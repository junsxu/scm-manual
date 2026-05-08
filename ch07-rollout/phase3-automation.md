# Phase 3：自动化测试（1-2 个月）

> **目标**：QEMU 集成测试接入 CI，HIL 测试平台搭建，多板卡并行构建，发布流程自动化。
>
> **验收标准**：每次 merge 到 develop 后，自动完成 Build + UT + 集成测试，**无需人工介入**。

---

## 概述

Phase 3 是最复杂的阶段，特别是 HIL 平台的搭建涉及硬件采购、线路连接和软件调试。

**本阶段四项核心工作**：
1. **QEMU 模拟测试接入**：让固件在 x86 上"运行"并自动验证
2. **HIL 测试平台搭建**：真实硬件自动化测试
3. **多板卡并行构建**：一次 CI 覆盖多个硬件型号
4. **发布流程自动化**：tag → 制品 → 通知全自动

---

## 1. 软硬件准备

### 1.1 QEMU 环境

| 组件 | 版本 | 安装方式 |
|---|---|---|
| qemu-system-arm | 7.x / 8.x | apt / Docker 镜像 |
| qemu-system-aarch64 | 同上 | 同上 |
| expect | 5.x | apt |
| Python pyserial | 3.5 | pip |

### 1.2 HIL 硬件清单

**控制侧（每套 HIL 测试台需要）**：

| 硬件 | 推荐型号 | 数量 | 用途 |
|---|---|---|---|
| HIL 控制主机 | 低功耗 PC 或工控机 | 1 台/多套共用 | 运行测试脚本 |
| JTAG/SWD 调试器 | J-Link EDU / CMSIS-DAP | 每块板 1 个 | 固件烧录 |
| USB-UART 转换器 | CP2102 / CH340 | 每块板 1 个 | 串口通信 |
| USB 继电器模块 | SainSmart 2路继电器 | 每块板 1 路 | 上下电控制 |
| USB HUB | 有源 USB HUB | 1 个/台 | 连接多个 USB 设备 |
| 网线 | Cat6 | 若干 | 网络连接（如固件有网络功能） |

**被测侧（目标硬件）**：
- 目标板卡（按测试矩阵数量配置，建议至少 2 套相同型号）
- 电源适配器（符合目标板规格）
- 连接线缆（JTAG/SWD、串口、电源）

### 1.3 HIL 控制主机配置

| 项目 | 要求 |
|---|---|
| OS | Ubuntu 22.04 LTS |
| USB 端口 | 至少 4 个（JTAG + UART + 继电器 + 预留） |
| Python | 3.10+ |
| OpenOCD | 0.12.x |
| 网络 | 内网可达 Jenkins Master |

---

## 2. QEMU 集成测试

### 2.1 在 Docker 镜像中添加 QEMU

```dockerfile
# 更新 docker/embedded-build/Dockerfile，添加 QEMU
RUN apt-get update && apt-get install -y \
    qemu-system-arm \
    qemu-system-aarch64 \
    expect \
    && rm -rf /var/lib/apt/lists/*
```

重新构建并推送：
```bash
docker build -t registry.internal/ci/embedded-build:22.04-v1.1 docker/embedded-build/
docker push registry.internal/ci/embedded-build:22.04-v1.1
```

### 2.2 固件适配（添加 CI 测试入口）

```c
// src/app/ci_test_entry.c
// 当 CI_TEST 宏定义时，main() 跑测试模式

#ifdef CI_TEST
#include "ci_test_framework.h"

// 各模块测试函数声明
int test_uart_module(void);
int test_gpio_module(void);
int test_timer_module(void);

int main(void) {
    system_init();  // 最小化初始化

    int total_failed = 0;
    total_failed += test_uart_module();
    total_failed += test_gpio_module();
    total_failed += test_timer_module();

    if (total_failed == 0) {
        printf("[CI] ALL TESTS PASSED\n");
        ci_exit(0);     // 通知 QEMU 正常退出
    } else {
        printf("[CI] TESTS FAILED: %d cases\n", total_failed);
        ci_exit(1);
    }
}

// QEMU semihosting 退出（ARM 特定）
void ci_exit(int code) {
    // SYS_EXIT via semihosting
    asm volatile (
        "mov r0, #0x18\n"   // SYS_EXIT
        "mov r1, %0\n"      // exit code
        "bkpt #0xAB\n"      // semihosting call
        :: "r"(code == 0 ? 0x20026 : 0x20023)
        : "r0", "r1"
    );
    while(1);  // 不应该到达这里
}
#endif // CI_TEST
```

