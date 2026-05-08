# 第 6 章　工程化关键规范

> **定位**：三项工程化规范确保 CI 体系长期可维护：可重复构建、环境标准化、配置管理。

---

## 本章概述

工程化规范是 CI 体系"不崩塌"的基础。本章三项规范缺一不可：

1. **Build 可复现**：同一 commit → 同一 binary（字节级一致）
2. **环境标准化**：Docker 化隔离，每次构建环境完全一致
3. **配置管理**：区分四类受控对象，全部纳入版本控制

---

## 本章文档

| 文档 | 内容 |
|---|---|
| [engineering-standards.md](./engineering-standards.md) | 可重复构建实现、Docker 镜像管理、配置管理规范、Repo 结构设计、常见问题 |

---

## 三项规范速查

### 规范 1：Build 可复现

```bash
# 禁止在代码中使用时间相关宏
# 错误：__DATE__ / __TIME__
# 正确：从构建参数传入固定版本字符串

# 工具链必须版本锁定（禁止 latest）
export TOOLCHAIN_VERSION=gcc-arm-none-eabi-10.3-2021.10
```

### 规范 2：Docker 化环境

```dockerfile
FROM ubuntu:22.04   # 锁定 OS 版本
RUN apt-get install -y \
    gcc-arm-none-eabi=... \  # 锁定包版本
    cmake=...
```

### 规范 3：四类受控对象

| 类型 | 示例 | 管理方式 |
|---|---|---|
| 代码 | driver / app | Git（主仓库） |
| 配置 | board config | Git（同主仓库 configs/ 目录） |
| 工具链 | 编译器 | 固定版本 + 路径声明文件纳入 Git |
| 依赖 | SDK / 第三方库 | Git submodule / Nexus |
