# 嵌入式团队 CI/CD 体系建设完整指南

> 版本：v1.0
> 日期：2026-04-21
> 适用对象：嵌入式软件团队 SCM 工程师 / CI/CD 架构师 / DevOps 负责人

---

## 阅读路径说明

本指南分为两个部分，覆盖嵌入式 CI/CD 体系建设的完整生命周期：

| 阶段 | 内容 | 适用时机 |
|---|---|---|
| **PART I** | 基础体系建设（第 1-8 章） | 团队 CI/CD 从 0 到 1 |
| **PART II** | 规模化编排（第 9-15 章） | 并行任务 10+、多架构、HIL 测试规模化 |

> 建议首次阅读按顺序通读；已有基础的团队可直接从 PART II 第 9 章开始。

---

# PART I：基础体系建设

> 目标：让一个嵌入式团队可以从 0 到 1 搭建可持续运转的 SCM + CI/CD 体系，并具备工程化扩展能力。

---

## 第 1 章　整体架构（Embedded CI/CD Reference Architecture）

嵌入式 CI/CD 体系整理为四层：

```
┌─────────────────────────────┐
│        开发协作层           │
│  GitLab / Gerrit            │
│  MR/CR + Code Review        │
└─────────────┬───────────────┘
              │ webhook / trigger
┌─────────────▼───────────────┐
│        CI 编排层            │
│  Jenkins Pipeline           │
│  (Declarative / Scripted)   │
└─────────────┬───────────────┘
              │
┌─────────────▼───────────────┐
│        构建测试层           │
│  Cross Compile / UT / AT    │
│  QEMU / HIL / Mock          │
└─────────────┬───────────────┘
              │
┌─────────────▼───────────────┐
│        制品管理层           │
│  Firmware / SDK / Image     │
│  版本化 + 发布              │
└─────────────────────────────┘
```

**各层职责一句话总结：**

- **开发协作层**：代码入口与质量门禁
- **CI 编排层**：构建流程的调度与执行
- **构建测试层**：多目标编译与自动化验证
- **制品管理层**：产物版本化存储与发布

---

## 第 2 章　SCM 层设计（GitLab + Gerrit 分工）

### 2.1 职责划分原则

GitLab 和 Gerrit 不要功能重叠，而是明确职责边界：

| 系统 | 职责 |
|---|---|
| Gerrit | 强制代码评审（CR Gate）|
| GitLab | Repo 托管 + CI 触发 + Issue 管理 |

工业界常见模式（尤其通信设备/嵌入式）：

- Gerrit = "代码入口"（质量门禁）
- GitLab = "工程平台"（流程整合）

### 2.2 典型代码流

```
开发者 → push → Gerrit
            ↓ review + verify
        merge → GitLab mirror
                  ↓ webhook
               Jenkins pipeline
```

三重门禁：

- Gerrit 做"质量门禁"
- Jenkins 做"构建门禁"
- GitLab 做"平台整合"

### 2.3 分支策略（嵌入式推荐）

不要直接用 GitFlow，建议简化：

```
main        → 可发布版本
develop     → 集成分支
feature/*   → 功能开发
hotfix/*    → 紧急修复
release/*   → 发布分支（可选）
```

**关键原则：**

- `main` 必须始终可烧录
- `develop` 必须始终可编译
- `feature` 必须 CI 通过才能合入

---

## 第 3 章　Jenkins Pipeline 设计

### 3.1 Pipeline 分层结构

建议拆成**标准 Stage 模板**：

```groovy
pipeline {
  agent { docker { image 'embedded-build:latest' } }

  stages {
    stage("Checkout")       { ... }
    stage("Toolchain Setup"){ ... }
    stage("Build")          { ... }
    stage("Unit Test")      { ... }
    stage("Static Analysis"){ ... }
    stage("Package")        { ... }
    stage("Artifact Upload"){ ... }
    stage("Integration Test"){ ... }
  }

  post {
    failure { notifyTeam() }
    success { archiveArtifacts 'dist/**' }
  }
}
```

### 3.2 嵌入式关键点：交叉编译

