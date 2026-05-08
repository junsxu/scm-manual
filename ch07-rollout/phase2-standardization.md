# Phase 2：标准化（2-4 周）

> **目标**：引入 UT、标准化 Build 脚本、制品管理、Docker 化构建环境。
>
> **验收标准**：任意新成员 clone 后可在 CI 环境**复现**构建结果。

---

## 概述

Phase 2 将 Phase 1 的"能跑"升级为"规范运转"。

**本阶段四项关键工作**：
1. **单元测试接入 CI**（设为 merge 门禁）
2. **构建脚本标准化**（无状态、参数化）
3. **制品管理**（版本号 + 存储 + SHA256）
4. **Docker 化**（构建环境完全容器化）

---

## 1. 软硬件准备

### 1.1 新增组件

| 组件 | 用途 | 安装在 |
|---|---|---|
| Docker Engine | 容器化构建环境 | Jenkins Agent |
| Nexus Repository（或 GitLab Package Registry） | 制品存储 | 新服务器或现有服务器 |
| ccache | 编译缓存加速 | Docker 镜像内 + Agent 挂载目录 |
| Unity + CMock | C 语言单元测试框架 | Docker 镜像内（Ruby 依赖） |
| Python 3 + gcovr | 覆盖率报告 | Docker 镜像内 |

### 1.2 存储扩充

| 位置 | 新增需求 | 用途 |
|---|---|---|
| Jenkins Agent | 50 GB SSD | ccache 目录 (`/cache/ccache`) |
| Nexus 服务器（或复用现有） | 500 GB HDD | 制品存储（firmware binary + log） |

---

## 2. 构建环境 Docker 化

### 2.1 构建 Dockerfile（详见第 6 章）

```bash
# 在代码仓库中创建 Docker 相关目录
mkdir -p docker/embedded-build
```

```dockerfile
# docker/embedded-build/Dockerfile
FROM ubuntu:22.04

ARG DEBIAN_FRONTEND=noninteractive

RUN apt-get update && apt-get install -y \
    gcc-arm-none-eabi \
    gcc-aarch64-linux-gnu \
    cmake \
    ninja-build \
    make \
    ccache \
    cppcheck \
    git \
    curl \
    wget \
    python3 \
    python3-pip \
    ruby \
    ruby-dev \
    && rm -rf /var/lib/apt/lists/*

RUN pip3 install --no-cache-dir gcovr==6.0 pyserial==3.5

ENV CCACHE_DIR=/cache/ccache
ENV CCACHE_MAXSIZE=20G

RUN useradd -m -u 1000 -s /bin/bash builder
USER builder
WORKDIR /workspace
```

```bash
# 构建并推送镜像
docker build -t registry.internal/ci/embedded-build:22.04-v1.0 \
    docker/embedded-build/

docker push registry.internal/ci/embedded-build:22.04-v1.0
```

### 2.2 更新 Jenkinsfile 使用 Docker

```groovy
// Jenkinsfile（Phase 2 版本）
pipeline {
    agent {
        docker {
            image 'registry.internal/ci/embedded-build:22.04-v1.0'
            args  '-v /opt/toolchains:/opt/toolchains:ro \
                   -v /cache/ccache:/cache/ccache'
        }
    }
    // ...
}
```

---

## 3. 构建脚本标准化

### 3.1 改造 Makefile（无状态构建）

**Phase 1 可能存在的问题**：

```makefile
# 错误写法：依赖增量构建状态
all:
    $(CC) $(CFLAGS) src/*.c -o build/firmware.elf
```

**Phase 2 标准写法**：

