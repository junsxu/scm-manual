# Jenkins 集群划分策略详解

---

## 1. 推荐集群方案（3+1 模式）

```
Jenkins-ARM    → ARM 交叉编译（gcc-arm-none-eabi）
Jenkins-X86    → x86 本地编译 + QEMU 模拟测试
Jenkins-HIL    → 硬件在环测试（物理板卡）
Jenkins-Prod   → 正式发布构建（独立环境，权限受控）
```

### 1.1 各实例配置

| 实例 | CPU | 内存 | 存储 | Agent 特殊要求 |
|---|---|---|---|---|
| Jenkins-ARM | 16C | 32G | 1TB SSD | ccache 目录、ARM 工具链 |
| Jenkins-X86 | 8C | 16G | 500G SSD | ccache 目录、QEMU 支持 |
| Jenkins-HIL | 4C | 8G | 200G | USB 直连 HIL 硬件、独立网络 |
| Jenkins-Prod | 8C | 16G | 500G SSD | 与 Jenkins-ARM 同配置，独立部署 |

### 1.2 Agent 标签策略

```groovy
// 在 Jenkinsfile 中通过 label 指定目标 Jenkins
agent { label 'arm-build' }    // → Jenkins-ARM 的 Agent
agent { label 'hil-node' }     // → Jenkins-HIL 的 Agent（有物理硬件）
agent { label 'x86-build' }    // → Jenkins-X86 的 Agent
agent { label 'release-build' }// → Jenkins-Prod 的 Agent
```

---

## 2. HIL 硬件独占锁定机制

### 2.1 问题描述

HIL 测试的核心挑战：**物理硬件无法虚拟化**。

```
场景：有 2 套 board_a 硬件，同时有 3 个 HIL 测试任务

如果没有锁机制：
  任务 A → 开始使用 board_a_01
  任务 B → 同时使用 board_a_01（冲突！）
  任务 C → 等待（因为 board_a_02 也被 B 的误操作占用）

结果：测试结果相互污染，烧录失败，设备损坏
```

### 2.2 完整 HIL 资源管理器

