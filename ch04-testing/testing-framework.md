# 嵌入式测试体系详解

> 涵盖单元测试（Unity/CMock）、QEMU 集成测试、HIL 硬件在环测试的完整配置与自动化方案。

---

## 1. 软硬件准备

### 1.1 单元测试环境

| 组件 | 版本 | 安装方式 |
|---|---|---|
| Unity（C 单元测试框架） | 2.5.x | Git submodule 或 CMake FetchContent |
| CMock（Mock 生成工具） | 2.5.x | 同上 |
| Ruby（CMock 依赖） | 3.x | apt / brew |
| Python 3（测试报告转换） | 3.10+ | apt |
| gcovr（覆盖率报告） | 5.x | pip install gcovr |

### 1.2 QEMU 集成测试环境

| 组件 | 版本 | 安装方式 |
|---|---|---|
| QEMU | 7.x 或 8.x | apt / 源码编译 |
| qemu-system-arm | 随 QEMU | 包含在 qemu-system 包中 |
| expect | 5.x | apt install expect |
| Python pyserial | 3.x | pip install pyserial |

### 1.3 HIL 硬件环境

| 硬件组件 | 说明 | 数量建议 |
|---|---|---|
| HIL 控制主机 | 运行测试脚本的 Linux 机器 | 1 台（可与 Jenkins Agent 合用） |
| 目标板卡 | 被测嵌入式硬件 | 按测试并发数确定 |
| JTAG/SWD 烧录器 | J-Link / CMSIS-DAP / OpenOCD 兼容 | 每块板对应 1 个 |
| USB-UART 转换器 | 串口通信（CP2102 / CH340 等） | 每块板对应 1 个 |
| 可编程电源/继电器 | 远程上下电控制 | 每块板对应 1 路 |
| 网络交换机 | HIL 设备内网互联 | 按规模 |

---

## 2. 单元测试（Unity + CMock）

### 2.1 目录结构

```
project/
├── src/
│   ├── driver/
│   │   ├── uart.c
│   │   └── uart.h
│   └── app/
│       └── main.c
├── test/
│   ├── unit/
│   │   ├── test_uart.c          ← Unity 测试文件
│   │   ├── mock_uart.c          ← CMock 生成的 mock
│   │   └── test_runner.c        ← 测试 runner（CMock 生成）
│   └── results/                 ← JUnit XML 输出目录
├── CMakeLists.txt
└── Makefile
```

### 2.2 Unity 测试文件示例

```c
// test/unit/test_uart.c
#include "unity.h"
#include "mock_uart.h"  // CMock 生成的 Mock
#include "app_logic.h"  // 被测模块

void setUp(void) {
    // 每个测试前的初始化
}

void tearDown(void) {
    // 每个测试后的清理
}

void test_uart_send_returns_success_on_normal_data(void) {
    // Arrange: 设置 mock 期望
    uart_send_ExpectAndReturn("Hello\r\n", 7, UART_OK);

    // Act: 调用被测函数
    int result = app_send_message("Hello");

    // Assert: 验证结果
    TEST_ASSERT_EQUAL(APP_OK, result);
}

void test_uart_send_handles_null_pointer(void) {
    // 测试空指针边界条件
    int result = app_send_message(NULL);
    TEST_ASSERT_EQUAL(APP_ERR_NULL_PTR, result);
}

// 注意：不要在这里写 main()，由 CMock 生成的 runner 提供
```

### 2.3 CMakeLists.txt 集成 Unity

```cmake
# CMakeLists.txt（测试部分）
cmake_minimum_required(VERSION 3.16)
project(firmware_tests)

# 引入 Unity
include(FetchContent)
FetchContent_Declare(
  unity
  GIT_REPOSITORY https://github.com/ThrowTheSwitch/Unity.git
  GIT_TAG        v2.5.2
)
FetchContent_MakeAvailable(unity)

# 定义测试可执行文件
add_executable(test_uart
    test/unit/test_uart.c
    test/unit/test_runner.c      # CMock 生成
    test/unit/mock_uart.c        # CMock 生成
    src/app/app_logic.c          # 被测源文件
)

target_include_directories(test_uart PRIVATE
    src/
    test/unit/
    ${unity_SOURCE_DIR}/src
)

target_link_libraries(test_uart unity)

# 覆盖率编译选项（Debug 构建时）
if(CMAKE_BUILD_TYPE STREQUAL "Debug")
    target_compile_options(test_uart PRIVATE --coverage)
    target_link_options(test_uart PRIVATE --coverage)
endif()

# 添加 CTest 测试
enable_testing()
add_test(NAME uart_tests COMMAND test_uart)
```