```makefile
# Makefile（标准化版本）

# 必须参数（CI 调用时传入，本地开发有默认值）
BOARD   ?= board_a
CONFIG  ?= release
CROSS_COMPILE ?= arm-none-eabi-

CC  = $(CROSS_COMPILE)gcc
CXX = $(CROSS_COMPILE)g++
OBJCOPY = $(CROSS_COMPILE)objcopy

# 配置文件加载
include configs/$(BOARD).conf

# 构建输出目录（按板卡和配置隔离）
BUILD_DIR = build/$(BOARD)/$(CONFIG)

# 版本信息（从环境变量获取，不使用 __DATE__/__TIME__）
VERSION   ?= 0.0.0-dev
GIT_HASH  ?= $(shell git rev-parse --short HEAD 2>/dev/null || echo "unknown")
BUILD_TS  ?= $(shell git log -1 --format=%ct HEAD 2>/dev/null || echo "0")

CFLAGS = -mcpu=cortex-m4 -mthumb
CFLAGS += -DBOARD=$(BOARD)
CFLAGS += -DVERSION=\"$(VERSION)\"
CFLAGS += -DGIT_HASH=\"$(GIT_HASH)\"
CFLAGS += -DBUILD_TIMESTAMP=$(BUILD_TS)

ifeq ($(CONFIG),release)
    CFLAGS += -O2 -DNDEBUG
else ifeq ($(CONFIG),debug)
    CFLAGS += -O0 -g3 -DDEBUG
endif

SRCS = $(wildcard src/**/*.c src/*.c)
OBJS = $(SRCS:src/%.c=$(BUILD_DIR)/%.o)

# 主目标
.PHONY: all clean test

all: $(BUILD_DIR)/firmware.bin

# 必须先 clean（在 CI 中通过 clean target 保证无状态）
$(BUILD_DIR)/firmware.bin: $(BUILD_DIR)/firmware.elf
    $(OBJCOPY) -O binary $< $@
    @echo "=== Build complete: $@ ==="
    @ls -la $@

$(BUILD_DIR)/firmware.elf: $(OBJS)
    @mkdir -p $(dir $@)
    $(CC) $(CFLAGS) $^ -T configs/linker/$(BOARD).ld -o $@
    $(CROSS_COMPILE)nm $@ | sort > $(BUILD_DIR)/symbols.map

$(BUILD_DIR)/%.o: src/%.c
    @mkdir -p $(dir $@)
    $(CC) $(CFLAGS) -c $< -o $@

clean:
    rm -rf build/

# 单元测试
test: clean_test
    cmake -B build_test -DCMAKE_BUILD_TYPE=Debug -DBUILD_TESTS=ON
    cmake --build build_test -j$(nproc)
    cd build_test && ctest --output-on-failure --output-junit ../test/results/results.xml

clean_test:
    rm -rf build_test/
```

### 3.2 CI 标准调用方式

```bash
# CI 中的标准调用（无状态、参数化、可重复）
make clean
make all \
    BOARD=board_a \
    CONFIG=release \
    CROSS_COMPILE=arm-none-eabi- \
    VERSION=1.2.3 \
    GIT_HASH=$(git rev-parse --short HEAD) \
    -j$(nproc)
```

---

## 4. 单元测试接入 CI

### 4.1 Unity 测试框架集成

```bash
# 添加 Unity 作为 Git Submodule
git submodule add https://github.com/ThrowTheSwitch/Unity.git third_party/unity
cd third_party/unity && git checkout v2.5.2 && cd ../..

git submodule add https://github.com/ThrowTheSwitch/CMock.git third_party/cmock
cd third_party/cmock && git checkout v2.5.3 && cd ../..

git add .gitmodules third_party/
git commit -m "Add Unity and CMock as submodules"
```

### 4.2 Jenkinsfile 加入 UT Stage

