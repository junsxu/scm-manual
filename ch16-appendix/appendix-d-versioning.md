# 附录 D：版本号与制品命名规范速查

> 统一团队的制品命名约定，确保任何制品都可追溯到对应的 commit、分支和构建时间。

---

## D.1 版本号格式

```
{产品}-{语义版本}-{commit-short}-{日期}.{扩展名}

示例：
router-v1.2.3-abc1234-20260421.bin
sdk-v2.0.0-abc1234-20260421.tar.gz
bootloader-v1.0.5-abc1234-20260421.bin
```

| 字段 | 格式 | 说明 |
|---|---|---|
| 产品 | 小写字母 + 连字符 | 与 Git 仓库名一致，如 `router`、`gateway-v2` |
| 语义版本 | `vMAJOR.MINOR.PATCH` | 严格遵守 SemVer，如 `v1.2.3` |
| commit-short | 7 位 Git commit hash | `git rev-parse --short HEAD` |
| 日期 | `YYYYMMDD` | 构建日期（使用 commit 日期，非系统时间） |
| 扩展名 | `.bin` / `.tar.gz` / `.map` 等 | 按制品类型选择 |

### 在 CI 中自动生成版本号

```bash
# Makefile 或 Jenkinsfile 中
PRODUCT      = router
VERSION      = v1.2.3                            # 从 git tag 或手动传入
GIT_SHORT    = $(shell git rev-parse --short HEAD)
BUILD_DATE   = $(shell git log -1 --format=%cd --date=format:%Y%m%d HEAD)

ARTIFACT_NAME = $(PRODUCT)-$(VERSION)-$(GIT_SHORT)-$(BUILD_DATE)
# 结果：router-v1.2.3-abc1234-20260421
```

---

## D.2 语义版本规则（SemVer）

| 版本段 | 含义 | 变更触发条件 | 示例 |
|---|---|---|---|
| **MAJOR** | 不兼容变更 | 接口破坏性修改、硬件不兼容升级 | `v1.x.x` → `v2.0.0` |
| **MINOR** | 向后兼容新功能 | 新增功能，旧版可正常使用 | `v1.2.x` → `v1.3.0` |
| **PATCH** | Bug 修复 | 仅修复缺陷，无新功能 | `v1.2.3` → `v1.2.4` |

### 版本号维护原则

```bash
# 正式版本：手动打 Git Tag
git tag v1.2.3
git push origin v1.2.3

# CI 自动拉取版本号
VERSION=$(git describe --tags --exact-match 2>/dev/null || echo "v0.0.0-dev")
```

---

## D.3 Git Tag 命名规范

| Tag 格式 | 含义 | 制品处理 |
|---|---|---|
| `v*.*.*` | 正式发布版本 | 上传到 Nexus `releases/` 目录，永久保留 |
| `v*.*.*-rc*` | 候选发布版本 | 上传到 Nexus `staging/` 目录 |
| `v*.*.*-dev*` | 开发版本 | **不上传**，仅本地测试 |

```bash
# 正式版本 Tag
git tag v1.2.3
git tag v1.2.3-rc1    # 候选版本
git tag v1.2.3-dev1   # 开发版本（不触发发布）
```

---

## D.4 制品目录结构（Nexus / Artifactory）

```
firmware/
  ├── {product}/
  │     ├── {branch}/                          ← 按分支存放（CI 中间产物）
  │     │     ├── {commit-short}/
  │     │     │     ├── firmware.bin
  │     │     │     ├── firmware.bin.sha256
  │     │     │     ├── bootloader.bin
  │     │     │     ├── symbols.map
  │     │     │     └── build.log
  │     │     └── latest.txt                   ← 记录当前 latest 的 commit-short
  │     └── releases/                          ← 正式发布（永久保留）
  │           └── v1.2.3/
  │                 ├── firmware.bin
  │                 ├── firmware.bin.sha256
  │                 ├── bootloader.bin
  │                 └── RELEASE_NOTES.txt
```

### 路径构造规则

```bash
# CI 中间产物路径
ARTIFACT_PATH="${PRODUCT}/${BRANCH}/${GIT_SHORT}"
# 例：router/develop/abc1234

# 正式发布路径
RELEASE_PATH="${PRODUCT}/releases/${TAG_NAME}"
# 例：router/releases/v1.2.3
```

---

## D.5 Checksum 规范

所有制品必须附带 SHA256 校验文件：

```bash
# 生成（上传前）
sha256sum firmware.bin > firmware.bin.sha256

# 文件内容格式（标准 sha256sum 格式）：
# abc1234...  firmware.bin

# 验证（下载后）
sha256sum -c firmware.bin.sha256
# 输出：firmware.bin: OK（验证通过）
#       firmware.bin: FAILED（文件损坏）

# CI 中强制验证
sha256sum -c firmware.bin.sha256 || { echo "Checksum FAILED"; exit 1; }
```

---

## D.6 制品保留策略

| 类型 | 保留时间 | 说明 |
|---|---|---|
| feature/* 分支制品 | 7 天 | 开发阶段，短期有效 |
| develop 分支制品 | 30 天 | 集成验证，中期保留 |
| release/* 分支制品 | 180 天 | 发布候选，较长保留 |
| main 分支制品 | 365 天 | 稳定版本，长期保留 |
| 正式 Tag 制品 | **永久** | 正式发布，不可删除 |
| symbols.map / .elf | 与对应 binary 相同 | 调试必需，不可单独删除 |

### 在 Nexus 中配置清理策略

```
Nexus → Settings → Repository → Cleanup Policies → Create

规则示例（develop 分支 30 天清理）：
  Name: cleanup-develop-30days
  Format: Raw
  Criteria:
    - Asset is in repository: firmware
    - Published before: 30 days
    - Asset name matches regex: .*/develop/.*
```

---

## D.7 快速参考卡片

```
┌────────────────────────────────────────────────────────────┐
│              制品命名规范速查                              │
├────────────────────────────────────────────────────────────┤
│ 格式：{产品}-{vMAJOR.MINOR.PATCH}-{commit7}-{YYYYMMDD}.{ext} │
│ 示例：router-v1.2.3-abc1234-20260421.bin                   │
├────────────────────────────────────────────────────────────┤
│ Tag 规则：                                                 │
│   v*.*.*      → 正式发布 → releases/ 永久保留             │
│   v*.*.*-rc*  → 候选版本 → staging/ 180天                 │
│   v*.*.*-dev* → 开发版本 → 不上传                         │
├────────────────────────────────────────────────────────────┤
│ 必备制品清单：                                             │
│   firmware.bin       主固件（必须）                        │
│   firmware.bin.sha256 校验文件（必须）                     │
│   symbols.map / .elf  调试符号（必须保留）                 │
│   build.log          构建日志（必须保留）                  │
├────────────────────────────────────────────────────────────┤
│ Nexus 路径：                                               │
│   CI产物：{product}/{branch}/{commit}/                     │
│   正式版：{product}/releases/{tag}/                        │
└────────────────────────────────────────────────────────────┘
```
