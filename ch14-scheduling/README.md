# 第 14 章　调度策略设计

> **定位**：设计优先级队列、限流和 Fallback 机制，保障 hotfix 响应速度。

---

## 调度策略三要素

### 优先级队列

```
P0 → hotfix（最高，立即插队）
P1 → release（发布构建，优先处理）
P2 → normal（普通 CI，按序）
P3 → nightly（夜间，利用空闲）
```

### 限流配置

```
ARM 编译最大并发   = 5
HIL 测试最大并发  = 2（受硬件数量限制）
x86 编译最大并发  = 10
```

### Fallback 机制

```
Jenkins-ARM-Primary 满载 → fallback 到 Jenkins-ARM-Secondary
Jenkins-Test 宕机       → 任务暂存队列，节点恢复后继续
HIL 硬件全占用         → 等待队列（最长 10 分钟后告警）
```

---

## 本章文档

| 文档 | 内容 |
|---|---|
| [scheduling-strategy.md](./scheduling-strategy.md) | 优先级队列实现、限流配置、Fallback 机制、动态调度策略 |