```groovy
pipeline {
    agent {
        docker {
            image 'registry.internal/ci/embedded-build:22.04-v1.0'
            args  '-v /opt/toolchains:/opt/toolchains:ro \
                   -v /cache/ccache:/cache/ccache'
        }
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
                sh 'git submodule update --init --recursive'
                script {
                    env.GIT_COMMIT_SHORT = sh(
                        script: 'git rev-parse --short HEAD',
                        returnStdout: true
                    ).trim()
                    env.BUILD_VERSION = "v${BUILD_NUMBER}-${env.GIT_COMMIT_SHORT}"
                }
            }
        }

        stage('Build') {
            steps {
                sh '''
                    export PATH=/opt/toolchains/gcc-arm-none-eabi-10.3-2021.10/bin:$PATH
                    make clean
                    make all \
                        BOARD=${BOARD:-board_a} \
                        CONFIG=${CONFIG:-release} \
                        CROSS_COMPILE=arm-none-eabi- \
                        GIT_HASH=${GIT_COMMIT_SHORT} \
                        -j$(nproc)
                '''
            }
        }

        stage('Unit Test') {
            steps {
                sh '''
                    mkdir -p test/results
                    make test
                '''
            }
            post {
                always {
                    junit 'test/results/*.xml'
                }
            }
        }

        stage('Package') {
            steps {
                sh '''
                    mkdir -p dist
                    cp build/board_a/release/firmware.bin \
                       dist/firmware-${BUILD_VERSION}.bin
                    cp build/board_a/release/symbols.map \
                       dist/firmware-${BUILD_VERSION}.map
                    sha256sum dist/firmware-${BUILD_VERSION}.bin \
                       > dist/firmware-${BUILD_VERSION}.bin.sha256
                '''
            }
        }
    }

    post {
        success {
            archiveArtifacts artifacts: 'dist/**', fingerprint: true
            emailext(
                subject: "[CI OK] ${JOB_NAME} #${BUILD_NUMBER} - ${GIT_COMMIT_SHORT}",
                body: "构建成功！\n版本：${BUILD_VERSION}\n详情：${BUILD_URL}",
                to: "${GIT_AUTHOR_EMAIL}"
            )
        }
        failure {
            emailext(
                subject: "[CI FAIL] ${JOB_NAME} #${BUILD_NUMBER} - ${GIT_COMMIT_SHORT}",
                body: "构建失败！\n版本：${BUILD_VERSION}\n日志：${BUILD_URL}console",
                to: "${GIT_AUTHOR_EMAIL}"
            )
        }
        always {
            sh 'ccache --show-stats || true'
            cleanWs()
        }
    }
}
```

---

## 5. 制品管理配置

### 5.1 GitLab Package Registry（小团队快速方案）

```bash
# 使用 GitLab 自带的 Generic Package Registry
# 无需额外部署，推荐 < 10 人团队使用

# 上传制品到 GitLab Package Registry
GITLAB_URL="http://gitlab-server"
PROJECT_ID="1"  # GitLab 项目 ID
VERSION="${BUILD_VERSION}"
TOKEN="${GITLAB_API_TOKEN}"

curl --header "PRIVATE-TOKEN: ${TOKEN}" \
     --upload-file dist/firmware-${VERSION}.bin \
     "${GITLAB_URL}/api/v4/projects/${PROJECT_ID}/packages/generic/firmware/${VERSION}/firmware-${VERSION}.bin"

# 下载
curl --header "PRIVATE-TOKEN: ${TOKEN}" \
     -O "${GITLAB_URL}/api/v4/projects/${PROJECT_ID}/packages/generic/firmware/${VERSION}/firmware-${VERSION}.bin"
```

### 5.2 Nexus Repository（中等团队方案）

详见第 5 章 [artifact-management.md](../ch05-artifact/artifact-management.md) 的 Nexus 部署配置。

---

## 6. 设置 UT 为 Merge 门禁

### 6.1 在 Gerrit 中设置 Verified 标签

```
Gerrit CR 流程：
  开发者提交 → Jenkins 自动跑构建 + UT
  UT 通过 → Jenkins 打 Verified +1
  UT 失败 → Jenkins 打 Verified -1，无法 Submit（merge）
```

```groovy
// Jenkinsfile 中添加 Gerrit Verified 标签（需要 Gerrit Trigger 插件）
post {
    success {
        gerritReview(
            labels: ['Verified': 1],
            message: "构建成功 - ${BUILD_URL}"
        )
    }
    failure {
        gerritReview(
            labels: ['Verified': -1],
            message: "构建失败 - 请查看 ${BUILD_URL}console"
        )
    }
}
```

