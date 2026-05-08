# 附录 B：Gerrit → GitLab 单向同步配置

> 说明代码如何从 Gerrit（CR 门禁）单向同步到 GitLab（工程平台），并自动触发 Jenkins CI。

---

## 架构说明

```
开发者 push → Gerrit（CR 门禁）
                ↓ Gerrit Replication Plugin（单向，CR 通过并 merge 后同步）
              GitLab（工程平台 + CI 触发）
                ↓ Webhook
              Jenkins Pipeline（构建门禁）
```

> **重要**：这是**单向同步**（Gerrit → GitLab），**不是双向**。
> 代码只能通过 Gerrit 写入（`git push origin HEAD:refs/for/<branch>`），
> GitLab 仓库只读，禁止开发者直接 push 到 GitLab。

---

## B.1 Gerrit 侧配置（Replication Plugin）

### 安装 Replication Plugin

```bash
# Replication Plugin 通常在 Gerrit 初始化时选择安装
# 如需手动安装：
wget https://gerrit-ci.gerritforge.com/plugin-replication-bazel-master/gerrit-plugins/replication.jar \
    -O /opt/gerrit/review_site/plugins/replication.jar

# 重新加载插件（无需重启 Gerrit）
ssh -p 29418 admin@gerrit gerrit plugin reload replication
```

### 配置 replication.config

```ini
# 文件路径：/opt/gerrit/review_site/etc/replication.config

[remote "gitlab"]
  # GitLab 仓库 URL 模板，${name} 会被替换为 Gerrit 项目名
  url = git@gitlab.internal:${name}.git

  # 同步 branch 和 tag
  push = +refs/heads/*:refs/heads/*
  push = +refs/tags/*:refs/tags/*

  # 超时设置（秒）
  timeout = 30

  # 延迟触发同步（秒），0 表示立即同步
  replicationDelay = 0

  # mirror=true 会同步删除操作（GitLab 上删除的分支保持一致）
  mirror = true

  # 只同步指定项目（正则匹配 Gerrit 项目名）
  # 示例：匹配 firmware, firmware-bsp, bootloader, sdk 开头的项目
  projects = ^(firmware|bootloader|sdk|bsp).*
```

### 配置 Gerrit 账户的 SSH Key（用于推送到 GitLab）

```bash
# 在 Gerrit 服务器上，切换到 gerrit 用户
sudo su - gerrit

# 生成专用 SSH Key（用于 Replication 推送）
ssh-keygen -t ed25519 \
           -C "gerrit-replication@internal" \
           -f ~/.ssh/gitlab_replication \
           -N ""   # 无密码

# 查看公钥（后续添加到 GitLab）
cat ~/.ssh/gitlab_replication.pub

# 配置 SSH Config，指定向 GitLab 使用此 Key
cat >> ~/.ssh/config << 'EOF'
Host gitlab.internal
    IdentityFile ~/.ssh/gitlab_replication
    StrictHostKeyChecking no
EOF
```

### 重启 Replication Plugin 使配置生效

```bash
ssh -p 29418 admin@gerrit gerrit plugin reload replication

# 或者完整重启 Gerrit
/opt/gerrit/review_site/bin/gerrit.sh restart
```

---

## B.2 GitLab 侧配置（接收同步 + 触发 CI）

### Step 1：在 GitLab 创建镜像仓库

```
GitLab → Groups → 对应 Group → New Project → Create blank project

项目名称必须与 Gerrit 项目名一致（因为 replication.config 中使用 ${name}）
例：Gerrit 项目名为 "firmware"，则 GitLab 也创建名为 "firmware" 的项目

Visibility：Internal（内部可见）
Initialize with README：❌ 取消（不要初始化，让 Gerrit 推送）
```

### Step 2：添加 Gerrit Replication SSH Key 为 Deploy Key

```
GitLab → 项目 → Settings → Repository → Deploy keys → Add new deploy key

Title: gerrit-replication
Key: （粘贴 ~/.ssh/gitlab_replication.pub 的内容）
Grant write permissions to this key: ✅ 勾选（Replication 需要写权限）
```

### Step 3：配置 GitLab Webhook 触发 Jenkins

```
GitLab → 项目 → Settings → Integrations → Add an integration → Jenkins

Jenkins URL: http://jenkins.internal:8080
Project name: firmware-pipeline（对应 Jenkins 的 Job 名称）
Username: jenkins-gitlab-user
Password: （Jenkins 用户的 API Token）

Trigger events：
  ✅ Push events
  ✅ Tag push events
  ☐ Merge request events（如果 Jenkins Job 不处理 MR 可以不勾选）

SSL verification: ❌（内网 HTTP 时关闭）
```

### Step 4：保护 GitLab 分支（防止开发者直接 push）

```
GitLab → 项目 → Settings → Repository → Protected branches

main：
  Allowed to merge: Maintainers
  Allowed to push: No one   ← 禁止所有人直接 push（包括 Maintainer）
  Allowed to force push: ❌

develop：
  Allowed to merge: Developers + Maintainers
  Allowed to push: No one
```

