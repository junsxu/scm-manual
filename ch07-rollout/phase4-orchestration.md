# Phase 4：规模化编排（2-4 个月）

> **目标**：单 Jenkins → 多 Jenkins 集群，引入 Orchestrator 调度层，统一制品库。
>
> **验收标准**：高优先级 hotfix 任务可在 **5 分钟内插队执行**，不受普通任务队列影响。
>
> **触发时机**：并行构建任务超过 10 个、或 HIL 资源出现争抢、或平均排队时间超过 15 分钟。

---

## 概述

Phase 4 解决 CI 体系的**规模化瓶颈**。

**迁移原则**：
- **不停服**：旧体系持续运行，新体系并行验证
- **可回滚**：每个步骤有明确回滚方案
- **渐进式**：先迁移低风险任务，再迁移核心 CI

**本阶段工作顺序**：
```
Step 1 → 部署 Orchestrator（透传模式，不改变行为）
Step 2 → 拆分 Jenkins-HIL（优先级最高，影响最清晰）
Step 3 → 拆分 Jenkins-ARM / Jenkins-X86
Step 4 → 迁移到统一 Artifact Repo（Nexus）
Step 5 → 可选：引入 Kubernetes
```

---

## 1. 软硬件准备

### 1.1 新增服务器

| 服务器 | 用途 | 最低配置 | 说明 |
|---|---|---|---|
| Orchestrator | Python Flask 调度服务 | 2C/4G/50G | 轻量，重要性高 |
| Redis | 分布式锁 + 队列状态 | 2C/4G/50G | Orchestrator 依赖 |
| Jenkins-ARM | ARM 交叉编译专用 | 8C/16G/500G SSD | 高 CPU 需求 |
| Jenkins-HIL | HIL 测试专用 | 4C/8G/200G | 靠近 HIL 硬件 |
| Jenkins-X86（可选） | x86 本地编译 | 8C/16G/500G SSD | 如有 x86 目标 |
| Nexus（升级） | 统一制品库 | 8C/16G/5TB HDD | 存储需求大 |

### 1.2 网络要求

```
Orchestrator ↔ Jenkins Master（各实例）：HTTP 8080（内网）
Orchestrator ↔ Redis：6379（内网）
GitLab → Orchestrator：HTTP（接收 webhook）
Orchestrator → 各 Jenkins：HTTP REST API
各 Jenkins Agent → Nexus：HTTP 8081
```

---

## 2. Step 1：部署 Orchestrator（透传模式）

### 2.1 安装 Orchestrator

```bash
# 在 Orchestrator 服务器上执行

# 安装依赖
sudo apt-get install -y python3 python3-pip redis-server

# 安装 Python 依赖
pip3 install flask==3.0.0 requests==2.31.0 redis==5.0.1

# 创建 Orchestrator 目录
mkdir -p /opt/orchestrator
cd /opt/orchestrator
```

```python
# /opt/orchestrator/main.py（完整实现见第 10 章 / 附录 C）
# Phase 4 Step 1：先部署透传模式（所有任务都转发到原有单 Jenkins）

from flask import Flask, request, jsonify
import requests
import logging

logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)

app = Flask(__name__)

# Step 1：只有一个 Jenkins（原有单实例）
JENKINS_INSTANCES = {
    "jenkins-origin": {
        "url": "http://jenkins-origin:8080",
        "user": "admin",
        "token": "xxx"
    }
}

def route_task_step1(arch: str, task_type: str) -> str:
    """Step 1：所有任务都路由到原有 Jenkins（透传模式）"""
    return "jenkins-origin"

@app.route('/submit', methods=['POST'])
def submit_task():
    data = request.json
    jenkins_id = route_task_step1(
        data.get('arch', 'arm'),
        data.get('task_type', 'build')
    )
    logger.info(f"[Passthrough] Routing to {jenkins_id}: {data.get('job_name')}")
    # 转发到对应 Jenkins
    return jsonify({'status': 'routed', 'jenkins': jenkins_id})

@app.route('/health', methods=['GET'])
def health():
    return jsonify({'status': 'ok', 'mode': 'passthrough-step1'})

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=8090)
```

### 2.2 Systemd 服务

```bash
cat > /etc/systemd/system/orchestrator.service << 'EOF'
[Unit]
Description=CI Orchestrator Service
After=network.target redis.service

[Service]
Type=simple
User=orchestrator
WorkingDirectory=/opt/orchestrator
ExecStart=/usr/bin/python3 main.py
Restart=always
RestartSec=10
StandardOutput=journal
StandardError=journal

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable orchestrator
sudo systemctl start orchestrator
```

### 2.3 修改 GitLab Webhook 指向 Orchestrator

```
GitLab → 项目 → Settings → Integrations → Jenkins CI

修改前：URL = http://jenkins-origin:8080/project/firmware-build
修改后：URL = http://orchestrator:8090/submit

注意：同时保留旧的 Jenkins webhook 作为备用
```

