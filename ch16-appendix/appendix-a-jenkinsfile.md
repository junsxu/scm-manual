# 附录 A：最小可用 Jenkinsfile 模板

> 以下是一个完整的、可直接使用的嵌入式项目 Jenkinsfile 模板，基于 Jenkins Shared Library 设计。
>
> **适用**：嵌入式 ARM 项目，Docker 化构建环境。

---

## 使用前提

| 前提条件 | 说明 |
|---|---|
| Jenkins Shared Library 已配置 | 库名 `embedded-ci-shared-lib`，参见 [第 3 章](../ch03-jenkins-pipeline/jenkins-pipeline-design.md#5-jenkins-shared-library-设计) |
| Docker 镜像已构建并推送 | `embedded-build:22.04`，参见 [第 6 章](../ch06-engineering/engineering-standards.md#2-环境标准化docker-化) |
| 工具链已安装在 Agent | `/opt/toolchains/gcc-arm-none-eabi-10.3`，参见 [Phase 1](../ch07-rollout/phase1-foundation.md) |
| Nexus 制品库已部署 | `http://nexus:8081/repository/firmware`，参见 [第 5 章](../ch05-artifact/artifact-management.md) |
| Jenkins Credentials 已配置 | `nexus-credentials`（Nexus 上传账户） |

---

## 完整 Jenkinsfile

```groovy
// Jenkinsfile（Declarative Pipeline 标准模板）
// 适用：嵌入式 ARM 项目，Docker 化构建环境
// 版本：v1.0

@Library('embedded-ci-shared-lib') _

pipeline {
    agent {
        docker {
            image 'embedded-build:22.04'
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
        TOOLCHAIN      = '/opt/toolchains/gcc-arm-none-eabi-10.3'
        CROSS_COMPILE  = 'arm-none-eabi-'
        CCACHE_DIR     = '/cache/ccache'
        ARTIFACT_REPO  = 'http://nexus:8081/repository/firmware'
    }

    options {
        timeout(time: 60, unit: 'MINUTES')
        buildDiscarder(logRotator(numToKeepStr: '30'))
        disableConcurrentBuilds()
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
                    env.BUILD_VERSION = "${params.BOARD}-${env.BUILD_NUMBER}-${env.GIT_COMMIT_SHORT}"
                }
            }
        }

        stage('Toolchain Setup') {
            steps {
                sh '''
                    export PATH=${TOOLCHAIN}/bin:$PATH
                    arm-none-eabi-gcc --version
                '''
            }
        }

        stage('Build') {
            steps {
                sh '''
                    export PATH=${TOOLCHAIN}/bin:$PATH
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
                sh 'make test BOARD=${BOARD}'
            }
            post {
                always {
                    junit 'test-results/**/*.xml'
                }
            }
        }

        stage('Static Analysis') {
            steps {
                sh 'cppcheck --xml --xml-version=2 src/ 2> cppcheck-result.xml || true'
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
                        curl -u ${NEXUS_USER}:${NEXUS_PASS} \
                             --upload-file dist/${BUILD_VERSION}.bin \
                             ${ARTIFACT_REPO}/${BRANCH}/${GIT_COMMIT_SHORT}/${BUILD_VERSION}.bin
                        curl -u ${NEXUS_USER}:${NEXUS_PASS} \
                             --upload-file dist/${BUILD_VERSION}.bin.sha256 \
                             ${ARTIFACT_REPO}/${BRANCH}/${GIT_COMMIT_SHORT}/${BUILD_VERSION}.bin.sha256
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
                body: "Build failed: ${BUILD_URL}console",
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

## 定制指南

### 修改板卡列表

```groovy
// 将 board_a, board_b 替换为实际板卡名称
parameters {
    choice(name: 'BOARD', choices: ['stm32f4_discovery', 'custom_board_v2'], description: '目标板卡')
}
```

### 修改工具链路径

```groovy
environment {
    // 替换为实际工具链安装路径和版本
    TOOLCHAIN     = '/opt/toolchains/gcc-arm-none-eabi-10.3-2021.10'
    CROSS_COMPILE = 'arm-none-eabi-'
}
```

### 多板卡并行构建

```groovy
// 将 Build stage 改为 parallel
stage('Parallel Build') {
    parallel {
        stage('Board A') {
            steps {
                sh '''
                    export PATH=${TOOLCHAIN}/bin:$PATH
                    make clean && make all BOARD=board_a CONFIG=release -j$(nproc)
                '''
            }
        }
        stage('Board B') {
            steps {
                sh '''
                    export PATH=${TOOLCHAIN}/bin:$PATH
                    make clean && make all BOARD=board_b CONFIG=release -j$(nproc)
                '''
            }
        }
    }
}
```

### 接入 Gerrit Verified 标签（与 Gerrit 联动时使用）

```groovy
post {
    success {
        gerritReview(labels: ['Verified': 1],  message: "CI 通过 - ${BUILD_URL}")
    }
    failure {
        gerritReview(labels: ['Verified': -1], message: "CI 失败 - ${BUILD_URL}console")
    }
}
```

---

## 相关参考

- 工具链安装：[Phase 1 - Step 4](../ch07-rollout/phase1-foundation.md#step-4配置-jenkins-agent)
- Docker 化环境：[第 6 章 - 2.1](../ch06-engineering/engineering-standards.md#21-docker-镜像设计原则)
- Shared Library：[第 3 章 - 5](../ch03-jenkins-pipeline/jenkins-pipeline-design.md#5-jenkins-shared-library-设计)
- 制品上传详解：[第 5 章](../ch05-artifact/artifact-management.md#4-jenkins-pipeline-集成制品上传)