```makefile
# Makefile 中添加 CI 测试构建目标
ci-test-build:
    make clean
    make all \
        BOARD=board_a \
        CONFIG=debug \
        CROSS_COMPILE=arm-none-eabi- \
        EXTRA_CFLAGS="-DCI_TEST -g --specs=rdimon.specs" \
        LDFLAGS="--specs=rdimon.specs" \
        -j$(nproc)
```

### 2.3 QEMU 测试脚本

```bash
#!/bin/bash
# scripts/run_qemu_integration_test.sh

FIRMWARE=${1:-build/board_a/debug/firmware.elf}
TIMEOUT=${2:-120}
RESULT_LOG="test/results/qemu_integration.log"
RESULT_XML="test/results/qemu_integration.xml"

mkdir -p test/results

echo "=== QEMU Integration Test ==="
echo "Firmware: ${FIRMWARE}"
echo "Timeout:  ${TIMEOUT}s"

# 运行 QEMU，捕获输出
timeout ${TIMEOUT} qemu-system-arm \
    -M virt \
    -cpu cortex-a15 \
    -m 256M \
    -semihosting-config enable=on,target=native \
    -kernel "${FIRMWARE}" \
    -nographic \
    -serial stdio \
    2>&1 | tee "${RESULT_LOG}"

QEMU_EXIT=$?

echo ""
echo "=== Analysis ==="

# 判断结果
if grep -q "\[CI\] ALL TESTS PASSED" "${RESULT_LOG}"; then
    TEST_STATUS="PASSED"
    EXIT_CODE=0
elif [ ${QEMU_EXIT} -eq 124 ]; then
    TEST_STATUS="TIMEOUT"
    EXIT_CODE=1
else
    TEST_STATUS="FAILED"
    EXIT_CODE=1
fi

echo "Result: ${TEST_STATUS}"

# 生成 JUnit XML
python3 - << PYTHON
import re
from xml.etree import ElementTree as ET
from datetime import datetime

with open("${RESULT_LOG}") as f:
    content = f.read()

# 解析测试输出（假设格式为 [CI] test_xxx: PASS/FAIL）
tests = []
for line in content.split('\n'):
    m = re.match(r'\[CI\] (\w+): (PASS|FAIL)(?:: (.+))?', line)
    if m:
        tests.append({'name': m.group(1), 'passed': m.group(2) == 'PASS', 'msg': m.group(3) or ''})

if not tests:
    # 如果没有逐条结果，用整体结果
    tests = [{'name': 'qemu_integration', 'passed': "${TEST_STATUS}" == "PASSED", 'msg': "${TEST_STATUS}"}]

failures = sum(1 for t in tests if not t['passed'])
suite = ET.Element('testsuite', name='QEMU Integration', tests=str(len(tests)), failures=str(failures), timestamp=datetime.now().isoformat())

for t in tests:
    case = ET.SubElement(suite, 'testcase', name=t['name'], time='0')
    if not t['passed']:
        fail = ET.SubElement(case, 'failure', message=t['msg'])
        fail.text = t['msg']

ET.ElementTree(suite).write("${RESULT_XML}", encoding='utf-8', xml_declaration=True)
print(f"JUnit XML written: {len(tests)} tests, {failures} failures")
PYTHON

exit ${EXIT_CODE}
```

---

## 3. HIL 测试平台搭建

### 3.1 物理搭建步骤

```
1. 安装 HIL 控制主机
   ├── 安装 Ubuntu 22.04 LTS
   ├── 安装 OpenOCD、pyserial、usbrelay 等工具
   └── 配置内网 IP（固定 IP）

2. 连接目标板卡
   ├── JTAG/SWD 线缆：调试器 → 板卡 JTAG 接口
   ├── USB-UART 线缆：USB-UART 转换器 → 板卡 UART 接口
   ├── 继电器控制线：USB 继电器 → 板卡电源开关
   └── 网线（如需）：板卡 ETH → 内网交换机

3. 验证物理连接
   ├── lsusb（确认 JTAG 调试器识别）
   ├── ls /dev/ttyUSB*（确认 UART 识别）
   └── OpenOCD 连接测试
```

### 3.2 HIL 控制主机初始化脚本