---

## B.3 验证同步

```bash
# 在 Gerrit 侧手动触发同步（调试用）
ssh -p 29418 admin@gerrit.internal replication start --all

# 只同步指定项目
ssh -p 29418 admin@gerrit.internal replication start firmware

# 查看同步状态列表
ssh -p 29418 admin@gerrit.internal replication list

# 实时查看同步日志
tail -f /opt/gerrit/review_site/logs/replication_log

# 验证 GitLab 是否已收到同步
# 在 GitLab 对应仓库查看最新 commit，应与 Gerrit 一致
```

---

## B.4 Gerrit CR 通过后自动触发 Jenkins

配置 Gerrit Trigger Jenkins Plugin（让 Jenkins 在 CR 创建或 merge 时自动构建）：

### 安装插件

```
Jenkins → Manage Jenkins → Manage Plugins → Available → 搜索 "Gerrit Trigger" → 安装
```

### 配置 Gerrit 服务器连接

```
Jenkins → Manage Jenkins → Gerrit Trigger → Add New Server

Server Name: gerrit-server（自定义名称，在 Job 中引用）
Frontend URL: http://gerrit.internal:8080
SSH port: 29418
Username: jenkins-ci（Gerrit 中的 CI 服务账户）
SSH key file: /var/lib/jenkins/.ssh/gerrit_ci    ← Jenkins 服务账户的私钥

测试连接后保存。
```

### 在 Gerrit 中给 Jenkins 账户授权

```
Gerrit → Admin → Groups → 创建 "CI Bots" 组
将 jenkins-ci 用户加入此组

Admin → Projects → All-Projects → Access
为 refs/* 添加：
  Label Verified：
    -1 ~ +1：CI Bots
```

### 在 Jenkins Job 中配置 Gerrit Trigger

```groovy
// Jenkins Job 配置（或在 Jenkinsfile 中通过 properties 声明）
// 方式 1：通过 Jenkins UI 配置 Job 的 Build Triggers

// 方式 2：Jenkinsfile 中声明（需要 Gerrit Trigger Plugin 支持）
properties([
    pipelineTriggers([
        gerritTrigger(
            serverName: 'gerrit-server',
            triggerOnEvents: [
                // 每次 push 新 patchset 时触发（用于 Verified 验证）
                [$class: 'PatchsetCreatedEvent'],
                // CR merge 后触发（用于 develop/main 分支的正式 CI）
                [$class: 'ChangeMergedEvent'],
            ],
            gerritProjects: [[
                compareType: 'PLAIN',
                pattern: 'firmware',
                branches: [[
                    compareType: 'REG_EXP',
                    pattern: '^(main|develop)$'
                ]]
            ]]
        )
    ])
])
```

---

## B.5 常见问题

### 问题 1：Replication 一直失败，日志显示 SSH 连接拒绝

```bash
# 以 gerrit 用户身份测试 SSH 连通性
sudo su - gerrit
ssh -i ~/.ssh/gitlab_replication -T git@gitlab.internal
# 期望输出：Welcome to GitLab, @gerrit-replication!

# 如果失败：
# 1. 确认公钥已正确添加到 GitLab Deploy Keys
# 2. 确认 known_hosts 中有 GitLab 指纹
ssh-keyscan -t ed25519 gitlab.internal >> ~/.ssh/known_hosts
```

### 问题 2：同步成功但 GitLab 没有触发 Jenkins

```bash
# 查看 GitLab Webhook 投递记录
# GitLab → 项目 → Settings → Integrations → Jenkins → Recent deliveries
# 查看最近的 webhook 请求和响应状态

# 常见原因：
# 1. Jenkins URL 不可达（检查防火墙）
# 2. Jenkins API Token 过期
# 3. Jenkins Job 名称与 Webhook 配置不匹配

# 手动测试 webhook
curl -X POST "http://jenkins.internal:8080/project/firmware-pipeline" \
     --user "jenkins-user:api-token" \
     -H "X-Gitlab-Event: Push Hook" \
     -H "Content-Type: application/json" \
     -d '{"ref": "refs/heads/develop", "project": {"name": "firmware"}}'
```

### 问题 3：Gerrit Trigger 不触发（Jenkins 无反应）

```bash
# 检查 Jenkins 中 Gerrit Trigger 插件连接状态
# Jenkins → Manage Jenkins → Gerrit Trigger
# 查看服务器状态是否显示 "Connected"

# 检查 Gerrit 中 jenkins-ci 账户的事件流权限
# Gerrit 中 jenkins-ci 需要有 Stream Events 权限
# Admin → Projects → All-Projects → Access
# refs/* → Stream Events：CI Bots +1
```

---

## 附录参考链接

- [第 2 章 SCM 层设计](../ch02-scm/scm-design.md)（含完整 Gerrit 部署步骤）
- [Phase 1 基础搭建](../ch07-rollout/phase1-foundation.md)（首次部署步骤）
