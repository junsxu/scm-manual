# Orchestrator 服务参考实现

> 基于方案 1（Python Flask + Jenkins REST API）的完整参考实现，可直接用于生产部署。
>
> 依赖：`pip install flask requests redis`

---

## 完整源码

```python
# orchestrator/main.py

from flask import Flask, request, jsonify
import requests
import redis
import threading
import time
import logging
import uuid
from dataclasses import dataclass, field
from typing import Optional
from queue import PriorityQueue, Empty

logging.basicConfig(
    level=logging.INFO,
    format='%(asctime)s [%(levelname)s] %(name)s: %(message)s'
)
logger = logging.getLogger(__name__)

app = Flask(__name__)

# ─── 配置 ───────────────────────────────────────────────────────────────────

JENKINS_INSTANCES = {
    "jenkins-arm":  {"url": "http://jenkins-arm:8080",  "user": "admin", "token": "xxx"},
    "jenkins-x86":  {"url": "http://jenkins-x86:8080",  "user": "admin", "token": "xxx"},
    "jenkins-hil":  {"url": "http://jenkins-hil:8080",  "user": "admin", "token": "xxx"},
    "jenkins-test": {"url": "http://jenkins-test:8080", "user": "admin", "token": "xxx"},
}

FALLBACK_MAP = {
    "jenkins-arm":  ["jenkins-arm-secondary"],
    "jenkins-x86":  [],
    "jenkins-hil":  [],
    "jenkins-test": ["jenkins-x86"],
}

THROTTLE_LIMITS = {
    "jenkins-arm":  5,
    "jenkins-x86":  10,
    "jenkins-hil":  2,
    "jenkins-test": 8,
}

PRIORITY_MAP = {
    "hotfix":  0,
    "release": 1,
    "normal":  2,
    "nightly": 3,
}

redis_client = redis.Redis(host='redis', port=6379, db=0, decode_responses=True)

# ─── 数据模型 ────────────────────────────────────────────────────────────────

@dataclass(order=True)
class Task:
    priority:  float
    task_id:   str  = field(compare=False)
    job_name:  str  = field(compare=False)
    params:    dict = field(compare=False)
    arch:      str  = field(compare=False)
    task_type: str  = field(compare=False)
    submitted_at: float = field(compare=False, default_factory=time.time)

task_queue = PriorityQueue()

# ─── 路由逻辑 ────────────────────────────────────────────────────────────────

def route_task(task: Task) -> str:
    if task.task_type == "hil":
        return "jenkins-hil"
    if task.task_type == "test":
        return "jenkins-test"
    if task.arch == "arm":
        return "jenkins-arm"
    if task.arch == "x86":
        return "jenkins-x86"
    return "jenkins-x86"

def route_with_fallback(task: Task) -> str:
    primary = route_task(task)
    health  = check_jenkins_health(primary)

    if not health.get("online"):
        for fb in FALLBACK_MAP.get(primary, []):
            if check_jenkins_health(fb).get("online"):
                logger.warning(f"{primary} offline → fallback {fb}")
                return fb

    if not check_throttle(primary):
        for fb in FALLBACK_MAP.get(primary, []):
            if check_throttle(fb) and check_jenkins_health(fb).get("online"):
                logger.info(f"{primary} throttled → fallback {fb}")
                return fb

    return primary

# ─── 限流 ────────────────────────────────────────────────────────────────────

def check_throttle(jenkins_id: str) -> bool:
    key     = f"throttle:{jenkins_id}"
    current = int(redis_client.get(key) or 0)
    limit   = THROTTLE_LIMITS.get(jenkins_id, 5)
    return current < limit

def acquire_slot(jenkins_id: str):
    redis_client.incr(f"throttle:{jenkins_id}")
    redis_client.expire(f"throttle:{jenkins_id}", 3600)

def release_slot(jenkins_id: str):
    lua = "local v=redis.call('get',KEYS[1]) if v and tonumber(v)>0 then return redis.call('decr',KEYS[1]) end return 0"
    redis_client.eval(lua, 1, f"throttle:{jenkins_id}")

# ─── Jenkins API 封装 ────────────────────────────────────────────────────────

def check_jenkins_health(jenkins_id: str) -> dict:
    cfg = JENKINS_INSTANCES.get(jenkins_id, {})
    if not cfg:
        return {"online": False}
    try:
        resp = requests.get(
            f"{cfg['url']}/computer/api/json",
            auth=(cfg['user'], cfg['token']),
            timeout=5
        )
        data = resp.json()
        total = data.get('totalExecutors', 0)
        busy  = data.get('busyExecutors', 0)
        return {
            "online": True,
            "total": total,
            "busy": busy,
            "idle": total - busy,
        }
    except Exception:
        return {"online": False}

def trigger_jenkins_job(jenkins_id: str, job_name: str, params: dict) -> Optional[int]:
    cfg = JENKINS_INSTANCES[jenkins_id]
    url = f"{cfg['url']}/job/{job_name}/buildWithParameters"
    resp = requests.post(url, params=params, auth=(cfg['user'], cfg['token']), timeout=30)
    if resp.status_code in (200, 201):
        queue_url = resp.headers.get('Location', '')
        return _poll_queue_item(cfg, queue_url)
    logger.error(f"Trigger failed {jenkins_id}/{job_name}: {resp.status_code}")
    return None

def _poll_queue_item(cfg: dict, queue_url: str, timeout: int = 60) -> Optional[int]:
    deadline = time.time() + timeout
    while time.time() < deadline:
        try:
            resp = requests.get(f"{queue_url}api/json", auth=(cfg['user'], cfg['token']))
            data = resp.json()
            if 'executable' in data:
                return data['executable']['number']
        except Exception:
            pass
        time.sleep(5)
    return None

def get_build_status(jenkins_id: str, job_name: str, build_number: int) -> str:
    cfg = JENKINS_INSTANCES[jenkins_id]
    url = f"{cfg['url']}/job/{job_name}/{build_number}/api/json"
    try:
        resp = requests.get(url, auth=(cfg['user'], cfg['token']), timeout=10)
        data = resp.json()
        if data.get('building'):
            return 'IN_PROGRESS'
        return data.get('result', 'UNKNOWN')
    except Exception:
        return 'ERROR'

def wait_for_completion(jenkins_id: str, job_name: str, build_num: int,
                        timeout: int = 3600) -> str:
    deadline = time.time() + timeout
    while time.time() < deadline:
        status = get_build_status(jenkins_id, job_name, build_num)
        if status != 'IN_PROGRESS':
            return status
        time.sleep(30)
    return 'TIMEOUT'

# ─── 状态管理 ────────────────────────────────────────────────────────────────

def update_task_status(task_id: str, **kwargs):
    key = f"task:{task_id}"
    kwargs['updated_at'] = str(time.time())
    redis_client.hset(key, mapping={k: str(v) for k, v in kwargs.items()})
    redis_client.expire(key, 7 * 24 * 3600)

# ─── 任务执行 ────────────────────────────────────────────────────────────────

def execute_task_with_retry(task: Task, jenkins_id: str, max_retry: int = 2):
    params = {**task.params, 'task_id': task.task_id}

    for attempt in range(max_retry + 1):
        build_num = trigger_jenkins_job(jenkins_id, task.job_name, params)
        if not build_num:
            if attempt < max_retry:
                time.sleep(30 * (attempt + 1))
                continue
            break

        update_task_status(task.task_id, status='IN_PROGRESS',
                           jenkins=jenkins_id, build_number=build_num, attempt=attempt+1)

        status = wait_for_completion(jenkins_id, task.job_name, build_num)
        logger.info(f"Task {task.task_id} attempt {attempt+1}: {status}")

        if status == 'SUCCESS':
            update_task_status(task.task_id, status='SUCCESS',
                               jenkins=jenkins_id, build_number=build_num)
            return

        if status in ('ABORTED',):
            break

        if attempt < max_retry:
            wait_time = 30 * (2 ** attempt)
            logger.warning(f"Retrying task {task.task_id} in {wait_time}s")
            time.sleep(wait_time)

    update_task_status(task.task_id, status='FAILED', jenkins=jenkins_id)
    logger.error(f"Task {task.task_id} failed after {max_retry+1} attempts")

def execute_and_release(task: Task, jenkins_id: str):
    try:
        execute_task_with_retry(task, jenkins_id)
    except Exception as e:
        logger.error(f"Unexpected error for task {task.task_id}: {e}", exc_info=True)
        update_task_status(task.task_id, status='FAILED', error=str(e))
    finally:
        release_slot(jenkins_id)

# ─── 调度工作线程 ────────────────────────────────────────────────────────────

def scheduler_worker():
    logger.info("Scheduler worker started")
    while True:
        try:
            task: Task = task_queue.get(timeout=30)
        except Empty:
            continue

        jenkins_id = route_with_fallback(task)

        if not check_throttle(jenkins_id):
            task.priority = min(task.priority + 0.5, 3.5)
            task_queue.put(task)
            time.sleep(10)
            continue

        acquire_slot(jenkins_id)
        update_task_status(task.task_id, status='DISPATCHED', jenkins=jenkins_id)

        threading.Thread(
            target=execute_and_release,
            args=(task, jenkins_id),
            daemon=True,
            name=f"task-{task.task_id[:8]}"
        ).start()

# ─── HTTP API ────────────────────────────────────────────────────────────────

@app.route('/submit', methods=['POST'])
def submit_task():
    data = request.json or {}
    priority_name = data.get('priority', 'normal')
    task = Task(
        priority  = PRIORITY_MAP.get(priority_name, 2),
        task_id   = data.get('task_id', str(uuid.uuid4())),
        job_name  = data.get('job_name', ''),
        params    = data.get('params', {}),
        arch      = data.get('arch', 'x86'),
        task_type = data.get('task_type', 'build'),
    )

    # 幂等检查
    existing = redis_client.hget(f"task:{task.task_id}", 'status')
    if existing in ('QUEUED', 'IN_PROGRESS', 'DISPATCHED', 'SUCCESS'):
        return jsonify({'task_id': task.task_id, 'status': existing, 'duplicate': True})

    update_task_status(task.task_id, status='QUEUED', job_name=task.job_name,
                       priority=priority_name)
    task_queue.put(task)
    logger.info(f"Queued task {task.task_id} ({priority_name}): {task.job_name}")
    return jsonify({'task_id': task.task_id, 'status': 'queued'})

@app.route('/status/<task_id>', methods=['GET'])
def get_status(task_id: str):
    data = redis_client.hgetall(f"task:{task_id}")
    if not data:
        return jsonify({'status': 'unknown', 'task_id': task_id})
    return jsonify(data)

@app.route('/queue/stats', methods=['GET'])
def queue_stats():
    return jsonify({
        'total_queue_size': task_queue.qsize(),
        'throttle_status': {
            jid: {
                'current': int(redis_client.get(f"throttle:{jid}") or 0),
                'limit': limit
            }
            for jid, limit in THROTTLE_LIMITS.items()
        }
    })

@app.route('/dashboard', methods=['GET'])
def dashboard():
    instances = {}
    for jid in JENKINS_INSTANCES:
        health = check_jenkins_health(jid)
        health['throttle_current'] = int(redis_client.get(f"throttle:{jid}") or 0)
        health['throttle_limit']   = THROTTLE_LIMITS.get(jid, 5)
        instances[jid] = health
    return jsonify({
        'timestamp': time.time(),
        'queue_size': task_queue.qsize(),
        'jenkins_instances': instances,
    })

@app.route('/health', methods=['GET'])
def health():
    return jsonify({
        'status': 'ok',
        'queue_size': task_queue.qsize(),
        'redis': 'ok' if redis_client.ping() else 'error'
    })

# ─── 启动 ────────────────────────────────────────────────────────────────────

if __name__ == '__main__':
    threading.Thread(target=scheduler_worker, daemon=True, name="scheduler").start()
    app.run(host='0.0.0.0', port=8090, threaded=True)
```

---

## 部署说明

### 目录结构

```
orchestrator/
├── main.py               ← 主程序（上方完整代码）
├── requirements.txt      ← 依赖声明
└── orchestrator.service  ← systemd 服务文件
```

```
# requirements.txt
flask==3.0.0
requests==2.31.0
redis==5.0.1
prometheus_client==0.20.0  # 可选，用于监控指标暴露
```

### 快速测试

```bash
# 提交一个 ARM 编译任务
curl -X POST http://orchestrator:8090/submit \
    -H 'Content-Type: application/json' \
    -d '{
        "job_name": "firmware-build",
        "arch": "arm",
        "task_type": "build",
        "priority": "normal",
        "params": {"BOARD": "board_a", "BRANCH": "develop"}
    }'

# 查询任务状态
curl http://orchestrator:8090/status/{task_id}

# 查看队列统计
curl http://orchestrator:8090/queue/stats

# 查看 Dashboard
curl http://orchestrator:8090/dashboard | python3 -m json.tool
```