```python
# scripts/hil_resource_manager.py

import redis
import time
import logging
from contextlib import contextmanager
from typing import Optional

logger = logging.getLogger(__name__)

class HILResourceManager:
    """
    基于 Redis 的 HIL 硬件资源分布式锁管理器
    
    使用场景：
    - Jenkins-HIL 中的多个并发任务需要使用物理硬件
    - 确保同一时刻每块板卡只被一个任务使用
    """

    def __init__(self, redis_url: str = "redis://redis.internal:6379/0"):
        self.redis = redis.from_url(redis_url)
        self.lock_ttl = 1800    # 30 分钟超时（测试任务超时保护）
        self.poll_interval = 30  # 30 秒轮询间隔

    def list_boards(self) -> dict:
        """列出所有已知板卡及其状态"""
        board_ids = self.redis.smembers("hil:boards")
        result = {}
        for board_id in board_ids:
            board_id = board_id.decode()
            lock_key = f"hil:lock:{board_id}"
            owner = self.redis.get(lock_key)
            result[board_id] = {
                "status": "locked" if owner else "available",
                "locked_by": owner.decode() if owner else None,
                "ttl": self.redis.ttl(lock_key)
            }
        return result

    def register_board(self, board_id: str, metadata: dict = None):
        """注册新的 HIL 板卡"""
        self.redis.sadd("hil:boards", board_id)
        if metadata:
            self.redis.hset(f"hil:board:{board_id}", mapping=metadata)
        logger.info(f"Registered board: {board_id}")

    def acquire(self, board_id: str, task_id: str) -> bool:
        """
        尝试获取板卡独占锁。
        返回 True 表示成功获取，False 表示已被占用。
        """
        lock_key = f"hil:lock:{board_id}"
        result = self.redis.set(
            lock_key,
            task_id,
            nx=True,            # 仅当 key 不存在时设置（原子操作）
            ex=self.lock_ttl    # 超时自动释放（防止死锁）
        )
        if result:
            logger.info(f"Acquired lock: board={board_id}, task={task_id}")
            # 记录获取时间（用于监控）
            self.redis.hset(f"hil:lock_info:{board_id}", mapping={
                "task_id": task_id,
                "acquired_at": time.time(),
                "expires_at": time.time() + self.lock_ttl
            })
        return bool(result)

    def release(self, board_id: str, task_id: str) -> bool:
        """
        释放板卡锁。
        只有锁的持有者（task_id 匹配）才能释放，防止误释放他人的锁。
        使用 Lua 脚本保证检查和删除的原子性。
        """
        lock_key = f"hil:lock:{board_id}"
        lua_script = """
            local current = redis.call('get', KEYS[1])
            if current == ARGV[1] then
                redis.call('del', KEYS[1])
                redis.call('del', KEYS[2])
                return 1
            end
            return 0
        """
        result = self.redis.eval(
            lua_script,
            2,                           # 2 个 key
            lock_key,                    # KEYS[1]
            f"hil:lock_info:{board_id}", # KEYS[2]
            task_id                      # ARGV[1]
        )
        if result:
            logger.info(f"Released lock: board={board_id}, task={task_id}")
        else:
            logger.warning(f"Release failed (not owner): board={board_id}, task={task_id}")
        return bool(result)

    def wait_for_board(self, board_id: str, task_id: str,
                       timeout: int = 600) -> bool:
        """
        等待板卡可用并获取锁。
        timeout: 最大等待时间（秒），超时返回 False
        """
        deadline = time.time() + timeout
        attempt = 0

        while time.time() < deadline:
            if self.acquire(board_id, task_id):
                logger.info(f"Board {board_id} acquired after {attempt} attempts")
                return True

            remaining = deadline - time.time()
            if remaining <= 0:
                break

            current_owner = self.redis.get(f"hil:lock:{board_id}")
            logger.info(f"Board {board_id} busy (owner: {current_owner.decode() if current_owner else 'unknown'}), "
                        f"waiting... ({remaining:.0f}s remaining)")

            wait = min(self.poll_interval, remaining)
            time.sleep(wait)
            attempt += 1

        logger.error(f"Timeout waiting for board {board_id} (waited {timeout}s)")
        return False

    def find_available_board(self, board_type: str, task_id: str,
                              timeout: int = 600) -> Optional[str]:
        """
        从指定类型的板卡中找一个可用的并加锁。
        适用于有多块同型号板卡的情况（自动负载均衡）。
        """
        board_type_key = f"hil:board_type:{board_type}"
        boards = self.redis.smembers(board_type_key)

        if not boards:
            logger.error(f"No boards registered for type: {board_type}")
            return None

        # 先尝试立即获取（不等待）
        for board_id in boards:
            board_id = board_id.decode()
            if self.acquire(board_id, task_id):
                return board_id

        # 等待任意板卡释放
        deadline = time.time() + timeout
        while time.time() < deadline:
            time.sleep(self.poll_interval)
            for board_id in boards:
                board_id = board_id.decode()
                if self.acquire(board_id, task_id):
                    return board_id

        return None

    @contextmanager
    def board_lock(self, board_id: str, task_id: str, timeout: int = 600):
        """
        Context manager 用法，自动获取和释放锁：
        
        with hil_manager.board_lock("board_a_01", task_id) as locked:
            if not locked:
                raise RuntimeError("Failed to acquire board")
            # 执行测试...
        # 锁自动释放
        """
        acquired = self.wait_for_board(board_id, task_id, timeout)
        try:
            yield acquired
        finally:
            if acquired:
                self.release(board_id, task_id)
```

### 2.3 在 Jenkins Pipeline 中使用锁管理器