**验证 Step 1**：

```bash
# 测试 Orchestrator 接收并路由 webhook
curl -X POST http://orchestrator:8090/submit \
    -H 'Content-Type: application/json' \
    -d '{"job_name": "firmware-build", "arch": "arm", "task_type": "build", "priority": "normal"}'

# 检查健康状态
curl http://orchestrator:8090/health

# 验证构建仍然正常触发（观察 Jenkins 日志）
tail -f /var/log/jenkins/jenkins.log
```

**回滚方案**：修改 GitLab webhook URL 重新指回 Jenkins-Origin。

---

## 3. Step 2：拆分 Jenkins-HIL

### 3.1 部署 Jenkins-HIL 实例

```bash
# 在 HIL 控制主机或独立服务器上安装新的 Jenkins 实例
# 安装步骤同 Phase 1 Step 3

# Jenkins-HIL 专用配置
# - 只配置 HIL 相关 Job（hil-test-board-a 等）
# - Agent 直连到 HIL 控制主机
# - 不配置编译 Agent
```

### 3.2 修改 Orchestrator 路由（Step 2 版本）

```python
# 更新 route_task 函数

JENKINS_INSTANCES = {
    "jenkins-origin": {"url": "http://jenkins-origin:8080", ...},
    "jenkins-hil":    {"url": "http://jenkins-hil:8080",   ...},
}

def route_task_step2(arch: str, task_type: str) -> str:
    """Step 2：HIL 任务路由到专用 Jenkins-HIL"""
    if task_type == "hil":
        return "jenkins-hil"
    return "jenkins-origin"  # 其他任务仍走原 Jenkins
```

**并行运行 2 周，对比结果**：

```bash
# 对比 Jenkins-HIL 和之前在 Jenkins-Origin 的 HIL 测试结果
# 确认：
# 1. 测试结果一致
# 2. 没有多余的资源争抢
# 3. HIL 测试执行时间变化在合理范围内（< 10%）
```

**回滚方案**：修改 Orchestrator 的 `route_task` 函数，将 `"hil"` 类型改为路由到 `jenkins-origin`。

---

## 4. Step 3：拆分编译 Jenkins

### 4.1 部署 Jenkins-ARM

```bash
# 新服务器安装 Jenkins，专门用于 ARM 编译
# 配置：
# - Agent 挂载 /opt/toolchains（ARM 工具链）
# - Agent 挂载 /cache/ccache（编译缓存）
# - Docker 环境（使用 embedded-build:22.04-v1.x 镜像）
# - 足够的 CPU 和内存用于并行编译
```

### 4.2 Step 3 路由配置

```python
JENKINS_INSTANCES = {
    "jenkins-origin": {...},   # 临时保留，作为 fallback
    "jenkins-arm":    {"url": "http://jenkins-arm:8080", ...},
    "jenkins-hil":    {"url": "http://jenkins-hil:8080", ...},
}

def route_task_step3(arch: str, task_type: str) -> str:
    """Step 3：按架构路由编译任务"""
    if task_type == "hil":
        return "jenkins-hil"
    if arch == "arm":
        return "jenkins-arm"
    if arch == "x86":
        return "jenkins-origin"  # x86 暂时仍走原 Jenkins
    return "jenkins-origin"
```

**稳定运行 1 个月后**，退役 Jenkins-Origin（或降级为备用）。

---

## 5. Step 4：引入统一 Artifact Repo

### 5.1 升级 Nexus 配置

```bash
# 将各 Jenkins 实例的制品上传统一指向同一个 Nexus

# 在所有 Jenkinsfile 中，统一 ARTIFACT_REPO 变量
environment {
    ARTIFACT_REPO = 'http://nexus.internal:8081/repository/firmware'
}

# 迁移旧制品（脚本批量迁移）
# scripts/migrate_artifacts.sh
```

### 5.2 Artifact 路径规范化

多 Jenkins 之间的关键约定：**统一路径格式**

```
http://nexus.internal:8081/repository/firmware/{product}/{branch}/{commit-short}/{filename}

Jenkins-ARM 上传：
  → /firmware/router/develop/abc1234/firmware-abc1234-board_a.bin

Jenkins-HIL 下载（无需重新编译）：
  ← /firmware/router/develop/abc1234/firmware-abc1234-board_a.bin

# 下载时校验 checksum（防止传输损坏）
sha256sum -c firmware-*.bin.sha256 || exit 1
```

---

## 6. Step 5（可选）：引入 Kubernetes

**评估时机**：
- Jenkins Agent 数量超过 20 个
- 构建频率超过 100 次/天
- 团队有 Kubernetes 运维能力

