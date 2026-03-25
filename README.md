# AutoOps

> 基于 Spring AI 的智能问答与运维系统

## 📖 项目简介

企业级智能业务代理系统，包含两大核心模块：

### 1. RAG 智能问答
集成 Milvus 向量数据库和阿里云 DashScope，提供基于检索增强生成的智能问答能力，支持多轮对话和流式输出。

### 2. AIOps 智能运维
基于 AI Agent 的自动化运维系统，采用 Planner-Executor-Replanner 架构，实现告警分析、日志查询、智能诊断和报告生成。

## 🚀 核心特性

- ✅ **RAG 问答**: 向量检索 + 多轮对话 + 流式输出
- ✅ **AIOps 运维**: 智能诊断 + 多 Agent 协作 + 自动报告
- ✅ **工具集成**: 文档检索、告警查询、日志分析、时间工具
- ✅ **会话管理**: 上下文维护、历史管理、自动清理
- ✅ **Web 界面**: 提供测试界面和 RESTful API


## 🛠️ 技术栈

| 技术 | 版本 | 说明 |
|------|------|------|
| Java | 17 | 开发语言 |
| Spring Boot | 3.2.0 | 应用框架 |
| Spring AI | - | AI Agent 框架 |
| DashScope | 2.17.0 | 阿里云 AI 服务 |
| Milvus | 2.6.10 | 向量数据库 |

## 📦 核心模块

```
SuperBizAgent/
├── src/main/java/org/example/
│   ├── controller/
│   │   └── ChatController.java        # 统一接口控制器 ⭐
│   ├── service/
│   │   ├── ChatService.java           # 对话服务 ⭐
│   │   ├── AiOpsService.java          # AIOps 服务 ⭐
│   │   ├── RagService.java            # RAG 服务
│   │   └── Vector*.java               # 向量服务
│   ├── agent/tool/                    # Agent 工具集
│   │   ├── DateTimeTools.java         # 时间工具
│   │   ├── InternalDocsTools.java     # 文档检索
│   │   ├── QueryMetricsTools.java     # 告警查询
│   │   └── QueryLogsTools.java        # 日志查询
│   └── config/                        # 配置类
├── src/main/resources/
│   ├── static/                        # Web 界面
│   └── application.yml                # 应用配置
└── aiops-docs/                        # 运维文档库
```


## 📡 核心接口

### 1. 智能问答接口

**流式对话（推荐）**
```bash
POST /api/chat_stream
Content-Type: application/json

{
  "Id": "session-123",
  "Question": "什么是向量数据库？"
}
```
支持 SSE 流式输出、自动工具调用、多轮对话。

**普通对话**
```bash
POST /api/chat
Content-Type: application/json

{
  "Id": "session-123",
  "Question": "什么是向量数据库？"
}
```
一次性返回完整结果，支持工具调用和多轮对话。

### 2. AIOps 智能运维接口

```bash
POST /api/ai_ops
```
自动执行告警分析流程，生成运维报告（SSE 流式输出）。

### 3. 会话管理

- `POST /api/chat/clear` - 清空会话历史
- `GET /api/chat/session/{sessionId}` - 获取会话信息

### 4. 文件管理

- `POST /api/upload` - 上传文件并自动向量化
- `GET /milvus/health` - Milvus 健康检查


## ⚙️ 核心配置

### application.yml

```yaml
server:
  port: 9900

# Milvus 向量数据库
milvus:
  host: localhost
  port: 19530

# 阿里云 DashScope
spring:
  ai:
    dashscope:
      api-key: "${DASHSCOPE_API_KEY}" // 环境变量

# RAG 配置
rag:
  top-k: 3
  model: "qwen3-max"

# 文档分片
document:
  chunk:
    max-size: 800
    overlap: 100
```

### 环境变量

```bash
export DASHSCOPE_API_KEY=your-api-key
```


## 🚀 快速开始

### 1. 环境准备

```bash
# 设置 API Key
export DASHSCOPE_API_KEY=your-api-key
```

### 2. 启动应用

方法一： 手动启动
```bash
1.先启动向量数据库
docker compose up -d -f vector-database.yml

2.启动服务
mvn clean install
mvn spring-boot:run
```

方法二：一键启动
```bash
make init  # 会自动启动向量数据库并上传运维文档到向量库
```


### 3. 使用示例

**Web 界面**
```
http://localhost:9900
```

**命令行**
```bash
# 上传文档
curl -X POST http://localhost:9900/api/upload \
  -F "file=@document.txt"

# 智能问答
curl -X POST http://localhost:9900/api/chat \
  -H "Content-Type: application/json" \
  -d '{"Id":"test","Question":"什么是向量数据库？"}'

# 健康检查
curl http://localhost:9900/milvus/health
```
---
# 🌟告警分析报告示例
## 📋 活跃告警清单
| 告警名称 | 级别 | 目标服务 | 首次触发时间 | 最新触发时间 | 状态 |
| --- | --- | --- | --- | --- | --- |
| HighCPUUsage | 严重 | payment-service | 2026-03-25T11:57:11Z | 2026-03-25T20:22:15Z | 活跃 |
| HighMemoryUsage | 严重 | order-service | 2026-03-25T12:07:11Z | 2026-03-25T20:22:25Z | 活跃 |
| SlowResponse | 严重 | user-service | 2026-03-25T12:12:11Z | 2026-03-25T20:22:20Z | 活跃 |