工具链管理必须标准化，建议结构：

```
/opt/toolchains/
    ├── gcc-arm-none-eabi-10
    ├── aarch64-linux-gnu
    └── riscv64-unknown-elf
```

Jenkins 中统一封装：

```bash
export TOOLCHAIN=/opt/toolchains/gcc-arm-none-eabi-10
export PATH=$TOOLCHAIN/bin:$PATH
export CROSS_COMPILE=arm-none-eabi-
```

### 3.3 构建脚本必须"无状态"

不要这样：

```bash
make
```

必须这样：

```bash
make clean
make all BOARD=xxx CONFIG=release
```

保证：可重复、可追溯、可并行。

### 3.4 Pipeline 优化

#### 并行编译

```groovy
parallel {
  stage("Board A") {
    steps { sh 'make all BOARD=board_a' }
  }
  stage("Board B") {
    steps { sh 'make all BOARD=board_b' }
  }
}
```

#### Cache 策略

- ccache（强烈推荐，可将重复编译提速 3-10 倍）
- Docker layer cache

---

## 第 4 章　测试体系（CI 的核心价值）

### 4.1 测试分层

| 层级 | 工具 | 特点 |
|---|---|---|
| 单元测试 | Unity / CMock | 快速，毫秒级 |
| 集成测试 | 自定义脚本 | 中速，分钟级 |
| 系统测试 | HIL | 慢但真实，接近实际运行环境 |

### 4.2 嵌入式测试难点解决方案

#### 方案 1：QEMU 模拟

适用于：

- ARM Linux
- RTOS 模拟（FreeRTOS / Zephyr 等）

```bash
qemu-system-arm -M virt -cpu cortex-a15 \
  -kernel firmware.elf \
  -nographic -serial mon:stdio
```

#### 方案 2：HIL（Hardware in Loop）

典型架构：

```
Jenkins → 控制板卡 → 烧录 → 执行测试 → 回传结果
```

关键技术点：

- 串口自动化（pyserial）
- 电源控制（继电器模块）
- JTAG / SWD 自动烧录（OpenOCD / J-Link Commander）

### 4.3 自动化测试触发策略

| 触发 | 测试 |
|---|---|
| 每次提交 | UT |
| 每次 merge | Build + UT |
| 每日构建 | Integration Test |
| 每周 | System Test（HIL）|

---

## 第 5 章　制品管理（Firmware / SDK）

### 5.1 输出物定义

嵌入式常见输出物，必须规范：

```
firmware.bin
bootloader.bin
rootfs.img
sdk.tar.gz
symbols.map        ← 调试必须保留
build.log          ← 问题追溯必须保留
```

### 5.2 版本号规范

推荐格式：

```
{产品}-{版本}-{commit}-{时间}.{扩展名}

例：
router-v1.2.3-abc1234-20260421.bin
```

### 5.3 制品存储选型

| 规模 | 推荐方案 |
|---|---|
| 小团队（<10人）| GitLab Package Registry |
| 中等规模 | Nexus Repository |
| 企业级 | JFrog Artifactory |

### 5.4 发布流程

```
CI 通过 → 打 tag → 自动打包 → 上传制品库 → 通知相关方
```

---

## 第 6 章　工程化关键规范

### 6.1 Build 可复现（Reproducible Build）

必须保证：

- 同一 commit → 同一 binary（字节级一致）
- 禁止在代码中引入系统时间（`__DATE__` / `__TIME__` 宏）
- 工具链版本锁定（在 CI 配置中显式指定版本号）

锁定示例：

```bash
# 明确版本，禁止使用 latest
export TOOLCHAIN_VERSION=gcc-arm-none-eabi-10.3-2021.10
```

### 6.2 环境标准化（强烈建议 Docker）

```dockerfile
FROM ubuntu:22.04

RUN apt-get update && apt-get install -y \
    gcc-arm-none-eabi \
    gcc-aarch64-linux-gnu \
    cmake \
    ninja-build \
    ccache \
    && rm -rf /var/lib/apt/lists/*

ENV CCACHE_DIR=/cache/ccache
```

