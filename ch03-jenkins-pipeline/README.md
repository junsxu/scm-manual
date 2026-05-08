# 第 3 章　Jenkins Pipeline 设计

> **定位**：CI 编排层的核心，定义构建流程的标准化结构与嵌入式关键配置。

---

## 本章概述

Jenkins Pipeline 是整个 CI 体系的"骨干"，本章解决：

1. **Pipeline 应该分哪些 Stage**（标准化结构）
2. **交叉编译工具链如何在 Pipeline 中管理**（嵌入式关键点）
3. **构建脚本如何保证无状态可重复**（工程化要求）
4. **并行构建与 ccache 如何配置**（性能优化）

---

## 本章文档

| 文档 | 内容 |
|---|---|
| [jenkins-pipeline-design.md](./jenkins-pipeline-design.md) | Pipeline 结构设计、工具链管理、性能优化、Shared Library 配置、常见问题 |

---

## 标准 Stage 速查

```
Checkout → Toolchain Setup → Build → Unit Test → Static Analysis → Package → Artifact Upload → Integration Test
```

| Stage | 必须/可选 | 说明 |
|---|---|---|
| Checkout | 必须 | 代码拉取 + 环境变量初始化（commit short hash、版本号） |
| Toolchain Setup | 必须 | 验证交叉编译工具链可用 |
| Build | 必须 | 无状态参数化编译（make clean && make all） |
| Unit Test | 必须 | UT 结果输出 JUnit XML，自动解析 |
| Static Analysis | 推荐 | cppcheck / clang-tidy，不阻断构建（|| true） |
| Package | 必须 | 制品打包 + sha256 校验生成 |
| Artifact Upload | 条件 | 仅 main/develop/release/* 分支上传 |
| Integration Test | 可选 | 每日构建触发，非每次 commit |

---

## 关键工程原则

- 构建脚本必须**无状态**：`make clean && make all BOARD=xxx CONFIG=xxx`
- 工具链路径必须**显式指定**，禁止依赖系统默认 PATH
- 版本号必须**包含 commit hash**，保证可追溯
- Docker 化构建环境，禁止依赖 Agent 本地软件包
