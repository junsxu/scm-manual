# Phase 1：能跑起来（1-2 周）

> **目标**：GitLab + Gerrit 打通，Jenkins 部署，第一条 Pipeline 能自动构建。
>
> **验收标准**：开发者 push 代码后，**15 分钟内**可收到构建成功/失败通知。

---

## 概述

Phase 1 是整个 CI 体系的"点火"阶段。不追求完美，只追求跑通。

**本阶段聚焦三件事**：
1. 基础设施部署（GitLab、Gerrit、Jenkins）
2. 工具链打通（webhook 触发 Pipeline）
3. 第一条 Pipeline 能自动编译 + 发通知

---

## 1. 软硬件准备

### 1.1 服务器清单

| 服务器 | 用途 | 最低配置 | 操作系统 |
|---|---|---|---|
| Server-01 | Gerrit | 2C/4G/50G SSD | Ubuntu 22.04 LTS |
| Server-02 | GitLab | 4C/8G/100G SSD | Ubuntu 22.04 LTS |
| Server-03 | Jenkins Master | 4C/8G/100G SSD | Ubuntu 22.04 LTS |
| Server-04 | Jenkins Agent | 8C/16G/200G SSD | Ubuntu 22.04 LTS |

> Phase 1 允许 GitLab 和 Jenkins 共用一台服务器（资源允许的话），后续 Phase 再拆分。

### 1.2 网络端口规划

| 服务 | 端口 | 协议 | 访问方 |
|---|---|---|---|
| Gerrit Web | 8443 | HTTPS | 开发者 |
| Gerrit SSH | 29418 | SSH | 开发者 push / GitLab Replication |
| GitLab Web | 443 | HTTPS | 开发者 / Jenkins |
| GitLab SSH | 22 | SSH | Gerrit Replication |
| Jenkins Web | 8080 | HTTP | 开发者 / GitLab Webhook |
| Jenkins Agent | 50000 | JNLP | Jenkins Master ↔ Agent |

### 1.3 软件依赖版本

| 软件 | 版本 | 安装在 |
|---|---|---|
| OpenJDK | 17.x | Gerrit 服务器、Jenkins 服务器 |
| Gerrit | 3.8.x | Server-01 |
| GitLab CE | 16.x / 17.x | Server-02 |
| Jenkins LTS | 2.440.x | Server-03 |
| Docker Engine | 24.x | Server-04（Jenkins Agent） |
| Git | 2.40+ | 所有服务器 |

---

## 2. 安装步骤

### Step 1：部署 Gerrit

```bash
# Server-01 上执行

# 1.1 安装 JDK
sudo apt-get update
sudo apt-get install -y openjdk-17-jdk

# 1.2 创建 Gerrit 用户
sudo useradd -m -s /bin/bash gerrit
sudo su - gerrit

# 1.3 下载 Gerrit
wget https://gerrit-releases.storage.googleapis.com/gerrit-3.8.0.war \
     -O gerrit-3.8.0.war

# 1.4 初始化（--dev 模式快速启动，生产环境删除 --dev）
java -jar gerrit-3.8.0.war init \
    -d /opt/gerrit/review_site \
    --batch \
    --install-plugin=replication \
    --install-plugin=download-commands

# 1.5 基础配置
cat >> /opt/gerrit/review_site/etc/gerrit.config << 'EOF'
[gerrit]
  basePath = git
  canonicalWebUrl = http://gerrit-server:8080/
[auth]
  type = DEVELOPMENT_BECOME_ANY_ACCOUNT
[sshd]
  listenAddress = *:29418
[httpd]
  listenUrl = http://*:8080/
EOF

# 1.6 启动
/opt/gerrit/review_site/bin/gerrit.sh start

# 验证
curl http://localhost:8080/
```

### Step 2：部署 GitLab

```bash
# Server-02 上执行

# 2.1 安装 GitLab CE
sudo apt-get install -y curl openssh-server ca-certificates
curl https://packages.gitlab.com/install/repositories/gitlab/gitlab-ce/script.deb.sh | sudo bash
sudo EXTERNAL_URL="http://gitlab-server" apt-get install -y gitlab-ce

# 2.2 等待初始化完成（约 3-5 分钟）
sudo gitlab-ctl status

# 2.3 获取初始管理员密码
sudo cat /etc/gitlab/initial_root_password

# 2.4 访问 http://gitlab-server，用 root 和上面的密码登录，修改密码
```

### Step 3：部署 Jenkins