```bash
#!/bin/bash
# scripts/setup_hil_host.sh

set -e

echo "=== HIL Host Setup ==="

# 1. 安装依赖
sudo apt-get update
sudo apt-get install -y \
    openocd \
    python3-pip \
    python3-serial \
    usbutils \
    minicom

pip3 install pyserial==3.5

# 2. 安装 usbrelay
sudo apt-get install -y libhidapi-hidraw0
pip3 install usbrelay

# 3. 配置 udev 规则（ST-Link）
cat > /tmp/49-stlink.rules << 'EOF'
SUBSYSTEM=="usb", ATTR{idVendor}=="0483", ATTR{idProduct}=="374b", MODE="0666", GROUP="plugdev"
SUBSYSTEM=="usb", ATTR{idVendor}=="0483", ATTR{idProduct}=="374e", MODE="0666", GROUP="plugdev"
EOF
sudo cp /tmp/49-stlink.rules /etc/udev/rules.d/

# 配置 J-Link udev 规则
cat > /tmp/99-jlink.rules << 'EOF'
SUBSYSTEM=="usb", ATTR{idVendor}=="1366", MODE="0666", GROUP="plugdev"
EOF
sudo cp /tmp/99-jlink.rules /etc/udev/rules.d/

sudo udevadm control --reload-rules
sudo udevadm trigger

# 4. 将 jenkins 用户加入必要的组
sudo usermod -aG plugdev,dialout jenkins

echo "=== HIL Host Setup Complete ==="
echo "Please reconnect USB devices and verify:"
echo "  lsusb | grep -i 'stlink\|jlink'"
echo "  ls /dev/ttyUSB*"
```

### 3.3 HIL 资源配置文件

```yaml
# config/hil_boards.yaml（纳入 Git 版本控制）
boards:
  board_a_01:
    description: "STM32F4 Discovery Board #1"
    jtag_interface: stlink
    jtag_target: stm32f4x
    uart_port: /dev/ttyUSB0
    uart_baudrate: 115200
    power_relay: RELAY1
    jenkins_label: hil-board-a

  board_a_02:
    description: "STM32F4 Discovery Board #2"
    jtag_interface: stlink
    jtag_target: stm32f4x
    uart_port: /dev/ttyUSB1
    uart_baudrate: 115200
    power_relay: RELAY2
    jenkins_label: hil-board-a

  board_b_01:
    description: "Custom Board B #1"
    jtag_interface: jlink
    jtag_target: cortex_m4
    uart_port: /dev/ttyUSB2
    uart_baudrate: 115200
    power_relay: RELAY3
    jenkins_label: hil-board-b
```

### 3.4 HIL Jenkins Pipeline Stage（完整版）

```groovy
stage('HIL Test') {
    agent { label 'hil-node' }
    options {
        timeout(time: 30, unit: 'MINUTES')
    }
    when {
        anyOf {
            branch 'main'
            branch pattern: 'release/.*', comparator: 'REGEXP'
            triggeredBy 'TimerTrigger'
        }
    }
    steps {
        script {
            // 获取 HIL 板卡配置
            def board = params.BOARD ?: 'board_a'

            // 1. 下载已验证的固件（从制品库，而非重新编译）
            sh """
                curl -f -u \${NEXUS_CREDS} \
                     -O ${ARTIFACT_REPO}/${BRANCH}/${GIT_COMMIT_SHORT}/firmware-*.bin
                sha256sum -c firmware-*.bin.sha256
            """

            // 2. 执行 HIL 测试序列
            sh """
                # 上电（确保板卡上电状态）
                python3 scripts/power_control.py on RELAY1

                # 烧录固件
                bash scripts/flash_board.sh firmware-*.bin stm32f4x stlink
                if [ \$? -ne 0 ]; then
                    echo "Flash FAILED - power cycle and retry"
                    python3 scripts/power_control.py cycle RELAY1
                    sleep 3
                    bash scripts/flash_board.sh firmware-*.bin stm32f4x stlink
                fi

                # 重置并运行测试
                python3 scripts/power_control.py cycle RELAY1
                sleep 5

                # 执行串口自动化测试
                python3 scripts/hil_serial_test.py /dev/ttyUSB0
            """
        }
    }
    post {
        always {
            junit 'test/results/hil_results.xml'
            archiveArtifacts artifacts: 'test/results/**', allowEmptyArchive: true
            // 确保板卡上电（不影响下一次测试）
            sh 'python3 scripts/power_control.py on RELAY1 || true'
        }
    }
}
```

