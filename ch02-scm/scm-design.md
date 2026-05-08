# SCM 层设计详解

> 涵盖 GitLab 与 Gerrit 的职责划分、部署配置、代码流设计、分支策略、双向同步及常见问题。

---

## 1. 软硬件准备

### 1.1 服务器规划

| 服务 | 操作系统 | 最低配置 | 推荐配置 | 存储说明 |
|---|---|---|---|---|
| Gerrit | Ubuntu 22.04 LTS | 2C/4G/50G | 4C/8G/200G SSD | 存储 Git 对象，建议 SSD |
| GitLab | Ubuntu 22.04 LTS | 4C/8G/100G | 8C/16G/500G SSD | 含 CI 产物缓存，需较大存储 |

### 1.2 网络要求

- Gerrit 与 GitLab 之间：内网可达（用于 Replication Plugin SSH 推送）
- Jenkins 访问 GitLab：HTTP/HTTPS（webhook 回调）
- 开发者访问 Gerrit：SSH 29418 端口 + HTTPS 8443 端口
- 开发者访问 GitLab：HTTPS 443 端口（只读，不直接 push）

### 1.3 依赖软件版本

| 软件 | 推荐版本 | 说明 |
|---|---|---|
| Gerrit | 3.8.x | 支持 ChangeId 自动注入 |
| GitLab CE/EE | 16.x 或 17.x | 使用 GitLab Runner 时需匹配版本 |
| JDK | OpenJDK 17 | Gerrit 3.8 要求 Java 17+ |
| Git | 2.40+ | Gerrit 服务端推荐版本 |

---

## 2. Gerrit 部署配置

### 2.1 安装步骤

```bash
# 1. 安装 JDK 17
sudo apt-get install -y openjdk-17-jdk

# 2. 创建 gerrit 用户
sudo useradd -m -s /bin/bash gerrit
sudo su - gerrit

# 3. 初始化 Gerrit 站点
java -jar gerrit-3.8.war init -d /opt/gerrit/review_site \
  --batch \
  --dev   # 生产环境删掉 --dev

# 4. 配置 gerrit.config（关键项）
cat >> /opt/gerrit/review_site/etc/gerrit.config << 'EOF'
[gerrit]
  basePath = git
  canonicalWebUrl = https://gerrit.internal/
[auth]
  type = LDAP
[ldap]
  server = ldap://ldap.internal
  accountBase = ou=People,dc=internal,dc=com
[sshd]
  listenAddress = *:29418
[httpd]
  listenUrl = https://*:8443/
[receive]
  enableSignedPush = false
EOF

# 5. 启动 Gerrit
/opt/gerrit/review_site/bin/gerrit.sh start
```

### 2.2 安装 Replication Plugin

```bash
# 下载 replication plugin（版本需与 Gerrit 版本匹配）
wget https://gerrit-ci.gerritforge.com/plugin-replication-bazel-master/gerrit-plugins/replication.jar \
  -O /opt/gerrit/review_site/plugins/replication.jar

# 重新加载 plugin（不需要重启 Gerrit）
ssh -p 29418 admin@gerrit gerrit plugin reload replication
```

### 2.3 配置 Replication 到 GitLab

```ini
# /opt/gerrit/review_site/etc/replication.config

[remote "gitlab"]
  url = git@gitlab.internal:${name}.git
  push = +refs/heads/*:refs/heads/*
  push = +refs/tags/*:refs/tags/*
  timeout = 30
  replicationDelay = 0
  mirror = true
  # 只同步指定项目（正则匹配）
  projects = ^(firmware|bootloader|sdk|bsp).*
```

```bash
# 生成 Gerrit 服务账户的 SSH key（用于推送到 GitLab）
sudo su - gerrit
ssh-keygen -t ed25519 -C "gerrit-replication@internal" -f ~/.ssh/gitlab_replication

# 查看公钥（后续添加到 GitLab）
cat ~/.ssh/gitlab_replication.pub
```

