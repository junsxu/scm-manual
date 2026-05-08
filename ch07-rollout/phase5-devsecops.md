# Phase 5：DevSecOps（长期持续）

> **目标**：将安全扫描、覆盖率分析、性能基准测试接入 CI，形成持续质量改进机制。
>
> **特点**：本 Phase 没有固定结束时间，是体系持续演进的长期工作。

---

## 概述

Phase 5 在前 4 个 Phase 的基础上，将 CI 从"构建验证"升级为"质量保障平台"。

**四个子方向（可并行推进）**：
1. **安全扫描**：SAST 静态应用安全测试 + 依赖漏洞检测
2. **覆盖率分析**：代码覆盖率接入 CI，设定门禁
3. **自动回归体系**：将历史 bug 转化为自动化测试用例
4. **性能基准测试**：关键路径的性能指标自动化测试

---

## 1. 安全扫描

### 1.1 SAST（静态应用安全测试）

**推荐工具**：

| 工具 | 适用场景 | 集成方式 |
|---|---|---|
| Semgrep | 通用代码安全规则 | Docker + Jenkins |
| cppcheck | C/C++ 代码质量 + 安全 | 已在 Phase 2 接入，扩展安全规则 |
| Flawfinder | C/C++ 安全漏洞检测 | Jenkins Shell |
| clang-tidy | C/C++ 代码分析 | Docker 镜像内 |

#### Semgrep 接入

```bash
# 在 Docker 镜像中安装 Semgrep
pip3 install semgrep

# Semgrep 扫描（使用嵌入式 C 规则集）
semgrep \
    --config "p/c" \          # C 语言规则
    --config "p/security" \   # 安全规则
    --json \
    --output semgrep-results.json \
    src/
```

#### Flawfinder 接入

```bash
# 安装
pip3 install flawfinder

# 扫描（关注高风险函数：strcpy, sprintf, gets 等）
flawfinder \
    --html \
    --minlevel=3 \    # 只报告 level 3+ 的问题（1-5，5 最严重）
    src/ > reports/flawfinder.html

# 生成 CSV 用于趋势分析
flawfinder --csv --minlevel=1 src/ > reports/flawfinder.csv
```

#### Jenkinsfile 中集成安全扫描

```groovy
stage('Security Scan') {
    parallel {
        stage('SAST - Semgrep') {
            steps {
                sh '''
                    mkdir -p reports
                    semgrep \
                        --config "p/c" \
                        --config "p/security" \
                        --json \
                        --output reports/semgrep.json \
                        src/ || true   # 发现问题不中断构建（先收集再决策）
                '''
            }
            post {
                always {
                    // 解析 semgrep.json 并上报到 Warnings Next Generation 插件
                    recordIssues(
                        tools: [jsonParser(pattern: 'reports/semgrep.json')]
                    )
                }
            }
        }

        stage('SAST - cppcheck Security') {
            steps {
                sh '''
                    cppcheck \
                        --enable=all \
                        --xml --xml-version=2 \
                        --suppressions-list=.cppcheck-suppressions \
                        src/ 2> reports/cppcheck-security.xml || true
                '''
            }
            post {
                always {
                    recordIssues(tools: [cppCheck(pattern: 'reports/cppcheck-security.xml')])
                }
            }
        }

        stage('SAST - Flawfinder') {
            steps {
                sh '''
                    flawfinder --csv --minlevel=3 src/ > reports/flawfinder.csv || true
                '''
            }
        }
    }
}
```

### 1.2 依赖漏洞检测

```bash
# 检查第三方依赖（Git submodule）中的已知 CVE

# 方案 1：使用 OSV-Scanner（Google 开源）
# 安装
wget https://github.com/google/osv-scanner/releases/latest/download/osv-scanner_linux_amd64 \
    -O /usr/local/bin/osv-scanner
chmod +x /usr/local/bin/osv-scanner

# 扫描
osv-scanner \
    --format json \
    --output reports/osv-scan.json \
    --recursive \
    third_party/

# 方案 2：检查 submodule 的最后更新时间（发现长期未更新的依赖）
git submodule foreach 'echo "$name: $(git log -1 --format=%ai)"'
```