Jenkins 直接用 container 跑，保证每次构建环境一致。

### 6.3 配置管理（SCM 真正核心）

嵌入式必须区分四类受控对象：

| 类型 | 示例 | 管理方式 |
|---|---|---|
| 代码 | driver / app | Git |
| 配置 | board config | Git |
| 工具链 | 编译器 | 固定版本 + 路径 |
| 依赖 | SDK / 第三方库 | Git submodule / package registry |

建议 Repo 结构：

```
repo/
 ├── src/
 ├── configs/
 │    ├── board_a.conf
 │    └── board_b.conf
 ├── toolchains/        ← 工具链版本声明文件
 └── scripts/           ← 构建/测试/发布脚本
```

---

## 第 7 章　统一落地路径

> 以下路径将基础体系建设与规模化编排统一为一套连贯演进路线。

### Phase 1（1-2 周）：能跑起来

- GitLab + Gerrit 打通（参见附录 B）
- Jenkins 部署，配置第一条 Pipeline
- 能自动 build，能看到构建结果

**验收标准：** 开发者 push 代码后，15 分钟内可收到构建成功/失败通知。

### Phase 2（2-4 周）：标准化

- 引入 UT（Unity / CMock）
- 标准化 build 脚本（无状态、参数化）
- 加入制品管理（版本号 + 存储）
- Docker 化构建环境

**验收标准：** 任意新成员 clone 后可在 CI 环境复现构建结果。

### Phase 3（1-2 个月）：自动化测试

- QEMU 模拟测试接入 CI
- HIL 测试平台建设
- 多板卡并行构建
- 发布流程自动化（tag → 制品 → 通知）

**验收标准：** 每次 merge 到 develop 后，自动完成 Build + UT + 集成测试，无需人工介入。

### Phase 4（2-4 个月）：单 Jenkins → 多 Jenkins 编排

> 当并行构建任务超过 10 个、或出现 HIL 资源争抢时，启动此阶段。

- 部署 Orchestrator 调度服务（参见附录 C）
- 拆分 Jenkins 集群（按架构/任务类型）
- 统一 Artifact Repo（Nexus / Artifactory）
- 平滑迁移（参见第 15 章）

**验收标准：** 高优先级 hotfix 任务可在 5 分钟内插队执行，不受普通任务队列影响。

### Phase 5（长期）：DevSecOps

- 安全扫描（SAST / 依赖漏洞检测）
- 覆盖率分析接入 CI
- 自动回归体系
- 性能基准测试自动化

---

## 第 8 章　常见坑与关键成功要素

### 8.1 三个关键成功要素

**① 工具链标准化（否则全乱）**

工具链版本不一致是嵌入式 CI 最常见的问题根源，同一代码在不同机器产出不同二进制，导致问题无法复现。解决方案：工具链版本与 CI 配置一起纳入版本控制。

**② Pipeline 模板化（否则不可复制）**

每个项目手写一套 Jenkinsfile 会导致维护成本爆炸。解决方案：抽取 Jenkins Shared Library，各项目复用同一套模板（参见附录 A）。

**③ 测试自动化（否则 CI 只是"自动编译"）**

没有自动化测试的 CI 体系只能发现编译错误，无法发现功能回归。解决方案：哪怕只有最基础的 UT，也要接入 CI 并设为 merge 门禁。

### 8.2 常见坑

| 坑 | 根因 | 解决方案 |
|---|---|---|
| Jenkins 写成"脚本垃圾场" | 无架构，临时堆砌 | 必须模块化，使用 Shared Library |
| 构建依赖开发机环境 | 环境未隔离 | 必须容器化（Docker）|
| 测试依赖人工触发 | 流程未自动化 | 必须接入 webhook，自动触发 |
| 版本不可追溯 | 制品未绑定 commit | 版本号必须包含 commit hash |
| Pipeline 越来越慢 | 无优化意识 | 引入 ccache + 并行 stage |

---

# PART II：规模化编排（Advanced）