### 2.4 Gerrit 评审策略配置（All-Projects）

在 Gerrit 网页 Admin → Projects → All-Projects → Access 中配置：

```
refs/heads/*
  - Read：Registered Users（所有登录用户可读）
  - Push：（禁止，必须通过 push 到 refs/for/* 方式提交 CR）

refs/for/refs/heads/*
  - Push：Registered Users（提交 Change 供评审）

refs/heads/main
  - Submit：Project Owners（只有 Owner 可合入 main）

Label Code-Review
  - -2 ~ +2：Project Owners
  - -1 ~ +1：Registered Users

Label Verified
  - -1 ~ +1：Service Users（Jenkins CI 账户）
```

---

## 3. GitLab 配置

### 3.1 接收 Gerrit 同步

```bash
# 1. 在 GitLab 中创建镜像仓库（与 Gerrit 项目名对应）
# 例：创建 firmware 仓库

# 2. 将 Gerrit replication 的 SSH 公钥添加为 Deploy Key
# GitLab → 项目 → Settings → Repository → Deploy Keys
# 粘贴 gerrit 用户的 ~/.ssh/gitlab_replication.pub
# 权限选择：Write access allowed（需要推送权限）
```

### 3.2 配置 Webhook 触发 Jenkins

```
GitLab → 项目 → Settings → Integrations → Add an integration → Jenkins

填写：
  Jenkins URL: http://jenkins.internal:8080
  Project name: firmware-pipeline
  Username: jenkins-gitlab-user
  Password: （Jenkins API Token）

触发事件：
  ✅ Push events
  ✅ Tag push events
  ✅ Merge request events
```

### 3.3 Branch Protection Rules

```
Settings → Repository → Protected Branches

main：
  - Allowed to merge: Maintainers
  - Allowed to push: No one（只能通过 MR 合入）
  - Require approval: 1 approver

develop：
  - Allowed to merge: Developers + Maintainers
  - Allowed to push: No one
  - Require CI to pass: ✅
```

---

## 4. 分支策略详解

### 4.1 嵌入式推荐分支模型

```
main ─────────────────────────────── v1.0 ──── v1.1 ──→
      \                             /    \
       release/v1.0 ───────────────      \
                                          hotfix/fix-uart ─→ main + develop
develop ──────────────────────────────────────────────────→
         \         \          \
          feature/a feature/b  feature/c
```

### 4.2 各分支的 CI 触发策略

| 分支 | CI 触发 | 执行内容 |
|---|---|---|
| `feature/*` | 每次 push | 编译 + 单元测试（快速反馈） |
| `develop` | 每次 merge | 编译 + 单元测试 + 集成测试 |
| `release/*` | 每次 push | 完整 CI + 系统测试（HIL） |
| `main` | 每次 tag | 完整 CI + 制品发布 |
| `hotfix/*` | 每次 push | 编译 + 单元测试（快速通道） |

---

## 5. 验证同步是否正常

```bash
# 在 Gerrit 侧手动触发同步
ssh -p 29418 admin@gerrit replication start --all

# 查看同步日志
tail -f /opt/gerrit/review_site/logs/replication_log

# 查看同步状态
ssh -p 29418 admin@gerrit replication list

# 验证 GitLab 收到同步
# 在 GitLab 对应仓库查看最新 commit 是否与 Gerrit 一致
```

---

## 6. 常见问题与解决

### 问题 1：Gerrit replication 到 GitLab 失败

**现象**：
```
replication_log: ERROR: Could not connect to git@gitlab.internal:firmware.git
```