### 2.4 Makefile 中的测试 Target

```makefile
# Makefile 测试相关 target

TEST_DIR   = test/unit
RESULT_DIR = test/results
UNITY_DIR  = third_party/unity/src

# 生成 CMock Mock 文件
.PHONY: mock
mock:
    ruby $(CMOCK_DIR)/lib/cmock.rb \
        --mock_path=$(TEST_DIR)/mocks \
        src/driver/uart.h \
        src/driver/gpio.h

# 编译并运行单元测试
.PHONY: test
test: mock
    mkdir -p $(RESULT_DIR)
    cmake -B build_test -DCMAKE_BUILD_TYPE=Debug -DBUILD_TESTS=ON
    cmake --build build_test --target test_uart
    ./build_test/test_uart > $(RESULT_DIR)/uart_results.txt 2>&1
    # 将 Unity 输出转换为 JUnit XML
    python3 scripts/unity_to_junit.py \
        $(RESULT_DIR)/uart_results.txt \
        $(RESULT_DIR)/uart_results.xml

# 覆盖率报告
.PHONY: coverage
coverage: test
    gcovr -r . \
        --html --html-details \
        -o test/results/coverage.html \
        --xml test/results/coverage.xml \
        --exclude 'test/.*' \
        --exclude 'third_party/.*'
```

### 2.5 Unity 输出转 JUnit XML 脚本

```python
#!/usr/bin/env python3
# scripts/unity_to_junit.py
import sys
import re
from xml.etree import ElementTree as ET
from datetime import datetime

def parse_unity_output(content):
    """解析 Unity 文本输出，提取测试结果"""
    tests = []
    for line in content.split('\n'):
        # 成功：test/unit/test_uart.c:42:test_uart_send_returns_success:PASS
        pass_match = re.match(r'(.+):(\d+):(\w+):PASS', line)
        # 失败：test/unit/test_uart.c:55:test_uart_send_handles_null_pointer:FAIL: Expected 1 Was 0
        fail_match = re.match(r'(.+):(\d+):(\w+):FAIL: (.+)', line)

        if pass_match:
            tests.append({
                'file': pass_match.group(1),
                'line': pass_match.group(2),
                'name': pass_match.group(3),
                'status': 'pass',
                'message': ''
            })
        elif fail_match:
            tests.append({
                'file': fail_match.group(1),
                'line': fail_match.group(2),
                'name': fail_match.group(3),
                'status': 'fail',
                'message': fail_match.group(4)
            })
    return tests

def to_junit_xml(tests, output_file):
    """生成 JUnit XML 格式"""
    total = len(tests)
    failures = sum(1 for t in tests if t['status'] == 'fail')

    suite = ET.Element('testsuite',
        name='Unity Unit Tests',
        tests=str(total),
        failures=str(failures),
        timestamp=datetime.now().isoformat()
    )

    for t in tests:
        case = ET.SubElement(suite, 'testcase',
            name=t['name'],
            classname=t['file'],
            time='0'
        )
        if t['status'] == 'fail':
            failure = ET.SubElement(case, 'failure',
                message=t['message'],
                type='AssertionError'
            )
            failure.text = f"File: {t['file']}, Line: {t['line']}\n{t['message']}"

    tree = ET.ElementTree(suite)
    ET.indent(tree, space='  ')
    tree.write(output_file, encoding='utf-8', xml_declaration=True)
    print(f"JUnit XML written to {output_file}: {total} tests, {failures} failures")

if __name__ == '__main__':
    input_file  = sys.argv[1]
    output_file = sys.argv[2]
    with open(input_file) as f:
        content = f.read()
    tests = parse_unity_output(content)
    to_junit_xml(tests, output_file)
```

---

## 3. QEMU 集成测试

### 3.1 QEMU 安装

