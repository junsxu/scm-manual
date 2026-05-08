# 第 12 章　Jenkins 集群划分策略

> **定位**：确定多 Jenkins 集群的划分维度，重点解决 HIL 硬件资源的独占锁定机制。

---

## 集群划分维度

| 划分维度 | Jenkins 实例 | 职责 |
|---|---|---|
| **按架构** | Jenkins-ARM / Jenkins-X86 / Jenkins-RISCV | 按 CPU 架构隔离编译资源 |
| **按任务类型** | Jenkins-Build / Jenkins-Test / Jenkins-HIL | 按任务性质隔离 |
| **按环境** | Jenkins-Dev / Jenkins-Prod | 按分支/质量要求隔离 |

**实际推荐**：架构 + 任务类型混合划分（3-5 个实例），避免过度拆分导致运维成本上升。

---

## HIL 硬件独占锁（核心）

HIL 测试必须设计**独占锁机制**，防止多任务同时操作同一硬件导致测试结果相互污染。

核心实现：基于 Redis 的分布式锁（见详细文档）

---

## 本章文档

| 文档 | 内容 |
|---|---|
| [jenkins-cluster-strategy.md](./jenkins-cluster-strategy.md) | 集群划分详细方案、HIL 资源锁完整实现、Agent 标签策略、监控方案 |
