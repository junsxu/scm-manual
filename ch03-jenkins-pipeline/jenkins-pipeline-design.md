# Jenkins Pipeline 设计详解

> 涵盖 Jenkins 安装、Pipeline 架构、交叉编译工具链管理、Docker 化环境、Shared Library 设计、性能优化及常见问题。

---

## 1. 软硬件准备

### 1.1 Jenkins Master 服务器

| 项目 | 最低要求 | 推荐配置 |
|---|---|---|
| CPU | 4 核 | 8 核 |
| 内存 | 8 GB | 16 GB |
| 磁盘 | 100 GB SSD | 500 GB SSD（存储工作区和制品） |
| 操作系统 | Ubuntu 22.04 LTS | Ubuntu 22.04 LTS |
| JDK | OpenJDK 17 | OpenJDK 17 |

### 1.2 Jenkins Agent 服务器（构建节点）

| 项目 | 最低要求 | 推荐配置 |
|---|---|---|
| CPU | 8 核 | 16 核（并行编译 `-j16`） |
| 内存 | 16 GB | 32 GB |
| 磁盘 | 200 GB SSD | 1 TB SSD（ccache 需要大量空间） |
| Docker | 24.x | 最新稳定版 |
| ccache | 4.x | ccache 目录建议专用 SSD |

### 1.3 网络要求

- Jenkins Master ↔ Agent：SSH 22 或 JNLP 50000 端口
- Jenkins Master ← GitLab Webhook：HTTP 8080 端口（或反向代理 443）
- Jenkins Agent → Git 仓库：SSH 22 / HTTPS 443
- Jenkins Agent → 制品库：HTTP/HTTPS
- Jenkins Agent → Docker Registry：HTTPS 5000/443

---

## 2. Jenkins 安装与基础配置

### 2.1 安装 Jenkins

```bash
# Ubuntu 22.04
sudo apt-get install -y openjdk-17-jdk

# 添加 Jenkins 官方仓库
curl -fsSL https://pkg.jenkins.io/debian-stable/jenkins.io-2023.key | \
  sudo tee /usr/share/keyrings/jenkins-keyring.asc > /dev/null

echo deb [signed-by=/usr/share/keyrings/jenkins-keyring.asc] \
  https://pkg.jenkins.io/debian-stable binary/ | \
  sudo tee /etc/apt/sources.list.d/jenkins.list > /dev/null

sudo apt-get update
sudo apt-get install -y jenkins

# 启动并设置开机自启
sudo systemctl enable jenkins
sudo systemctl start jenkins

# 查看初始管理员密码
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```

### 2.2 必装插件清单

在 Jenkins 初始化向导或 Manage Jenkins → Plugins 中安装：

| 插件名称 | 用途 |
|---|---|
| Pipeline | Declarative Pipeline 支持 |
| Pipeline: Shared Groovy Libraries | Shared Library 支持 |
| Git | Git 代码拉取 |
| GitLab | GitLab webhook 触发 |
| Gerrit Trigger | Gerrit Change 触发 |
| Docker Pipeline | Pipeline 中使用 Docker |
| JUnit | 测试报告解析 |
| Warnings Next Generation | 静态分析报告（cppcheck 等） |
| Email Extension | 邮件通知 |
| Credentials | 凭据管理 |
| Blue Ocean（可选） | 更好看的 Pipeline 可视化 |

### 2.3 配置 Jenkins Agent

```bash
# 在 Agent 机器上安装 Docker
sudo apt-get install -y docker.io
sudo usermod -aG docker jenkins  # jenkins 用户需要运行 docker

# 在 Jenkins Master 添加 Agent
# Manage Jenkins → Nodes → New Node
# 选择 "Permanent Agent"，配置：
# - Remote root directory: /var/lib/jenkins/workspace
# - Launch method: SSH
# - Host: agent-ip
# - Credentials: jenkins SSH key
```

---

## 3. 构建环境 Docker 化

### 3.1 嵌入式构建 Dockerfile