```yaml
# kubernetes/jenkins-agent-pod-template.yaml
apiVersion: v1
kind: Pod
metadata:
  name: jenkins-agent
  namespace: ci
spec:
  containers:
    - name: build
      image: registry.internal/ci/embedded-build:22.04-v1.1
      resources:
        requests:
          cpu: "4"
          memory: "8Gi"
        limits:
          cpu: "8"
          memory: "16Gi"
      volumeMounts:
        - name: toolchains
          mountPath: /opt/toolchains
          readOnly: true
        - name: ccache
          mountPath: /cache/ccache
  volumes:
    - name: toolchains
      hostPath:
        path: /opt/toolchains
    - name: ccache
      hostPath:
        path: /cache/ccache
  nodeSelector:
    ci-role: build-arm   # 调度到 ARM 构建节点
```

> 注意：HIL 测试不适合 Kubernetes 调度（需要独占物理硬件），HIL Jenkins 保持独立运行。

---

## 7. Orchestrator 完整实现

完整 Python Orchestrator 实现参见 [附录 C](../ch15-migration/orchestrator-reference.md)，核心功能：

| 功能 | 说明 |
|---|---|
| 优先级队列 | P0 hotfix > P1 release > P2 normal > P3 nightly |
| 任务路由 | 按 arch/task_type 分发到对应 Jenkins |
| 限流 | ARM 最大并发 5，HIL 最大并发 2 |
| 重试 | 失败自动重试，最多 2 次，指数退避 |
| Fallback | Jenkins 宕机时自动切换备用实例 |
| 幂等性 | task_id 唯一，防止重复触发 |

---

## 8. Phase 4 验收检查清单

```
□ Orchestrator 服务运行稳定（运行超过 1 周无异常）
□ Jenkins-HIL 独立运行，HIL 任务不再影响编译队列
□ Jenkins-ARM 独立运行，ARM 编译资源有保障
□ hotfix 任务（P0 优先级）可以在 5 分钟内开始执行
□ 各 Jenkins 实例之间通过 Nexus 传递制品（不再本地传输）
□ Orchestrator Fallback 机制测试通过（模拟 Jenkins 宕机）
□ 旧 Jenkins-Origin 可以安全退役（所有任务已迁移）
□ 迁移过程中没有 CI 中断（不停服验证）
□ 监控大盘可以看到各 Jenkins 的负载和队列状态
```

---

## 9. 常见问题与解决

### 问题 1：Orchestrator 任务路由错误（ARM 任务被发到 Jenkins-HIL）

```bash
# 检查路由逻辑
curl -X POST http://orchestrator:8090/submit \
    -H 'Content-Type: application/json' \
    -d '{"arch": "arm", "task_type": "build", "job_name": "test"}'
# 观察返回的 jenkins 字段

# 查看路由日志
journalctl -u orchestrator -n 50 | grep "Routing"
```

### 问题 2：多 Jenkins 时 Artifact 找不到

```bash
# 确认所有 Jenkins 的 ARTIFACT_REPO 指向同一个 Nexus URL
# 在各 Jenkins 的 Jenkinsfile 中检查：
grep ARTIFACT_REPO Jenkinsfile

# 确认 Nexus 路径格式一致
curl http://nexus.internal:8081/repository/firmware/router/develop/abc1234/
```

### 问题 3：Redis 连接失败导致 HIL 锁失效

```bash
# 检查 Redis 服务
sudo systemctl status redis-server
redis-cli ping  # 应该返回 PONG

# 检查 Redis 中的 HIL 锁状态
redis-cli keys "hil:lock:*"
redis-cli hgetall "hil:lock:board_a_01"

# 强制释放死锁（谨慎使用）
redis-cli del "hil:lock:board_a_01"
```

---

## 10. 日志与监控

### 10.1 Orchestrator 关键指标

| 指标 | 目标值 | 告警阈值 |
|---|---|---|
| 队列等待时间（P0） | < 1 分钟 | > 5 分钟 |
| 队列等待时间（P2） | < 10 分钟 | > 20 分钟 |
| 任务路由错误率 | 0% | > 0.1% |
| Jenkins 可用性 | > 99% | < 95%（连续失败） |
| 限流触发频率 | < 5%/小时 | > 20%/小时（说明资源不足） |

### 10.2 监控大盘建议

```python
# Orchestrator 暴露 Prometheus metrics（可接入 Grafana）
# 安装 prometheus_client
# pip3 install prometheus_client

from prometheus_client import Counter, Gauge, Histogram, start_http_server

queue_size    = Gauge('orchestrator_queue_size', 'Current queue size', ['priority'])
task_total    = Counter('orchestrator_tasks_total', 'Total tasks submitted', ['status', 'jenkins'])
wait_duration = Histogram('orchestrator_wait_seconds', 'Task queue wait time', ['priority'])

# 在 Orchestrator 启动时开启 metrics 端点（默认 :9090）
start_http_server(9090)
```

Grafana Dashboard 建议面板：
- 各 Jenkins 当前并发任务数
- 优先级队列长度趋势
- 任务平均等待时间趋势
- 各 Jenkins 构建成功率
