# Orchestration 层架构详解

> 涵盖四项核心职责的设计与实现，以及任务重试、幂等性、状态聚合方案。

---

## 1. 职责 1：任务路由（Routing）

### 1.1 路由维度

路由决策基于三个维度：

```python
def route_task(task: Task) -> str:
    """
    路由规则优先级（从上到下依次匹配）：
    1. task_type 优先（HIL 必须去 HIL Jenkins）
    2. arch 次之（ARM 去 ARM Jenkins）
    3. 默认兜底
    """
    # HIL 测试必须在有物理硬件的 Jenkins 上
    if task.task_type == "hil":
        return "jenkins-hil"

    # 测试任务（QEMU 等）
    if task.task_type == "test":
        return "jenkins-test"

    # 发布任务（可能需要签名等特殊权限）
    if task.task_type == "release":
        return "jenkins-arm"  # 发布通常也是 ARM 构建

    # 按架构路由编译任务
    arch_map = {
        "arm":   "jenkins-arm",
        "x86":   "jenkins-x86",
        "riscv": "jenkins-riscv",
    }
    return arch_map.get(task.arch, "jenkins-x86")
```

### 1.2 资源感知路由（进阶）

```python
def route_with_load_balancing(task: Task) -> str:
    """
    在路由时考虑各 Jenkins 的当前负载，
    优先分配到空闲 Jenkins（同类型中负载最低的）
    """
    primary = get_primary_jenkins(task)  # 按规则获取主目标
    load = get_jenkins_load(primary)

    if load > LOAD_THRESHOLD:
        # 主目标过载，尝试 fallback
        fallback = get_fallback_jenkins(primary)
        if fallback:
            logger.info(f"Load balancing: {primary}({load}%) → {fallback}")
            return fallback

    return primary

def get_jenkins_load(jenkins_id: str) -> float:
    """查询 Jenkins executor 使用率（0-100）"""
    cfg = JENKINS_INSTANCES[jenkins_id]
    resp = requests.get(
        f"{cfg['url']}/computer/api/json",
        auth=(cfg['user'], cfg['token']),
        timeout=5
    )
    data = resp.json()
    total = data.get('totalExecutors', 1)
    busy  = data.get('busyExecutors', 0)
    return (busy / total) * 100
```

---

## 2. 职责 2：队列调度（Scheduling）

### 2.1 优先级队列设计

```python
from dataclasses import dataclass, field
from queue import PriorityQueue

@dataclass(order=True)
class Task:
    priority: int               # 0=hotfix, 1=release, 2=normal, 3=nightly
    task_id:  str = field(compare=False)
    job_name: str = field(compare=False)
    params:   dict = field(compare=False)
    arch:     str = field(compare=False)
    task_type: str = field(compare=False)
    submitted_at: float = field(compare=False, default_factory=time.time)

PRIORITY_MAP = {
    "hotfix":  0,  # 最高优先级，紧急修复
    "release": 1,  # 发布构建
    "normal":  2,  # 普通 CI（feature/develop 分支）
    "nightly": 3,  # 夜间构建，利用空闲时段
}

task_queue = PriorityQueue()
```

### 2.2 限流（Throttling）

```python
# 每类 Jenkins 的最大并发任务数（防止某类任务压垮特定 Jenkins）
THROTTLE_LIMITS = {
    "jenkins-arm":  5,   # ARM 编译最多 5 并发（受 CPU 限制）
    "jenkins-x86":  10,  # x86 编译最多 10 并发
    "jenkins-hil":  2,   # HIL 最多 2 并发（受硬件套数限制）
    "jenkins-test": 8,   # 测试最多 8 并发
}

def check_throttle(jenkins_id: str) -> bool:
    """检查是否超过限流（基于 Redis 计数器）"""
    key = f"throttle:{jenkins_id}"
    current = int(redis_client.get(key) or 0)
    limit   = THROTTLE_LIMITS.get(jenkins_id, 5)
    return current < limit

def acquire_slot(jenkins_id: str):
    """占用一个执行槽"""
    key = f"throttle:{jenkins_id}"
    redis_client.incr(key)
    redis_client.expire(key, 3600)  # 1 小时过期（兜底，防止计数器泄漏）

def release_slot(jenkins_id: str):
    """释放执行槽"""
    key = f"throttle:{jenkins_id}"
    # 使用 Lua 脚本保证原子性（不能小于 0）
    lua_script = """
        local val = redis.call('get', KEYS[1])
        if val and tonumber(val) > 0 then
            return redis.call('decr', KEYS[1])
        end
        return 0
    """
    redis_client.eval(lua_script, 1, key)
```