```dockerfile
# embedded-build/Dockerfile
FROM ubuntu:22.04

# 避免交互式提示
ENV DEBIAN_FRONTEND=noninteractive

# 安装基础工具
RUN apt-get update && apt-get install -y \
    # ARM 交叉编译工具链
    gcc-arm-none-eabi \
    gcc-aarch64-linux-gnu \
    # 构建工具
    cmake \
    ninja-build \
    make \
    # 缓存加速
    ccache \
    # 代码检查
    cppcheck \
    # 实用工具
    git \
    curl \
    wget \
    python3 \
    python3-pip \
    # 测试框架依赖
    ruby \
    && rm -rf /var/lib/apt/lists/*

# 安装 RISC-V 工具链（如需要）
# RUN apt-get install -y gcc-riscv64-unknown-elf

# ccache 配置
ENV CCACHE_DIR=/cache/ccache
ENV CCACHE_MAXSIZE=10G

# 工具链路径
ENV PATH="/usr/lib/ccache:${PATH}"

# 创建构建用户
RUN useradd -m -u 1000 builder
USER builder

WORKDIR /workspace
```

```bash
# 构建镜像（在 CI 服务器或专用构建机上）
docker build -t embedded-build:22.04 ./embedded-build/

# 推送到内部 Docker Registry
docker tag embedded-build:22.04 registry.internal/ci/embedded-build:22.04
docker push registry.internal/ci/embedded-build:22.04
```

### 3.2 工具链标准化目录

```bash
# 在 Jenkins Agent 上创建统一工具链目录
sudo mkdir -p /opt/toolchains
sudo chown jenkins:jenkins /opt/toolchains

# 工具链目录结构（所有 Agent 必须保持一致）
/opt/toolchains/
├── gcc-arm-none-eabi-10.3-2021.10/
│   ├── bin/
│   │   ├── arm-none-eabi-gcc
│   │   ├── arm-none-eabi-g++
│   │   └── arm-none-eabi-objcopy
│   └── ...
├── aarch64-linux-gnu-12/
│   └── bin/
└── riscv64-unknown-elf-12/
    └── bin/
```

```bash
# 下载并安装 ARM 工具链（示例）
TOOLCHAIN_VERSION="gcc-arm-none-eabi-10.3-2021.10"
TOOLCHAIN_URL="https://developer.arm.com/-/media/Files/downloads/gnu-rm/10.3-2021.10/${TOOLCHAIN_VERSION}-x86_64-linux.tar.bz2"

cd /opt/toolchains
wget "${TOOLCHAIN_URL}"
tar xjf "${TOOLCHAIN_VERSION}-x86_64-linux.tar.bz2"
rm "${TOOLCHAIN_VERSION}-x86_64-linux.tar.bz2"

# 验证工具链
/opt/toolchains/${TOOLCHAIN_VERSION}/bin/arm-none-eabi-gcc --version
```

---

## 4. Pipeline 标准结构

### 4.1 完整 Jenkinsfile 模板

