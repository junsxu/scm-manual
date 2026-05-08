# 附录 C：Orchestrator 服务参考实现（Python）

> 以下是一个可直接运行的 Orchestrator 服务骨架，基于方案 1（REST API 调度）。
>
> **依赖**：`pip install flask requests redis`
>
> 完整生产级实现（含 Fallback、幂等性、Prometheus 监控）见 [第 15 章附录](../ch15-migration/orchestrator-reference.md)。

---

## 快速启动

```bash
# 1. 安装依赖
pip install flask requests redis

# 2. 确保 Redis 运行
redis-server &

# 3. 启动 Orchestrator
python3 orchestrator/main.py

# 4. 验证运行
curl http://localhost:8090/health
# → {"status": "ok", "queue_size": 0}
```

---

## 核心代码

```python
# orchestrator/main.py
# 依赖：pip install flask requests redis

from flask import Flask, request, jsonify
import requests
import redis
import threading
import time
import logging
import uuid
from dataclasses import dataclass, field
from typing import Optional
from queue import PriorityQueue

logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)

app = Flask(__name__)

# ─── 配置 ───────────────────────────────────────────────────────────────────

JENKINS_INSTANCES = {
    "jenkins-arm":  {"url": "http://jenkins-arm:8080",  "user": "admin", "token": "xxx"},
    "jenkins-x86":  {"url": "http://jenkins-x86:8080",  "user": "admin", "token": "xxx"},
    "jenkins-hil":  {"url": "http://jenkins-hil:8080",  "user": "admin", "token": "xxx"},
    "jenkins-test": {"url": "http://jenkins-test:8080", "user": "admin", "token": "xxx"},
}

THROTTLE_LIMITS = {
    "jenkins-arm":  5,
    "jenkins-x86":  10,
    "jenkins-hil":  2,
    "jenkins-test": 8,
}

redis_client = redis.Redis(host='redis', port=6379, db=0)

# ─── 数据模型 ────────────────────────────────────────────────────────────────

@dataclass(order=True)
class Task:
    priority: int               # 数值越小优先级越高（0=hotfix, 2=normal）
    task_id:  str = field(compare=False)
    job_name: str = field(compare=False)
    params:   dict = field(compare=False)
    arch:     str = field(compare=False)   # arm / x86 / riscv
    task_type: str = field(compare=False)  # build / test / hil / release

task_queue = PriorityQueue()

# ─── 路由逻辑 ────────────────────────────────────────────────────────────────

def route_task(task: Task) -> str:
    """根据任务属性决定目标 Jenkins"""
    if task.task_type == "hil":
        return "jenkins-hil"
    if task.task_type == "test":
        return "jenkins-test"
    if task.arch == "arm":
        return "jenkins-arm"
    if task.arch == "x86":
        return "jenkins-x86"
    return "jenkins-x86"  # 默认

# ─── Jenkins API 封装 ────────────────────────────────────────────────────────

def trigger_jenkins_job(jenkins_id: str, job_name: str, params: dict) -> Optional[int]:
    """触发 Jenkins Job，返回构建号"""
    cfg = JENKINS_INSTANCES[jenkins_id]
    url = f"{cfg['url']}/job/{job_name}/buildWithParameters"

    resp = requests.post(
        url, params=params,
        auth=(cfg['user'], cfg['token']),
        timeout=30
    )

    if resp.status_code in (200, 201):
        # 从 Location header 获取构建号
        location = resp.headers.get('Location', '')
        build_number = _poll_queue_item(cfg, location)
        logger.info(f"Triggered {jenkins_id}/{job_name} → build #{build_number}")
        return build_number
    else:
        logger.error(f"Failed to trigger {jenkins_id}/{job_name}: {resp.status_code}")
        return None

def _poll_queue_item(cfg: dict, queue_url: str) -> Optional[int]:
    """等待队列项转换为构建号"""
    for _ in range(30):
        resp = requests.get(
            f"{queue_url}api/json",
            auth=(cfg['user'], cfg['token'])
        )
        data = resp.json()
        if 'executable' in data:
            return data['executable']['number']
        time.sleep(5)
    return None

def get_build_status(jenkins_id: str, job_name: str, build_number: int) -> str:
    """查询构建状态：SUCCESS / FAILURE / ABORTED / IN_PROGRESS"""
    cfg = JENKINS_INSTANCES[jenkins_id]
    url = f"{cfg['url']}/job/{job_name}/{build_number}/api/json"
    resp = requests.get(url, auth=(cfg['user'], cfg['token']))
    data = resp.json()

    if data.get('building'):
        return 'IN_PROGRESS'
    return data.get('result', 'UNKNOWN')

# ─── 调度工作线程 ────────────────────────────────────────────────────────────

def scheduler_worker():
    """从优先级队列取任务，调度到对应 Jenkins"""
    while True:
        task: Task = task_queue.get()
        jenkins_id = route_task(task)

        # 限流检查
        throttle_key = f"throttle:{jenkins_id}"
        current = int(redis_client.get(throttle_key) or 0)
        limit = THROTTLE_LIMITS.get(jenkins_id, 5)

        if current >= limit:
            # 超出限流，重新入队（降低优先级，避免饥饿）
            logger.warning(f"{jenkins_id} throttled ({current}/{limit}), requeue {task.task_id}")
            task.priority = min(task.priority + 1, 3)
            task_queue.put(task)
            time.sleep(10)
            continue

        # 执行任务
        redis_client.incr(throttle_key)
        redis_client.expire(throttle_key, 3600)

        threading.Thread(
            target=execute_task,
            args=(task, jenkins_id),
            daemon=True
        ).start()

def execute_task(task: Task, jenkins_id: str):
    """执行单个任务（含重试逻辑）"""
    params = {**task.params, 'task_id': task.task_id}
    max_retry = 2

    for attempt in range(max_retry + 1):
        build_num = trigger_jenkins_job(jenkins_id, task.job_name, params)
        if not build_num:
            time.sleep(30)
            continue

        # 轮询等待完成
        status = wait_for_completion(jenkins_id, task.job_name, build_num)

        if status == 'SUCCESS':
            logger.info(f"Task {task.task_id} succeeded on {jenkins_id} #{build_num}")
            redis_client.decr(f"throttle:{jenkins_id}")
            redis_client.hset(f"task:{task.task_id}", mapping={
                'status': 'SUCCESS',
                'jenkins': jenkins_id,
                'build': build_num
            })
            return

        logger.warning(f"Task {task.task_id} attempt {attempt+1} failed: {status}")
        time.sleep(30 * (attempt + 1))  # 指数退避

    redis_client.decr(f"throttle:{jenkins_id}")
    redis_client.hset(f"task:{task.task_id}", mapping={'status': 'FAILED'})
    logger.error(f"Task {task.task_id} failed after {max_retry} retries")

def wait_for_completion(jenkins_id: str, job_name: str, build_num: int,
                         timeout: int = 3600) -> str:
    """轮询等待构建完成，返回最终状态"""
    deadline = time.time() + timeout
    while time.time() < deadline:
        status = get_build_status(jenkins_id, job_name, build_num)
        if status != 'IN_PROGRESS':
            return status
        time.sleep(30)
    return 'TIMEOUT'

# ─── HTTP API ────────────────────────────────────────────────────────────────

@app.route('/submit', methods=['POST'])
def submit_task():
    """提交任务接口"""
    data = request.json
    task = Task(
        priority  = {'hotfix': 0, 'release': 1, 'normal': 2, 'nightly': 3}.get(
                        data.get('priority', 'normal'), 2),
        task_id   = data.get('task_id', str(uuid.uuid4())),
        job_name  = data['job_name'],
        params    = data.get('params', {}),
        arch      = data.get('arch', 'x86'),
        task_type = data.get('task_type', 'build'),
    )
    task_queue.put(task)
    logger.info(f"Queued task {task.task_id} (priority={task.priority})")
    return jsonify({'task_id': task.task_id, 'status': 'queued'})

@app.route('/status/<task_id>', methods=['GET'])
def get_status(task_id: str):
    """查询任务状态接口"""
    info = redis_client.hgetall(f"task:{task_id}")
    if not info:
        return jsonify({'status': 'pending_or_unknown'})
    return jsonify({k.decode(): v.decode() for k, v in info.items()})

@app.route('/health', methods=['GET'])
def health():
    return jsonify({'status': 'ok', 'queue_size': task_queue.qsize()})

# ─── 启动 ────────────────────────────────────────────────────────────────────

if __name__ == '__main__':
    threading.Thread(target=scheduler_worker, daemon=True).start()
    app.run(host='0.0.0.0', port=8090)
```

