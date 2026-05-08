# 工程化关键规范详解

> 涵盖可重复构建实现、Docker 镜像管理、Repo 结构设计、配置管理规范与常见问题。

---

## 1. Build 可复现（Reproducible Build）

### 1.1 什么是可重复构建

**目标**：对同一个 Git commit，在任何机器、任何时间执行构建，产出**字节级一致**的固件 binary。

**验证方法**：
```bash
# 两次构建同一 commit
git checkout abc1234
make clean && make all BOARD=board_a CONFIG=release
sha256sum build/firmware.bin > /tmp/build1.sha256

make clean && make all BOARD=board_a CONFIG=release
sha256sum build/firmware.bin > /tmp/build2.sha256

# 对比（应该完全一致）
diff /tmp/build1.sha256 /tmp/build2.sha256
echo "Return code: $? (0=consistent, 1=different)"
```

### 1.2 影响可重复性的常见因素

| 因素 | 问题描述 | 解决方案 |
|---|---|---|
| 时间宏 | `__DATE__`/`__TIME__` 每次不同 | 替换为构建参数传入的固定字符串 |
| 构建路径 | debug 符号包含绝对路径 | 使用 `-ffile-prefix-map` 规范化路径 |
| 工具链版本 | 不同机器工具链版本不一致 | 锁定版本，Docker 化 |
| 环境变量 | `MAKEFLAGS` 等影响构建 | CI 中显式设置所有关键环境变量 |
| 并行顺序 | `make -j` 导致链接顺序不定 | 检查 Makefile，确保链接顺序确定 |
| 第三方库 | 外部库版本不固定 | 使用 Git submodule 或固定版本包 |

### 1.3 时间宏替换方案

```c
// 错误做法：使用编译时时间宏
static const char* BUILD_TIME = __DATE__ " " __TIME__;

// 正确做法：从构建系统传入
// Makefile 中定义（固定为 commit 时间，而非编译时间）
BUILD_TIMESTAMP := $(shell git log -1 --format=%ct HEAD)

CFLAGS += -DBUILD_TIMESTAMP=$(BUILD_TIMESTAMP)
CFLAGS += -DBUILD_VERSION=\"$(VERSION)\"

// 代码中使用：
static const uint32_t BUILD_TIMESTAMP = BUILD_TIMESTAMP;
static const char*    BUILD_VERSION   = BUILD_VERSION;
```

### 1.4 构建路径规范化

```makefile
# 消除调试符号中的绝对路径差异
CFLAGS += -ffile-prefix-map=$(PWD)=.
CFLAGS += -ffile-prefix-map=$(HOME)=~

# 或者更激进：将所有路径映射为相对路径
CFLAGS += -fdebug-prefix-map=/var/lib/jenkins/workspace/=src/
```

### 1.5 工具链版本声明文件

```yaml
# toolchain/versions.yaml（纳入 Git 版本控制）
toolchains:
  arm-none-eabi:
    version: "10.3-2021.10"
    sha256: "8c5b8de344e23cd035ca3b1bc1756c7de0b00dbc0e38cf5e3b6dde0b72f9a636"
    download_url: "https://developer.arm.com/-/media/Files/downloads/gnu-rm/10.3-2021.10/gcc-arm-none-eabi-10.3-2021.10-x86_64-linux.tar.bz2"
    install_path: "/opt/toolchains/gcc-arm-none-eabi-10.3-2021.10"

  aarch64-linux-gnu:
    version: "12.3"
    sha256: "..."
    install_path: "/opt/toolchains/aarch64-linux-gnu-12.3"
```

```bash
#!/bin/bash
# toolchain/install.sh（CI 初始化时调用，验证工具链版本）

VERSIONS_FILE="$(dirname $0)/versions.yaml"

check_toolchain() {
    local name=$1
    local install_path=$2

    if [ ! -f "${install_path}/bin/${name}-gcc" ]; then
        echo "ERROR: Toolchain not found at ${install_path}"
        exit 1
    fi

    local version=$("${install_path}/bin/${name}-gcc" --version | head -1)
    echo "Toolchain OK: ${version}"
}

check_toolchain "arm-none-eabi" "/opt/toolchains/gcc-arm-none-eabi-10.3-2021.10"
check_toolchain "aarch64-linux-gnu" "/opt/toolchains/aarch64-linux-gnu-12.3"
```

---

## 2. 环境标准化（Docker 化）

### 2.1 Docker 镜像设计原则

1. **基础镜像版本固定**：`ubuntu:22.04`，禁止 `ubuntu:latest`
2. **软件包版本固定**：使用 `apt-get install package=version`
3. **多阶段构建**：减小最终镜像体积
4. **非 root 用户**：安全最佳实践
5. **工具链以挂载方式提供**：工具链不打进镜像（体积大，更新频繁）

### 2.2 生产级 Dockerfile

