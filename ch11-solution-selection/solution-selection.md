# Orchestration 实现方案选型详解

---

## 1. 方案 1：轻量级（Python/Go + Jenkins REST API）

### 适用场景
- 团队规模 < 50 人
- Jenkins 实例 2-5 个
- 已有 Python/Go 开发能力
- 希望快速落地（2-4 周内）

### 架构

```
GitLab Webhook
    ↓ HTTP POST
Orchestrator（Python Flask 服务）
    ↓ REST API
Jenkins A / B / C（多实例）
    ↓
制品上传到 Nexus
```

### 核心技术点

```python
# Jenkins REST API 调用
POST /job/{job-name}/buildWithParameters  # 触发构建
GET  /job/{job-name}/{build-number}/api/json  # 查询状态
GET  /job/{job-name}/{build-number}/consoleText  # 获取日志

# 关键：轮询获取构建号（Jenkins 触发后不立即返回 build number）
def get_build_number_from_queue(queue_url, cfg, timeout=60):
    deadline = time.time() + timeout
    while time.time() < deadline:
        resp = requests.get(f"{queue_url}api/json", auth=(cfg['user'], cfg['token']))
        data = resp.json()
        if 'executable' in data:
            return data['executable']['number']
        time.sleep(5)
    return None
```

### 优缺点

| 优点 | 缺点 |
|---|---|
| 快速落地（2-4 周） | 调度逻辑需自己维护 |
| 完全可控，可按需定制 | 缺乏弹性伸缩能力 |
| 适配现有 Jenkins 体系 | 调度服务本身需要高可用设计 |
| 运维简单（Python 进程） | 大规模时性能瓶颈 |

---

## 2. 方案 2：中等规模（Kubernetes + Jenkins Agent）

### 适用场景
- 团队规模 50-200 人
- 已有 Kubernetes 集群
- 构建频率 > 100 次/天
- 希望弹性伸缩

### 架构

```
Orchestrator → Kubernetes API
                    ↓
              Jenkins Agent Pod（按需动态创建）
                    ↓
              Nexus（制品存储）
```

### Kubernetes Jenkins Agent 配置

```yaml
# Kubernetes Plugin 配置（在 Jenkins Master）
# 安装：Kubernetes Plugin

# Pod Template 配置（在 Manage Jenkins → Clouds → Kubernetes）
containers:
  - name: build
    image: registry.internal/ci/embedded-build:22.04-v1.1
    tty: true
    resourceRequestCpu: "4"
    resourceLimitCpu: "8"
    resourceRequestMemory: "8Gi"
    resourceLimitMemory: "16Gi"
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

# Node Selector（调度到有工具链的节点）
nodeSelector:
  ci-role: build-arm
```

### 注意：HIL 不适合 Kubernetes

```
HIL 测试需要独占物理硬件（USB 设备、串口），无法在 Pod 中动态调度。

HIL Jenkins 实例应保持独立运行（不迁移到 Kubernetes），
通过 Orchestrator 的路由规则将 HIL 任务始终发送到独立的 Jenkins-HIL。
```

### 优缺点

| 优点 | 缺点 |
|---|---|
| 自动弹性伸缩 Agent | 学习成本高（K8s 运维）|
| 资源隔离好（Pod 级别） | HIL 需要额外设计（不适合 Pod）|
| 接近云原生 CI | 对嵌入式工具链支持较复杂 |
| 易于扩展 | 工具链挂载需要每个节点都有 |

---

## 3. 方案 3：企业级（Tekton / Argo Workflows）

### 适用场景
- 团队 200 人以上
- 已有完整 K8s + DevOps 平台
- 愿意重构现有 CI 体系

### 简述

Tekton 和 Argo Workflows 是原生 Kubernetes CI/CD 框架，将 Pipeline 定义为 Kubernetes 资源（CRD），天生支持云原生编排。

**对嵌入式团队的挑战**：
- HIL 硬件仍需特殊处理（Device Plugin 或节点亲和性）
- 现有 Jenkinsfile 需要完全重写
- 学习成本高，迁移风险大

**不推荐直接跳到方案 3**，除非：
- 团队有足够的 K8s/DevOps 专家
- 旧体系已经严重无法维护，推翻重来的成本低于维护成本

---

## 4. 技术选型决策树

```
当前团队规模？
├── < 20 人
│   └── 先不引入 Orchestration → Phase 1-3 足够
│
├── 20-100 人，Jenkins 已出现队列问题
│   └── → 选方案 1（Python + REST API）
│
├── 50-200 人，已有 K8s 基础设施
│   └── → 先方案 1，稳定后演进方案 2
│
└── 200 人以上，全面云原生化
    └── → 评估方案 3，或方案 1/2 的企业级加固版
```

---

## 5. 各方案实施要点

### 方案 1 实施要点（快速落地 Checklist）

```
□ Python 3.10+ 环境准备
□ pip install flask requests redis
□ Redis 部署（单机或主从）
□ Orchestrator 服务部署（systemd 管理）
□ GitLab Webhook URL 修改指向 Orchestrator
□ 各 Jenkins 的 REST API Token 配置
□ 路由规则配置（Jenkins 实例 → 任务类型映射）
□ 限流参数配置（每类 Jenkins 的最大并发数）
□ 监控接入（Prometheus metrics 暴露）
□ 告警配置（Orchestrator 宕机告警）
```

### 方案 2 实施要点

```
□ Kubernetes 集群就绪（含 build 节点，带工具链）
□ Jenkins Kubernetes Plugin 安装配置
□ Pod Template 定义（包含工具链挂载）
□ 节点标签配置（ci-role: build-arm 等）
□ HIL Jenkins 保留独立运行（不迁移到 K8s）
□ 制品存储迁移到 Nexus（不能用 Pod 本地存储）
□ 资源配额设置（ResourceQuota）
□ Pod 优先级类配置（PriorityClass，对应 P0/P1/P2）
```

---

## 6. 常见问题

### Q：方案 1 能支撑多大规模？

基于实际经验，方案 1（Python Orchestrator + 3-5 个 Jenkins）可以支撑：
- 日构建次数：100-500 次
- 并发任务数：20-50 个
- 团队规模：10-80 人

超出以上规模，考虑演进到方案 2。

### Q：方案 1 和 2 可以共存吗？

可以。实践路径：
1. 先用方案 1 建立 Orchestrator 框架
2. 方案 1 的 Orchestrator 负责路由
3. 部分 Jenkins 迁移到 K8s 动态 Agent（HIL 保持独立）
4. Orchestrator 同时管理 K8s Jenkins 和独立 HIL Jenkins
