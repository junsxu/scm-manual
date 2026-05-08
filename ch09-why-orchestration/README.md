# 第 9 章　为什么需要 Orchestration

> **定位**：帮助团队判断"是否需要引入 Orchestration"，避免过早或过晚引入。

---

## 本章概述

Orchestration 不是一开始就需要的。本章回答：**什么时候需要，为什么需要**。

**核心判断**：Jenkins 不应该负责"调度决策"，只负责"执行任务"。

---

## 引入 Orchestration 的时机判断

| 指标 | 阈值 | 说明 |
|---|---|---|
| 并行构建任务数 | > 10 个 | 单 Jenkins executor 不足 |
| 构建架构种类 | > 2 种 | ARM / x86 / RISC-V 相互干扰 |
| HIL 硬件套数 | > 3 套 | 资源调度需要精细控制 |
| 平均排队时长 | > 15 分钟 | 开发效率明显受损 |

如果以上任意一条满足，进入 Phase 4（第 15 章）。

---

## 单 Jenkins 三类瓶颈

| 瓶颈 | 症状 |
|---|---|
| 资源瓶颈 | executor 满，新任务排队 |
| 队列问题 | hotfix 无法插队，被普通任务阻塞 |
| Pipeline 复杂度 | Jenkinsfile 既是调度器又是执行器 |

---

## 本章文档

| 文档 | 内容 |
|---|---|
| [why-orchestration.md](./why-orchestration.md) | 单 Jenkins 瓶颈分析、引入时机判断、预期收益与成本评估 |
