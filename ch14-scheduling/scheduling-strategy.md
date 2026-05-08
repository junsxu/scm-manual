# 调度策略详解

---

## 1. 优先级队列实现

### 1.1 优先级定义

```python
PRIORITY_MAP = {
    "hotfix":  0,   # 紧急修复，最高优先级
    "release": 1,   # 发布构建
    "normal":  2,   # 常规 CI（feature/develop）
    "nightly": 3,   # 夜间构建（利用低峰期）
}

# 优先级通过 webhook payload 中的字段传入
# 示例 webhook payload：
# {
#   "job_name": "firmware-build",
#   "priority": "hotfix",   ← 由 GitLab webhook 或手动触发时指定
#   "arch": "arm",
#   "branch": "hotfix/critical-uart-bug"
# }

# 自动优先级推断（根据分支名）
def infer_priority(branch: str, manual_priority: str = None) -> str:
    if manual_priority:
        return manual_priority
    if branch.startswith("hotfix/"):
        return "hotfix"
    if branch.startswith("release/") or branch == "main":
        return "release"
    if branch == "nightly" or branch.endswith("-nightly"):
        return "nightly"
    return "normal"
```

### 1.2 队列调度器

```python
def scheduler_worker():
    """主调度循环：从优先级队列取任务，分发到 Jenkins"""
    logger.info("Scheduler started")

    while True:
        try:
            task: Task = task_queue.get(timeout=30)
        except Empty:
            continue

        jenkins_id = route_task(task)

        # 检查限流
        if not check_throttle(jenkins_id):
            # 超出限流：重新入队，稍后重试
            # 优先级适当降低，防止高优先级任务无限抢占（饥饿保护）
            new_priority = min(task.priority + 0.1, 3.0)
            task_queue.put(Task(
                priority=new_priority,
                task_id=task.task_id,
                **{k: getattr(task, k) for k in ['job_name', 'params', 'arch', 'task_type']}
            ))
            time.sleep(5)
            continue

        # 获取执行槽
        acquire_slot(jenkins_id)

        # 异步执行（不阻塞调度器）
        threading.Thread(
            target=execute_task_safe,
            args=(task, jenkins_id),
            daemon=True,
            name=f"task-{task.task_id[:8]}"
        ).start()

def execute_task_safe(task: Task, jenkins_id: str):
    """执行任务（含错误处理）"""
    try:
        execute_task_with_retry(task, jenkins_id)
    except Exception as e:
        logger.error(f"Unexpected error executing task {task.task_id}: {e}", exc_info=True)
        update_task_status(task.task_id, status="FAILED", error=str(e))
    finally:
        release_slot(jenkins_id)
```

---

## 2. 限流配置

### 2.1 动态限流

限流上限可以根据当前时间动态调整（低峰期允许更多并发）：

```python
import datetime

def get_throttle_limit(jenkins_id: str) -> int:
    """根据时间段动态调整限流"""
    hour = datetime.datetime.now().hour

    base_limits = {
        "jenkins-arm":  5,
        "jenkins-x86":  10,
        "jenkins-hil":  2,
        "jenkins-test": 8,
    }

    # 夜间（22:00 - 06:00）允许更高并发（用于 nightly build）
    if 22 <= hour or hour < 6:
        night_multiplier = 1.5
        return int(base_limits.get(jenkins_id, 5) * night_multiplier)

    # 工作时间（09:00 - 18:00）限制 nightly 并发（优先保障 normal 任务）
    return base_limits.get(jenkins_id, 5)
```

### 2.2 资源感知限流

```python
def check_jenkins_health(jenkins_id: str) -> dict:
    """检查 Jenkins 实例健康状态"""
    cfg = JENKINS_INSTANCES[jenkins_id]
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
            "total_executors": total,
            "busy_executors":  busy,
            "idle_executors":  total - busy,
            "load_percent":    (busy / total * 100) if total > 0 else 0
        }
    except Exception:
        return {"online": False}
```

---

## 3. Fallback 机制

### 3.1 Jenkins 实例 Fallback 配置