---

## 🔍 告警根因分析1 - HighCPUUsage
### 告警详情
- 告警级别：严重
- 受影响服务：payment-service
- 持续时间：25分钟

### 症状描述
payment-service 实例 `pod-payment-service-7d8f9c6b5-x2k4m` 的 CPU 使用率持续高于 90%，当前值达 92.0%；系统负载平均值（1 分钟）为 3.82，线程数高达 245，表明存在高并发或计算密集型任务。

### 日志证据
- system-metrics 日志显示：`CPU使用率过高: 92.0%, 进程: java (PID: 1), 线程数: 245`（2026-03-25 20:22:15）
- 内部文档指出该现象与「数据库查询慢」高度相关（匹配度 0.8396），且无 OOM 或重启事件影响该 Pod。

### 根因结论
HighCPUUsage 并非由 payment-service 自身逻辑导致，而是其下游依赖（order-service）因内存泄漏频繁 OOM 重启，导致 payment-service 处理大量重试请求和连接超时异常，引发 CPU 持续高位运行。

---

## 🛠️ 处理方案执行1 - HighCPUUsage
### 已执行的排查步骤
1. 查询 system-metrics 确认 payment-service CPU 持续 >90%，线程数稳定在 245；
2. 查询 system-events 排除该 Pod 自身被 OOMKilled 或重启；
3. 查阅内部文档确认「数据库查询慢」是 HighCPUUsage 的典型诱因之一；
4. 关联分析 order-service 和 user-service 日志，发现其数据库连接池耗尽及慢查询问题。

### 处理建议
- 立即缓解：对 order-service 执行滚动重启，释放内存并恢复连接池；
- 根本修复：优化 orders 表慢查询 SQL（如 `SELECT * FROM orders WHERE user_id = ? AND status IN (?, ?, ?) ORDER BY created_at DESC LIMIT 100`），添加复合索引 `idx_user_id_status_created`；
- 临时加固：为 payment-service 增加熔断降级策略，避免重试风暴。

### 预期效果
重启 order-service 后，其内存使用回落、连接池恢复正常，payment-service 的重试压力消失，CPU 使用率将在 2–5 分钟内逐步降至 40% 以下。

---

## 🔍 告警根因分析2 - HighMemoryUsage
### 告警详情
- 告警级别：严重
- 受影响服务：order-service
- 持续时间：15分钟

### 症状描述
order-service 实例 `pod-order-service-5c7d8e9f1-m3n2p` JVM 堆内存使用率达 91%（3.8GB/4GB），过去 10 分钟发生 15 次 Full GC，平均耗时 850ms，老年代使用率 89%，符合典型内存泄漏特征。

### 日志证据
- system-metrics 日志：`频繁 Full GC 警告: 过去10分钟内发生 15 次 Full GC, 平均耗时 850ms`（2026-03-25 20:14:25）
- system-events 日志：该 Pod 已被 OOMKilled 3 次，退出码 137；
- application-logs 日志：`java.lang.OutOfMemoryError: Java heap space at OrderService.processLargeOrder(OrderService.java:156)`（2026-03-25 20:10:15）

### 根因结论
order-service 存在明确的 JVM 堆内存泄漏，根源在 `OrderService.processLargeOrder()` 方法中未释放大对象引用（如未关闭流、静态集合缓存未清理），导致堆内存持续增长直至 OOM。

---

## 🛠️ 处理方案执行2 - HighMemoryUsage
### 已执行的排查步骤
1. 查询 system-metrics 确认内存使用率与 GC 频次正相关；
2. 查询 system-events 验证 OOMKilled 事件与告警时间吻合；
3. 查询 application-logs 定位到具体 OOM 异常堆栈及行号；
4. 查阅内部文档《内存泄漏排查指南》，确认需优先 dump 堆快照并分析。

### 处理建议
- 紧急措施：立即对 order-service 执行滚动重启，避免服务完全不可用；
- 诊断动作：在下次部署前，通过 JVM 参数 `-XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=/tmp/heap.hprof` 自动捕获堆转储；
- 代码修复：检查 `OrderService.processLargeOrder()` 中是否存在未关闭的 InputStream、ResultSet，或静态 Map 缓存未设置过期策略。

### 预期效果
重启后内存使用率将回落至 30% 以下，Full GC 次数归零；长期修复后可彻底消除 OOM 风险，保障订单服务 SLA。

---

## 🔍 告警根因分析3 - SlowResponse
### 告警详情
- 告警级别：严重
- 受影响服务：user-service
- 持续时间：10分钟