---

## 4. 多板卡并行构建

### 4.1 Matrix 构建（多配置）

```groovy
// Jenkinsfile 中的多板卡并行构建
stage('Multi-Board Build') {
    matrix {
        axes {
            axis {
                name 'BOARD'
                values 'board_a', 'board_b', 'board_c'
            }
            axis {
                name 'CONFIG'
                values 'release', 'debug'
            }
        }
        excludes {
            // 排除不需要的组合
            exclude {
                axis { name 'BOARD'; values 'board_c' }
                axis { name 'CONFIG'; values 'debug' }
            }
        }
        stages {
            stage('Build') {
                steps {
                    sh """
                        export PATH=/opt/toolchains/gcc-arm-none-eabi-10.3-2021.10/bin:\$PATH
                        make clean
                        make all \
                            BOARD=${BOARD} \
                            CONFIG=${CONFIG} \
                            CROSS_COMPILE=arm-none-eabi- \
                            GIT_HASH=${GIT_COMMIT_SHORT} \
                            -j\$(nproc)
                        # 打包
                        mkdir -p dist/${BOARD}/${CONFIG}
                        cp build/${BOARD}/${CONFIG}/firmware.bin \
                           dist/${BOARD}/${CONFIG}/firmware-${BUILD_VERSION}-${BOARD}-${CONFIG}.bin
                    """
                }
            }
        }
    }
}
```

### 4.2 并行测试触发

```groovy
stage('Parallel Tests') {
    parallel {
        stage('Unit Tests') {
            steps {
                sh 'make test'
            }
            post {
                always { junit 'test/results/unit/*.xml' }
            }
        }
        stage('QEMU Integration') {
            when { branch 'develop' }
            steps {
                sh 'bash scripts/run_qemu_integration_test.sh build/board_a/debug/firmware.elf'
            }
            post {
                always { junit 'test/results/qemu_integration.xml' }
            }
        }
        stage('Static Analysis') {
            steps {
                sh 'cppcheck --xml --xml-version=2 src/ 2> test/results/cppcheck.xml || true'
            }
        }
    }
}
```

---

## 5. 发布流程自动化

### 5.1 Tag 触发完整发布流程

```groovy
// 在 Jenkinsfile 中添加发布流程
stage('Release') {
    when {
        buildingTag()
        tag pattern: 'v\\d+\\.\\d+\\.\\d+', comparator: 'REGEXP'
    }
    stages {
        stage('Run Full Test Suite') {
            steps {
                // 运行完整测试（UT + QEMU + 静态分析）
                sh 'make test'
                sh 'bash scripts/run_qemu_integration_test.sh'
            }
        }

        stage('Build Release Package') {
            steps {
                sh '''
                    # 为所有支持的板卡构建 release 版本
                    for board in board_a board_b; do
                        make clean
                        make all \
                            BOARD=${board} \
                            CONFIG=release \
                            VERSION=${TAG_NAME} \
                            GIT_HASH=${GIT_COMMIT_SHORT} \
                            -j$(nproc)
                        mkdir -p dist/release/${board}
                        cp build/${board}/release/firmware.bin \
                           dist/release/${board}/firmware-${TAG_NAME}-${board}.bin
                        sha256sum dist/release/${board}/firmware-${TAG_NAME}-${board}.bin \
                           > dist/release/${board}/firmware-${TAG_NAME}-${board}.bin.sha256
                    done

                    # 生成 Release Notes 占位（实际从 CHANGELOG 读取）
                    echo "Release ${TAG_NAME} - $(date +%Y-%m-%d)" > dist/release/RELEASE_NOTES.txt
                    echo "Commit: ${GIT_COMMIT_SHORT}" >> dist/release/RELEASE_NOTES.txt
                '''
            }
        }

        stage('Publish to Nexus') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'nexus-ci-uploader',
                    usernameVariable: 'NEXUS_USER',
                    passwordVariable: 'NEXUS_PASS'
                )]) {
                    sh '''
                        find dist/release -type f | while read f; do
                            FILENAME=$(basename "$f")
                            BOARD_DIR=$(dirname "$f" | xargs basename)
                            curl -f -u "${NEXUS_USER}:${NEXUS_PASS}" \
                                 --upload-file "$f" \
                                 "http://nexus.internal:8081/repository/firmware/releases/${TAG_NAME}/${BOARD_DIR}/${FILENAME}"
                        done
                        echo "All artifacts published for ${TAG_NAME}"
                    '''
                }
            }
        }

        stage('Notify Release') {
            steps {
                emailext(
                    subject: "[Release] firmware ${TAG_NAME} 正式发布",
                    body: """
固件新版本已发布！

版本号：${TAG_NAME}
构建时间：${BUILD_TIMESTAMP}
Commit：${GIT_COMMIT_SHORT}

制品下载地址：
http://nexus.internal:8081/repository/firmware/releases/${TAG_NAME}/

支持板卡：board_a, board_b
构建详情：${BUILD_URL}
""",
                    to: 'firmware-team@internal.com,test-team@internal.com'
                )
            }
        }
    }
}
```