---

## 3. 职责 3：Pipeline 编排（Orchestration）

### 3.1 跨 Jenkins 流水线

```python
async def run_pipeline(task_def: dict) -> dict:
    """
    跨 Jenkins 编排执行顺序：
    Build（Jenkins-ARM）→ Test（Jenkins-Test）→ Package（Jenkins-ARM）→ Release
    """
    results = {}

    # Step 1：构建
    build_result = await submit_and_wait(
        jenkins_id="jenkins-arm",
        job_name="firmware-build",
        params={
            "BOARD": task_def["board"],
            "CONFIG": "release",
            "BRANCH": task_def["branch"],
            "GIT_COMMIT": task_def["commit"]
        }
    )
    results["build"] = build_result

    if build_result["status"] != "SUCCESS":
        return {"status": "FAILED", "failed_at": "build", "results": results}

    # Step 2：测试（等待 Build 完成后才开始）
    test_result = await submit_and_wait(
        jenkins_id="jenkins-test",
        job_name="firmware-test",
        params={
            "ARTIFACT_COMMIT": task_def["commit"],
            "BRANCH": task_def["branch"]
        }
    )
    results["test"] = test_result

    if test_result["status"] != "SUCCESS":
        return {"status": "FAILED", "failed_at": "test", "results": results}

    # Step 3：打包发布（仅在测试通过后）
    package_result = await submit_and_wait(
        jenkins_id="jenkins-arm",
        job_name="firmware-package",
        params={"VERSION": task_def.get("version", ""), "COMMIT": task_def["commit"]}
    )
    results["package"] = package_result

    return {
        "status": "SUCCESS" if package_result["status"] == "SUCCESS" else "FAILED",
        "results": results
    }
```

### 3.2 并行编排（多架构同时构建）

```python
import asyncio

async def run_parallel_builds(task_def: dict) -> dict:
    """并行触发多架构构建，等待全部完成"""
    tasks = [
        submit_and_wait("jenkins-arm",   "firmware-build", {"ARCH": "arm",   **task_def}),
        submit_and_wait("jenkins-x86",   "firmware-build", {"ARCH": "x86",   **task_def}),
        submit_and_wait("jenkins-riscv", "firmware-build", {"ARCH": "riscv", **task_def}),
    ]

    results = await asyncio.gather(*tasks, return_exceptions=True)

    all_passed = all(
        isinstance(r, dict) and r.get("status") == "SUCCESS"
        for r in results
    )

    return {
        "status": "SUCCESS" if all_passed else "FAILED",
        "arm_result":   results[0],
        "x86_result":   results[1],
        "riscv_result": results[2],
    }
```

---

## 4. 职责 4：状态聚合（State Aggregation）

### 4.1 状态存储设计

```python
# 任务状态使用 Redis Hash 存储
# key: task:{task_id}
# fields: status, jenkins, build_number, started_at, finished_at, result_url

def update_task_status(task_id: str, **kwargs):
    key = f"task:{task_id}"
    kwargs['updated_at'] = time.time()
    redis_client.hset(key, mapping={k: str(v) for k, v in kwargs.items()})
    redis_client.expire(key, 7 * 24 * 3600)  # 7 天过期

def get_task_status(task_id: str) -> dict:
    key = f"task:{task_id}"
    data = redis_client.hgetall(key)
    if not data:
        return {"status": "unknown", "task_id": task_id}
    return {k.decode(): v.decode() for k, v in data.items()}
```

### 4.2 聚合 Dashboard API