```bash
# Server-03 上执行

# 3.1 安装 JDK
sudo apt-get install -y openjdk-17-jdk

# 3.2 安装 Jenkins
curl -fsSL https://pkg.jenkins.io/debian-stable/jenkins.io-2023.key | \
    sudo tee /usr/share/keyrings/jenkins-keyring.asc > /dev/null

echo "deb [signed-by=/usr/share/keyrings/jenkins-keyring.asc] \
    https://pkg.jenkins.io/debian-stable binary/" | \
    sudo tee /etc/apt/sources.list.d/jenkins.list > /dev/null

sudo apt-get update
sudo apt-get install -y jenkins

sudo systemctl enable jenkins
sudo systemctl start jenkins

# 3.3 获取初始密码
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```

### Step 4：配置 Jenkins Agent

```bash
# Server-04 上执行

# 4.1 安装 Docker
sudo apt-get install -y docker.io
sudo systemctl enable docker
sudo systemctl start docker

# 4.2 安装 JDK（JNLP Agent 需要）
sudo apt-get install -y openjdk-17-jre

# 4.3 安装工具链（ARM 交叉编译）
sudo mkdir -p /opt/toolchains
cd /opt/toolchains
wget "https://developer.arm.com/-/media/Files/downloads/gnu-rm/10.3-2021.10/gcc-arm-none-eabi-10.3-2021.10-x86_64-linux.tar.bz2" \
    -O arm-toolchain.tar.bz2
tar xjf arm-toolchain.tar.bz2
rm arm-toolchain.tar.bz2

# 验证
/opt/toolchains/gcc-arm-none-eabi-10.3-2021.10/bin/arm-none-eabi-gcc --version

# 4.4 创建 ccache 目录
sudo mkdir -p /cache/ccache
sudo apt-get install -y ccache
```

---

## 3. 工具链配置

### 3.1 在 Jenkins 中注册 Agent

```
Jenkins → Manage Jenkins → Nodes → New Node
  Node name: build-agent-01
  Type: Permanent Agent

配置：
  Remote root directory: /var/lib/jenkins/workspace
  Labels: build arm-build
  Usage: Use this node as much as possible
  Launch method: Launch agent by connecting it to the controller
```

```bash
# 在 Server-04 上下载并启动 agent.jar
mkdir -p ~/jenkins-agent
cd ~/jenkins-agent

# 从 Jenkins Master 下载 agent.jar
curl -O http://jenkins-server:8080/jnlpJars/agent.jar

# 启动 Agent（用 Jenkins 生成的命令，含 secret）
java -jar agent.jar \
    -url http://jenkins-server:8080/ \
    -secret <agent-secret-from-jenkins> \
    -name build-agent-01 \
    -workDir /var/lib/jenkins/workspace
```

### 3.2 第一条 Jenkinsfile（极简版，Phase 1 使用）

```groovy
// Jenkinsfile（项目根目录）
pipeline {
    agent {
        node { label 'arm-build' }
    }

    environment {
        TOOLCHAIN = '/opt/toolchains/gcc-arm-none-eabi-10.3-2021.10'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
                script {
                    env.GIT_COMMIT_SHORT = sh(
                        script: 'git rev-parse --short HEAD',
                        returnStdout: true
                    ).trim()
                }
                echo "Building commit: ${env.GIT_COMMIT_SHORT}"
            }
        }

        stage('Build') {
            steps {
                sh '''
                    export PATH=${TOOLCHAIN}/bin:$PATH
                    arm-none-eabi-gcc --version
                    make clean
                    make all BOARD=board_a CONFIG=release -j$(nproc)
                '''
            }
        }
    }

    post {
        success {
            echo "Build PASSED: ${GIT_COMMIT_SHORT}"
            archiveArtifacts artifacts: 'build/*.bin', allowEmptyArchive: true
        }
        failure {
            echo "Build FAILED: ${GIT_COMMIT_SHORT}"
            // Phase 1 先用 echo，Phase 2 再接邮件通知
        }
    }
}
```

### 3.3 在 Jenkins 中创建第一个 Job

```
Jenkins → New Item → Pipeline

配置：
  General:
    - Build Triggers: ✅ Poll SCM（先用轮询，Phase 1 快速验证）
      Schedule: H/5 * * * *（每 5 分钟检查一次）

  Pipeline:
    Definition: Pipeline script from SCM
    SCM: Git
    Repository URL: http://gitlab-server/firmware/firmware-project.git
    Credentials: (添加 GitLab 访问凭据)
    Branch: */develop
    Script Path: Jenkinsfile
```

---

## 4. 打通 GitLab Webhook（自动触发）

```
# Phase 1 先用轮询验证正确性，验证后改为 webhook 触发

# GitLab → 项目 → Settings → Integrations → Jenkins CI
URL: http://jenkins-server:8080/project/firmware-build
Project name: firmware-build
Username: jenkins-api-user
Password: （Jenkins 用户的 API Token）

触发事件：
✅ Push events
✅ Merge request events
```

---

## 5. Gerrit → Jenkins 触发（可选，Phase 1）

