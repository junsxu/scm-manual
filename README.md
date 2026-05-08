# 嵌入式团队 CI/CD 体系建设完整指南

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
![Version](https://img.shields.io/badge/version-v1.0-blue)
![Platform](https://img.shields.io/badge/platform-embedded%20%7C%20Jenkins%20%7C%20GitLab%20%7C%20Gerrit-orange)
![Language](https://img.shields.io/badge/language-%E4%B8%AD%E6%96%87-red)

> 版本：v1.0 | 日期：2026-04-21
> 适用对象：嵌入式软件团队 SCM 工程师 / CI/CD 架构师 / DevOps 负责人

---

## 文档结构

本指南分两部分，按章节组织为独立目录，每个目录包含 README 导读和详细文档。

> **两种阅读方式**
> - [`scm-cicd-complete-guide.md`](./scm-cicd-complete-guide.md)：**单文件完整版**，适合整体浏览或离线下载
> - 各 `ch*/` 目录：**分章版**，结构化索引，适合按需查阅和快速定位具体问题

```
SCM-manual/
├── README.md                        ← 本文件（导航入口）
├── scm-cicd-complete-guide.md       ← 原始完整指南（概览）
│
├── PART I：基础体系建设（第 1-8 章）
│   ├── ch01-architecture/           ← 第 1 章：整体架构
│   ├── ch02-scm/                    ← 第 2 章：SCM 层设计
│   ├── ch03-jenkins-pipeline/       ← 第 3 章：Jenkins Pipeline
│   ├── ch04-testing/                ← 第 4 章：测试体系
│   ├── ch05-artifact/               ← 第 5 章：制品管理
│   ├── ch06-engineering/            ← 第 6 章：工程化规范
│   ├── ch07-rollout/                ← 第 7 章：落地路径（含 Phase 1-5）
│   └── ch08-pitfalls/               ← 第 8 章：常见坑与成功要素
│
├── PART II：规模化编排（第 9-15 章）
│   ├── ch09-why-orchestration/      ← 第 9 章：为什么需要 Orchestration
│   ├── ch10-orchestration-arch/     ← 第 10 章：Orchestration 层架构
│   ├── ch11-solution-selection/     ← 第 11 章：实现方案选型
│   ├── ch12-jenkins-cluster/        ← 第 12 章：Jenkins 集群划分策略
│   ├── ch13-pipeline-artifact/      ← 第 13 章：Pipeline 拆分与 Artifact 流转
│   ├── ch14-scheduling/             ← 第 14 章：调度策略设计
│   └── ch15-migration/              ← 第 15 章：规模化落地路径
│
└── 附录（第 16 章）
    └── ch16-appendix/               ← 附录 A-D：模板与规范速查
```

---

## 阅读路径

### 路径 A：从 0 开始建设 CI/CD（推荐顺序阅读）

```
第 1 章（架构总览）
    ↓
第 2 章（SCM 层：GitLab + Gerrit）
    ↓
第 3 章（Jenkins Pipeline 设计）
    ↓
第 4 章（测试体系）
    ↓
第 5 章（制品管理）
    ↓
第 6 章（工程化规范）
    ↓
第 7 章（落地路径：Phase 1 → Phase 2 → Phase 3）
    ↓
第 8 章（避坑指南，随时参考）
```

### 路径 B：已有基础，解决规模化问题

直接从 **第 9 章** 开始，按 Phase 4 路线推进。

### 路径 C：遇到具体问题，查阅对应章节

| 问题 | 查阅章节 |
|---|---|
| 如何设置 Gerrit + GitLab 双向同步 | [第 2 章](./ch02-scm/scm-design.md) |
| Jenkins Pipeline 怎么写 | [第 3 章](./ch03-jenkins-pipeline/jenkins-pipeline-design.md) |
| 如何在 CI 中跑单元测试 | [第 4 章](./ch04-testing/testing-framework.md) |
| HIL 自动化测试怎么做 | [第 4 章](./ch04-testing/testing-framework.md#4-hil-硬件在环测试) |
| 固件版本号怎么规范 | [第 5 章](./ch05-artifact/artifact-management.md#1-制品清单与规范) |
| Nexus 如何部署和配置 | [第 5 章](./ch05-artifact/artifact-management.md#3-nexus-repository-部署) |
| 如何保证构建可重复性 | [第 6 章](./ch06-engineering/engineering-standards.md) |
| 第一条 Pipeline 怎么搭 | [Phase 1](./ch07-rollout/phase1-foundation.md) |
| 如何引入 Docker 化构建 | [Phase 2](./ch07-rollout/phase2-standardization.md) |
| QEMU 测试怎么接入 CI | [Phase 3](./ch07-rollout/phase3-automation.md) |
| CI 队列排队太长怎么办 | [第 9 章](./ch09-why-orchestration/why-orchestration.md) |
| HIL 硬件如何实现独占锁 | [第 12 章](./ch12-jenkins-cluster/jenkins-cluster-strategy.md) |
| 多 Jenkins 间制品如何传递 | [第 13 章](./ch13-pipeline-artifact/pipeline-artifact-flow.md) |
| 如何从单 Jenkins 平滑迁移 | [第 15 章](./ch15-migration/migration-guide.md) |
| Jenkinsfile 模板（直接可用） | [附录 A](./ch16-appendix/appendix-a-jenkinsfile.md) |
| Gerrit ↔ GitLab 同步配置 | [附录 B](./ch16-appendix/appendix-b-gerrit-gitlab-sync.md) |
| Orchestrator 最小实现代码 | [附录 C](./ch16-appendix/appendix-c-orchestrator.md) |
| 版本号与制品命名规范 | [附录 D](./ch16-appendix/appendix-d-versioning.md) |

---

## PART I：基础体系建设

### 第 1 章　整体架构

**目录**：[ch01-architecture/](./ch01-architecture/)

四层参考架构：开发协作层 → CI 编排层 → 构建测试层 → 制品管理层。

| 文档 | 说明 |
|---|---|
| [README.md](./ch01-architecture/README.md) | 章节概述与层次关系 |
| [architecture-overview.md](./ch01-architecture/architecture-overview.md) | 四层架构详解、各层接口、硬件准备 |

---

### 第 2 章　SCM 层设计（GitLab + Gerrit 分工）

**目录**：[ch02-scm/](./ch02-scm/)

三重门禁：Gerrit 质量门禁 → Jenkins 构建门禁 → GitLab 平台整合。

| 文档 | 说明 |
|---|---|
| [README.md](./ch02-scm/README.md) | 章节概述、核心设计、关键规范速查 |
| [scm-design.md](./ch02-scm/scm-design.md) | Gerrit/GitLab 部署配置、分支策略、同步验证、常见问题 |

---

### 第 3 章　Jenkins Pipeline 设计

**目录**：[ch03-jenkins-pipeline/](./ch03-jenkins-pipeline/)

标准 Stage 序列：Checkout → Build → UT → Static Analysis → Package → Upload。

| 文档 | 说明 |
|---|---|
| [README.md](./ch03-jenkins-pipeline/README.md) | 章节概述、Stage 速查、关键原则 |
| [jenkins-pipeline-design.md](./ch03-jenkins-pipeline/jenkins-pipeline-design.md) | Jenkins 安装、Docker 化、工具链管理、Shared Library、ccache、常见问题 |

---

### 第 4 章　测试体系

**目录**：[ch04-testing/](./ch04-testing/)

三层测试：单元测试（Unity/CMock）→ QEMU 集成测试 → HIL 硬件在环测试。

| 文档 | 说明 |
|---|---|
| [README.md](./ch04-testing/README.md) | 章节概述、测试分层速查 |
| [testing-framework.md](./ch04-testing/testing-framework.md) | Unity 配置、QEMU 集成、HIL 自动化、电源控制、常见问题 |

---

### 第 5 章　制品管理

**目录**：[ch05-artifact/](./ch05-artifact/)

制品版本化：命名规范 + Nexus 存储 + SHA256 验证 + 发布自动化。

| 文档 | 说明 |
|---|---|
| [README.md](./ch05-artifact/README.md) | 章节概述、命名规范速查、存储选型 |
| [artifact-management.md](./ch05-artifact/artifact-management.md) | Nexus 部署、Pipeline 集成、发布流程、常见问题 |

---

### 第 6 章　工程化关键规范

**目录**：[ch06-engineering/](./ch06-engineering/)

三项规范：可重复构建 + Docker 化环境 + 配置管理。

| 文档 | 说明 |
|---|---|
| [README.md](./ch06-engineering/README.md) | 章节概述、三项规范速查 |
| [engineering-standards.md](./ch06-engineering/engineering-standards.md) | 可重复构建实现、Dockerfile、Repo 结构、Git Submodule 管理 |

---

### 第 7 章　统一落地路径

**目录**：[ch07-rollout/](./ch07-rollout/)

5 个 Phase 的分阶段建设路线，每个 Phase 有详细操作步骤。

| 文档 | 时间 | 目标 | 验收标准 |
|---|---|---|---|
| [README.md](./ch07-rollout/README.md) | — | 总览 | — |
| [phase1-foundation.md](./ch07-rollout/phase1-foundation.md) | 1-2 周 | 能跑起来 | push 后 15 分钟内收到通知 |
| [phase2-standardization.md](./ch07-rollout/phase2-standardization.md) | 2-4 周 | 标准化 | 任意新成员可复现构建 |
| [phase3-automation.md](./ch07-rollout/phase3-automation.md) | 1-2 月 | 自动化测试 | merge 后全自动 Build+UT+集成测试 |
| [phase4-orchestration.md](./ch07-rollout/phase4-orchestration.md) | 2-4 月 | 规模化编排 | hotfix 5 分钟内插队执行 |
| [phase5-devsecops.md](./ch07-rollout/phase5-devsecops.md) | 长期 | DevSecOps | 安全扫描+覆盖率+性能基准自动化 |

---

### 第 8 章　常见坑与关键成功要素

**目录**：[ch08-pitfalls/](./ch08-pitfalls/)

| 文档 | 说明 |
|---|---|
| [README.md](./ch08-pitfalls/README.md) | 三大成功要素、五大常见坑速查 |
| [pitfalls-and-solutions.md](./ch08-pitfalls/pitfalls-and-solutions.md) | 各坑详细分析、根因诊断、快速自检清单 |

---

## PART II：规模化编排

> 前提：当并行构建任务 > 10、或 HIL 资源出现争抢、或队列等待超过 15 分钟，启动 PART II。

### 第 9 章　为什么需要 Orchestration

**目录**：[ch09-why-orchestration/](./ch09-why-orchestration/)

| 文档 | 说明 |
|---|---|
| [README.md](./ch09-why-orchestration/README.md) | 引入时机判断表 |
| [why-orchestration.md](./ch09-why-orchestration/why-orchestration.md) | 单 Jenkins 瓶颈分析、指标测量脚本、成本收益评估 |

---

### 第 10 章　Orchestration 层架构设计

**目录**：[ch10-orchestration-arch/](./ch10-orchestration-arch/)

四项核心职责：路由 + 调度 + 编排 + 状态聚合。

| 文档 | 说明 |
|---|---|
| [README.md](./ch10-orchestration-arch/README.md) | 目标架构图、四项职责速查 |
| [orchestration-arch.md](./ch10-orchestration-arch/orchestration-arch.md) | 路由设计、优先级队列、跨 Jenkins 编排、幂等性 |

---

### 第 11 章　实现方案选型

**目录**：[ch11-solution-selection/](./ch11-solution-selection/)

| 文档 | 说明 |
|---|---|
| [README.md](./ch11-solution-selection/README.md) | 三方案对比速查 |
| [solution-selection.md](./ch11-solution-selection/solution-selection.md) | 方案 1/2/3 详细对比、决策树、实施 Checklist |

---

### 第 12 章　Jenkins 集群划分策略

**目录**：[ch12-jenkins-cluster/](./ch12-jenkins-cluster/)

| 文档 | 说明 |
|---|---|
| [README.md](./ch12-jenkins-cluster/README.md) | 集群划分维度速查 |
| [jenkins-cluster-strategy.md](./ch12-jenkins-cluster/jenkins-cluster-strategy.md) | 3+1 集群方案、HIL 资源锁完整实现、监控脚本 |

---

### 第 13 章　Pipeline 拆分与 Artifact 流转

**目录**：[ch13-pipeline-artifact/](./ch13-pipeline-artifact/)

| 文档 | 说明 |
|---|---|
| [README.md](./ch13-pipeline-artifact/README.md) | 流转模式速查 |
| [pipeline-artifact-flow.md](./ch13-pipeline-artifact/pipeline-artifact-flow.md) | 拆分原则、路径规范、上传/下载脚本、Jenkinsfile 模板 |

---

### 第 14 章　调度策略设计

**目录**：[ch14-scheduling/](./ch14-scheduling/)

| 文档 | 说明 |
|---|---|
| [README.md](./ch14-scheduling/README.md) | 三要素速查（优先级/限流/Fallback） |
| [scheduling-strategy.md](./ch14-scheduling/scheduling-strategy.md) | 优先级队列实现、动态限流、Fallback 机制、监控 API |

---

### 第 15 章　规模化落地路径

**目录**：[ch15-migration/](./ch15-migration/)

| 文档 | 说明 |
|---|---|
| [README.md](./ch15-migration/README.md) | 五步迁移路线速查 |
| [migration-guide.md](./ch15-migration/migration-guide.md) | 五步详细操作、验收标准、回滚操作、迁移期间监控 |
| [orchestrator-reference.md](./ch15-migration/orchestrator-reference.md) | Orchestrator 完整 Python 源码（可直接使用） |

---

## 附录（第 16 章）

**目录**：[ch16-appendix/](./ch16-appendix/)

可直接复用的配置模板、参考实现与规范速查表。

| 文档 | 内容 |
|---|---|
| [README.md](./ch16-appendix/README.md) | 附录索引、快速取用说明 |
| [appendix-a-jenkinsfile.md](./ch16-appendix/appendix-a-jenkinsfile.md) | 最小可用 Jenkinsfile 模板（嵌入式 ARM，含定制指南） |
| [appendix-b-gerrit-gitlab-sync.md](./ch16-appendix/appendix-b-gerrit-gitlab-sync.md) | Gerrit → GitLab 单向同步完整配置（Replication Plugin + Webhook + Gerrit Trigger） |
| [appendix-c-orchestrator.md](./ch16-appendix/appendix-c-orchestrator.md) | Orchestrator Python 参考实现（可直接运行的骨架代码） |
| [appendix-d-versioning.md](./ch16-appendix/appendix-d-versioning.md) | 版本号命名规范、语义版本规则、目录结构、保留策略速查卡 |

---

## 关键工具链版本参考

| 工具 | 推荐版本 | 用途 |
|---|---|---|
| GitLab CE | 16.x / 17.x | 代码托管 + CI 触发 |
| Gerrit | 3.8.x | 代码评审门禁 |
| Jenkins LTS | 2.440.x | CI 编排 |
| gcc-arm-none-eabi | 10.3-2021.10 | ARM 交叉编译 |
| Docker Engine | 24.x | 构建环境容器化 |
| ccache | 4.x | 编译缓存加速 |
| Nexus Repository OSS | 3.68.x | 制品存储 |
| QEMU | 7.x / 8.x | ARM 模拟测试 |
| OpenOCD | 0.12.x | HIL 固件烧录 |
| Redis | 7.x | Orchestrator 状态存储 + HIL 分布式锁 |
| Unity | 2.5.x | C 语言单元测试框架 |
| CMock | 2.5.x | C 语言 Mock 生成 |

---

*本指南由 [@junsxu](https://github.com/junsxu) 整理，基于嵌入式工业级 CI/CD 实践经验编写。建议每半年评审一次，随体系规模演进持续更新。*
