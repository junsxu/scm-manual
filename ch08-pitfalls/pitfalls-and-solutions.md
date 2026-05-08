# 常见坑与解决方案详解

> 基于嵌入式 CI/CD 工业实践整理的高频问题集，每个问题包含：现象描述、根因分析、解决方案、预防措施。

---

## 坑 1：Jenkins 变成"脚本垃圾场"

**现象**：
- 每个项目的 Jenkinsfile 格式不同，互相复制粘贴
- Pipeline 中夹杂大量临时 bash 脚本
- 某个环节改动，需要同时修改 10 个 Job
- 没人知道某段代码的原始意图

**根因**：缺乏架构意识，Pipeline 被当作"一次性脚本"而非"可维护代码"对待。

**解决方案**：

```groovy
// 1. 建立 Jenkins Shared Library
// 路径：embedded-ci-shared-lib/vars/embeddedBuild.groovy

def call(Map config = [:]) {
    def board       = config.board       ?: 'board_a'
    def buildConfig = config.buildConfig ?: 'release'
    def toolchain   = config.toolchain   ?: '/opt/toolchains/gcc-arm-none-eabi-10.3-2021.10'
    def jobs        = config.jobs        ?: Runtime.getRuntime().availableProcessors()

    sh """
        export PATH=${toolchain}/bin:\$PATH
        make clean
        make all \
            BOARD=${board} \
            CONFIG=${buildConfig} \
            CROSS_COMPILE=arm-none-eabi- \
            -j${jobs}
    """
}

// 2. 项目 Jenkinsfile 只保留业务配置，调用 Shared Library
@Library('embedded-ci-shared-lib') _

pipeline {
    agent { docker { image 'embedded-build:22.04-v1.1' } }
    stages {
        stage('Build') {
            steps {
                embeddedBuild(board: 'board_a', buildConfig: 'release')
            }
        }
    }
}
```

**预防措施**：
- 新 Job 必须从 Shared Library 模板创建，禁止从零手写
- 定期（每季度）Review 所有 Jenkinsfile，清理重复代码
- Pipeline 代码纳入代码评审（Jenkinsfile 改动需要 CR）

---

## 坑 2：构建依赖开发机的特定环境

**现象**：
- "在我机器上可以编，CI 报错"
- 某 Agent 装了某个库，另一个 Agent 没有
- Agent 升级后，某些 Job 突然失败

**根因**：构建环境未隔离，隐式依赖宿主机的软件包、环境变量、文件系统布局。

**诊断方法**：

```bash
# 在 Jenkins Pipeline 中打印环境信息（诊断用）
stage('Environment Dump') {
    steps {
        sh '''
            echo "=== OS ==="
            cat /etc/os-release
            echo "=== PATH ==="
            echo $PATH
            echo "=== Installed Packages ==="
            dpkg --list | grep -E "gcc|cmake|make"
            echo "=== Docker ==="
            docker --version || echo "Docker not available"
        '''
    }
}
```

**解决方案**：

```dockerfile
# 将所有构建依赖封装进 Docker 镜像
FROM ubuntu:22.04

# 锁定所有依赖版本
RUN apt-get update && apt-get install -y \
    gcc-arm-none-eabi=15:10.3-2021.07-4 \
    cmake=3.22.1-1ubuntu1.22.04.2 \
    ...
```

```groovy
// 所有构建必须在 Docker 容器中进行
agent {
    docker {
        image 'registry.internal/ci/embedded-build:22.04-v1.1'
        args '-v /opt/toolchains:/opt/toolchains:ro -v /cache/ccache:/cache/ccache'
    }
}
```

**预防措施**：
- Docker 镜像版本锁定，禁止使用 `:latest`
- 新增依赖必须修改 Dockerfile 并重新构建镜像（不允许手动在 Agent 上安装）

---

## 坑 3：测试依赖人工触发

**现象**：
- "等我有空再跑一下测试"
- 集成测试只在发布前才跑
- 某个 Bug 在代码合入 3 周后才被发现

**根因**：测试没有接入自动化触发链，CI 的"C"（Continuous）徒有虚名。

**解决方案**：

```groovy
// 在 Jenkinsfile 中为不同分支/事件设置不同触发
pipeline {
    triggers {
        // 每日凌晨 2 点触发完整测试（不依赖人工）
        cron('0 2 * * *')
        // merge 后立即触发
        gitlab(triggerOnMergeRequest: true, branchFilterType: 'All')
    }
    stages {
        stage('Unit Test') {
            // 每次 commit 必跑
            steps { sh 'make test' }
        }
        stage('Integration Test') {
            when {
                anyOf {
                    branch 'develop'
                    triggeredBy 'TimerTrigger'  // cron 触发
                }
            }
            steps { sh 'bash scripts/run_qemu_integration_test.sh' }
        }
        stage('HIL Test') {
            when {
                anyOf {
                    branch 'main'
                    triggeredBy 'TimerTrigger'
                }
            }
            steps { sh 'python3 scripts/hil_serial_test.py /dev/ttyUSB0' }
        }
    }
}
```

**预防措施**：
- 制度层面：UT 失败不允许合入（Gerrit Verified 门禁）
- 技术层面：webhook 配置自动触发，禁用手动触发为唯一触发方式

---

## 坑 4：版本不可追溯

**现象**：
- "这个固件是哪个版本？"—— 没人知道
- 客户反馈的 Bug，无法确定是哪次提交引入的
- 制品库里有多个 firmware.bin，不知道用哪个

**根因**：制品命名不规范，未绑定 commit hash 和时间戳。

**解决方案**：

