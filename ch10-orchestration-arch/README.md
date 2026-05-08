# 第 10 章　Orchestration 层架构设计

> **定位**：设计 Orchestration 层的核心架构，明确四项职责的实现方式。

---

## 本章概述

Orchestration 层的**四项核心职责**：

| 职责 | 说明 |
|---|---|
| **任务路由（Routing）** | 按平台/类型/优先级分发到对应 Jenkins |
| **队列调度（Scheduling）** | 优先级队列 + 限流 + 资源感知 |
| **Pipeline 编排（Orchestration）** | 跨 Jenkins 协调执行顺序 |
| **状态聚合（State Aggregation）** | 统一汇总各 Jenkins 的构建状态 |

---

## 目标架构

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

---

## 本章文档

| 文档 | 内容 |
|---|---|
| [orchestration-arch.md](./orchestration-arch.md) | 四项职责详细设计、任务重试与幂等性、路由规则设计、状态聚合方案 |