> 前提：当你的 CI 体系运行一段时间后，出现以下任一症状，说明需要引入 Orchestration：
> - 构建队列排队时间超过 20 分钟
> - 多架构构建资源相互干扰
> - HIL 硬件资源出现争抢
> - Jenkinsfile 变成了"调度器 + 执行器混合体"

---

## 第 9 章　为什么需要 Orchestration

### 9.1 单 Jenkins 的瓶颈本质

**① 资源瓶颈**

- executor 数量有限，cross compile + 多板卡非常吃资源
- 单节点 IO/CPU 竞争严重

**② 队列问题**

- 构建排队时间不可控
- 高优先级任务（hotfix）无法插队

**③ Pipeline 复杂度爆炸**

- 多产品 / 多平台 / 多分支，Jenkinsfile 变成"调度器 + 执行器"混合体
- 调度逻辑与执行逻辑耦合，无法独立演进

**核心判断：Jenkins 不应该负责"调度决策"，只负责"执行任务"。**

### 9.2 引入 Orchestration 的时机判断

| 指标 | 阈值 | 说明 |
|---|---|---|
| 并行构建任务数 | > 10 | 单 Jenkins executor 不足 |
| 构建架构种类 | > 2 | ARM / x86 / RISC-V 相互干扰 |
| HIL 硬件数量 | > 3 套 | 资源调度需要精细控制 |
| 平均排队时长 | > 15 分钟 | 开发效率明显受损 |

---

## 第 10 章　Orchestration 层架构设计

### 10.1 目标架构

```
                ┌──────────────────────┐
                │   Orchestration 层   │
                │ (统一调度 / 路由)    │
                └─────────┬────────────┘
                          │
        ┌─────────────────┼─────────────────┐
        │                 │                 │
┌───────▼───────┐ ┌───────▼───────┐ ┌───────▼───────┐
│ Jenkins A     │ │ Jenkins B     │ │ Jenkins C     │
│ (ARM build)   │ │ (x86 build)   │ │ (HIL test)    │
└───────┬───────┘ └───────┬───────┘ └───────┬───────┘
        │                 │                 │
   Executors         Executors         Hardware Lab
```

### 10.2 Orchestration 层的四项核心职责

#### 职责 1：任务路由（Routing）

根据以下维度将任务分发到不同 Jenkins：

- 平台（ARM / RISC-V / x86）
- 任务类型（build / test / release）
- 优先级（hotfix / normal）

#### 职责 2：队列调度（Scheduling）

- 优先级队列（P0 hotfix > P1 release > P2 normal）
- 限流（throttling），防止某类任务压垮特定 Jenkins
- 资源感知（探测哪个 Jenkins 当前负载低）

#### 职责 3：Pipeline 编排（Orchestration）

不是执行步骤，而是跨 Jenkins 协调执行顺序：

```
Build（Jenkins-A）→ Test（Jenkins-B）→ Package（Jenkins-C）→ Release
```

每一步可能在不同 Jenkins 上执行，Orchestrator 负责等待上一步完成后触发下一步。

#### 职责 4：状态聚合（State Aggregation）

统一输出：

- build status（各 Jenkins 构建状态汇总）
- test result（测试报告聚合）
- artifact metadata（产物元数据）

### 10.3 任务重试与幂等性保障

Orchestrator 必须处理 Jenkins 任务的异常情况：

| 异常场景 | 处理策略 |
|---|---|
| Jenkins 节点宕机 | 超时检测 + 自动 fallback 到备用 Jenkins |
| 任务失败（非硬件原因）| 最多重试 2 次，记录重试日志 |
| 任务超时 | 配置每类任务的超时阈值，超时后强制终止并告警 |
| 幂等性 | 每个任务携带唯一 task_id，Jenkins 侧通过参数去重 |

```python
# 重试逻辑示例
def submit_with_retry(jenkins, job, params, max_retry=2):
    for attempt in range(max_retry + 1):
        result = jenkins.build(job, params)
        if result.success:
            return result
        if attempt < max_retry:
            logger.warning(f"Task {params['task_id']} failed, retry {attempt+1}")
            time.sleep(30 * (attempt + 1))  # 指数退避
    raise TaskFailedError(f"Task {params['task_id']} failed after {max_retry} retries")
```