```bash
# Ubuntu 22.04
sudo apt-get install -y qemu-system-arm qemu-system-aarch64

# 验证安装
qemu-system-arm --version
# 列出支持的 ARM 机器类型
qemu-system-arm -M help | head -20
```

### 3.2 基础 QEMU 运行脚本

```bash
#!/bin/bash
# scripts/run_qemu_test.sh

FIRMWARE=$1        # 固件路径，如 build/firmware.elf
TEST_TIMEOUT=${2:-120}  # 超时时间（秒）
RESULT_FILE="test/results/qemu_test.log"

echo "=== Starting QEMU integration test ==="
echo "Firmware: ${FIRMWARE}"
echo "Timeout: ${TEST_TIMEOUT}s"

# 使用 timeout 命令限制运行时间
timeout ${TEST_TIMEOUT} \
    qemu-system-arm \
        -M virt \
        -cpu cortex-a15 \
        -m 256M \
        -kernel "${FIRMWARE}" \
        -nographic \
        -serial mon:stdio \
        -no-reboot \
        2>&1 | tee "${RESULT_FILE}"

EXIT_CODE=$?

# 分析输出判断测试结果
if grep -q "ALL TESTS PASSED" "${RESULT_FILE}"; then
    echo "=== QEMU Test: PASSED ==="
    exit 0
elif [ ${EXIT_CODE} -eq 124 ]; then
    echo "=== QEMU Test: TIMEOUT (${TEST_TIMEOUT}s) ==="
    exit 1
else
    echo "=== QEMU Test: FAILED ==="
    grep -i "fail\|error\|assert" "${RESULT_FILE}" || true
    exit 1
fi
```

### 3.3 在 Jenkins Pipeline 中集成 QEMU

```groovy
stage('QEMU Integration Test') {
    when {
        // 仅在 develop / release 分支触发，或每日 nightly 构建
        anyOf {
            branch 'develop'
            branch pattern: 'release/.*', comparator: 'REGEXP'
            triggeredBy 'TimerTrigger'  // cron 定时触发
        }
    }
    steps {
        sh '''
            # 确认固件存在
            ls -la build/firmware.elf

            # 运行 QEMU 测试（120秒超时）
            bash scripts/run_qemu_test.sh build/firmware.elf 120
        '''
    }
    post {
        always {
            // 保存 QEMU 输出日志
            archiveArtifacts artifacts: 'test/results/qemu_test.log'
        }
    }
}
```

### 3.4 QEMU 网络测试（需要网络功能的固件）

```bash
# 启动 QEMU 带虚拟网络接口
qemu-system-arm \
    -M virt \
    -cpu cortex-a15 \
    -m 256M \
    -kernel firmware.elf \
    -netdev user,id=net0,hostfwd=tcp::8888-:80 \
    -device virtio-net-device,netdev=net0 \
    -nographic \
    -serial mon:stdio &

QEMU_PID=$!

# 等待固件启动（检测串口输出）
sleep 10

# 发送测试请求
curl -f http://localhost:8888/api/status || {
    echo "HTTP test FAILED"
    kill ${QEMU_PID}
    exit 1
}

echo "HTTP test PASSED"
kill ${QEMU_PID}
```

---

## 4. HIL 硬件在环测试

### 4.1 HIL 系统架构

```
Jenkins Agent（HIL 节点）
    │
    ├── JTAG/SWD 接口 ──→ 目标板卡（被测设备）
    │   (OpenOCD / J-Link)
    │
    ├── UART 接口 ────→ 目标板卡串口（测试命令/结果）
    │   (pyserial)
    │
    └── GPIO/继电器 ──→ 目标板卡电源控制（上下电）
        (RPi GPIO / USB继电器)
```

### 4.2 烧录脚本（OpenOCD）

```bash
#!/bin/bash
# scripts/flash_board.sh

FIRMWARE=$1
BOARD_TYPE=${2:-stm32f4}
INTERFACE=${3:-stlink}

echo "=== Flashing ${FIRMWARE} to ${BOARD_TYPE} via ${INTERFACE} ==="

openocd \
    -f interface/${INTERFACE}.cfg \
    -f target/${BOARD_TYPE}.cfg \
    -c "program ${FIRMWARE} verify reset exit" \
    2>&1

if [ $? -eq 0 ]; then
    echo "Flash: SUCCESS"
    exit 0
else
    echo "Flash: FAILED"
    exit 1
fi
```