```python
# Fallback 关系配置（按优先级列表）
FALLBACK_MAP = {
    "jenkins-arm":  ["jenkins-arm-secondary", "jenkins-x86"],  # ARM 满时用备用实例，再用 x86
    "jenkins-x86":  ["jenkins-x86-secondary"],
    "jenkins-hil":  [],   # HIL 没有 Fallback（必须有物理硬件）
    "jenkins-test": ["jenkins-x86"],
}

def route_with_fallback(task: Task) -> str:
    """带 Fallback 的路由"""
    primary = route_task(task)

    # 检查主目标健康状态
    health = check_jenkins_health(primary)
    if not health["online"]:
        logger.warning(f"{primary} is offline, trying fallback")
        for fallback in FALLBACK_MAP.get(primary, []):
            fb_health = check_jenkins_health(fallback)
            if fb_health["online"]:
                logger.info(f"Routing to fallback: {fallback}")
                return fallback
        # 所有 Fallback 都不可用
        logger.error(f"No available Jenkins for task {task.task_id}")
        return primary  # 仍然尝试，会失败并重试

    # 检查限流（满载时尝试 Fallback）
    if not check_throttle(primary):
        for fallback in FALLBACK_MAP.get(primary, []):
            if check_throttle(fallback) and check_jenkins_health(fallback)["online"]:
                logger.info(f"Load balancing to fallback: {fallback}")
                return fallback

    return primary
```

### 3.2 任务暂存（Jenkins 宕机时）

```python
def handle_jenkins_down(jenkins_id: str):
    """
    Jenkins 宕机处理：
    1. 将该 Jenkins 的所有 IN_PROGRESS 任务标记为失败
    2. 将 QUEUED 任务重新路由到其他 Jenkins（或等待恢复）
    """
    # 查找所有分配到该 Jenkins 的排队任务
    task_keys = redis_client.keys("task:*")
    rerouted = 0

    for key in task_keys:
        data = redis_client.hgetall(key)
        if not data:
            continue
        task_data = {k.decode(): v.decode() for k, v in data.items()}

        if (task_data.get("jenkins") == jenkins_id and
            task_data.get("status") == "QUEUED"):
            # 重新入队，Orchestrator 会路由到 Fallback
            task_id = task_data["task_id"]
            update_task_status(task_id, status="REROUTED", jenkins="")
            # 重建 Task 对象并重新入队
            # ...
            rerouted += 1

    logger.warning(f"Jenkins {jenkins_id} down: rerouted {rerouted} tasks")
```

---

## 4. 调度策略监控

### 4.1 队列健康检查

```python
@app.route('/queue/stats', methods=['GET'])
def queue_stats():
    """实时队列统计"""
    # 按优先级统计队列中的任务数
    priority_counts = {0: 0, 1: 0, 2: 0, 3: 0}
    queue_items = list(task_queue.queue)  # 注意：这会获取内存队列的快照

    for item in queue_items:
        priority = int(item.priority)
        priority_counts[priority] = priority_counts.get(priority, 0) + 1

    return jsonify({
        "total_queue_size": task_queue.qsize(),
        "by_priority": {
            "p0_hotfix":  priority_counts[0],
            "p1_release": priority_counts[1],
            "p2_normal":  priority_counts[2],
            "p3_nightly": priority_counts[3],
        },
        "throttle_status": {
            jenkins_id: {
                "current": int(redis_client.get(f"throttle:{jenkins_id}") or 0),
                "limit":   limit
            }
            for jenkins_id, limit in THROTTLE_LIMITS.items()
        }
    })
```

### 4.2 关键调度指标

| 指标 | 计算方式 | 告警条件 |
|---|---|---|
| P0 任务等待时间 | 从提交到开始执行的时间 | > 5 分钟 |
| P2 任务等待时间 | 同上 | > 20 分钟 |
| 限流触发率 | 被限流次数 / 总提交次数 | > 20%（说明资源不足） |
| Fallback 触发率 | Fallback 次数 / 总路由次数 | > 5%（说明主实例有问题） |
| 队列积压增长率 | 队列长度变化趋势 | 持续增长超过 10 分钟 |