---

## 7. Phase 2 验收检查清单

```
□ Docker 镜像已构建并推送到内部 Registry
□ Jenkins Pipeline 使用 Docker Agent（不再直接跑在 Host 上）
□ 工具链通过目录挂载提供（不打进 Docker 镜像）
□ make clean && make all BOARD=xxx CONFIG=xxx 可以正常工作
□ 单元测试可以通过 make test 运行
□ Jenkins 可以解析 JUnit XML 并显示测试报告
□ 制品已上传到制品库（带版本号和 SHA256）
□ 构建失败时开发者收到邮件通知
□ 同一 commit 两次构建产出相同 SHA256 的 binary（可重复性验证）
□ 新成员按照文档可以在 15 分钟内理解 CI 流程
```

---

## 8. 常见问题与解决

### 问题 1：Docker 容器中工具链挂载后权限问题

```bash
# 错误信息
# permission denied: /opt/toolchains/gcc-arm-none-eabi-10.3-2021.10/bin/arm-none-eabi-gcc

# 原因：容器内 builder 用户（uid=1000）对挂载目录没有执行权限

# 解决：确保 Host 上工具链目录的权限正确
ls -la /opt/toolchains/
# 如果权限是 700 且属于 root，需要调整
sudo chmod -R 755 /opt/toolchains/
sudo chown -R root:root /opt/toolchains/

# 或者在 Docker args 中以 root 运行（非生产环境可接受）
agent {
    docker {
        image 'embedded-build:22.04-v1.0'
        args '-u root -v /opt/toolchains:/opt/toolchains:ro ...'
    }
}
```

### 问题 2：ccache 命中率低（第一次构建后仍然 100% miss）

```bash
# 检查 ccache 目录是否正确挂载
docker run --rm -v /cache/ccache:/cache/ccache embedded-build:22.04-v1.0 \
    ccache --show-stats

# 检查 CCACHE_DIR 是否正确设置
docker run --rm embedded-build:22.04-v1.0 env | grep CCACHE

# 确认 ccache 包装器生效
which arm-none-eabi-gcc
ls -la $(which arm-none-eabi-gcc)
# 应该显示 -> /usr/bin/ccache
```

### 问题 3：UT 在 Docker 容器中编译失败（找不到目标架构头文件）

```bash
# 原因：UT 单元测试在 x86 上运行，不需要交叉编译工具链
# 但代码中包含了 MCU 相关头文件

# 解决：UT 使用 Host GCC 编译（非交叉编译），硬件层通过 Mock 隔离
# 在 Makefile 中区分：

# 应用构建（交叉编译）
CC_HOST  = arm-none-eabi-gcc
CC_TEST  = gcc  # UT 使用 Host GCC

# CMakeLists.txt 中
if(BUILD_TESTS)
    # 强制使用 Host 编译器（不使用交叉编译器）
    set(CMAKE_C_COMPILER gcc)
    set(CMAKE_CXX_COMPILER g++)
endif()
```

---

## 9. 日志与监控

### 9.1 Phase 2 新增监控指标

| 指标 | 目标值 | 告警阈值 |
|---|---|---|
| 单元测试通过率 | 100% | < 100%（任何失败立即告警） |
| ccache 命中率 | > 70% | < 50% |
| 构建时间（含 UT） | < 15 分钟 | > 20 分钟 |
| 制品上传成功率 | 100% | < 98% |
| Docker 镜像拉取时间 | < 2 分钟 | > 5 分钟（考虑本地 Registry） |

### 9.2 ccache 统计自动上报

```groovy
// 在 Pipeline post 段记录 ccache 统计
post {
    always {
        script {
            def ccacheStats = sh(
                script: 'ccache --show-stats 2>/dev/null || echo "ccache not available"',
                returnStdout: true
            ).trim()
            echo "=== ccache Stats ===\n${ccacheStats}"
            // 可以将 hit rate 写入 Jenkins 自定义属性，用于趋势图
        }
    }
}
```