### 4.3 串口自动化测试脚本（pyserial）

```python
#!/usr/bin/env python3
# scripts/hil_serial_test.py

import serial
import time
import sys
import re
from dataclasses import dataclass
from typing import Optional

@dataclass
class TestResult:
    name: str
    passed: bool
    message: str = ""
    duration_ms: float = 0

class HILSerialTester:
    def __init__(self, port: str, baudrate: int = 115200, timeout: float = 30):
        self.port = port
        self.baudrate = baudrate
        self.timeout = timeout
        self.ser: Optional[serial.Serial] = None

    def connect(self):
        self.ser = serial.Serial(
            port=self.port,
            baudrate=self.baudrate,
            timeout=1.0,
            bytesize=serial.EIGHTBITS,
            parity=serial.PARITY_NONE,
            stopbits=serial.STOPBITS_ONE
        )
        print(f"Connected to {self.port} at {self.baudrate} baud")

    def disconnect(self):
        if self.ser and self.ser.is_open:
            self.ser.close()
            print(f"Disconnected from {self.port}")

    def send_command(self, cmd: str) -> str:
        """发送命令并等待响应"""
        self.ser.write(f"{cmd}\r\n".encode())
        self.ser.flush()
        return self.read_until_prompt(timeout=self.timeout)

    def read_until_prompt(self, prompt: str = "$ ", timeout: float = 30) -> str:
        """读取直到出现提示符"""
        buf = ""
        deadline = time.time() + timeout
        while time.time() < deadline:
            if self.ser.in_waiting:
                chunk = self.ser.read(self.ser.in_waiting).decode(errors='replace')
                buf += chunk
                if prompt in buf:
                    return buf
            else:
                time.sleep(0.05)
        raise TimeoutError(f"Timeout waiting for prompt '{prompt}' after {timeout}s")

    def wait_for_boot(self, boot_msg: str = "System ready", timeout: float = 60) -> bool:
        """等待系统启动完成"""
        print(f"Waiting for boot message: '{boot_msg}' (timeout={timeout}s)")
        deadline = time.time() + timeout
        buf = ""
        while time.time() < deadline:
            if self.ser.in_waiting:
                chunk = self.ser.read(self.ser.in_waiting).decode(errors='replace')
                buf += chunk
                print(chunk, end='', flush=True)
                if boot_msg in buf:
                    print("\n=== Boot: COMPLETE ===")
                    return True
        print("\n=== Boot: TIMEOUT ===")
        return False

    def run_test(self, test_name: str, command: str, expected_pattern: str) -> TestResult:
        """运行单个测试用例"""
        print(f"\n[TEST] {test_name}")
        start = time.time()

        try:
            response = self.send_command(command)
            duration_ms = (time.time() - start) * 1000

            if re.search(expected_pattern, response):
                print(f"  ✓ PASS ({duration_ms:.0f}ms)")
                return TestResult(test_name, True, response, duration_ms)
            else:
                print(f"  ✗ FAIL: expected '{expected_pattern}', got '{response[:200]}'")
                return TestResult(test_name, False, f"Expected: {expected_pattern}\nGot: {response}", duration_ms)
        except TimeoutError as e:
            duration_ms = (time.time() - start) * 1000
            print(f"  ✗ TIMEOUT ({duration_ms:.0f}ms)")
            return TestResult(test_name, False, str(e), duration_ms)

def generate_junit_xml(results: list[TestResult], output_file: str):
    """生成 JUnit XML 测试报告"""
    from xml.etree import ElementTree as ET
    from datetime import datetime

    failures = sum(1 for r in results if not r.passed)
    suite = ET.Element('testsuite',
        name='HIL Tests',
        tests=str(len(results)),
        failures=str(failures),
        timestamp=datetime.now().isoformat()
    )
    for r in results:
        case = ET.SubElement(suite, 'testcase',
            name=r.name,
            time=f"{r.duration_ms/1000:.3f}"
        )
        if not r.passed:
            failure = ET.SubElement(case, 'failure', message=r.message)
            failure.text = r.message

    tree = ET.ElementTree(suite)
    ET.indent(tree, space='  ')
    tree.write(output_file, encoding='utf-8', xml_declaration=True)
    print(f"\nJUnit XML: {output_file} ({len(results)} tests, {failures} failures)")

# ─── 主测试序列 ────────────────────────────────────────────────────────────────

def run_hil_tests(port: str) -> int:
    tester = HILSerialTester(port=port, baudrate=115200, timeout=30)
    results = []

    try:
        tester.connect()

        # 等待系统启动
        if not tester.wait_for_boot("System ready", timeout=60):
            print("ERROR: Board did not boot within 60s")
            return 1

        # 测试用例列表
        test_cases = [
            ("UART Loopback Test",   "test uart loopback",  r"PASS"),
            ("GPIO Output Test",     "test gpio output 0",  r"GPIO 0: HIGH"),
            ("ADC Reading Test",     "test adc channel 0",  r"ADC: \d+"),
            ("Flash Write/Read Test","test flash rw",        r"Flash W/R: OK"),
            ("Network Ping Test",    "ping 192.168.1.1",    r"bytes from"),
        ]

        for name, cmd, pattern in test_cases:
            result = tester.run_test(name, cmd, pattern)
            results.append(result)

    finally:
        tester.disconnect()

    # 生成测试报告
    generate_junit_xml(results, "test/results/hil_results.xml")

    failed = sum(1 for r in results if not r.passed)
    print(f"\n=== HIL Test Summary: {len(results)-failed}/{len(results)} PASSED ===")
    return 1 if failed > 0 else 0

if __name__ == '__main__':
    port = sys.argv[1] if len(sys.argv) > 1 else '/dev/ttyUSB0'
    sys.exit(run_hil_tests(port))
```