---

## 第 11 章　实现方案选型

### 方案 1：轻量级（推荐初期引入）

使用"调度服务 + Jenkins REST API"

```
Orchestrator（Python/Go 服务）
        ↓ REST API
  Jenkins A / B / C
```

**核心 API：**

```bash
# 触发 Job
POST /job/{job-name}/buildWithParameters

# 查询构建状态
GET /job/{job-name}/{build-number}/api/json

# 获取构建日志
GET /job/{job-name}/{build-number}/consoleText
```

优点：快速落地，完全可控，适配现有体系
缺点：调度逻辑需自己维护

---

### 方案 2：中等规模（推荐长期）

引入 Kubernetes + Jenkins Agent：

```
Orchestrator → Kubernetes
                ↓
          Jenkins Agent Pod（按需创建）
```

核心思想：

- Jenkins 只保留 Master（负责 Pipeline 解析）
- 所有执行跑在 K8s Pod（动态创建/销毁）
- 用 K8s 调度器管理资源分配

优点：自动扩缩容，资源隔离，接近云原生 CI
缺点：学习成本高，对嵌入式 HIL 支持较弱（HIL 需要独占物理硬件，需额外设计，见第 12 章）

---

### 方案 3：企业级（大规模）

引入 Tekton / Argo Workflows，或用 GitLab CI 替代 Jenkins。

> 当前已有 Gerrit + Jenkins 体系，**不建议直接推翻重来**，建议先走方案 1，再逐步演进到方案 2。

---

## 第 12 章　Jenkins 集群划分策略

### 12.1 推荐划分维度

**按架构划分：**

| Jenkins 实例 | 职责 |
|---|---|
| Jenkins-ARM | ARM 交叉编译（gcc-arm-none-eabi）|
| Jenkins-X86 | x86 本地编译 |
| Jenkins-RISCV | RISC-V 新架构构建 |

**按任务类型划分：**

| Jenkins 实例 | 职责 |
|---|---|
| Jenkins-Build | 编译任务 |
| Jenkins-Test | QEMU / 自动化测试 |
| Jenkins-HIL | 硬件在环测试 |

**按环境划分：**

| Jenkins 实例 | 职责 |
|---|---|
| Jenkins-Dev | 开发验证（feature 分支）|
| Jenkins-Prod | 发布构建（release / main 分支）|

**实际推荐：架构 + 任务类型混合划分**，避免过度拆分导致运维成本上升。

### 12.2 HIL 硬件独占锁定机制

HIL 测试涉及物理硬件，必须设计独占锁，防止多任务同时操作同一硬件：

```python
# HIL 资源锁管理（基于 Redis 实现分布式锁）
import redis
import time

class HILResourceManager:
    def __init__(self, redis_client):
        self.redis = redis_client
        self.lock_ttl = 1800  # 30 分钟超时

    def acquire(self, board_id: str, task_id: str) -> bool:
        """尝试获取硬件锁，返回是否成功"""
        lock_key = f"hil:lock:{board_id}"
        return self.redis.set(
            lock_key, task_id,
            nx=True,        # 仅当不存在时设置
            ex=self.lock_ttl
        )

    def release(self, board_id: str, task_id: str):
        """释放硬件锁（只有持有者可释放）"""
        lock_key = f"hil:lock:{board_id}"
        current = self.redis.get(lock_key)
        if current and current.decode() == task_id:
            self.redis.delete(lock_key)

    def wait_for_board(self, board_id: str, task_id: str, timeout: int = 600):
        """等待硬件资源可用"""
        deadline = time.time() + timeout
        while time.time() < deadline:
            if self.acquire(board_id, task_id):
                return True
            time.sleep(30)  # 每 30 秒重试
        raise TimeoutError(f"Board {board_id} unavailable for {timeout}s")
```

---

## 第 13 章　Pipeline 拆分与 Artifact 流转

### 13.1 Pipeline 拆分

单一 Pipeline 改为跨 Jenkins 编排：

**原来（单 Jenkins）：**

