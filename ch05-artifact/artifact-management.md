# 制品管理详解

> 涵盖嵌入式制品定义、版本号规范、Nexus 部署配置、发布自动化、常见问题与监控。

---

## 1. 制品清单与规范

### 1.1 嵌入式标准输出物

| 文件 | 必须保留 | 说明 |
|---|---|---|
| `firmware.bin` | 是 | 主固件，烧录到目标设备 |
| `bootloader.bin` | 是（如适用） | BootLoader |
| `rootfs.img` | 是（Linux 系统） | 根文件系统镜像 |
| `sdk.tar.gz` | 是（如提供 SDK） | 软件开发包 |
| `symbols.map` / `.elf` | **必须** | 调试符号，用于 crash 分析 |
| `build.log` | **必须** | 构建日志，用于问题复现 |
| `*.sha256` | **必须** | SHA256 校验文件，防传输损坏 |

### 1.2 版本号规范

**推荐格式**：
```
{产品}-{语义版本}-{commit-short}-{日期}.{扩展名}

示例：
router-v1.2.3-abc1234-20260421.bin
sdk-v2.0.0-def5678-20260421.tar.gz
bootloader-v1.0.5-ghi9012-20260421.bin
```

**语义版本规则（SemVer）**：

| 版本段 | 含义 | 变更触发条件 |
|---|---|---|
| MAJOR（主版本） | 不兼容变更 | 接口破坏性修改、硬件不兼容 |
| MINOR（次版本） | 向后兼容新功能 | 新增功能，旧版兼容 |
| PATCH（补丁版本） | Bug 修复 | 仅修复缺陷，无新功能 |

**Tag 命名规则**：
```
v1.2.3        → 正式发布版本
v1.2.3-rc1    → 候选发布版本（Release Candidate）
v1.2.3-dev1   → 开发版本（不对外发布）
```

### 1.3 制品目录结构（Nexus / Artifactory）

```
firmware/
├── {product}/
│   ├── {branch}/
│   │   ├── {commit-short}/
│   │   │   ├── firmware.bin
│   │   │   ├── firmware.bin.sha256
│   │   │   ├── bootloader.bin
│   │   │   ├── symbols.map
│   │   │   └── build.log
│   │   └── latest/               ← 软链接或重定向，指向最新 commit
│   └── tags/
│       ├── v1.2.3/
│       │   └── firmware.bin      ← 正式发布制品
│       └── v1.2.2/
```

---

## 2. 软硬件准备

### 2.1 Nexus Repository 服务器

| 项目 | 最低要求 | 推荐配置 |
|---|---|---|
| CPU | 4 核 | 8 核 |
| 内存 | 8 GB | 16 GB |
| 磁盘 | 500 GB HDD | 5 TB HDD（制品积累快） |
| 操作系统 | Ubuntu 22.04 | Ubuntu 22.04 |
| JDK | OpenJDK 17 | OpenJDK 17 |
| 网络 | 内网 1Gbps | 内网 10Gbps（大固件传输） |

### 2.2 磁盘规划

```
/nexus-data/        ← Nexus 数据目录（独立挂载点，建议 RAID）
    ├── blobs/      ← 制品二进制存储（主要占用空间）
    ├── db/         ← 元数据数据库
    └── tmp/        ← 临时文件
```

---

## 3. Nexus Repository 部署

### 3.1 安装 Nexus

```bash
# 1. 安装 JDK 17
sudo apt-get install -y openjdk-17-jdk

# 2. 创建 nexus 用户
sudo useradd -r -m -s /bin/bash nexus
sudo mkdir -p /opt/nexus /nexus-data
sudo chown nexus:nexus /opt/nexus /nexus-data

# 3. 下载 Nexus OSS
NEXUS_VERSION="3.68.0-04"
wget "https://download.sonatype.com/nexus/3/nexus-${NEXUS_VERSION}-unix.tar.gz" \
     -O /tmp/nexus.tar.gz

sudo tar xzf /tmp/nexus.tar.gz -C /opt/nexus --strip-components=1

# 4. 配置 Nexus 数据目录
cat > /opt/nexus/bin/nexus.vmoptions << 'EOF'
-Xms2703m
-Xmx2703m
-XX:MaxDirectMemorySize=2703m
-XX:+UnlockDiagnosticVMOptions
-XX:+LogVMOutput
-XX:LogFile=../sonatype-work/nexus3/log/jvm.log
-XX:-OmitStackTraceInFastThrow
-Djava.net.preferIPv4Stack=true
-Dkaraf.home=.
-Dkaraf.base=.
-Dkaraf.etc=etc/karaf
-Djava.util.logging.config.file=etc/karaf/java.util.logging.properties
-Dkaraf.data=/nexus-data
-Dkaraf.log=/nexus-data/log
-Djava.io.tmpdir=/nexus-data/tmp
EOF

# 5. 创建 systemd 服务
cat > /etc/systemd/system/nexus.service << 'EOF'
[Unit]
Description=Nexus Repository Manager
After=network.target

[Service]
Type=forking
User=nexus
Group=nexus
ExecStart=/opt/nexus/bin/nexus start
ExecStop=/opt/nexus/bin/nexus stop
Restart=on-failure
LimitNOFILE=65536

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable nexus
sudo systemctl start nexus

# 6. 查看初始管理员密码
cat /nexus-data/admin.password
```