```bash
# 版本号生成脚本（纳入构建流程）
GIT_HASH=$(git rev-parse --short HEAD)
BUILD_DATE=$(date +%Y%m%d)
VERSION="router-v${SEMANTIC_VERSION}-${GIT_HASH}-${BUILD_DATE}"

# 制品命名
cp build/firmware.bin dist/firmware-${VERSION}.bin

# 同时生成版本元数据文件
cat > dist/version.json << EOF
{
    "version": "${VERSION}",
    "semantic_version": "${SEMANTIC_VERSION}",
    "git_hash": "${GIT_HASH}",
    "git_branch": "${GIT_BRANCH}",
    "build_date": "${BUILD_DATE}",
    "build_number": "${BUILD_NUMBER}",
    "jenkins_url": "${BUILD_URL}"
}
EOF
```

```c
// 在固件中内嵌版本信息（便于运行时查询）
// 通过 Makefile 传入
const char* FIRMWARE_VERSION = VERSION_STRING;  // "router-v1.2.3-abc1234-20260421"
const char* GIT_COMMIT_HASH  = GIT_HASH_STRING; // "abc1234"
```

**预防措施**：
- 制品库目录结构按 `product/branch/commit-short/` 组织
- 所有制品上传时必须包含对应的 `version.json`

---

## 坑 5：Pipeline 越来越慢

**现象**：
- 最初构建 5 分钟，3 个月后变成 40 分钟
- 开发者不愿意等 CI 结果，开始绕过
- Agent 大量时间浪费在重复编译相同的文件

**根因**：
1. 没有编译缓存（每次 full build）
2. 串行执行可以并行的 Stage
3. 没有早期失败（耗时测试在最前面）

**解决方案**：

```groovy
// 1. 合理安排 Stage 顺序（快速失败优先）
stages {
    stage('Quick Sanity Check') {  // 最快的验证放最前面
        steps { sh 'python3 scripts/check_config.py' }  // 2秒
    }
    stage('Build') {               // 主要构建（有 ccache 加速）
        steps { sh 'make all ...' }
    }
    stage('Parallel Verify') {     // 可并行的任务并行跑
        parallel {
            stage('Unit Test')     { steps { sh 'make test' } }
            stage('Static Analysis') { steps { sh 'cppcheck ...' } }
        }
    }
    stage('Integration Test') {    // 最慢的放最后（有条件才跑）
        when { branch 'develop' }
        steps { sh 'bash scripts/run_qemu_test.sh' }
    }
}
```

```bash
# 2. 配置 ccache（可将重复编译加速 3-10 倍）
export CCACHE_DIR=/cache/ccache
export CCACHE_MAXSIZE=20G
export CCACHE_COMPRESS=1

# 使用 ccache 透明包装器
export PATH=/usr/lib/ccache:$PATH

# 监控 ccache 命中率（定期检查，确保缓存有效）
ccache --show-stats | grep "cache hit rate"
```

**预防措施**：
- 构建时间写入 CI 报告，每次超过基准的 20% 自动告警
- 每季度 Review Pipeline 结构，优化慢速 Stage

---

## 其他高频坑

### 坑 6：Jenkinsfile 中硬编码服务器地址

```groovy
// 错误：直接硬编码
def nexusUrl = "http://192.168.1.100:8081/repository/firmware"

// 正确：通过 Jenkins 全局配置或环境变量传入
environment {
    ARTIFACT_REPO = credentials('nexus-url')  // 从 Jenkins Credentials 读取
}
// 或在 Jenkins 全局配置中设置环境变量
```

### 坑 7：HIL 测试后没有确保硬件恢复状态

```groovy
// 错误：测试失败后，板卡停留在异常状态
stage('HIL Test') {
    steps {
        sh 'python3 scripts/hil_test.py'
    }
    // 如果测试失败，板卡可能在异常状态，下次测试必然失败
}

// 正确：无论成功失败，都确保板卡恢复到已知状态
stage('HIL Test') {
    steps {
        sh 'python3 scripts/hil_test.py'
    }
    post {
        always {
            // 测试结束后，确保板卡上电处于正常状态
            sh 'python3 scripts/power_control.py on RELAY1 || true'
            sh 'sleep 2'
        }
    }
}
```

### 坑 8：没有 Pipeline 级别超时

```groovy
// 错误：没有超时，Jenkins 可能等待数小时
pipeline {
    stages {
        stage('HIL Test') {
            steps { sh 'python3 scripts/hil_test.py' }  // 如果卡死，会永久等待
        }
    }
}

// 正确：多层超时保护
pipeline {
    options {
        timeout(time: 60, unit: 'MINUTES')  // 整体超时
    }
    stages {
        stage('HIL Test') {
            options {
                timeout(time: 30, unit: 'MINUTES')  // Stage 超时
            }
            steps { sh 'python3 scripts/hil_test.py' }
        }
    }
}
```

---

## 快速自检清单

对照以下清单，评估当前 CI 体系的健康度：

```
工具链标准化：
□ 工具链版本锁定在配置文件中（toolchains/versions.yaml）
□ CI 使用 Docker 容器，不依赖 Agent 宿主机环境
□ 同一 commit 两次构建产出相同 SHA256（可重复性已验证）

Pipeline 质量：
□ 使用 Jenkins Shared Library（非每个项目手写 Jenkinsfile）
□ Pipeline 中没有超过 20 行的内联 bash 脚本
□ 所有 Stage 有超时设置

测试自动化：
□ 单元测试是 merge 门禁（不通过不能合入）
□ 测试由 webhook 自动触发（不依赖人工）
□ 测试结果上报到 Jenkins（JUnit XML）

制品管理：
□ 制品命名包含 commit hash
□ 制品上传到独立制品库（非 Jenkins workspace）
□ 所有制品有 SHA256 校验文件

性能：
□ ccache 命中率 > 70%
□ 构建时间有基准值，超过告警
□ 并行构建已启用（可以并行的 Stage 并行执行）
```