```
build → test → package（全在一个 Jenkins）
```

**改为（多 Jenkins 编排）：**

```
Orchestrator:
    Step 1 → Jenkins-ARM  (build)
    Step 2 → Jenkins-Test (test)    # 等待 Step 1 完成
    Step 3 → Jenkins-Build (package) # 等待 Step 2 完成
```

好处：可扩展、可并行、可复用各 Jenkins 的专用能力。

### 13.2 Artifact 流转设计

多 Jenkins 之间最关键的问题：**产物怎么传？**

**推荐方案：中央制品库**

```
Jenkins-ARM → 上传 artifact（带 checksum）
Jenkins-Test → 下载 artifact（验证 checksum）
```

**命名规范（必须统一）：**

```
{project}/{branch}/{commit-short}/{artifact-name}

例：
router/develop/abc1234/firmware.bin
router/develop/abc1234/firmware.bin.sha256
```

**Checksum 校验（防止传输损坏）：**

```bash
# 上传时生成
sha256sum firmware.bin > firmware.bin.sha256

# 下载后验证
sha256sum -c firmware.bin.sha256 || exit 1
```

---

## 第 14 章　调度策略设计

### 14.1 优先级队列

```
P0 → hotfix（最高优先级，立即插队）
P1 → release（发布构建，优先处理）
P2 → normal（普通 CI，按序处理）
P3 → nightly（夜间构建，利用空闲时段）
```

### 14.2 限流（防止资源耗尽）

```
ARM 编译最大并发   = 5
HIL 测试最大并发  = 2（受硬件数量限制）
x86 编译最大并发  = 10
```

### 14.3 Fallback 机制

```
Jenkins-ARM-Primary 满载 → fallback 到 Jenkins-ARM-Secondary
Jenkins-Test 宕机       → 任务暂存队列，节点恢复后继续
HIL 硬件全占用         → 等待队列（最长等待 10 分钟后告警）
```

---

## 第 15 章　规模化落地路径（从单 Jenkins 平滑迁移）

### 15.1 迁移原则

- **不停服**：迁移过程中旧体系持续运行，新体系并行验证
- **可回滚**：每个阶段都有明确的回滚方案
- **渐进式**：先迁移低风险任务（如 nightly build），再迁移核心 CI

### 15.2 迁移步骤

#### Step 1：部署 Orchestrator（不影响现有 Jenkins）

- 部署 Orchestrator 服务（参见附录 C）
- 将 Orchestrator 配置为调用现有单 Jenkins
- 验证路由逻辑正确（此阶段 Orchestrator 只是透传，不改变任何行为）

```
现状：webhook → Jenkins（单实例）
Step1后：webhook → Orchestrator → Jenkins（单实例，行为不变）
```

**回滚方案：** 修改 GitLab webhook，直接指回 Jenkins。

#### Step 2：拆分第一个专用 Jenkins（HIL）

HIL 测试对资源独占性要求最强，优先拆出：

- 部署 Jenkins-HIL（专用实例）
- 修改 Orchestrator 路由：HIL 任务 → Jenkins-HIL，其他任务 → 原 Jenkins
- 并行运行 2 周，对比结果

```
Step2后：webhook → Orchestrator → Jenkins-HIL（HIL任务）
                               → Jenkins-Origin（其他任务）
```

**回滚方案：** 修改 Orchestrator 路由配置，将 HIL 任务切回原 Jenkins。

#### Step 3：按架构拆分编译 Jenkins

- 部署 Jenkins-ARM / Jenkins-X86
- 迁移编译任务，原 Jenkins 保留作为 fallback
- 稳定运行 1 个月后，退役原 Jenkins

```
Step3后：webhook → Orchestrator → Jenkins-ARM（ARM任务）
                               → Jenkins-X86（x86任务）
                               → Jenkins-HIL（HIL任务）
```

#### Step 4：引入统一 Artifact Repo

- 部署 Nexus / Artifactory
- 修改所有 Pipeline 的 artifact 上传/下载逻辑
- 清理各 Jenkins 本地的 artifact 存储

#### Step 5（可选）：引入 Kubernetes