```python
@app.route('/dashboard', methods=['GET'])
def dashboard():
    """汇总所有 Jenkins 的当前状态"""
    result = {
        "timestamp": time.time(),
        "queue": {
            "size": task_queue.qsize(),
        },
        "jenkins_instances": {},
        "recent_tasks": []
    }

    # 查询各 Jenkins 状态
    for jenkins_id, cfg in JENKINS_INSTANCES.items():
        try:
            resp = requests.get(
                f"{cfg['url']}/computer/api/json",
                auth=(cfg['user'], cfg['token']),
                timeout=5
            )
            data = resp.json()
            throttle_key = f"throttle:{jenkins_id}"
            result["jenkins_instances"][jenkins_id] = {
                "status": "online",
                "total_executors": data.get("totalExecutors", 0),
                "busy_executors":  data.get("busyExecutors", 0),
                "current_tasks":   int(redis_client.get(throttle_key) or 0),
                "throttle_limit":  THROTTLE_LIMITS.get(jenkins_id, 5),
            }
        except Exception as e:
            result["jenkins_instances"][jenkins_id] = {
                "status": "offline",
                "error": str(e)
            }

    # 最近 20 个任务
    task_keys = redis_client.keys("task:*")
    recent = []
    for k in task_keys[:20]:
        task_data = redis_client.hgetall(k)
        if task_data:
            recent.append({k.decode(): v.decode() for k, v in task_data.items()})
    result["recent_tasks"] = sorted(recent, key=lambda x: x.get("updated_at", "0"), reverse=True)[:20]

    return jsonify(result)
```

---

## 5. 任务重试与幂等性

### 5.1 重试策略

```python
def execute_task_with_retry(task: Task, jenkins_id: str, max_retry: int = 2):
    """执行任务，失败时指数退避重试"""
    params = {**task.params, 'task_id': task.task_id}

    for attempt in range(max_retry + 1):
        try:
            build_num = trigger_jenkins_job(jenkins_id, task.job_name, params)
            if not build_num:
                raise RuntimeError(f"Failed to get build number from {jenkins_id}")

            status = wait_for_completion(jenkins_id, task.job_name, build_num)

            if status == "SUCCESS":
                update_task_status(task.task_id,
                    status="SUCCESS",
                    jenkins=jenkins_id,
                    build_number=build_num,
                    attempts=attempt + 1
                )
                return

            # 非成功状态，判断是否值得重试
            if status in ("FAILURE", "UNSTABLE") and attempt < max_retry:
                wait_time = 30 * (2 ** attempt)  # 指数退避：30s, 60s
                logger.warning(f"Task {task.task_id} failed (attempt {attempt+1}), "
                               f"retrying in {wait_time}s")
                time.sleep(wait_time)
                continue

            if status == "ABORTED":
                # 手动取消的不重试
                break

        except Exception as e:
            logger.error(f"Task {task.task_id} attempt {attempt+1} exception: {e}")
            if attempt < max_retry:
                time.sleep(30 * (attempt + 1))

    update_task_status(task.task_id, status="FAILED", attempts=max_retry + 1)
```

### 5.2 幂等性保障

```python
# 幂等性：同一个 task_id 不重复执行
def submit_task_idempotent(task: Task) -> dict:
    """幂等提交：同一 task_id 只执行一次"""
    existing = redis_client.hget(f"task:{task.task_id}", "status")
    if existing:
        status = existing.decode()
        if status in ("QUEUED", "IN_PROGRESS", "SUCCESS"):
            logger.info(f"Task {task.task_id} already {status}, skip")
            return {"task_id": task.task_id, "status": status, "duplicate": True}

    # 标记为已入队
    update_task_status(task.task_id, status="QUEUED", job_name=task.job_name)
    task_queue.put(task)
    return {"task_id": task.task_id, "status": "queued"}
```

---

## 6. 常见问题

### 问题 1：Orchestrator 重启后队列中的任务丢失

**解决**：任务入队时同时持久化到 Redis（或数据库），重启后从持久化存储恢复队列。

```python
def enqueue_persistent(task: Task):
    """持久化入队"""
    # 1. 写入 Redis
    task_data = {
        "task_id": task.task_id,
        "job_name": task.job_name,
        "priority": task.priority,
        "arch": task.arch,
        "task_type": task.task_type,
        "params": json.dumps(task.params),
        "status": "QUEUED",
        "submitted_at": time.time()
    }
    redis_client.hset(f"task:{task.task_id}", mapping=task_data)

    # 2. 加入 Redis Sorted Set（按优先级排序，支持持久化恢复）
    redis_client.zadd("task_queue", {task.task_id: task.priority})

    # 3. 加入内存队列
    task_queue.put(task)
```

### 问题 2：多个 Orchestrator 实例并发重复路由

```python
# 使用 Redis 分布式锁确保同一任务只被一个 Orchestrator 处理
def acquire_task_lock(task_id: str) -> bool:
    lock_key = f"processing_lock:{task_id}"
    return redis_client.set(lock_key, "1", nx=True, ex=300)  # 5 分钟锁

def release_task_lock(task_id: str):
    redis_client.delete(f"processing_lock:{task_id}")
```