**排查步骤**：
```bash
# 1. 测试 SSH 连通性
sudo su - gerrit
ssh -i ~/.ssh/gitlab_replication -T git@gitlab.internal

# 2. 检查 GitLab 仓库是否存在
# → 如不存在，在 GitLab 手动创建同名仓库

# 3. 检查 Deploy Key 是否有写权限
# GitLab → 项目 → Settings → Repository → Deploy Keys
# 确认 Write access allowed

# 4. 检查 SSH known_hosts
ssh-keyscan gitlab.internal >> ~/.ssh/known_hosts
```

### 问题 2：开发者 push 到 Gerrit 被拒绝

**现象**：
```
remote: error: branch refs/heads/main: you are not allowed to upload merges
```

**原因**：开发者试图直接 push 到保护分支，而不是通过 `refs/for/` 提交 CR。

**解决**：
```bash
# 正确的提交方式（提交 Change 供评审）
git push origin HEAD:refs/for/develop

# 配置 git alias 简化操作（在开发者本地）
git config alias.review 'push origin HEAD:refs/for/develop'
# 之后只需：
git review
```

### 问题 3：Jenkins Verified +1 不自动触发

**现象**：Gerrit CR 创建后，Jenkins 没有自动跑构建和打 Verified 标签。

**排查**：
```bash
# 1. 检查 Jenkins Gerrit Trigger 插件是否安装
# Jenkins → Manage Jenkins → Manage Plugins → Installed → 搜索 Gerrit Trigger

# 2. 检查 Gerrit Trigger 配置
# Jenkins → Manage Jenkins → Gerrit Trigger → 服务器配置
# 确认 Frontend URL、SSH Port、账户 Token 正确

# 3. 检查 Jenkins 账户在 Gerrit 的 Verified 权限
# Gerrit → All-Projects → Access → Label Verified → Service Users +1
```

### 问题 4：GitLab webhook 触发 Jenkins 失败

**现象**：代码 push 到 GitLab 后，Jenkins 没有自动构建。

**排查**：
```bash
# 查看 GitLab webhook 日志
# GitLab → 项目 → Settings → Integrations → Jenkins → 查看 Recent deliveries

# 常见原因：
# 1. Jenkins URL 不可达（防火墙/网络）
# 2. Jenkins 用户名/密码（API Token）错误
# 3. Jenkins Job 名称不匹配

# 手动测试 webhook
curl -X POST "http://jenkins.internal:8080/project/firmware-pipeline" \
  --user "jenkins-user:api-token" \
  -H "Content-Type: application/json" \
  -d '{"ref": "refs/heads/develop"}'
```

---

## 7. 日志与监控

### 7.1 Gerrit 关键日志

| 日志文件 | 内容 | 监控建议 |
|---|---|---|
| `logs/error_log` | 服务异常、认证失败 | 告警：ERROR 级别 |
| `logs/replication_log` | 同步状态（成功/失败） | 监控：同步失败率 |
| `logs/httpd_log` | HTTP 请求记录 | 可选：审计用 |
| `logs/sshd_log` | SSH 连接记录 | 可选：安全审计 |

```bash
# 监控 replication 失败次数（可接入告警）
grep -c "ERROR" /opt/gerrit/review_site/logs/replication_log

# 查看最近 100 条同步记录
tail -100 /opt/gerrit/review_site/logs/replication_log
```

### 7.2 GitLab 关键指标

```bash
# 查看 GitLab 服务状态
sudo gitlab-ctl status

# 查看 gitlab-rails 日志（包含 webhook 触发记录）
sudo tail -f /var/log/gitlab/gitlab-rails/production.log

# 查看 nginx 访问日志
sudo tail -f /var/log/gitlab/nginx/gitlab_access.log
```

### 7.3 监控指标建议

| 指标 | 阈值告警 | 说明 |
|---|---|---|
| Gerrit replication 延迟 | > 5 分钟 | 同步太慢影响 CI 触发 |
| Gerrit replication 失败 | 连续 3 次失败 | 立即告警 |
| GitLab webhook 失败率 | > 10% | CI 无法触发 |
| GitLab 磁盘使用率 | > 80% | 提前扩容 |