评估时机：当 Jenkins Agent 数量超过 20 个，或构建频率超过 100 次/天时考虑。

---

# 附录

---

## 附录 A：最小可用 Jenkinsfile 模板

以下是一个完整的、可直接使用的嵌入式项目 Jenkinsfile 模板，基于 Jenkins Shared Library 设计。

```groovy
// Jenkinsfile（Declarative Pipeline 标准模板）
// 适用：嵌入式 ARM 项目，Docker 化构建环境

@Library('embedded-ci-shared-lib') _

pipeline {
    agent {
        docker {
            image 'embedded-build:22.04'
            args  '-v /opt/toolchains:/opt/toolchains:ro \
                   -v /cache/ccache:/cache/ccache'
        }
    }

    parameters {
        choice(name: 'BOARD',   choices: ['board_a', 'board_b'], description: '目标板卡')
        choice(name: 'CONFIG',  choices: ['release', 'debug'],   description: '构建配置')
        string(name: 'BRANCH',  defaultValue: 'develop',         description: '分支名')
    }

    environment {
        TOOLCHAIN      = '/opt/toolchains/gcc-arm-none-eabi-10.3'
        CROSS_COMPILE  = 'arm-none-eabi-'
        CCACHE_DIR     = '/cache/ccache'
        ARTIFACT_REPO  = 'http://nexus:8081/repository/firmware'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
                script {
                    env.GIT_COMMIT_SHORT = sh(
                        script: 'git rev-parse --short HEAD',
                        returnStdout: true
                    ).trim()
                    env.BUILD_VERSION = "${params.BOARD}-${env.BUILD_NUMBER}-${env.GIT_COMMIT_SHORT}"
                }
            }
        }

        stage('Toolchain Setup') {
            steps {
                sh '''
                    export PATH=${TOOLCHAIN}/bin:$PATH
                    arm-none-eabi-gcc --version
                '''
            }
        }

        stage('Build') {
            steps {
                sh '''
                    export PATH=${TOOLCHAIN}/bin:$PATH
                    make clean
                    make all \
                        BOARD=${BOARD} \
                        CONFIG=${CONFIG} \
                        CROSS_COMPILE=${CROSS_COMPILE} \
                        -j$(nproc)
                '''
            }
        }

        stage('Unit Test') {
            steps {
                sh 'make test BOARD=${BOARD}'
            }
            post {
                always {
                    junit 'test-results/**/*.xml'
                }
            }
        }

        stage('Static Analysis') {
            steps {
                sh 'cppcheck --xml --xml-version=2 src/ 2> cppcheck-result.xml || true'
            }
        }

        stage('Package') {
            steps {
                sh '''
                    mkdir -p dist
                    cp build/firmware.bin   dist/${BUILD_VERSION}.bin
                    cp build/symbols.map    dist/${BUILD_VERSION}.map
                    sha256sum dist/${BUILD_VERSION}.bin > dist/${BUILD_VERSION}.bin.sha256
                '''
            }
        }

        stage('Artifact Upload') {
            when {
                branch pattern: '^(main|develop|release/.*)$', comparator: 'REGEXP'
            }
            steps {
                sh '''
                    curl -u ${NEXUS_CREDS} \
                         --upload-file dist/${BUILD_VERSION}.bin \
                         ${ARTIFACT_REPO}/${BRANCH}/${GIT_COMMIT_SHORT}/${BUILD_VERSION}.bin
                '''
            }
        }
    }

    post {
        success {
            echo "Build ${BUILD_VERSION} succeeded"
            archiveArtifacts artifacts: 'dist/**', fingerprint: true
        }
        failure {
            emailext(
                subject: "[CI FAILED] ${JOB_NAME} #${BUILD_NUMBER}",
                body: "Build failed: ${BUILD_URL}console",
                to: "${GIT_AUTHOR_EMAIL}"
            )
        }
        always {
            cleanWs()
        }
    }
}
```

---

## 附录 B：Gerrit → GitLab 单向同步配置

### B.1 架构说明