### 4.4 电源控制（继电器上下电）

```python
#!/usr/bin/env python3
# scripts/power_control.py
# 支持 USB 继电器（如 usbrelay 工具控制的继电器模块）

import subprocess
import time
import sys

def power_off(relay_id: str):
    """断电"""
    subprocess.run(['usbrelay', f'{relay_id}=0'], check=True)
    print(f"Power OFF: relay {relay_id}")

def power_on(relay_id: str):
    """上电"""
    subprocess.run(['usbrelay', f'{relay_id}=1'], check=True)
    print(f"Power ON: relay {relay_id}")

def power_cycle(relay_id: str, off_time: float = 3.0):
    """断电 → 等待 → 上电（硬重启）"""
    power_off(relay_id)
    time.sleep(off_time)
    power_on(relay_id)
    print(f"Power cycle complete (off={off_time}s)")

if __name__ == '__main__':
    action   = sys.argv[1]  # on / off / cycle
    relay_id = sys.argv[2]  # 继电器 ID，如 RELAY1

    if action == 'on':
        power_on(relay_id)
    elif action == 'off':
        power_off(relay_id)
    elif action == 'cycle':
        power_cycle(relay_id)
    else:
        print(f"Unknown action: {action}")
        sys.exit(1)
```

### 4.5 HIL Jenkins Pipeline Stage

```groovy
stage('HIL Test') {
    agent { label 'hil-node' }  // 指定有 HIL 硬件的 Agent
    when {
        anyOf {
            branch 'main'
            triggeredBy 'TimerTrigger'  // 每日 nightly
        }
    }
    steps {
        script {
            // 下载已构建的固件
            sh '''
                curl -f -u ${NEXUS_CREDS} \
                     -O ${ARTIFACT_REPO}/${BRANCH}/${GIT_COMMIT_SHORT}/firmware.bin
                sha256sum -c firmware.bin.sha256  // 校验完整性
            '''

            // 1. 硬重启目标板卡
            sh 'python3 scripts/power_control.py cycle RELAY1'
            sleep(5)

            // 2. 烧录固件
            sh 'bash scripts/flash_board.sh firmware.bin stm32f4 stlink'

            // 3. 重启进入测试模式
            sh 'python3 scripts/power_control.py cycle RELAY1'

            // 4. 运行串口自动化测试
            sh 'python3 scripts/hil_serial_test.py /dev/ttyUSB0'
        }
    }
    post {
        always {
            junit 'test/results/hil_results.xml'
            archiveArtifacts artifacts: 'test/results/**'
            // 测试结束后确保板卡上电（不影响其他测试）
            sh 'python3 scripts/power_control.py on RELAY1 || true'
        }
    }
}
```

