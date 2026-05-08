# 第 13 章　Pipeline 拆分与 Artifact 流转

> **定位**：多 Jenkins 场景下，Pipeline 如何拆分，制品如何在各 Jenkins 间流转。

---

## 核心问题：多 Jenkins 间制品如何传递？

**答案**：通过统一的中央制品库（Nexus）传递，绝不直接在 Jenkins 实例间传文件。

```
Jenkins-ARM（构建）→ 上传到 Nexus（含 SHA256）
Jenkins-Test（测试）← 从 Nexus 下载（验证 SHA256）
Jenkins-HIL（测试）← 从 Nexus 下载（验证 SHA256）
```

---

## Pipeline 拆分模式

```
原来（单 Jenkins）：
build → test → package（全在一个 Jenkins）

改为（多 Jenkins 编排）：
Orchestrator:
    Step 1 → Jenkins-ARM  (build)
    Step 2 → Jenkins-Test (test)    ← 等待 Step 1 完成
    Step 3 → Jenkins-ARM  (package) ← 等待 Step 2 完成
```

---

## 本章文档

| 文档 | 内容 |
|---|---|
| [pipeline-artifact-flow.md](./pipeline-artifact-flow.md) | Pipeline 拆分策略、Artifact 路径规范、Checksum 验证、常见问题 |