```dockerfile
# embedded-build/Dockerfile
FROM ubuntu:22.04 AS base

ARG DEBIAN_FRONTEND=noninteractive
ARG TARGETARCH=amd64

# 固定 apt 包版本（生产环境务必锁版本）
RUN apt-get update && apt-get install -y \
    # 交叉编译工具链（通用版，特定版本通过挂载提供）
    gcc-arm-none-eabi=15:10.3-2021.07-4 \
    gcc-aarch64-linux-gnu=4:11.2.0-1ubuntu1 \
    # 构建工具
    cmake=3.22.1-1ubuntu1.22.04.2 \
    ninja-build=1.10.1-1 \
    make=4.3-4.1build1 \
    # 编译缓存
    ccache=4.5.1-1 \
    # 代码质量
    cppcheck=2.7-1 \
    # 测试框架依赖
    ruby=1:3.0~exp1 \
    ruby-dev=1:3.0~exp1 \
    # 实用工具
    git=1:2.34.1-1ubuntu1.11 \
    curl=7.81.0-1ubuntu1.18 \
    wget=1.21.2-2ubuntu1 \
    python3=3.10.6-1~22.04 \
    python3-pip=22.0.2+dfsg-1ubuntu0.4 \
    file=1:5.41-3ubuntu0.1 \
    && rm -rf /var/lib/apt/lists/*

# Python 工具（锁版本）
RUN pip3 install --no-cache-dir \
    pyserial==3.5 \
    gcovr==6.0

# ccache 配置
ENV CCACHE_DIR=/cache/ccache
ENV CCACHE_MAXSIZE=20G
ENV CCACHE_COMPRESS=1

# 创建透明 ccache 包装器
RUN ln -sf /usr/bin/ccache /usr/local/bin/arm-none-eabi-gcc && \
    ln -sf /usr/bin/ccache /usr/local/bin/arm-none-eabi-g++ && \
    ln -sf /usr/bin/ccache /usr/local/bin/aarch64-linux-gnu-gcc && \
    ln -sf /usr/bin/ccache /usr/local/bin/aarch64-linux-gnu-g++

# 非 root 用户
RUN useradd -m -u 1000 -s /bin/bash builder
USER builder

WORKDIR /workspace

# 版本元数据（便于调试）
LABEL maintainer="ci-team@internal.com"
LABEL version="22.04-v1.3"
LABEL description="Embedded CI Build Environment"
```

### 2.3 镜像构建与发布

```bash
#!/bin/bash
# scripts/build-docker-image.sh

IMAGE_NAME="registry.internal/ci/embedded-build"
IMAGE_TAG="22.04-v1.3"

# 构建
docker build \
    --no-cache \
    -t "${IMAGE_NAME}:${IMAGE_TAG}" \
    -t "${IMAGE_NAME}:latest" \
    ./embedded-build/

# 验证
docker run --rm "${IMAGE_NAME}:${IMAGE_TAG}" arm-none-eabi-gcc --version
docker run --rm "${IMAGE_NAME}:${IMAGE_TAG}" cmake --version

# 推送到内部 Registry
docker push "${IMAGE_NAME}:${IMAGE_TAG}"
docker push "${IMAGE_NAME}:latest"

echo "Image published: ${IMAGE_NAME}:${IMAGE_TAG}"
```

### 2.4 内部 Docker Registry 部署

```bash
# 部署简单的私有 Docker Registry
docker run -d \
    --name registry \
    --restart always \
    -p 5000:5000 \
    -v /data/registry:/var/lib/registry \
    registry:2.8

# 配置 Jenkins Agent 使用内部 Registry（不验证 TLS，仅内网）
cat > /etc/docker/daemon.json << 'EOF'
{
    "insecure-registries": ["registry.internal:5000"],
    "log-driver": "json-file",
    "log-opts": {
        "max-size": "100m",
        "max-file": "3"
    }
}
EOF

sudo systemctl restart docker
```

---

## 3. 配置管理（SCM 真正核心）

### 3.1 四类受控对象

| 类型 | 示例 | 管理方式 | 变更审批 |
|---|---|---|---|
| 代码 | driver / app / bsp | Git 主仓库 | Gerrit CR + Jenkins CI |
| 配置 | board_a.conf, linker.ld | Git 主仓库 configs/ | 同上 |
| 工具链 | gcc-arm-none-eabi 版本声明 | Git 主仓库 toolchains/ | 变更需额外评审 |
| 依赖 | RTOS / 第三方库 | Git submodule 或 Nexus | submodule 更新需 CR |

### 3.2 推荐 Repo 目录结构

