# Pipeline 拆分与 Artifact 流转详解

---

## 1. Pipeline 拆分原则

### 1.1 单职责原则

每个 Jenkins Job 只做一件事：

| Job 名称 | 职责 | 运行在 |
|---|---|---|
| `firmware-build` | 编译固件 | Jenkins-ARM |
| `firmware-unit-test` | 单元测试 | Jenkins-ARM 或 Jenkins-X86 |
| `firmware-qemu-test` | QEMU 集成测试 | Jenkins-X86 |
| `firmware-hil-test` | HIL 硬件测试 | Jenkins-HIL |
| `firmware-package` | 制品打包 + 发布 | Jenkins-ARM |

### 1.2 Job 之间的依赖关系

```
firmware-build
    ↓ 上传 firmware.bin 到 Nexus
firmware-unit-test    ← 依赖 build 成功
firmware-qemu-test    ← 依赖 build 成功
    ↓ 两者并行，都通过
firmware-hil-test     ← 依赖 UT + QEMU 成功
    ↓ 全部通过
firmware-package      ← 正式打包发布
```

### 1.3 Orchestrator 编排代码

```python
async def orchestrate_ci_pipeline(commit: str, branch: str, board: str) -> dict:
    """完整 CI 流水线编排"""

    # Phase 1：编译
    build = await trigger_and_wait(
        jenkins_id="jenkins-arm",
        job="firmware-build",
        params={"GIT_COMMIT": commit, "BRANCH": branch, "BOARD": board}
    )
    if build.status != "SUCCESS":
        return {"status": "FAILED", "stage": "build", "detail": build}

    # Phase 2：并行测试（UT 和 QEMU 同时跑）
    ut_task    = trigger_and_wait("jenkins-arm",  "firmware-unit-test",
                                  {"ARTIFACT_COMMIT": commit})
    qemu_task  = trigger_and_wait("jenkins-x86",  "firmware-qemu-test",
                                  {"ARTIFACT_COMMIT": commit})

    ut, qemu = await asyncio.gather(ut_task, qemu_task)

    if ut.status != "SUCCESS" or qemu.status != "SUCCESS":
        return {"status": "FAILED", "stage": "test",
                "ut": ut.status, "qemu": qemu.status}

    # Phase 3：HIL 测试（仅 main/release 分支）
    if branch in ("main",) or branch.startswith("release/"):
        hil = await trigger_and_wait("jenkins-hil", "firmware-hil-test",
                                     {"ARTIFACT_COMMIT": commit})
        if hil.status != "SUCCESS":
            return {"status": "FAILED", "stage": "hil"}

    # Phase 4：打包发布
    package = await trigger_and_wait("jenkins-arm", "firmware-package",
                                     {"ARTIFACT_COMMIT": commit, "BRANCH": branch})

    return {"status": "SUCCESS" if package.status == "SUCCESS" else "FAILED"}
```

---

## 2. Artifact 流转设计

### 2.1 统一路径规范

所有 Jenkins 实例使用相同的路径格式，确保上传和下载路径一致：

```
Nexus 路径格式：
{nexus_base}/{product}/{branch}/{commit-short}/{filename}

示例：
http://nexus.internal:8081/repository/firmware/router/develop/abc1234/firmware-abc1234-board_a.bin
http://nexus.internal:8081/repository/firmware/router/develop/abc1234/firmware-abc1234-board_a.bin.sha256
http://nexus.internal:8081/repository/firmware/router/develop/abc1234/symbols-abc1234-board_a.map
http://nexus.internal:8081/repository/firmware/router/develop/abc1234/build-abc1234.log
```

### 2.2 上传脚本（Jenkins-ARM 编译后调用）

```bash
#!/bin/bash
# scripts/upload_artifacts.sh
# 在 firmware-build Job 完成后调用

set -e

NEXUS_BASE="http://nexus.internal:8081/repository/firmware"
PRODUCT="${PRODUCT:-router}"
BRANCH="${BRANCH:-develop}"
COMMIT="${GIT_COMMIT_SHORT}"
BOARD="${BOARD:-board_a}"

ARTIFACT_PATH="${PRODUCT}/${BRANCH}/${COMMIT}"

echo "=== Uploading artifacts to Nexus ==="
echo "Path: ${NEXUS_BASE}/${ARTIFACT_PATH}/"

upload_file() {
    local file=$1
    local filename=$(basename "$file")

    echo "Uploading: ${filename}"
    curl -f -s \
         -u "${NEXUS_USER}:${NEXUS_PASS}" \
         --upload-file "${file}" \
         "${NEXUS_BASE}/${ARTIFACT_PATH}/${filename}"

    if [ $? -ne 0 ]; then
        echo "ERROR: Failed to upload ${filename}"
        exit 1
    fi
    echo "  OK: ${filename}"
}

# 生成 SHA256 校验文件
for bin_file in dist/*.bin; do
    sha256sum "${bin_file}" > "${bin_file}.sha256"
done

# 上传所有制品
for f in dist/*; do
    upload_file "${f}"
done

# 上传构建日志
if [ -f "build.log" ]; then
    upload_file "build.log"
fi

echo "=== All artifacts uploaded ==="
```

### 2.3 下载与验证脚本（Jenkins-Test / Jenkins-HIL 调用）