```groovy
// Jenkinsfile（Declarative Pipeline 标准模板）
// 适用：嵌入式 ARM 项目，Docker 化构建环境

@Library('embedded-ci-shared-lib') _

pipeline {
    agent {
        docker {
            image 'registry.internal/ci/embedded-build:22.04'
            args  '-v /opt/toolchains:/opt/toolchains:ro \
                   -v /cache/ccache:/cache/ccache'
        }
    }

    parameters {
        choice(name: 'BOARD',   choices: ['board_a', 'board_b'], description: '目标板卡')
        choice(name: 'CONFIG',  choices: ['release', 'debug'],   description: '构建配置')
        string(name: 'BRANCH',  defaultValue: 'develop',         description: '分支名')
    }

    environment {
        TOOLCHAIN      = '/opt/toolchains/gcc-arm-none-eabi-10.3-2021.10'
        CROSS_COMPILE  = 'arm-none-eabi-'
        CCACHE_DIR     = '/cache/ccache'
        ARTIFACT_REPO  = 'http://nexus.internal:8081/repository/firmware'
    }

    options {
        timeout(time: 60, unit: 'MINUTES')    // 整体超时 60 分钟
        buildDiscarder(logRotator(numToKeepStr: '30'))  // 保留最近 30 次构建
        disableConcurrentBuilds()              // 同分支禁止并发构建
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
                    env.BUILD_VERSION = "${params.BOARD}-v${BUILD_NUMBER}-${env.GIT_COMMIT_SHORT}"
                    echo "Building: ${env.BUILD_VERSION}"
                }
            }
        }

        stage('Toolchain Setup') {
            steps {
                sh '''
                    export PATH=${TOOLCHAIN}/bin:$PATH
                    arm-none-eabi-gcc --version
                    echo "Toolchain: OK"
                    ccache --version
                    ccache --show-stats
                '''
            }
        }

        stage('Build') {
            steps {
                sh '''
                    export PATH=${TOOLCHAIN}/bin:$PATH
                    # 必须 clean，保证无状态
                    make clean
                    make all \
                        BOARD=${BOARD} \
                        CONFIG=${CONFIG} \
                        CROSS_COMPILE=${CROSS_COMPILE} \
                        -j$(nproc)
                '''
            }
        }

        stage('Unit Test') {
            steps {
                sh '''
                    make test BOARD=${BOARD}
                '''
            }
            post {
                always {
                    junit 'test-results/**/*.xml'
                }
            }
        }

        stage('Static Analysis') {
            steps {
                sh '''
                    cppcheck --xml --xml-version=2 \
                        --enable=warning,style \
                        src/ 2> cppcheck-result.xml || true
                '''
            }
            post {
                always {
                    recordIssues tools: [cppCheck(pattern: 'cppcheck-result.xml')]
                }
            }
        }

        stage('Package') {
            steps {
                sh '''
                    mkdir -p dist
                    cp build/firmware.bin   dist/${BUILD_VERSION}.bin
                    cp build/symbols.map    dist/${BUILD_VERSION}.map
                    cp build/build.log      dist/${BUILD_VERSION}.log 2>/dev/null || true
                    sha256sum dist/${BUILD_VERSION}.bin > dist/${BUILD_VERSION}.bin.sha256
                '''
            }
        }

        stage('Artifact Upload') {
            when {
                branch pattern: '^(main|develop|release/.*)$', comparator: 'REGEXP'
            }
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'nexus-credentials',
                    usernameVariable: 'NEXUS_USER',
                    passwordVariable: 'NEXUS_PASS'
                )]) {
                    sh '''
                        for f in dist/*; do
                            curl -f -u ${NEXUS_USER}:${NEXUS_PASS} \
                                 --upload-file ${f} \
                                 ${ARTIFACT_REPO}/${BRANCH}/${GIT_COMMIT_SHORT}/$(basename ${f})
                        done
                    '''
                }
            }
        }
    }

    post {
        success {
            echo "Build ${BUILD_VERSION} succeeded"
            archiveArtifacts artifacts: 'dist/**', fingerprint: true
        }
        failure {
            emailext(
                subject: "[CI FAILED] ${JOB_NAME} #${BUILD_NUMBER}",
                body: """构建失败详情：
Job: ${JOB_NAME}
Build: #${BUILD_NUMBER}
Branch: ${BRANCH}
Commit: ${GIT_COMMIT_SHORT}
URL: ${BUILD_URL}console""",
                to: "${GIT_AUTHOR_EMAIL}"
            )
        }
        always {
            // 显示 ccache 统计（监控缓存命中率）
            sh 'ccache --show-stats || true'
            cleanWs()
        }
    }
}
```

### 4.2 多板卡并行构建

```groovy
stage('Parallel Build') {
    parallel {
        stage('Board A - Release') {
            steps {
                sh '''
                    export PATH=${TOOLCHAIN}/bin:$PATH
                    make clean
                    make all BOARD=board_a CONFIG=release CROSS_COMPILE=${CROSS_COMPILE} -j$(nproc)
                '''
            }
        }
        stage('Board B - Release') {
            steps {
                sh '''
                    export PATH=${TOOLCHAIN}/bin:$PATH
                    make clean
                    make all BOARD=board_b CONFIG=release CROSS_COMPILE=${CROSS_COMPILE} -j$(nproc)
                '''
            }
        }
        stage('Board A - Debug') {
            steps {
                sh '''
                    export PATH=${TOOLCHAIN}/bin:$PATH
                    make clean
                    make all BOARD=board_a CONFIG=debug CROSS_COMPILE=${CROSS_COMPILE} -j$(nproc)
                '''
            }
        }
    }
}
```