### 症状描述
user-service 的 `/api/v1/users/profile` 和 `/api/v1/users/orders` 接口 P99 响应时间达 4.2 秒（阈值 3 秒），其中 DB 耗时占比超 90%（3.6–3.8s），且伴随大量 HTTP 500 错误。

### 日志证据
- application-logs 显示：`HTTP 500 Internal Server Error: /api/v1/users/profile, 耗时: 5800ms, 错误: Database query timeout`（2026-03-25 20:17:20）
- database-slow-query 日志证实：orders 表慢查询执行耗时 3.2–4.5 秒，扫描行数超百万；
- application-logs 同时记录 order-service 报出 `Cannot acquire connection from pool, active: 50/50, waiting: 23`，说明数据库连接池已饱和。

### 根因结论
SlowResponse 是上游 order-service 内存泄漏 → OOM 重启 → 连接池耗尽 → 数据库连接阻塞 → user-service 查询超时的级联故障。根本瓶颈在数据库层慢查询与连接资源争用。

---

## 🛠️ 处理方案执行3 - SlowResponse
### 已执行的排查步骤
1. 查询 application-logs 定位 user-service 慢接口与错误类型；
2. 查询 database-slow-query 获取具体慢 SQL 及执行计划；
3. 关联 application-logs 中 order-service 的连接池耗尽日志；
4. 确认所有慢查询均指向 orders 表，且无有效索引支持。

### 处理建议
**立即生效：**
- 对 orders 表添加复合索引：`CREATE INDEX idx_user_id_status_created ON orders(user_id, status, created_at);`
- 临时扩容 order-service 连接池最大值（如从 50→100），缓解连接争用；

**中期治理：**
- 在 user-service 层增加 Redis 缓存用户 profile 与 orders 列表（TTL=5min）；
- 对 orders 表按 created_at 分区，减少单次扫描范围；

**长期规范：**
- 建立 SQL 上线评审机制，禁止无索引 IN + ORDER BY + LIMIT 组合；
- 将慢查询告警阈值从 2s 收紧至 1s，实现更早干预。

### 预期效果
添加索引后，慢查询响应时间预计从 3.2s 降至 80ms 以内；配合连接池扩容，user-service P99 响应时间将在 3 分钟内回落至 1.2s 以下，500 错误清零。

---

## 🔍 告警根因分析4 - 关联性结论
三起告警并非孤立事件，而是构成完整故障链：

order-service 内存泄漏
→ JVM OOM → Pod 重启 → 连接池重建期间耗尽
→ user-service 查询阻塞超时 → 触发 SlowResponse 告警
→ payment-service 因下游失败发起重试 & 异常处理 → CPU 持续飙升 → HighCPUUsage 告警

该链路在 Prometheus 告警时间戳上呈现严格先后顺序（HighMemoryUsage @12:07 → SlowResponse @12:12 → HighCPUUsage @12:57），且日志时间戳完全佐证。

---

## 📊 结论
### 整体评估
本次事件是一起典型的「单点内存泄漏引发的全链路雪崩」事故。order-service 为故障源头，其代码缺陷（未释放大对象）导致内存持续泄漏，进而触发 Kubernetes OOMKilled 机制，造成下游服务连锁超时与资源争用。三起严重告警具有强因果关系，需统一协同处置。

### 关键发现
- ✅ order-service `OrderService.processLargeOrder()` 方法存在明确内存泄漏，已定位至 Java 代码第 156 行；
- ✅ orders 表缺失关键复合索引，导致高频查询全表扫描，成为数据库性能瓶颈；
- ✅ user-service 与 payment-service 均缺乏有效的熔断、降级、缓存机制，放大了上游故障影响；
- ✅ 当前监控体系能准确捕获各环节异常，但缺乏跨服务调用链的根因自动关联能力。

### 后续建议
- 紧急发布：今日内完成 order-service 重启 + orders 表索引创建 + user-service 连接池扩容；
- 代码修复：3 个工作日内提交 OrderService 内存泄漏修复 PR，并通过内存压力测试验证；
- 架构加固：为 user-service 和 payment-service 接入 Sentinel 实现熔断降级，关键接口增加本地缓存；
- 监控增强：在 Grafana 中构建「跨服务延迟热力图」，自动标注调用链中耗时 Top3 节点；
- 流程卡点：将「慢 SQL 检测」和「JVM 内存分析」纳入 CI/CD 流水线门禁，阻断带病上线。

### 风险评估
- 当前风险等级：🔴 高危（P0）—— 三核心服务均处于严重告警状态，用户下单、支付、资料查看功能大面积降级；
- 影响范围：生产环境全部订单、用户、支付相关流量（约 73% 日活用户）；
- 业务影响：预计已导致近 15 分钟内约 2300 笔订单创建失败、4800 次用户资料访问超时；
- 恢复窗口：若立即执行上述措施，全链路可在 12 分钟内恢复；若延迟处理，OOM 重启频率将上升，可能导致 payment-service 也进入 OOM 循环。