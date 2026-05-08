# 附录

> **定位**：可直接复用的配置模板、参考实现与规范速查表，无需逐章阅读即可取用。

---

## 附录索引

| 附录 | 文档 | 内容 |
|---|---|---|
| **附录 A** | [appendix-a-jenkinsfile.md](./appendix-a-jenkinsfile.md) | 最小可用 Jenkinsfile 模板（嵌入式 ARM 项目，可直接使用） |
| **附录 B** | [appendix-b-gerrit-gitlab-sync.md](./appendix-b-gerrit-gitlab-sync.md) | Gerrit ↔ GitLab 单向同步配置（Replication Plugin + Webhook） |
| **附录 C** | [appendix-c-orchestrator.md](./appendix-c-orchestrator.md) | Orchestrator 服务参考实现（Python，可直接部署） |
| **附录 D** | [appendix-d-versioning.md](./appendix-d-versioning.md) | 版本号与制品命名规范速查表 |

---

## 附录与正文章节的对应关系

| 附录 | 主要展开自 |
|---|---|
| 附录 A | [第 3 章 Jenkins Pipeline 设计](../ch03-jenkins-pipeline/) |
| 附录 B | [第 2 章 SCM 层设计](../ch02-scm/) |
| 附录 C | [第 10 章 Orchestration 架构](../ch10-orchestration-arch/)、[第 15 章 迁移指南](../ch15-migration/) |
| 附录 D | [第 5 章 制品管理](../ch05-artifact/) |

---

## 快速取用说明

- **附录 A**：新建嵌入式 Jenkins Job 时，复制此 Jenkinsfile 作为起点，修改 `BOARD`、`TOOLCHAIN` 等环境变量即可
- **附录 B**：配置 Gerrit → GitLab 同步时，照抄 `replication.config` 并按说明替换 URL
- **附录 C**：部署 Orchestrator 时，复制 `main.py`，填入各 Jenkins 实例的地址和 API Token
- **附录 D**：统一团队的制品命名规范，粘贴到 Wiki 或项目 README 中作为强制规范引用