---

## 5. Jenkins Shared Library 设计

### 5.1 Shared Library 目录结构

```
embedded-ci-shared-lib/
├── vars/
│   ├── embeddedBuild.groovy      # 标准构建步骤封装
│   ├── embeddedTest.groovy       # 测试步骤封装
│   └── sendNotification.groovy   # 通知封装
├── src/
│   └── com/internal/ci/
│       ├── BuildConfig.groovy    # 构建配置类
│       └── ArtifactManager.groovy # 制品管理类
└── resources/
    └── Jenkinsfile.template      # Pipeline 模板
```

### 5.2 vars/embeddedBuild.groovy 示例

```groovy
// vars/embeddedBuild.groovy
def call(Map config = [:]) {
    def board   = config.board   ?: 'board_a'
    def cfg     = config.config  ?: 'release'
    def toolchain = config.toolchain ?: '/opt/toolchains/gcc-arm-none-eabi-10.3-2021.10'

    sh """
        export PATH=${toolchain}/bin:\$PATH
        make clean
        make all \\
            BOARD=${board} \\
            CONFIG=${cfg} \\
            CROSS_COMPILE=arm-none-eabi- \\
            -j\$(nproc)
    """
}
```

使用方式（在项目 Jenkinsfile 中）：

```groovy
@Library('embedded-ci-shared-lib') _

pipeline {
    agent { docker { image 'embedded-build:22.04' } }
    stages {
        stage('Build') {
            steps {
                embeddedBuild(board: params.BOARD, config: params.CONFIG)
            }
        }
    }
}
```

### 5.3 在 Jenkins 中注册 Shared Library

```
Manage Jenkins → Configure System → Global Pipeline Libraries

Name: embedded-ci-shared-lib
Default version: main
Retrieval method: Modern SCM → Git
Project Repository: git@gitlab.internal:ci/embedded-ci-shared-lib.git
```

---

## 6. ccache 配置与管理

### 6.1 ccache 目录规划

```bash
# 在 Agent 机器上创建 ccache 目录
sudo mkdir -p /cache/ccache
sudo chown -R jenkins:jenkins /cache/ccache

# 设置 ccache 容量（每个 Agent 建议 10-50GB）
ccache --set-config max_size=20G
ccache --set-config cache_dir=/cache/ccache
```

### 6.2 ccache 效果监控

```bash
# 查看缓存命中统计
ccache --show-stats

# 输出示例（关注 cache hit rate）：
# cache directory                     /cache/ccache
# primary config                      /cache/ccache/ccache.conf
# stats updated                       Tue Apr 21 10:00:00 2026
# cache hit (direct)                  1523
# cache hit (preprocessed)             342
# cache miss                           231
# cache hit rate                      88.36 %
# files in cache                      4821
# cache size                          8.2 GB / 20.0 GB
```

### 6.3 ccache 最佳实践

```makefile
# Makefile 中启用 ccache（在编译器前加 ccache）
CC  = ccache arm-none-eabi-gcc
CXX = ccache arm-none-eabi-g++
```

```bash
# 或通过 PATH 透明启用（Docker 镜像已配置）
export PATH=/usr/lib/ccache:$PATH
# /usr/lib/ccache/ 下有 arm-none-eabi-gcc 等符号链接，透明调用 ccache
```

---

## 7. 常见问题与解决

### 问题 1：工具链找不到，编译失败

**现象**：
```
arm-none-eabi-gcc: command not found
```

**原因**：Pipeline 中没有正确设置 `PATH`，或工具链目录挂载失败。

