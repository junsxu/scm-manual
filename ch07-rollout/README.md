# 第 7 章　统一落地路径

> **定位**：将前 6 章内容整合为一套可执行的分阶段建设路线图，从 0 到 1 再到规模化。

---

## 本章概述

本章给出 5 个 Phase 的具体落地路径，每个 Phase 有明确的**验收标准**和**时间预估**。

```
Phase 1（1-2 周）   → 能跑起来（pipeline 自动触发 + 构建通知）
Phase 2（2-4 周）   → 标准化（UT + 参数化构建 + 制品管理 + Docker 化）
Phase 3（1-2 个月） → 自动化测试（QEMU + HIL + 多板卡并行 + 发布自动化）
Phase 4（2-4 个月） → 规模化编排（多 Jenkins + Orchestrator + 统一制品库）
Phase 5（长期）     → DevSecOps（安全扫描 + 覆盖率 + 性能基准）
```

---

## Phase 文档索引

| Phase | 文档 | 核心目标 | 验收标准 |
|---|---|---|---|
| Phase 1 | [phase1-foundation.md](./phase1-foundation.md) | 能跑起来 | push 后 15 分钟内收到构建通知 |
| Phase 2 | [phase2-standardization.md](./phase2-standardization.md) | 标准化 | 任意新成员可复现构建 |
| Phase 3 | [phase3-automation.md](./phase3-automation.md) | 自动化测试 | merge 后全自动 Build+UT+集成测试 |
| Phase 4 | [phase4-orchestration.md](./phase4-orchestration.md) | 规模化编排 | hotfix 5分钟内插队执行 |
| Phase 5 | [phase5-devsecops.md](./phase5-devsecops.md) | DevSecOps | 安全扫描+覆盖率+性能基准自动化 |

---

## 演进路线图

```
Week 1-2:  GitLab + Gerrit + Jenkins 打通，第一条 Pipeline 跑起来
    ↓
Week 3-6:  引入 UT、Docker 化、制品管理，build 过程标准化
    ↓
Month 2-3: QEMU 集成测试、HIL 平台搭建、多板卡并行、发布流程自动化
    ↓
Month 3-7: 多 Jenkins 集群、Orchestrator 调度、Nexus 统一制品库
    ↓
持续迭代:  安全扫描、覆盖率、性能基准，体系持续运转
```

---

## 每个 Phase 的投入产出

| Phase | 主要投入 | 核心产出 | 风险 |
|---|---|---|---|
| Phase 1 | 2 人 × 2 周 | CI 体系跑通 | 低（工具配置为主） |
| Phase 2 | 2 人 × 3 周 | 可复现构建 + 制品管理 | 中（需要改造 Makefile） |
| Phase 3 | 3 人 × 6 周 | 全自动测试 | 高（HIL 硬件搭建复杂） |
| Phase 4 | 2 人 × 8 周 | 规模化调度 | 中（平滑迁移，不停服） |
| Phase 5 | 1 人持续 | 质量提升 | 低（渐进接入） |