---

## 5. 常见问题与解决

### 问题 1：Unity 测试在 x86 CI 机器上编译失败（交叉编译相关）

**现象**：单元测试使用了硬件相关头文件，在 x86 上无法编译。

**解决方案**：将硬件层通过 Mock 隔离。

```c
// 不要在 UT 中包含硬件寄存器头文件
// 错误做法：
// #include "stm32f4xx_hal.h"

// 正确做法：通过 Mock 隔离
// #include "mock_uart_hal.h"   ← CMock 生成的 mock
```

### 问题 2：QEMU 测试挂起不退出

**现象**：QEMU 进程运行超时，固件进入无限循环。

**解决**：在固件中添加"测试结束"信号输出：

```c
// 在固件测试入口点
void run_ci_tests(void) {
    int failed = 0;
    failed += test_uart_module();
    failed += test_gpio_module();

    // 输出结束信号（QEMU 脚本检测这个字符串）
    if (failed == 0) {
        printf("ALL TESTS PASSED\n");
    } else {
        printf("TESTS FAILED: %d\n", failed);
    }

    // 触发 QEMU 退出（写特殊地址或使用 semihosting）
    exit(failed);  // 对于支持 semihosting 的配置
}
```

### 问题 3：HIL 测试板卡烧录失败

**现象**：
```
Error: unable to open ftdi device
```

**排查步骤**：

```bash
# 1. 检查 USB 设备识别
lsusb | grep -i "stlink\|jlink\|cmsis"

# 2. 检查设备权限
ls -la /dev/bus/usb/...
# 如果权限不足，添加 udev 规则

# 添加 udev 规则（以 ST-Link 为例）
cat > /etc/udev/rules.d/49-stlink.rules << 'EOF'
SUBSYSTEM=="usb", ATTR{idVendor}=="0483", ATTR{idProduct}=="374b", MODE="0666", GROUP="plugdev"
EOF
sudo udevadm control --reload-rules
sudo udevadm trigger

# 3. 将 jenkins 用户加入 plugdev 组
sudo usermod -aG plugdev jenkins

# 4. 测试 OpenOCD 连接
openocd -f interface/stlink.cfg -f target/stm32f4x.cfg -c "init; halt; exit"
```

### 问题 4：HIL 串口设备被占用

**现象**：
```
serial.serialutil.SerialException: [Errno 16] could not open port /dev/ttyUSB0
```

**解决**：

```bash
# 检查哪个进程占用
fuser /dev/ttyUSB0

# 强制释放（谨慎）
fuser -k /dev/ttyUSB0

# 更好的方案：在 Orchestrator 层实现硬件锁（见第 12 章）
# 确保同一时间只有一个 Jenkins 任务使用该串口
```

---

## 6. 日志与性能监控

### 6.1 测试报告收集

```groovy
// Pipeline 中统一收集各层测试报告
post {
    always {
        junit 'test/results/**/*.xml'
        // 覆盖率报告（需要 Coverage 插件）
        publishHTML(target: [
            reportDir:   'test/results',
            reportFiles: 'coverage.html',
            reportName:  '代码覆盖率报告'
        ])
    }
}
```

### 6.2 关键测试指标

| 指标 | 目标值 | 告警阈值 | 说明 |
|---|---|---|---|
| 单元测试通过率 | 100% | < 100% | 任何失败都需要修复 |
| 代码覆盖率（行覆盖） | > 70% | < 60% | 覆盖率趋势下降需关注 |
| 单元测试执行时间 | < 2 分钟 | > 5 分钟 | 测试太慢影响反馈速度 |
| QEMU 测试通过率 | > 98% | < 95% | 偶发失败需要分析原因 |
| HIL 测试通过率 | > 95% | < 90% | HIL 可能有硬件不稳定问题 |
| HIL 烧录成功率 | > 99% | < 95% | 烧录失败影响测试可信度 |

### 6.3 测试趋势分析

Jenkins 中启用 "Test Result Trend" 插件，在 Dashboard 查看：
- 每次构建的通过/失败测试数量趋势
- 测试执行时间趋势（识别测试变慢的时间点）
- 覆盖率趋势（确保不随需求增加而下降）
