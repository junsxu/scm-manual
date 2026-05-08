# 嵌入式 CI/CD 参考架构详解

> 本文档对应第 1 章内容，详细展开四层参考架构的设计思路、各层职责边界和典型部署形态。

---

## 1. 为什么嵌入式 CI/CD 需要专门的架构

嵌入式软件与普通 Web 应用的 CI/CD 有本质差异：

| 差异点 | Web 应用 | 嵌入式软件 |
|---|---|---|
| 编译环境 | x86 本地或云端 | 需要交叉编译工具链（arm-none-eabi-gcc 等） |
| 测试执行 | 直接在 CI 机器运行 | 需要模拟器（QEMU）或真实硬件（HIL） |
| 产物 | 可执行文件、容器镜像 | 固件二进制、符号文件、BootLoader |
| 环境依赖 | 较少 | 工具链版本、BSP、SDK 等强依赖 |
| 硬件资源 | 无 | HIL 硬件需要独占调度 |

嵌入式 CI/CD 的四层架构正是为了应对这些差异而设计。

---

## 2. 四层架构详解

### 2.1 开发协作层

**核心功能**：
- 代码托管（Git 仓库）
- 代码评审（Code Review）
- 合并请求门禁（Merge Gate）
- CI 触发（Webhook）

**推荐工具组合**：
- **Gerrit**：强制代码评审，所有代码必须经过 +2 Review 才能合入
- **GitLab**：仓库托管、Issue 管理、Webhook 触发、CI 状态展示

**工作流程**：
```
开发者本地 git push
    ↓
Gerrit（代码评审门禁）
    ↓ 通过 +2 Review 后 merge
GitLab（镜像同步）
    ↓ webhook 触发
Jenkins Pipeline
```

**关键配置要点**：
- Gerrit 与 GitLab 通过 Replication Plugin 单向同步（Gerrit → GitLab）
- GitLab webhook 配置 push/merge 事件触发 Jenkins
- Branch Protection Rule：main/develop 禁止直接 push

---

### 2.2 CI 编排层

**核心功能**：
- Pipeline 定义与执行
- 构建环境管理（Docker 容器）
- Stage 编排（串行 / 并行）
- 构建结果通知

**推荐工具**：
- **Jenkins**（Declarative Pipeline）：成熟稳定，插件生态丰富
- **Jenkins Shared Library**：模板化 Pipeline，避免每个项目重复编写

**Pipeline 标准 Stage 序列**：
```
Checkout → Toolchain Setup → Build → Unit Test → Static Analysis → Package → Artifact Upload → Integration Test
```

**扩展路径**：
- 初期：单 Jenkins 实例
- 规模化：多 Jenkins 集群 + Orchestrator 调度层（见第 9-15 章）

---

### 2.3 构建测试层

**核心功能**：
- 交叉编译（Cross Compile）
- 单元测试（UT）
- 集成测试（IT）
- 硬件在环测试（HIL）

**嵌入式特有挑战与解法**：

| 挑战 | 解决方案 |
|---|---|
| 目标架构与 CI 主机不同 | 交叉编译工具链（gcc-arm-none-eabi 等） |
| 无法直接运行固件 | QEMU 模拟 / HIL 真实硬件测试 |
| 多板卡构建 | Jenkins parallel stage |
| HIL 硬件资源有限 | 分布式锁 + 调度队列（见第 12 章） |

**测试分层策略**：
```
每次 commit    → 单元测试（秒级/分钟级）
每次 merge     → Build + 单元测试
每日 nightly   → 集成测试（分钟级）
每周           → 系统测试 HIL（小时级）
```

---

### 2.4 制品管理层

**核心功能**：
- 固件二进制版本化存储
- 与 commit / tag 的绑定追溯
- 发布流程自动化

**嵌入式标准产出物清单**：
```
firmware.bin       ← 主固件
bootloader.bin     ← BootLoader
rootfs.img         ← 根文件系统（Linux 类系统）
sdk.tar.gz         ← SDK 包
symbols.map        ← 调试符号（必须保留）
build.log          ← 构建日志（必须保留）
firmware.bin.sha256 ← 完整性校验
```

**制品命名规范**：
```
{产品}-{版本}-{commit short}-{日期}.{扩展名}
示例：router-v1.2.3-abc1234-20260421.bin
```

---

## 3. 各层间接口设计

```
┌────────────────────┐
│    开发协作层       │  输出：webhook 事件（JSON payload，含 branch、commit、事件类型）
└────────┬───────────┘
         │ HTTP webhook
┌────────▼───────────┐
│    CI 编排层        │  输出：构建制品（binary + log + checksum）
└────────┬───────────┘
         │ artifact upload
┌────────▼───────────┐
│    构建测试层       │  → 测试报告（JUnit XML）→ 上报 CI 编排层
└────────┬───────────┘
         │
┌────────▼───────────┐
│    制品管理层       │  输出：版本化 URL / 发布通知
└────────────────────┘
```

---

## 4. 硬件准备要求（开始部署前）

| 组件 | 最低配置 | 推荐配置 |
|---|---|---|
| GitLab 服务器 | 4 核 8GB RAM 100GB SSD | 8 核 16GB RAM 500GB SSD |
| Gerrit 服务器 | 2 核 4GB RAM 50GB SSD | 4 核 8GB RAM 200GB SSD |
| Jenkins Master | 4 核 8GB RAM 100GB SSD | 8 核 16GB RAM 500GB SSD |
| Jenkins Agent | 8 核 16GB RAM 200GB SSD | 16 核 32GB RAM 1TB SSD |
| 制品库（Nexus） | 4 核 8GB RAM 2TB HDD | 8 核 16GB RAM 10TB HDD |
| HIL 控制主机 | 2 核 4GB RAM（依硬件数量） | 按实际 HIL 板卡数量规划 |

---

## 5. 常见误区

| 误区 | 正确做法 |
|---|---|
| "用 GitLab CI 替代 Jenkins，省掉一层" | 对嵌入式交叉编译和 HIL 支持，Jenkins 生态更成熟；两者并不冲突 |
| "直接在 Jenkins Agent 装工具链，不用 Docker" | 必须 Docker 化，保证环境一致性 |
| "制品直接存在 Jenkins workspace" | workspace 会被清理，制品必须上传到独立制品库 |
| "先把所有层一起建好再用" | 按 Phase 渐进建设，Phase 1 只需 Jenkins + GitLab 就能运转 |