```groovy
// Jenkins Pipeline（调用 HIL 资源管理器）
stage('HIL Test') {
    agent { label 'hil-node' }
    steps {
        script {
            def taskId = "${JOB_NAME}-${BUILD_NUMBER}"
            def boardId = "board_a_01"

            // 等待板卡可用（最多等 10 分钟）
            def locked = sh(
                script: """
                    python3 - << 'PYTHON'
import sys
sys.path.insert(0, 'scripts')
from hil_resource_manager import HILResourceManager

mgr = HILResourceManager()
acquired = mgr.wait_for_board("${boardId}", "${taskId}", timeout=600)
sys.exit(0 if acquired else 1)
PYTHON
                """,
                returnStatus: true
            )

            if (locked != 0) {
                error("Failed to acquire HIL board ${boardId} within 10 minutes")
            }

            try {
                // 执行 HIL 测试
                sh '''
                    python3 scripts/power_control.py cycle RELAY1
                    sleep 5
                    bash scripts/flash_board.sh firmware.bin stm32f4x stlink
                    python3 scripts/hil_serial_test.py /dev/ttyUSB0
                '''
            } finally {
                // 确保锁被释放（即使测试失败）
                sh """
                    python3 -c "
from scripts.hil_resource_manager import HILResourceManager
HILResourceManager().release('${boardId}', '${taskId}')
"
                """
            }
        }
    }
}
```

### 2.4 HIL 锁监控

```bash
#!/bin/bash
# scripts/check_hil_locks.sh
# 查看当前 HIL 锁状态（运维监控用）

redis-cli -h redis.internal KEYS "hil:lock:*" | while read key; do
    owner=$(redis-cli -h redis.internal GET "$key")
    ttl=$(redis-cli -h redis.internal TTL "$key")
    board=$(echo "$key" | sed 's/hil:lock://')
    echo "Board: ${board} | Owner: ${owner} | TTL: ${ttl}s"
done

echo ""
echo "=== Available Boards ==="
# 查看所有注册的板卡
redis-cli -h redis.internal SMEMBERS "hil:boards" | while read board; do
    locked=$(redis-cli -h redis.internal EXISTS "hil:lock:${board}")
    status=$([ "$locked" = "1" ] && echo "LOCKED" || echo "AVAILABLE")
    echo "  ${board}: ${status}"
done
```

---

## 3. 常见问题

### 问题 1：HIL 锁超时后板卡处于未知状态

```python
# 解决：在锁超时时，触发板卡上电复位（恢复已知状态）
# 配置 Redis keyspace notification（当 key 过期时触发回调）

# redis.conf 中启用
# notify-keyspace-events "Ex"  # 启用过期事件通知

# Python 监听过期事件
pubsub = redis_client.pubsub()
pubsub.psubscribe("__keyevent@0__:expired")

for message in pubsub.listen():
    if message["type"] == "pmessage":
        key = message["data"].decode()
        if key.startswith("hil:lock:"):
            board_id = key.replace("hil:lock:", "")
            logger.warning(f"HIL lock expired for {board_id}, performing power cycle")
            power_cycle(board_id)  # 自动上电复位
```

### 问题 2：Jenkins-HIL 宕机，锁没有释放

```bash
# 方法 1：手动清除死锁
redis-cli -h redis.internal DEL "hil:lock:board_a_01"

# 方法 2：查看锁的 TTL，等待自动超时（最多 30 分钟）
redis-cli -h redis.internal TTL "hil:lock:board_a_01"
```

---

## 4. 日志与监控

### 4.1 HIL 资源使用率监控

```python
# Prometheus 指标暴露
from prometheus_client import Gauge

hil_board_status = Gauge(
    'hil_board_status',
    'HIL board lock status (1=locked, 0=available)',
    ['board_id']
)

def update_hil_metrics():
    """定期更新 HIL 板卡状态指标"""
    mgr = HILResourceManager()
    boards = mgr.list_boards()
    for board_id, info in boards.items():
        status = 1 if info["status"] == "locked" else 0
        hil_board_status.labels(board_id=board_id).set(status)
```

### 4.2 关键告警规则

| 告警 | 条件 | 说明 |
|---|---|---|
| HIL 全部占用 | 所有板卡连续 30 分钟被锁 | 可能有任务死锁 |
| HIL 锁超时频繁 | 每小时超过 3 次锁超时 | 测试脚本问题 |
| Jenkins-HIL 离线 | 心跳检测失败 | 立即告警 |
