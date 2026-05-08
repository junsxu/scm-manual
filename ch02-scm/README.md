# 第 2 章　SCM 层设计（GitLab + Gerrit 分工）

> **定位**：规范代码入口与质量门禁，是整个 CI/CD 体系的"源头"。

---

## 本章概述

SCM（Source Code Management）层是 CI/CD 的起点。本章解决三个核心问题：

1. **GitLab 和 Gerrit 各自做什么**（职责不重叠）
2. **代码如何从开发者流向 CI 系统**（典型代码流）
3. **分支策略如何为嵌入式项目定制**（不照抄 GitFlow）

---

## 核心设计：三重门禁

```
开发者 → push → Gerrit（质量门禁：CR +2 Review）
                    ↓ merge 后
                GitLab（平台整合：镜像 + Issue + CI 触发）
                    ↓ webhook
                Jenkins（构建门禁：Build + UT 通过才算入库）
```

**三重门禁含义**：
- **Gerrit**：代码质量门禁（人工审查）
- **Jenkins**：构建质量门禁（自动验证）
- **GitLab**：整合平台（不做门禁，做聚合）

---

## 本章文档

| 文档 | 内容 |
|---|---|
| [scm-design.md](./scm-design.md) | GitLab + Gerrit 职责划分、分支策略、双向同步配置详解 |

---

## 关键规范速查

### 分支命名规范

| 分支 | 用途 | 保护级别 |
|---|---|---|
| `main` | 可发布版本，始终可烧录 | 禁止直接 push，必须 MR + CI 通过 |
| `develop` | 集成分支，始终可编译 | 禁止直接 push，必须 MR + CI 通过 |
| `feature/*` | 功能开发 | CI 通过才能合入 develop |
| `hotfix/*` | 紧急修复 | 从 main 切出，修复后合入 main + develop |
| `release/*` | 发布准备（可选） | 从 develop 切出，验收后合入 main |

### Gerrit 评审规则

| 评审维度 | 说明 |
|---|---|
| Code-Review +2 | 至少 1 名 Owner 级别的正向评审 |
| Verified +1 | Jenkins 自动验证通过（编译 + UT） |
| 两者都满足 | 才允许 Submit（merge） |