```groovy
stage('Dependency Vulnerability Scan') {
    when {
        anyOf {
            branch 'main'
            branch 'develop'
        }
    }
    steps {
        sh '''
            osv-scanner \
                --format json \
                --output reports/osv-scan.json \
                --recursive \
                third_party/ || true

            # 检查高严重级漏洞（CRITICAL/HIGH）
            python3 - << 'PYTHON'
import json, sys

with open("reports/osv-scan.json") as f:
    data = json.load(f)

critical = []
for result in data.get("results", []):
    for pkg in result.get("packages", []):
        for vuln in pkg.get("vulnerabilities", []):
            severity = vuln.get("database_specific", {}).get("severity", "")
            if severity in ("CRITICAL", "HIGH"):
                critical.append({
                    "id": vuln["id"],
                    "severity": severity,
                    "package": pkg.get("package", {}).get("name", "unknown")
                })

if critical:
    print(f"WARNING: Found {len(critical)} CRITICAL/HIGH vulnerabilities:")
    for v in critical:
        print(f"  [{v['severity']}] {v['id']} in {v['package']}")
    # Phase 5 初期：警告但不阻断构建
    # 后期可改为 sys.exit(1) 设为门禁
else:
    print("No CRITICAL/HIGH vulnerabilities found")
PYTHON
        '''
    }
}
```

---

## 2. 覆盖率分析

### 2.1 gcov + gcovr 集成

```c
// 在 CMakeLists.txt 的测试构建中启用覆盖率
if(BUILD_TESTS AND ENABLE_COVERAGE)
    target_compile_options(test_uart PRIVATE --coverage -fprofile-arcs -ftest-coverage)
    target_link_options(test_uart PRIVATE --coverage)
endif()
```

```makefile
# Makefile 覆盖率相关 target
coverage: test
    # 收集覆盖率数据
    gcovr \
        -r . \
        --exclude 'test/.*' \
        --exclude 'third_party/.*' \
        --html --html-details -o reports/coverage/coverage.html \
        --xml reports/coverage.xml \
        --json reports/coverage.json \
        --print-summary

    # 提取覆盖率百分比（用于门禁判断）
    python3 -c "
import json
with open('reports/coverage.json') as f:
    data = json.load(f)
line_rate = data['line_percent']
print(f'Line Coverage: {line_rate:.1f}%')
if line_rate < 70:
    print('FAIL: Coverage below 70% threshold')
    exit(1)
print('PASS: Coverage meets minimum threshold')
"
```

### 2.2 Jenkinsfile 集成覆盖率

```groovy
stage('Coverage') {
    steps {
        sh 'make coverage'
    }
    post {
        always {
            // 发布 HTML 覆盖率报告
            publishHTML(target: [
                allowMissing: false,
                alwaysLinkToLastBuild: true,
                keepAll: true,
                reportDir: 'reports/coverage',
                reportFiles: 'coverage.html',
                reportName: '代码覆盖率报告'
            ])

            // Cobertura 格式接入 Coverage 插件（趋势图）
            cobertura coberturaReportFile: 'reports/coverage.xml',
                      onlyStable: false,
                      failNoReports: false,
                      failUnhealthy: false,
                      lineCoverageTargets: '70, 65, 60'  // healthy, unstable, failing
        }
    }
}
```

### 2.3 覆盖率门禁策略

