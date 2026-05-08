# 规模化落地路径详解

> 从单 Jenkins 体系平滑迁移到多 Jenkins 集群的分步骤操作指南。

---

## 迁移前准备

### 环境基线文档

在开始迁移前，记录当前体系的状态（作为回滚基准）：

```bash
#!/bin/bash
# scripts/baseline_snapshot.sh
# 迁移前执行，记录当前状态

echo "=== CI Baseline Snapshot $(date) ==="

echo "--- Jenkins Jobs ---"
curl -s http://jenkins.internal:8080/api/json \
    --user admin:token | python3 -m json.tool | grep '"name"'

echo "--- GitLab Webhooks ---"
# 手动记录各 GitLab 项目的 webhook 配置
echo "请手动记录以下信息："
echo "  GitLab → 各项目 → Settings → Integrations → Jenkins CI"
echo "  记录：URL、Project name、触发事件配置"

echo "--- Nexus Repositories ---"
curl -s http://nexus.internal:8081/service/rest/v1/repositories \
    --user admin:password | python3 -m json.tool | grep '"name"'

echo "=== Snapshot Complete ==="
```

---

## Step 1：部署 Orchestrator（透传模式）

### 1.1 目标

```
迁移前：GitLab Webhook → Jenkins（单实例）
Step 1后：GitLab Webhook → Orchestrator → Jenkins（单实例，行为不变）
```

### 1.2 操作步骤

```bash
# 1. 部署 Orchestrator 服务（详见 Phase 4 指南）
sudo systemctl start orchestrator

# 2. 验证 Orchestrator 正常响应
curl http://orchestrator.internal:8090/health
# 期望：{"status": "ok", "mode": "passthrough-step1"}

# 3. 修改 GitLab Webhook 指向 Orchestrator
# 注意：先在一个项目上测试，确认正常再全面推广
```

### 1.3 验收标准

```
□ Orchestrator 服务稳定运行 24 小时
□ GitLab Webhook 触发 Orchestrator，Orchestrator 转发到 Jenkins
□ 构建结果与直接触发 Jenkins 完全一致
□ 构建触发延迟增加 < 5 秒
```

### 1.4 回滚操作

```bash
# GitLab → 项目 → Settings → Integrations
# 修改 Jenkins CI URL 从 Orchestrator 改回原 Jenkins
# 例：http://orchestrator:8090/submit → http://jenkins:8080/project/firmware-build
```

---

## Step 2：拆分 Jenkins-HIL

### 2.1 目标

```
Step 1后：Orchestrator → Jenkins-Origin（所有任务）
Step 2后：Orchestrator → Jenkins-HIL（HIL任务）
                       → Jenkins-Origin（其他任务）
```

### 2.2 操作步骤

```bash
# 1. 部署 Jenkins-HIL（参考 Phase 4 指南）
# 在 HIL 控制主机上安装 Jenkins，连接 HIL Agent

# 2. 在 Jenkins-HIL 上创建 HIL 测试 Job（firmware-hil-test）
# 复制原 Jenkins-Origin 上的 HIL Job 配置

# 3. 并行运行验证（2 周）：
# 同时在 Jenkins-Origin 和 Jenkins-HIL 上各跑一遍 HIL 测试
# 对比测试结果是否一致

# 4. 验证一致后，更新 Orchestrator 路由配置
# 修改 route_task 函数，将 task_type="hil" 路由到 "jenkins-hil"
sudo systemctl restart orchestrator

# 5. 观察 1 周，确认稳定
```

### 2.3 验收标准

```
□ Jenkins-HIL 可以独立完成 HIL 测试
□ HIL 测试结果与原 Jenkins-Origin 一致（至少 10 次对比）
□ 原 Jenkins-Origin 不再处理 HIL 任务
□ 其他任务（编译、UT）不受影响
```

---

## Step 3：拆分编译 Jenkins

### 3.1 目标

```
Step 2后：Orchestrator → Jenkins-HIL（HIL）
                       → Jenkins-Origin（ARM编译 + 其他）

Step 3后：Orchestrator → Jenkins-ARM（ARM编译）
                       → Jenkins-X86（x86编译）
                       → Jenkins-HIL（HIL）
                       → Jenkins-Origin（fallback）
```

### 3.2 迁移验证脚本