```
firmware-project/
├── src/                    ← 业务代码
│   ├── drivers/
│   │   ├── uart/
│   │   ├── gpio/
│   │   └── i2c/
│   ├── app/
│   │   ├── main.c
│   │   └── app_tasks.c
│   └── bsp/               ← Board Support Package
│       ├── board_a/
│       └── board_b/
├── configs/               ← 板卡配置（全部纳入 Git）
│   ├── board_a.conf
│   ├── board_b.conf
│   └── linker/
│       ├── board_a.ld
│       └── board_b.ld
├── toolchains/            ← 工具链版本声明
│   ├── versions.yaml      ← 工具链版本锁定（详见 1.5 节）
│   └── install.sh         ← 工具链验证脚本
├── scripts/               ← 构建/测试/发布脚本
│   ├── build.sh
│   ├── flash.sh
│   ├── run_tests.sh
│   └── publish.sh
├── test/                  ← 测试代码
│   ├── unit/
│   └── integration/
├── third_party/           ← 第三方依赖（submodule）
│   ├── freertos/          ← git submodule
│   └── unity/             ← git submodule
├── docker/                ← 构建环境 Dockerfile
│   └── Dockerfile
├── Jenkinsfile            ← CI Pipeline 定义
├── CMakeLists.txt         ← 构建系统入口
└── README.md
```

### 3.3 Git Submodule 管理规范

```bash
# 添加第三方依赖
git submodule add https://github.com/FreeRTOS/FreeRTOS.git third_party/freertos
git submodule add https://github.com/ThrowTheSwitch/Unity.git third_party/unity

# 锁定到特定版本（必须！禁止指向 HEAD）
cd third_party/freertos
git checkout V10.6.1
cd ../..
git add third_party/freertos
git commit -m "Lock FreeRTOS to V10.6.1"

# CI 中拉取所有 submodule
git submodule update --init --recursive

# Jenkinsfile 中
stage('Checkout') {
    steps {
        checkout scm
        sh 'git submodule update --init --recursive'
    }
}
```

### 3.4 .gitignore 规范

```gitignore
# build/
build/
build_*/
dist/

# 工具链二进制（不提交到 Git，只提交版本声明文件）
toolchains/**/*.tar.gz
toolchains/**/bin/

# IDE 文件
.vscode/
.idea/
*.suo
*.user

# ccache（不提交）
.ccache/

# OS 文件
.DS_Store
Thumbs.db

# 测试结果（CI 负责保存，不提交代码）
test/results/

# 允许提交：
# !toolchains/versions.yaml
# !toolchains/install.sh
# !configs/*.conf
# !scripts/*.sh
```

---

## 4. 常见问题与解决

### 问题 1：同一 commit 不同 Agent 构建结果不同

**排查清单**：

```bash
# 1. 确认工具链版本一致
arm-none-eabi-gcc --version  # 在不同 Agent 上执行对比

# 2. 确认 Docker 镜像版本一致
docker images registry.internal/ci/embedded-build  # 对比 IMAGE ID

# 3. 搜索代码中是否有时间宏
grep -r "__DATE__\|__TIME__" src/

# 4. 对比两次构建的详细日志（关注 CFLAGS）
diff build1.log build2.log | head -50
```

### 问题 2：Docker 镜像更新后工具链不可用

**原因**：新 Docker 镜像切换了工具链版本，但旧版制品无法复现。

**解决方案**：
- Docker 镜像实行版本标签管理（`22.04-v1.3`，不依赖 `latest`）
- Jenkinsfile 中锁定 Docker 镜像版本标签
- 旧镜像在制品库中保留 1 年以上

```groovy
// Jenkinsfile 中锁定镜像版本（禁止使用 :latest）
agent {
    docker {
        image 'registry.internal/ci/embedded-build:22.04-v1.3'  // 锁定版本
    }
}
```

### 问题 3：Git Submodule 更新导致构建失败

```bash
# 回滚 submodule 到上一个已知工作版本
cd third_party/freertos
git log --oneline -5  # 查看历史
git checkout <previous-good-commit>
cd ../..
git add third_party/freertos
git commit -m "Revert FreeRTOS submodule to known good version"
```

---

## 5. 日志与监控

### 5.1 构建环境一致性检查脚本

```bash
#!/bin/bash
# scripts/check_build_env.sh
# 在每次构建前运行，记录环境快照

echo "=== Build Environment Snapshot ==="
echo "Date: $(date -u +%Y-%m-%dT%H:%M:%SZ)"
echo "Host: $(hostname)"
echo "Docker Image: ${DOCKER_IMAGE:-not_in_docker}"
echo ""

echo "--- Toolchain Versions ---"
arm-none-eabi-gcc --version | head -1
cmake --version | head -1
make --version | head -1
ccache --version | head -1
echo ""

echo "--- Git Status ---"
git log -1 --format="%H %s"
git submodule status
echo ""

echo "--- ccache Stats ---"
ccache --show-stats | grep -E "hit|miss|size"
echo "=================================="
```

在 Jenkinsfile 中调用：

```groovy
stage('Environment Check') {
    steps {
        sh 'bash scripts/check_build_env.sh | tee build-env-snapshot.txt'
        archiveArtifacts artifacts: 'build-env-snapshot.txt'
    }
}
```