---

## 6. Phase 3 验收检查清单

```
□ QEMU 集成测试可以在 CI 中运行（固件在 x86 上跑测试）
□ HIL 控制主机已配置，与 Jenkins Agent 连通
□ 至少 1 块目标板卡可以通过 CI 自动烧录
□ HIL 串口自动化测试可以运行，结果输出 JUnit XML
□ 多板卡（board_a / board_b）可以并行构建
□ git tag 触发后，发布流程全自动完成
□ 发布制品已上传到 Nexus，包含 SHA256 校验
□ 发布通知邮件自动发出
□ 每次 merge 到 develop，全程无人工介入
□ HIL 硬件独占锁机制生效（详见第 12 章）
```

---

## 7. 常见问题与解决

### 问题 1：QEMU 中固件串口无输出

```bash
# 检查 QEMU 串口配置
# 确认固件的 UART 寄存器地址与 QEMU 虚拟硬件一致
# QEMU virt 机器的 UART 基地址：0x09000000

# 调试方法：先用最简单的 QEMU 配置
qemu-system-arm -M virt -cpu cortex-a15 \
    -kernel firmware.elf \
    -nographic -serial stdio \
    -d in_asm,int -D /tmp/qemu.log  # 输出执行日志
```

### 问题 2：HIL 烧录成功但固件无响应

```bash
# 排查步骤
# 1. 用 minicom 手动连接串口，确认固件有输出
minicom -D /dev/ttyUSB0 -b 115200

# 2. 用 OpenOCD + GDB 调试
openocd -f interface/stlink.cfg -f target/stm32f4x.cfg &
arm-none-eabi-gdb build/board_a/debug/firmware.elf
(gdb) target remote :3333
(gdb) monitor reset halt
(gdb) continue
```

### 问题 3：并行构建时 make 产生冲突

```bash
# 确认每个 Board/Config 组合使用独立的 BUILD_DIR
# 在 Makefile 中：
BUILD_DIR = build/$(BOARD)/$(CONFIG)

# Jenkins matrix 中每个 stage 在独立 workspace 中运行（或用 stash/unstash）
# 如果共享 workspace，确认 BUILD_DIR 不重叠
```

---

## 8. 日志与监控

### 8.1 Phase 3 关键指标

| 指标 | 目标值 | 告警阈值 |
|---|---|---|
| QEMU 测试通过率 | > 98% | < 95% |
| HIL 烧录成功率 | > 99% | < 95% |
| HIL 测试通过率 | > 95% | < 90% |
| 多板卡构建时间（并行） | < 20 分钟 | > 40 分钟 |
| 发布流程时间 | < 30 分钟 | > 60 分钟 |
| HIL 硬件可用率 | > 95% | < 90%（硬件问题） |

### 8.2 HIL 健康检查脚本

```bash
#!/bin/bash
# scripts/check_hil_health.sh
# 建议加入 cron，每 30 分钟运行一次

echo "=== HIL Health Check $(date) ==="

# 检查 USB 设备
echo "USB Devices:"
lsusb | grep -E "ST-Link|J-Link|CP2102|CH340" || echo "  WARNING: No known HIL USB devices found"

# 检查串口
echo "Serial Ports:"
ls /dev/ttyUSB* 2>/dev/null || echo "  WARNING: No /dev/ttyUSB* devices found"

# 检查 OpenOCD 是否能连接
echo "OpenOCD Connection:"
timeout 10 openocd \
    -f interface/stlink.cfg \
    -f target/stm32f4x.cfg \
    -c "init; halt; exit" 2>&1 | tail -3 \
    && echo "  OpenOCD: OK" \
    || echo "  OpenOCD: FAILED"

echo "=== Health Check Complete ==="
```