### 3.2 创建制品仓库（Raw Repository）

```
访问 http://nexus.internal:8081
登录后：Settings → Repositories → Create repository → raw (hosted)

配置：
  Name: firmware
  Blob store: default
  Deployment policy: Allow redeploy（允许覆盖，用于 latest 更新）
  Strict Content Type Validation: false
```

### 3.3 创建 Nexus 用户

```
Settings → Security → Users → Create local user

创建两个用户：
1. ci-uploader（用于 Jenkins 上传）：
   - Roles: nx-repository-view-raw-firmware-*
   - 允许：read, browse, add, edit

2. developer（用于开发者下载）：
   - Roles: nx-repository-view-raw-firmware-read
   - 允许：read, browse
```

---

## 4. Jenkins Pipeline 集成制品上传

### 4.1 打包与上传 Stage

```groovy
stage('Package') {
    steps {
        sh '''
            mkdir -p dist

            # 收集制品
            cp build/firmware.bin     dist/${BUILD_VERSION}.bin
            cp build/bootloader.bin   dist/${BUILD_VERSION}-bootloader.bin   2>/dev/null || true
            cp build/symbols.map      dist/${BUILD_VERSION}.map
            cp build/firmware.elf     dist/${BUILD_VERSION}.elf
            cp ${WORKSPACE}/build.log dist/${BUILD_VERSION}.build.log        2>/dev/null || true

            # 生成 SHA256 校验
            for f in dist/*.bin; do
                sha256sum "$f" > "${f}.sha256"
            done

            ls -la dist/
        '''
    }
}

stage('Artifact Upload') {
    when {
        anyOf {
            branch 'main'
            branch 'develop'
            branch pattern: 'release/.*', comparator: 'REGEXP'
        }
    }
    steps {
        withCredentials([usernamePassword(
            credentialsId: 'nexus-ci-uploader',
            usernameVariable: 'NEXUS_USER',
            passwordVariable: 'NEXUS_PASS'
        )]) {
            sh '''
                NEXUS_BASE="http://nexus.internal:8081/repository/firmware"
                ARTIFACT_PATH="${PRODUCT}/${BRANCH}/${GIT_COMMIT_SHORT}"

                # 上传所有制品
                for f in dist/*; do
                    FILENAME=$(basename "$f")
                    curl -f -u "${NEXUS_USER}:${NEXUS_PASS}" \
                         --upload-file "$f" \
                         "${NEXUS_BASE}/${ARTIFACT_PATH}/${FILENAME}"
                    echo "Uploaded: ${ARTIFACT_PATH}/${FILENAME}"
                done

                # 更新 latest 标记（写入 latest.txt 记录当前最新 commit）
                echo "${GIT_COMMIT_SHORT}" | \
                    curl -f -u "${NEXUS_USER}:${NEXUS_PASS}" \
                         --upload-file - \
                         "${NEXUS_BASE}/${PRODUCT}/${BRANCH}/latest.txt"
            '''
        }
    }
}
```

### 4.2 Tag 触发正式发布

```groovy
stage('Release Upload') {
    when {
        buildingTag()  // 仅 git tag 触发时执行
        tag pattern: 'v\\d+\\.\\d+\\.\\d+', comparator: 'REGEXP'
    }
    steps {
        withCredentials([usernamePassword(
            credentialsId: 'nexus-ci-uploader',
            usernameVariable: 'NEXUS_USER',
            passwordVariable: 'NEXUS_PASS'
        )]) {
            sh '''
                NEXUS_BASE="http://nexus.internal:8081/repository/firmware"
                TAG_VERSION="${TAG_NAME}"   # 如 v1.2.3

                # 上传到 tags 目录（永久保存）
                for f in dist/*.bin dist/*.map; do
                    FILENAME=$(basename "$f")
                    curl -f -u "${NEXUS_USER}:${NEXUS_PASS}" \
                         --upload-file "$f" \
                         "${NEXUS_BASE}/${PRODUCT}/tags/${TAG_VERSION}/${FILENAME}"
                done

                echo "Release ${TAG_VERSION} published to Nexus"
            '''
        }

        // 发送发布通知
        emailext(
            subject: "[Release] ${PRODUCT} ${TAG_NAME} published",
            body: """
新版本已发布！

产品: ${PRODUCT}
版本: ${TAG_NAME}
Commit: ${GIT_COMMIT_SHORT}
制品地址: http://nexus.internal:8081/repository/firmware/${PRODUCT}/tags/${TAG_NAME}/

构建详情: ${BUILD_URL}
""",
            to: 'team@internal.com'
        )
    }
}
```