| 门禁类型 | 策略 | 说明 |
|---|---|---|
| feature/* 分支 | 警告不阻断 | 新功能开发阶段允许覆盖率低 |
| develop 分支 | 覆盖率不得低于前次 | 防止覆盖率下降 |
| main 分支 | 覆盖率 ≥ 70% | 硬门禁 |
| release 分支 | 覆盖率 ≥ 75% | 发布前要求更高 |

---

## 3. 自动回归体系

### 3.1 Bug 转测试用例流程

```
1. 发现 Bug（现场或客户反馈）
2. 定位根因
3. 编写复现最小化测试用例（Unity）
4. 将测试用例提交到 test/regression/ 目录
5. CI 自动运行回归测试
6. Bug 修复后，测试用例作为永久防护网
```

### 3.2 回归测试目录结构

```
test/
├── unit/             ← 单元测试
├── integration/      ← 集成测试
└── regression/       ← 回归测试（每个 bug 一个文件）
    ├── BUG-001_uart_buffer_overflow.c
    ├── BUG-012_gpio_race_condition.c
    └── BUG-023_flash_write_corruption.c
```

```c
// test/regression/BUG-001_uart_buffer_overflow.c
// 对应 Jira 工单 BUG-001：UART 缓冲区溢出导致系统重启

#include "unity.h"
#include "mock_uart_hal.h"
#include "uart_driver.h"

void setUp(void) { uart_init(); }
void tearDown(void) { uart_deinit(); }

// 回归测试：发送超过 UART_BUF_SIZE 的数据不应导致溢出
void test_BUG001_uart_send_large_data_no_overflow(void) {
    // 发送 UART_BUF_SIZE + 1 字节，确保不崩溃
    char large_buf[UART_BUF_SIZE + 10];
    memset(large_buf, 'A', sizeof(large_buf));

    // 不应该触发 HardFault 或断言
    int result = uart_send(large_buf, sizeof(large_buf));

    // 应该返回截断后发送的字节数，而非段错误
    TEST_ASSERT_GREATER_OR_EQUAL(0, result);
    TEST_ASSERT_LESS_OR_EQUAL(UART_BUF_SIZE, result);
}
```

---

## 4. 性能基准测试

### 4.1 关键性能指标定义

| 指标 | 单位 | 测量方式 | 典型阈值 |
|---|---|---|---|
| 启动时间（Boot Time） | ms | 上电到"系统就绪"的串口输出时间 | < 500ms |
| 中断响应延迟 | μs | GPIO 触发到 ISR 执行时间 | < 10μs |
| 任务调度延迟 | μs | RTOS 任务切换时间 | < 5μs |
| 内存占用 | KB | 运行时 RAM 使用量 | < 80% 可用 RAM |
| Flash 占用 | KB | 固件大小 | < 90% Flash 容量 |
| UART 吞吐量 | KB/s | 数据传输速率 | > 理论值的 95% |

### 4.2 启动时间自动化测量

```python
#!/usr/bin/env python3
# scripts/measure_boot_time.py

import serial
import time
import json
import sys

def measure_boot_time(port: str, baudrate: int = 115200, timeout: float = 10.0) -> dict:
    """测量固件启动时间"""
    results = {}

    with serial.Serial(port, baudrate, timeout=1.0) as ser:
        # 触发硬件重启（通过继电器或 DTR 信号）
        ser.dtr = False
        time.sleep(0.1)
        ser.dtr = True
        ser.reset_input_buffer()

        boot_start = time.monotonic()
        buf = ""
        deadline = time.monotonic() + timeout

        while time.monotonic() < deadline:
            if ser.in_waiting:
                chunk = ser.read(ser.in_waiting).decode(errors='replace')
                buf += chunk

                # 检测关键启动阶段时间戳
                if "HAL Init" in buf and 'hal_init_ms' not in results:
                    results['hal_init_ms'] = (time.monotonic() - boot_start) * 1000

                if "RTOS Start" in buf and 'rtos_start_ms' not in results:
                    results['rtos_start_ms'] = (time.monotonic() - boot_start) * 1000

                if "System ready" in buf and 'system_ready_ms' not in results:
                    results['system_ready_ms'] = (time.monotonic() - boot_start) * 1000
                    break
            else:
                time.sleep(0.01)

    if 'system_ready_ms' not in results:
        results['system_ready_ms'] = timeout * 1000  # 超时
        results['timed_out'] = True

    results['total_boot_ms'] = results.get('system_ready_ms', timeout * 1000)
    return results

def check_thresholds(results: dict, thresholds: dict) -> bool:
    """检查性能指标是否满足阈值"""
    passed = True
    for metric, threshold in thresholds.items():
        value = results.get(metric)
        if value is None:
            print(f"  SKIP: {metric} not measured")
            continue
        status = "PASS" if value <= threshold else "FAIL"
        if status == "FAIL":
            passed = False
        print(f"  {status}: {metric} = {value:.1f} (threshold: {threshold})")
    return passed

if __name__ == '__main__':
    port = sys.argv[1] if len(sys.argv) > 1 else '/dev/ttyUSB0'

    THRESHOLDS = {
        'hal_init_ms':     100,   # HAL 初始化 < 100ms
        'rtos_start_ms':   200,   # RTOS 启动 < 200ms
        'system_ready_ms': 500,   # 系统就绪 < 500ms
    }

    print("=== Boot Time Measurement ===")
    results = measure_boot_time(port)
    print(f"Raw results: {json.dumps(results, indent=2)}")
    print("\n=== Threshold Check ===")
    passed = check_thresholds(results, THRESHOLDS)

    # 输出到 JSON 文件（用于 CI 存档和趋势分析）
    with open("reports/boot_time.json", "w") as f:
        json.dump({**results, **THRESHOLDS, 'passed': passed}, f, indent=2)

    sys.exit(0 if passed else 1)
```

### 4.3 固件大小趋势监控

```bash
#!/bin/bash
# scripts/check_firmware_size.sh

FIRMWARE="build/board_a/release/firmware.bin"
ELF="build/board_a/release/firmware.elf"
MAX_SIZE_KB=512    # 最大允许固件大小（根据 Flash 容量调整）
MAX_RAM_KB=128     # 最大允许 RAM 使用

# 检查固件大小
FIRMWARE_SIZE=$(wc -c < "${FIRMWARE}")
FIRMWARE_KB=$((FIRMWARE_SIZE / 1024))
echo "Firmware size: ${FIRMWARE_KB} KB / ${MAX_SIZE_KB} KB"

if [ ${FIRMWARE_KB} -gt ${MAX_SIZE_KB} ]; then
    echo "FAIL: Firmware size exceeds limit!"
    exit 1
fi

# 分析 Section 大小（RAM 使用）
arm-none-eabi-size "${ELF}"
# 输出格式：text  data  bss  dec  hex  filename

TEXT=$(arm-none-eabi-size "${ELF}" | tail -1 | awk '{print $1}')
DATA=$(arm-none-eabi-size "${ELF}" | tail -1 | awk '{print $2}')
BSS=$(arm-none-eabi-size "${ELF}"  | tail -1 | awk '{print $3}')
RAM_USED=$(( (DATA + BSS) / 1024 ))

echo "RAM usage: ${RAM_USED} KB / ${MAX_RAM_KB} KB"
if [ ${RAM_USED} -gt ${MAX_RAM_KB} ]; then
    echo "FAIL: RAM usage exceeds limit!"
    exit 1
fi

# 输出 JSON 用于趋势存档
cat > reports/firmware_size.json << EOF
{
    "firmware_kb": ${FIRMWARE_KB},
    "text_bytes": ${TEXT},
    "data_bytes": ${DATA},
    "bss_bytes": ${BSS},
    "ram_kb": ${RAM_USED},
    "limits": {
        "firmware_kb": ${MAX_SIZE_KB},
        "ram_kb": ${MAX_RAM_KB}
    },
    "passed": true,
    "commit": "$(git rev-parse --short HEAD)",
    "timestamp": "$(date -u +%Y-%m-%dT%H:%M:%SZ)"
}
EOF

echo "PASS: All size checks passed"
```

### 4.4 性能基准 Jenkins Stage

```groovy
stage('Performance Baseline') {
    when {
        anyOf {
            branch 'develop'
            branch 'main'
            triggeredBy 'TimerTrigger'  // 每日 nightly
        }
    }
    parallel {
        stage('Firmware Size Check') {
            steps {
                sh 'bash scripts/check_firmware_size.sh'
            }
            post {
                always {
                    archiveArtifacts artifacts: 'reports/firmware_size.json'
                }
            }
        }
        stage('Boot Time Test') {
            agent { label 'hil-node' }
            steps {
                sh 'python3 scripts/measure_boot_time.py /dev/ttyUSB0'
            }
            post {
                always {
                    archiveArtifacts artifacts: 'reports/boot_time.json'
                }
            }
        }
    }
}
```

---

## 5. 性能趋势分析（Grafana + InfluxDB）

### 5.1 将性能数据推送到 InfluxDB

```python
#!/usr/bin/env python3
# scripts/push_metrics.py
# 将 CI 性能数据推送到 InfluxDB，在 Grafana 中展示趋势

import json
import requests
import subprocess
import sys

INFLUX_URL  = "http://influxdb.internal:8086"
INFLUX_DB   = "ci_metrics"
INFLUX_TOKEN = "your-influxdb-token"

def push_metric(measurement: str, fields: dict, tags: dict = None):
    tags = tags or {}
    git_hash = subprocess.check_output(
        ['git', 'rev-parse', '--short', 'HEAD']
    ).decode().strip()
    tags['commit'] = git_hash
    tags['branch'] = tags.get('branch', 'unknown')

    # InfluxDB Line Protocol
    tag_str = ','.join(f"{k}={v}" for k, v in tags.items())
    field_str = ','.join(f"{k}={v}" for k, v in fields.items())
    line = f"{measurement},{tag_str} {field_str}"

    resp = requests.post(
        f"{INFLUX_URL}/api/v2/write?org=ci&bucket={INFLUX_DB}&precision=s",
        headers={"Authorization": f"Token {INFLUX_TOKEN}"},
        data=line
    )
    print(f"InfluxDB: {resp.status_code} - {measurement}")

# 推送固件大小
with open("reports/firmware_size.json") as f:
    size_data = json.load(f)

push_metric("firmware_size", {
    "firmware_kb": size_data["firmware_kb"],
    "ram_kb": size_data["ram_kb"],
    "text_bytes": size_data["text_bytes"],
    "bss_bytes": size_data["bss_bytes"],
}, {"board": "board_a", "config": "release"})

# 推送启动时间
with open("reports/boot_time.json") as f:
    boot_data = json.load(f)

if 'system_ready_ms' in boot_data:
    push_metric("boot_time", {
        "system_ready_ms": boot_data["system_ready_ms"],
        "hal_init_ms":     boot_data.get("hal_init_ms", 0),
        "rtos_start_ms":   boot_data.get("rtos_start_ms", 0),
    }, {"board": "board_a"})
```

---

## 6. Phase 5 持续改进清单

```
安全扫描：
□ Semgrep 扫描接入 CI，每次 commit 自动扫描
□ 高危漏洞（CRITICAL）设为 merge 门禁
□ 依赖漏洞扫描每日运行，结果发送给负责人
□ .cppcheck-suppressions 文件维护（白名单，避免误报）

覆盖率：
□ 行覆盖率 > 70%（develop 分支 merge 门禁）
□ 覆盖率趋势在 Grafana 中可见
□ 覆盖率不得逐次降低（与上次对比检查）

回归测试：
□ 所有 P0 Bug 修复后，对应回归测试用例已提交
□ 回归测试独立运行，结果单独上报
□ 回归用例数量趋势（应持续增长）

性能基准：
□ 固件大小检查接入每次构建
□ 启动时间每日 HIL 测试中测量
□ 性能数据推送到 Grafana，可看趋势
□ 性能退化（如固件大小增加 > 10%）触发告警
```

---

## 7. 日志与监控

### 7.1 Phase 5 新增监控维度

| 维度 | 指标 | 告警条件 |
|---|---|---|
| 安全 | 高危漏洞数 | 新增 CRITICAL 漏洞立即告警 |
| 覆盖率 | 行覆盖率 | 连续 3 次构建覆盖率下降 |
| 性能 | 固件大小 | 增幅 > 5%（单次 commit） |
| 性能 | 启动时间 | 增幅 > 10%（周环比） |
| 回归 | 回归测试通过率 | < 100%（任何失败立即告警） |
