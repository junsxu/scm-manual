# 第 15 章　规模化落地路径（从单 Jenkins 平滑迁移）

> **定位**：不停服地将单 Jenkins 体系平滑迁移到多 Jenkins 集群的分步骤操作指南。

---

## 迁移原则

- **不停服**：迁移过程中旧体系持续运行，新体系并行验证
- **可回滚**：每个阶段都有明确的回滚方案
- **渐进式**：先迁移低风险任务，再迁移核心 CI

---

## 五步迁移路线

| 步骤 | 内容 | 风险 | 回滚方案 |
|---|---|---|---|
| Step 1 | 部署 Orchestrator（透传模式） | 极低 | 改 webhook URL |
| Step 2 | 拆分 Jenkins-HIL | 低 | 改 Orchestrator 路由配置 |
| Step 3 | 拆分 Jenkins-ARM/X86 | 中 | 改 Orchestrator 路由配置 |
| Step 4 | 引入统一 Nexus | 中 | 改 Jenkinsfile 中的制品 URL |
| Step 5 | 可选：引入 Kubernetes | 高 | 回滚到 Step 4 状态 |

---

## 本章文档

| 文档 | 内容 |
|---|---|
| [migration-guide.md](./migration-guide.md) | 五步迁移详细操作、每步验收标准、回滚操作、迁移期间的监控 |
| [orchestrator-reference.md](./orchestrator-reference.md) | Orchestrator 完整参考实现（Python，可直接使用） |