```
开发者 push → Gerrit（CR 门禁）
                ↓ Gerrit replication（单向，merge 后同步）
              GitLab（工程平台 + CI 触发）
```

注意：这是**单向同步**（Gerrit → GitLab），不是双向。代码只通过 Gerrit 写入。

### B.2 Gerrit 侧配置（Replication Plugin）

在 Gerrit 服务器上配置 `replication.config`：

```ini
# /etc/gerrit/replication.config

[remote "gitlab"]
  url = git@gitlab.internal:${name}.git
  push = +refs/heads/*:refs/heads/*
  push = +refs/tags/*:refs/tags/*
  timeout = 30
  replicationDelay = 0
  mirror = true
  projects = ^(firmware|bootloader|sdk).*
```

重启 Replication Plugin：

```bash
ssh -p 29418 admin@gerrit gerrit plugin reload replication
```

### B.3 GitLab 侧配置（接收同步 + 触发 CI）

1. 在 GitLab 创建对应 Repo（镜像仓库）
2. 将 Gerrit 的 SSH public key 添加为 GitLab Deploy Key（只读/读写权限按需）
3. 配置 GitLab Webhook 触发 Jenkins：

```
GitLab → Project Settings → Integrations → Jenkins CI
URL: http://jenkins:8080/project/firmware-pipeline
Trigger: Push events / Merge request events
```

### B.4 验证同步

```bash
# 在 Gerrit 侧手动触发同步
ssh -p 29418 admin@gerrit replication start --all

# 查看同步状态
ssh -p 29418 admin@gerrit replication list
```

### B.5 Gerrit CR 通过后自动触发 Jenkins

在 Gerrit 中配置 Trigger（通过 Gerrit Trigger Jenkins Plugin）：

```groovy
// Jenkins Gerrit Trigger 配置（在 Jenkins Job 配置中）
gerritTrigger {
    serverName('gerrit-server')
    triggerOnEvents([
        ChangeMerged()   // 仅在 CR 通过并 merge 后触发
    ])
    gerritProjects([
        GerritProject(
            compareType: 'PLAIN',
            pattern: 'firmware',
            branches: [Branch(compareType: 'REG_EXP', pattern: '^(main|develop)$')]
        )
    ])
}
```

---

## 附录 C：Orchestrator 服务参考实现（Python）

以下是一个可直接运行的 Orchestrator 服务骨架，基于方案 1（REST API 调度）。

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
        time.sleep(30 * (attempt + 1))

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

**使用方式（提交一个 ARM 编译任务）：**

```bash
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

# 查询状态
curl http://orchestrator:8090/status/{task_id}
```

---

## 附录 D：版本号与制品命名规范速查

### D.1 版本号格式

```
{产品}-{语义版本}-{commit short}-{日期}.{扩展名}

例：
router-v1.2.3-abc1234-20260421.bin
sdk-v2.0.0-abc1234-20260421.tar.gz
```

### D.2 语义版本规则

| 版本段 | 含义 | 变更触发条件 |
|---|---|---|
| MAJOR | 不兼容变更 | 接口破坏性修改 |
| MINOR | 向后兼容新功能 | 新增功能 |
| PATCH | Bug 修复 | 缺陷修复 |

### D.3 制品目录结构（Nexus / Artifactory）

```
firmware/
  ├── {product}/
  │     ├── {branch}/
  │     │     ├── {commit-short}/
  │     │     │     ├── firmware.bin
  │     │     │     ├── firmware.bin.sha256
  │     │     │     ├── bootloader.bin
  │     │     │     └── build.log
  │     │     └── latest -> {commit-short}/   ← 软链接
  │     └── tags/
  │           └── v1.2.3/
  │                 └── firmware.bin
```

### D.4 Tag 触发发布规则

```
v*.*.*      → 正式发布，上传到 releases 目录
v*.*.*-rc*  → 候选版本，上传到 staging 目录
v*.*.*-dev* → 开发版本，不上传
```

---

*本指南由 [@junsxu](https://github.com/junsxu) 整理，基于嵌入式工业级 CI/CD 实践经验编写。建议每半年评审一次，随体系规模演进持续更新。*