---

## 使用方式

```bash
# 提交一个 ARM 编译任务
curl -X POST http://orchestrator:8090/submit \
  -H 'Content-Type: application/json' \
  -d '{
    "job_name": "firmware-build",
    "arch": "arm",
    "task_type": "build",
    "priority": "normal",
    "params": {
      "BOARD": "board_a",
      "BRANCH": "develop"
    }
  }'

# 提交一个 hotfix（最高优先级）
curl -X POST http://orchestrator:8090/submit \
  -H 'Content-Type: application/json' \
  -d '{
    "job_name": "firmware-build",
    "arch": "arm",
    "task_type": "build",
    "priority": "hotfix",
    "params": {
      "BOARD": "board_a",
      "BRANCH": "hotfix/critical-fix"
    }
  }'

# 查询任务状态
curl http://orchestrator:8090/status/{task_id}
# → {"status": "SUCCESS", "jenkins": "jenkins-arm", "build": "42"}

# 健康检查
curl http://orchestrator:8090/health
# → {"status": "ok", "queue_size": 3}
```

---

## 生产部署注意事项

| 项目 | 说明 |
|---|---|
| Redis 高可用 | 配置 Redis 主从或 Sentinel，防止状态丢失 |
| Orchestrator 多实例 | 多实例时需要分布式锁防止重复调度（见完整实现） |
| Jenkins Token 安全 | Token 存入环境变量或 Vault，不要硬编码 |
| 日志持久化 | 配置 journald 或将日志写入文件，设置轮转 |
| 健康监控 | 对 `/health` 端点设置定期探活告警 |

完整生产级实现（含 Fallback、幂等性保障、Prometheus 指标、systemd 服务文件）：
→ [第 15 章 orchestrator-reference.md](../ch15-migration/orchestrator-reference.md)