---

## 5. 下载与验证制品

```bash
#!/bin/bash
# scripts/download_firmware.sh
# 用法：./download_firmware.sh develop abc1234

BRANCH=${1:-develop}
COMMIT=${2:-}
PRODUCT=${3:-router}
NEXUS_BASE="http://nexus.internal:8081/repository/firmware"

if [ -z "$COMMIT" ]; then
    # 获取 latest commit
    COMMIT=$(curl -s "${NEXUS_BASE}/${PRODUCT}/${BRANCH}/latest.txt")
    echo "Latest commit: ${COMMIT}"
fi

ARTIFACT_PATH="${PRODUCT}/${BRANCH}/${COMMIT}"

# 下载固件
curl -f -O "${NEXUS_BASE}/${ARTIFACT_PATH}/${PRODUCT}-*-${COMMIT}-*.bin"
curl -f -O "${NEXUS_BASE}/${ARTIFACT_PATH}/${PRODUCT}-*-${COMMIT}-*.bin.sha256"

# 验证 SHA256
sha256sum -c *.sha256 && echo "Checksum: OK" || { echo "Checksum: FAILED"; exit 1; }

echo "Firmware downloaded and verified."
```

---

## 6. 常见问题与解决

### 问题 1：制品上传失败（401 Unauthorized）

```bash
# 检查 Nexus 凭据
curl -u "ci-uploader:password" \
     http://nexus.internal:8081/repository/firmware/ \
     -I

# 确认 Jenkins Credentials 配置正确
# Manage Jenkins → Credentials → 检查 nexus-ci-uploader 的用户名密码
```

### 问题 2：制品上传后 SHA256 校验失败

**原因**：文件在上传过程中损坏（网络不稳定或 HTTP 截断）。

```bash
# 在下载后立即验证
curl -f -O http://nexus.internal:8081/.../firmware.bin
curl -f -O http://nexus.internal:8081/.../firmware.bin.sha256
sha256sum -c firmware.bin.sha256

# 如果失败，重新下载
# 在 CI 中设置 curl 重试
curl --retry 3 --retry-delay 5 -f -O http://...
```

### 问题 3：Nexus 磁盘满

```bash
# 查看磁盘使用
df -h /nexus-data

# Nexus 中配置清理策略（Cleanup Policy）
# Settings → Repository → Cleanup Policies → Create Cleanup Policy
# 例：保留最近 90 天的制品，删除更早的

# 手动触发清理任务
# Settings → System → Tasks → Run "Cleanup service"

# 同时配置 Compact Blob Store Task（实际释放磁盘空间）
# Settings → System → Tasks → "Compact blob store"
```

### 问题 4：同一 commit 制品被覆盖

**解决**：在 Nexus 仓库配置中将 Deployment policy 改为 **Disable redeploy**（正式发布仓库）。

开发分支制品可以 Allow redeploy（develop/latest 会更新），但 tags/ 目录应禁止覆盖。

---

## 7. 日志与监控

### 7.1 Nexus 关键日志

```bash
# 访问日志（记录所有上传/下载请求）
tail -f /nexus-data/log/nexus.log | grep -i "PUT\|GET\|error"

# 任务日志
tail -f /nexus-data/log/tasks/

# 系统日志
journalctl -u nexus -f
```

### 7.2 监控指标

| 指标 | 目标值 | 告警阈值 |
|---|---|---|
| 磁盘使用率 | < 70% | > 85% |
| 制品上传成功率 | 100% | < 98% |
| 下载响应时间 | < 5 秒 | > 30 秒 |
| Nexus 服务可用性 | 99.9% | 连续 2 次检测失败 |

```bash
# 简单可用性检测脚本（加入 cron 或监控系统）
curl -f -s -o /dev/null http://nexus.internal:8081/service/rest/v1/status \
    && echo "Nexus: OK" \
    || echo "Nexus: UNREACHABLE"
```