```
# 在 Jenkins 中配置 Gerrit Trigger 插件
Manage Jenkins → Configure System → Gerrit Trigger

服务器配置：
  Server name: gerrit-server
  Frontend URL: http://gerrit-server:8080
  SSH port: 29418
  Username: jenkins-ci（Gerrit 中的 CI 账户）
  SSH key: （Jenkins 私钥，对应 Gerrit 中 jenkins-ci 的公钥）

在 Job 中配置触发：
  Build Triggers → Gerrit event
  Trigger on: Patchset Created（每次 push 新版本到评审时触发）
  Project: firmware
  Branch: develop
```

---

## 6. Phase 1 验收检查清单

完成以下所有项目，Phase 1 验收通过：

```
□ Gerrit 可以正常登录，开发者可以 push 代码提交 CR
□ GitLab 仓库已创建，Gerrit Replication 可以同步代码到 GitLab
□ Jenkins 启动正常，Agent 已连接，可以看到 build-agent-01 在线
□ 手动触发 Jenkins Job，构建成功
□ 在 GitLab 中 push 一次代码，5 分钟内 Jenkins 自动触发构建
□ 构建成功/失败可以在 Jenkins 界面查看
□ （加分）构建失败时开发者收到 echo/通知
□ 整体构建时间 < 15 分钟
```

---

## 7. 常见问题与解决

### 问题 1：Jenkins 无法连接到 GitLab

```bash
# 检查网络连通性
curl -v http://gitlab-server:80/

# 检查 GitLab 凭据（在 Jenkins 凭据管理中测试）
# Manage Jenkins → Credentials → 对应凭据 → Update → 验证

# 常见原因：
# 1. GitLab URL 填写错误（http vs https，端口）
# 2. GitLab 访问令牌权限不足（需要 api 和 read_repository）
```

### 问题 2：Jenkins Agent 无法启动

```bash
# 检查 Agent 日志
journalctl -u jenkins-agent -n 50

# 检查端口连通性（Agent → Master 的 50000 端口）
nc -zv jenkins-server 50000

# 检查防火墙
sudo ufw status
sudo ufw allow 50000/tcp  # 在 Jenkins Master 上开放端口
```

### 问题 3：arm-none-eabi-gcc 找不到

```bash
# 在 Jenkins Pipeline 中验证工具链路径
stage('Toolchain Check') {
    steps {
        sh '''
            ls /opt/toolchains/
            ls /opt/toolchains/gcc-arm-none-eabi-10.3-2021.10/bin/ | head
            export PATH=/opt/toolchains/gcc-arm-none-eabi-10.3-2021.10/bin:$PATH
            arm-none-eabi-gcc --version
        '''
    }
}
```

### 问题 4：Gerrit Replication 到 GitLab 失败

```bash
# 在 Gerrit 机器上测试 SSH 连接到 GitLab
sudo su - gerrit
ssh -T git@gitlab-server

# 如果失败：
# 1. 检查 gerrit 用户的 SSH key 是否添加到 GitLab Deploy Keys
# 2. 检查 GitLab 项目是否存在（需要先在 GitLab 手动创建同名项目）
ssh-keyscan gitlab-server >> ~/.ssh/known_hosts

# 手动触发同步测试
ssh -p 29418 admin@gerrit-server replication start --all
tail -f /opt/gerrit/review_site/logs/replication_log
```

---

## 8. 日志与监控（Phase 1 基础版）

### 8.1 Jenkins 构建状态监控

```bash
# Jenkins 提供 REST API 查询构建状态
# 最近一次构建结果
curl http://jenkins-server:8080/job/firmware-build/lastBuild/api/json \
    --user admin:api-token | python3 -m json.tool | grep result

# 构建队列长度（应该接近 0）
curl http://jenkins-server:8080/queue/api/json \
    --user admin:api-token | python3 -m json.tool | grep size
```

### 8.2 Phase 1 关键指标

| 指标 | Phase 1 目标 | 说明 |
|---|---|---|
| 触发延迟 | < 5 分钟 | webhook 到 Jenkins 开始构建的时间 |
| 构建时间 | < 15 分钟 | 从开始到构建完成的时间 |
| 构建成功率 | > 80% | Phase 1 初期允许一些配置问题 |
| Agent 在线率 | 100% | Agent 离线需要立即处理 |

---

## 9. Phase 1 → Phase 2 过渡准备

Phase 1 完成后，在进入 Phase 2 前准备：

1. **整理 Makefile**：确认 `make clean && make all BOARD=xxx CONFIG=xxx` 可以工作
2. **选定 UT 框架**：确认项目使用 Unity / CMock 还是其他框架
3. **规划 Docker 镜像**：准备 `embedded-build/Dockerfile`
4. **确认制品库方案**：小团队用 GitLab Package Registry，中等规模用 Nexus
