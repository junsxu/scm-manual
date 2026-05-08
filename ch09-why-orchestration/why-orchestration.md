# 为什么需要 Orchestration

> 帮助团队做出"是否引入 Orchestration"的理性决策，包括瓶颈识别、成本评估和预期收益。

---

## 1. 单 Jenkins 的瓶颈本质

### 1.1 资源瓶颈

**症状**：

```bash
# Jenkins 队列中有大量任务在等待
# 通过 REST API 查看队列
curl http://jenkins:8080/queue/api/json \
    --user admin:token | python3 -m json.tool | grep -c '"why"'
# 返回数量就是等待中的任务数

# 查看 executor 使用情况
curl http://jenkins:8080/computer/api/json \
    --user admin:token | python3 -m json.tool | grep -E '"busy"|"idle"'
```

**根因**：

- 单 Jenkins 的 executor 数量受限于 Agent 机器的 CPU 核数
- 嵌入式交叉编译非常吃 CPU（`arm-none-eabi-gcc` 编译大型项目耗时很长）
- 多板卡并行构建时，10 个 executor 很快就被占满

### 1.2 队列问题

**症状**：

```
场景：develop 分支有 8 个普通 CI 任务在队列中，
      此时有一个 hotfix 需要紧急构建。

结果：hotfix 排在队列末尾，等待 15-30 分钟才能开始执行。
      紧急修复的响应速度完全不符合"紧急"的要求。
```

**根因**：Jenkins 原生的优先级队列能力有限，Priority Sorter Plugin 功能简单，无法实现跨 Jenkins 实例的优先级调度。

### 1.3 Pipeline 复杂度爆炸

**症状**：随着项目增加，Jenkinsfile 开始出现类似这样的代码：

```groovy
// 这是一个反模式：Jenkinsfile 既负责调度决策，又负责执行步骤
stage('Route and Execute') {
    steps {
        script {
            def arch = determineArchitecture()
            def availableAgent = findLeastLoadedAgent(arch)  // 调度决策
            if (arch == 'arm') {
                runOnAgent(availableAgent, 'arm-build.sh')    // 执行
            } else if (arch == 'riscv') {
                runOnAgent(availableAgent, 'riscv-build.sh')  // 执行
            }
            // ... 越来越复杂
        }
    }
}
```

**正确的职责分工**：

```
Orchestrator（调度层）：决定在哪里跑
Jenkins（执行层）：只管怎么跑
```

---

## 2. 引入 Orchestration 的判断流程

```
Step 1: 测量当前体系的关键指标（建议连续 2 周）
    ↓
Step 2: 对照阈值表，判断是否达到触发条件
    ↓
Step 3: 评估引入成本（人力、时间、风险）
    ↓
Step 4: 确认 → 进入 Phase 4 落地路径
```

### 2.1 关键指标测量脚本