```bash
#!/bin/bash
# scripts/download_and_verify.sh
# 在 firmware-test / firmware-hil-test Job 开始时调用

set -e

NEXUS_BASE="http://nexus.internal:8081/repository/firmware"
PRODUCT="${PRODUCT:-router}"
BRANCH="${BRANCH:-develop}"
COMMIT="${ARTIFACT_COMMIT}"  # 从 Orchestrator 传入
BOARD="${BOARD:-board_a}"

ARTIFACT_PATH="${PRODUCT}/${BRANCH}/${COMMIT}"

echo "=== Downloading artifacts from Nexus ==="
echo "Commit: ${COMMIT}"
echo "Path: ${NEXUS_BASE}/${ARTIFACT_PATH}/"

mkdir -p artifacts/

# 下载固件
FIRMWARE_NAME="firmware-${COMMIT}-${BOARD}.bin"
curl -f -s \
     -u "${NEXUS_USER}:${NEXUS_PASS}" \
     -o "artifacts/${FIRMWARE_NAME}" \
     "${NEXUS_BASE}/${ARTIFACT_PATH}/${FIRMWARE_NAME}"

# 下载 SHA256
curl -f -s \
     -u "${NEXUS_USER}:${NEXUS_PASS}" \
     -o "artifacts/${FIRMWARE_NAME}.sha256" \
     "${NEXUS_BASE}/${ARTIFACT_PATH}/${FIRMWARE_NAME}.sha256"

# 验证完整性（防止传输损坏）
echo "Verifying SHA256..."
cd artifacts/
sha256sum -c "${FIRMWARE_NAME}.sha256" || {
    echo "ERROR: SHA256 verification FAILED!"
    echo "File may be corrupted during transfer."
    exit 1
}
cd ..

echo "=== Artifact verified: ${FIRMWARE_NAME} ==="
```

### 2.4 Jenkinsfile 模板（带 Artifact 流转）

```groovy
// firmware-build/Jenkinsfile
pipeline {
    agent { label 'arm-build' }

    environment {
        NEXUS_BASE = 'http://nexus.internal:8081/repository/firmware'
        PRODUCT    = 'router'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
                script {
                    env.GIT_COMMIT_SHORT = sh(script: 'git rev-parse --short HEAD', returnStdout: true).trim()
                }
            }
        }
        stage('Build') {
            steps {
                sh '''
                    export PATH=/opt/toolchains/gcc-arm-none-eabi-10.3-2021.10/bin:$PATH
                    make clean
                    make all BOARD=${BOARD} CONFIG=release GIT_HASH=${GIT_COMMIT_SHORT} -j$(nproc)
                '''
            }
        }
        stage('Package & Upload') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'nexus-ci-uploader',
                    usernameVariable: 'NEXUS_USER', passwordVariable: 'NEXUS_PASS')]) {
                    sh '''
                        mkdir -p dist
                        cp build/${BOARD}/release/firmware.bin dist/firmware-${GIT_COMMIT_SHORT}-${BOARD}.bin
                        cp build/${BOARD}/release/symbols.map  dist/symbols-${GIT_COMMIT_SHORT}-${BOARD}.map
                        bash scripts/upload_artifacts.sh
                    '''
                }
            }
        }
    }
}

// firmware-hil-test/Jenkinsfile
pipeline {
    agent { label 'hil-node' }

    stages {
        stage('Download Artifact') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'nexus-ci-uploader',
                    usernameVariable: 'NEXUS_USER', passwordVariable: 'NEXUS_PASS')]) {
                    sh 'bash scripts/download_and_verify.sh'
                }
            }
        }
        stage('HIL Test') {
            steps {
                sh '''
                    python3 scripts/power_control.py cycle RELAY1
                    bash scripts/flash_board.sh artifacts/firmware-${ARTIFACT_COMMIT}-${BOARD}.bin
                    python3 scripts/hil_serial_test.py /dev/ttyUSB0
                '''
            }
            post {
                always {
                    junit 'test/results/hil_results.xml'
                }
            }
        }
    }
}
```

---

## 3. 常见问题

### 问题 1：制品上传到 Nexus 后，下游 Jenkins 找不到

```bash
# 检查 Nexus 路径是否一致
# 上游 Job 的 ARTIFACT_PATH：
echo "${PRODUCT}/${BRANCH}/${COMMIT}"

# 下游 Job 的 ARTIFACT_PATH（应该相同）：
echo "${PRODUCT}/${BRANCH}/${ARTIFACT_COMMIT}"

# 常见错误：
# 1. BRANCH 格式不同（"develop" vs "refs/heads/develop"）
# 2. COMMIT 来源不同（HEAD vs 构建时的 HEAD）

# 最佳实践：commit hash 由 Orchestrator 统一获取并传给所有 Job
```

### 问题 2：并发上传同一 Commit 的制品冲突

```bash
# Nexus 配置 Deployment Policy = Disable Redeploy（正式发布仓库）
# 对于 CI 中间制品，Allow Redeploy（develop 分支允许）
# 同一 commit 被重新触发时，允许覆盖（结果应该一致）
```

### 问题 3：大文件上传超时

```bash
# curl 加入超时和重试
curl -f \
     --retry 3 \
     --retry-delay 10 \
     --max-time 300 \     # 5 分钟超时
     -u "${NEXUS_USER}:${NEXUS_PASS}" \
     --upload-file firmware.bin \
     "${NEXUS_URL}/firmware.bin"
```