**解决**：
```groovy
// Jenkinsfile 中必须显式设置 PATH
environment {
    TOOLCHAIN = '/opt/toolchains/gcc-arm-none-eabi-10.3-2021.10'
}
stages {
    stage('Build') {
        steps {
            sh '''
                export PATH=${TOOLCHAIN}/bin:$PATH
                arm-none-eabi-gcc --version  // 先验证工具链
                make all ...
            '''
        }
    }
}

// Docker 启动参数需要挂载工具链目录
agent {
    docker {
        image 'embedded-build:22.04'
        args '-v /opt/toolchains:/opt/toolchains:ro'  // 关键：挂载工具链
    }
}
```

### 问题 2：构建结果不可重复（同一 commit 产出不同二进制）

**现象**：同一 commit 在不同时间构建，得到不同的 `firmware.bin`。

**常见原因**：

```bash
# 原因 1：代码中使用了 __DATE__ / __TIME__ 宏
grep -r "__DATE__\|__TIME__" src/  # 找出所有使用时间宏的地方
# 解决：替换为固定版本字符串或从构建参数传入

# 原因 2：工具链版本不一致
arm-none-eabi-gcc --version  # 在不同 Agent 上对比版本
# 解决：锁定 Docker 镜像版本，工具链版本写进 Docker 镜像

# 原因 3：Makefile 没有 clean
# 解决：构建前必须执行 make clean
```

### 问题 3：Jenkins workspace 磁盘占满

**现象**：Agent 磁盘使用率 100%，构建失败。

**解决**：
```groovy
// 方法 1：Pipeline 末尾清理 workspace
post {
    always {
        cleanWs()  // 每次构建后清理
    }
}

// 方法 2：Jenkins 全局配置磁盘使用阈值
// Manage Jenkins → Disk Usage → 设置阈值告警

// 方法 3：定期清理旧构建
options {
    buildDiscarder(logRotator(
        numToKeepStr: '30',        // 最多保留 30 次构建
        artifactNumToKeepStr: '10' // 制品只保留最近 10 次
    ))
}
```

### 问题 4：并行 Stage 导致 ccache 冲突

**现象**：并行构建时，ccache 命中率异常低，或出现文件锁错误。

**解决**：
```bash
# ccache 支持并发，但 cache_dir 必须一致
# 确认所有并行 stage 使用相同的 CCACHE_DIR

# 如果并行 stage 在不同容器中运行，挂载同一 ccache 目录
docker run -v /cache/ccache:/cache/ccache ...
```

### 问题 5：Pipeline 超时，不知道卡在哪

```groovy
// 为每个 Stage 单独设置超时（细粒度控制）
stage('Build') {
    options {
        timeout(time: 30, unit: 'MINUTES')
    }
    steps { ... }
}

stage('Unit Test') {
    options {
        timeout(time: 15, unit: 'MINUTES')
    }
    steps { ... }
}
```

---

## 8. 日志与性能监控

### 8.1 构建日志管理

```bash
# Jenkins 构建日志自动保存在：
/var/lib/jenkins/jobs/{job-name}/builds/{build-number}/log

# 关键日志信息提取（用于快速定位问题）
# 编译错误：
grep -n "error:" /var/lib/jenkins/jobs/firmware-build/builds/100/log

# 链接错误：
grep -n "undefined reference" /var/lib/jenkins/jobs/firmware-build/builds/100/log
```

### 8.2 Pipeline 执行时间监控

```groovy
// 在 Jenkinsfile 中记录各 Stage 耗时
stage('Build') {
    steps {
        script {
            def startTime = System.currentTimeMillis()
            sh 'make clean && make all BOARD=${BOARD} -j$(nproc)'
            def duration = (System.currentTimeMillis() - startTime) / 1000
            echo "Build took ${duration}s"
            // 可以将 duration 发送到监控系统
        }
    }
}
```

### 8.3 关键性能指标

| 指标 | 基准值 | 告警阈值 | 说明 |
|---|---|---|---|
| 完整构建时间 | < 15 分钟 | > 30 分钟 | 超时说明需要优化 |
| ccache 命中率 | > 80% | < 50% | 命中率低说明缓存失效 |
| 单元测试通过率 | 100% | < 95% | 有测试失败需要关注 |
| 制品上传成功率 | 100% | < 98% | 制品库连接问题 |
| 队列等待时间 | < 5 分钟 | > 15 分钟 | Agent 资源不足 |