```python
#!/usr/bin/env python3
# scripts/measure_ci_health.py
# 连接 Jenkins REST API，收集 CI 健康指标

import requests
import statistics
from datetime import datetime, timedelta

JENKINS_URL   = "http://jenkins.internal:8080"
JENKINS_USER  = "admin"
JENKINS_TOKEN = "api-token"

auth = (JENKINS_USER, JENKINS_TOKEN)

def get_recent_builds(job_name: str, count: int = 50) -> list:
    """获取最近 N 次构建信息"""
    url = f"{JENKINS_URL}/job/{job_name}/api/json"
    params = {"tree": f"builds[number,timestamp,duration,result,builtOn]{{0,{count}}}"}
    resp = requests.get(url, auth=auth, params=params)
    return resp.json().get("builds", [])

def get_queue_stats() -> dict:
    """获取当前队列统计"""
    url = f"{JENKINS_URL}/queue/api/json"
    resp = requests.get(url, auth=auth)
    items = resp.json().get("items", [])
    wait_times = []
    for item in items:
        in_queue_since = item.get("inQueueSince", 0)
        if in_queue_since:
            wait_ms = datetime.now().timestamp() * 1000 - in_queue_since
            wait_times.append(wait_ms / 60000)  # 转为分钟
    return {
        "queue_length": len(items),
        "avg_wait_min": statistics.mean(wait_times) if wait_times else 0,
        "max_wait_min": max(wait_times) if wait_times else 0,
    }

def analyze_builds(job_name: str):
    builds = get_recent_builds(job_name)
    if not builds:
        return

    durations_min = [b['duration'] / 60000 for b in builds if b.get('duration')]
    print(f"\n=== Job: {job_name} ===")
    print(f"  Average duration:  {statistics.mean(durations_min):.1f} min")
    print(f"  Max duration:      {max(durations_min):.1f} min")
    print(f"  95th percentile:   {sorted(durations_min)[int(len(durations_min)*0.95)]:.1f} min")

def main():
    print("=== CI Health Report ===")
    print(f"Generated: {datetime.now().isoformat()}")

    queue_stats = get_queue_stats()
    print(f"\n=== Queue Status ===")
    print(f"  Queue length:      {queue_stats['queue_length']}")
    print(f"  Avg wait time:     {queue_stats['avg_wait_min']:.1f} min")
    print(f"  Max wait time:     {queue_stats['max_wait_min']:.1f} min")

    # 分析主要 Job
    for job in ['firmware-build', 'firmware-test', 'firmware-hil']:
        analyze_builds(job)

    print("\n=== Orchestration Decision ===")
    print(f"  Queue > 15 min avg: {'YES → Consider Orchestration' if queue_stats['avg_wait_min'] > 15 else 'NO'}")

if __name__ == '__main__':
    main()
```

---

## 3. 引入 Orchestration 的成本与收益

### 3.1 成本评估

| 成本项 | 估算 | 说明 |
|---|---|---|
| 人力成本 | 2 人 × 6-8 周 | Orchestrator 开发 + 迁移 |
| 服务器成本 | 2-3 台新服务器 | Jenkins-ARM, Jenkins-HIL, Orchestrator |
| 学习成本 | 1-2 周 | 团队熟悉新架构 |
| 迁移风险 | 中等 | 按 Phase 4 步骤可控 |

### 3.2 预期收益

| 收益 | 量化目标 |
|---|---|
| hotfix 响应时间 | 从 30 分钟降至 5 分钟 |
| 构建队列等待 | 从 20 分钟降至 5 分钟 |
| HIL 资源利用率 | 从 60% 提升到 90%（精细调度） |
| 体系可扩展性 | 按需增加 Jenkins 实例，无需停服 |

### 3.3 不引入 Orchestration 的替代方案

如果团队资源有限，以下替代方案可以缓解（但不根治）瓶颈：

```bash
# 方案 A：增加 Jenkins Agent 数量（扩容）
# 缺点：治标不治本，资源浪费（忙时不够用，闲时浪费）

# 方案 B：使用 Jenkins Priority Sorter Plugin
# Manage Jenkins → Configure System → Queue Priority
# 缺点：只能在单 Jenkins 内排序，无法跨实例调度

# 方案 C：按项目划分 Jenkins 实例（手动路由）
# 手动将不同项目的 webhook 指向不同 Jenkins
# 缺点：路由逻辑分散在各处，难以统一管理
```

---

## 4. 常见问题

### Q1：Orchestration 会不会引入单点故障？

**解答**：是的，Orchestrator 本身成为新的关键节点。缓解措施：

- Orchestrator 设计为无状态（状态存在 Redis 中）
- 部署多实例（主备切换）
- 保留 GitLab webhook 直连 Jenkins 的回退路径
- Redis 配置主从复制

### Q2：现有的 Jenkinsfile 需要大幅改动吗？

**解答**：不需要。Orchestrator 的职责是**路由和调度**，各 Jenkins 内部的 Jenkinsfile 不需要改动。改动的只是：
- GitLab webhook 的目标 URL（指向 Orchestrator 而非 Jenkins）
- Jenkinsfile 中的制品上传/下载路径（统一指向 Nexus）

### Q3：如果 Orchestrator 宕机，CI 会停吗？

**解答**：有备用方案：
```bash
# 紧急情况下，将 GitLab webhook 直接改回 Jenkins
# GitLab → 项目 → Settings → Integrations → 修改 URL

# 或者在 Orchestrator 代码中实现 health endpoint
# 监控系统检测到宕机时自动修改 webhook
```