```bash
#!/bin/bash
# scripts/validate_migration.sh
# 迁移 Step 3 后的自动化验证

echo "=== Migration Validation ==="

# 触发一个 ARM 构建任务到 Orchestrator
BUILD_ID=$(curl -s -X POST http://orchestrator:8090/submit \
    -H "Content-Type: application/json" \
    -d '{"job_name":"firmware-build","arch":"arm","task_type":"build","priority":"normal","params":{"BOARD":"board_a","BRANCH":"develop"}}' \
    | python3 -c "import sys,json; print(json.load(sys.stdin)['task_id'])")

echo "Submitted task: ${BUILD_ID}"

# 轮询等待完成
for i in $(seq 1 30); do
    STATUS=$(curl -s http://orchestrator:8090/status/${BUILD_ID} \
        | python3 -c "import sys,json; print(json.load(sys.stdin).get('status','pending'))")
    echo "  Status: ${STATUS}"
    if [ "${STATUS}" = "SUCCESS" ] || [ "${STATUS}" = "FAILED" ]; then
        break
    fi
    sleep 60
done

# 验证是在 Jenkins-ARM 上执行的
JENKINS=$(curl -s http://orchestrator:8090/status/${BUILD_ID} \
    | python3 -c "import sys,json; print(json.load(sys.stdin).get('jenkins','unknown'))")

if [ "${JENKINS}" = "jenkins-arm" ]; then
    echo "✓ Task correctly routed to jenkins-arm"
else
    echo "✗ Task was NOT routed to jenkins-arm (got: ${JENKINS})"
    exit 1
fi

if [ "${STATUS}" = "SUCCESS" ]; then
    echo "✓ Build succeeded"
else
    echo "✗ Build failed"
    exit 1
fi

echo "=== Validation PASSED ==="
```

---

## Step 4：引入统一 Artifact Repo

### 4.1 制品迁移策略

```bash
#!/bin/bash
# scripts/migrate_artifacts.sh
# 将旧 Jenkins 本地 workspace 中的制品迁移到 Nexus

JENKINS_URL="http://jenkins-origin:8080"
NEXUS_URL="http://nexus.internal:8081/repository/firmware"
PRODUCT="router"

# 获取最近 30 个成功构建
curl -s "${JENKINS_URL}/job/firmware-build/api/json?tree=builds[number,result,artifacts]{0,30}" \
    --user admin:token | python3 -c "
import json, sys
data = json.load(sys.stdin)
for b in data['builds']:
    if b['result'] == 'SUCCESS':
        print(b['number'])
" | while read BUILD_NUM; do
    echo "Migrating build #${BUILD_NUM}..."
    # 下载并重新上传（如果制品还在 Jenkins workspace）
    # 注意：Jenkins workspace 可能已被 cleanWs() 清理
    # 此步骤主要针对还在 Jenkins 本地的制品
done
```

### 4.2 Jenkinsfile 统一制品路径

```bash
# 修改所有 Jenkins 实例上的 Jenkinsfile 环境变量
# 从：
# ARTIFACT_REPO = 'http://jenkins-origin:8080/job/firmware-build/artifacts'
# 改为：
# ARTIFACT_REPO = 'http://nexus.internal:8081/repository/firmware'

# 使用 Jenkins 全局环境变量（推荐）：
# Manage Jenkins → Configure System → Global Properties → Environment variables
# 添加：ARTIFACT_REPO = http://nexus.internal:8081/repository/firmware
```

---

## Step 5（可选）：引入 Kubernetes

### 评估标准

在进行 Step 5 前，确认满足以下条件：

```
□ Jenkins Agent 数量超过 20 个，或
□ 构建频率超过 100 次/天，且当前 Agent 经常满载
□ 团队有 Kubernetes 运维能力（至少 1 名 K8s 工程师）
□ 已有生产级 Kubernetes 集群
□ HIL 测试已在 Step 2 独立到专用 Jenkins-HIL（不受影响）
```

如果不满足以上条件，**建议停在 Step 4**，不要强行引入 Kubernetes。

---

## 迁移期间监控

### 关键监控命令

```bash
# 实时监控 Orchestrator 状态
watch -n 5 "curl -s http://orchestrator:8090/queue/stats | python3 -m json.tool"

# 实时监控各 Jenkins 负载
watch -n 10 "
for j in jenkins-origin jenkins-arm jenkins-hil; do
    STATUS=\$(curl -s http://\${j}:8080/computer/api/json --user admin:token \
             | python3 -c 'import sys,json; d=json.load(sys.stdin); print(f\"{d.get(\"busyExecutors\",0)}/{d.get(\"totalExecutors\",0)}\")' 2>/dev/null || echo 'offline')
    echo \"\${j}: \${STATUS}\"
done
"

# 查看最近迁移后的任务状态
redis-cli -h redis.internal KEYS "task:*" | head -20 | while read key; do
    STATUS=$(redis-cli -h redis.internal HGET "$key" status)
    JENKINS=$(redis-cli -h redis.internal HGET "$key" jenkins)
    echo "${key}: status=${STATUS}, jenkins=${JENKINS}"
done
```

### 迁移异常处置

| 异常 | 判断 | 处置 |
|---|---|---|
| Orchestrator 崩溃 | 服务不响应 | 回滚到直接 webhook → Jenkins |
| 构建路由错误 | 任务到了错误的 Jenkins | 修改 route_task 逻辑，重启 Orchestrator |
| 构建结果不一致 | 新旧 Jenkins 结果不同 | 暂停迁移，排查工具链/环境差异 |
| 制品找不到 | 下游 Job 找不到上游产出 | 检查 Nexus 路径规范一致性 |
