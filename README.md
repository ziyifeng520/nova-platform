🟢 第一阶段 Checklist（0–3 个月）
主题：现代 Java + Spring Boot 3 基础工程能力

通过标准：你能把一个 Boot 2 项目迁移到 Boot 3，并清楚说明“为什么这样改”

✅ 必做清单（不做 = 未完成）
Java / JVM

 使用 Java 17+（明确版本）

 至少 3 处使用 Records 建模不可变对象

 至少 1 处使用 Sealed Class 表达有限继承

 使用 Switch Pattern 处理状态分支

 写一个 虚拟线程 vs 普通线程 对比 Demo

 记录 GC 行为（至少一次压测对比）

Spring Boot 3

 项目基于 Spring Boot 3.x

 使用 Jakarta EE 命名空间（jakarta.*）

 Spring Validation / Exception Handler 统一处理

 至少一个 自定义 Starter 或 AutoConfiguration

📦 必须产出的“看得见的东西”

 Boot 2 → Boot 3 迁移文档

列出 ≥5 个踩坑点

 README：

Java 17 特性用在了哪里

虚拟线程结论（什么时候不用）

 可直接 mvn test && mvn spring-boot:run

🎤 面试必答点（答不出来 = 白做）

为什么 Records 适合做 DTO？

为什么虚拟线程不适合所有场景？

Boot 3 最大的 breaking change 是什么？

🟡 第二阶段 Checklist（3–9 个月）
主题：云原生 + 分布式 + 事件驱动

通过标准：系统能独立部署、失败可恢复、发布可回滚。

✅ 必做清单
容器 & K8s

 每个服务有 独立 Dockerfile

 使用 非 root 用户运行容器

 K8s Deployment + Service + Ingress

 配置 Liveness / Readiness Probe

 配置 HPA（哪怕压测是模拟的）

GitOps

 使用 ArgoCD

 Git push → 自动部署

 至少回滚 1 次（并记录过程）

事件驱动 / Kafka

 Kafka Producer / Consumer

 消息 Key 与分区策略合理

 Consumer 幂等处理

 失败消息重试 / DLQ

 一个 Saga 场景（补偿逻辑）

微服务治理

 Spring Cloud Gateway

 限流 / 超时 / 重试（Resilience4j）

 Istio 流量切分（≥1 次）
📦 必须产出的东西

 系统架构图（真实，不是 PPT 模板）

 Kafka 事件流图

 GitOps 发布记录（截图 / 日志）

 一次“故障演练”说明文档

🎤 面试必答点

Kafka 如何保证不丢消息？

Saga vs 2PC？

GitOps 为什么比脚本发布安全？


🔵 第三阶段 Checklist（9–18 个月）
主题：可观测性 + 稳定性 + AI 融合

通过标准：你能定位一次线上问题 + AI 出错也不影响系统。

✅ 必做清单
可观测性

 OpenTelemetry Java Agent 接入

 Trace 覆盖：HTTP → Kafka → 下游服务

 Prometheus 指标采集

 Grafana 仪表盘（≥3 个面板）

 自定义业务指标（如失败率）

稳定性

 压测并找到至少 1 个瓶颈

 JVM 参数调整并说明理由

 降级策略（AI / 下游失败）

AI 集成（工程化）

 LangChain4j 接入

 向量数据库（哪怕本地 Docker）

 Prompt 版本管理

 输出 JSON Schema 校验

 AI 超时 / fallback

📦 必须产出的东西

 一次线上问题复盘文档

 AI 调用失败的日志与降级演示

 架构演进对比图（阶段 1 → 3）

🎤 面试必答点

Trace 为什么比日志更重要？

AI 为什么不能进主事务？

如果 AI 输出错误，你系统怎么兜底？



# NovaPlatform

NovaPlatform 是一个基于 **Java 17 + Spring Boot 3** 构建的  
**云原生、事件驱动、可观测、AI 增强的后端系统示例项目**。

本项目不是玩具 Demo，而是一个 **可逐阶段演进的工程化实践**，  
覆盖现代 Java、分布式系统、云原生治理、可观测性与 AI 安全集成。

---

## ✨ 项目目标

- 演示 **现代 Java（17+）在真实工程中的应用**
- 展示 **从单体到微服务的演进过程**
- 实践 **云原生部署、GitOps、事件驱动架构**
- 构建 **生产级可观测性与稳定性保障**
- 探索 **AI（LLM）在后端系统中的工程化落地方式**

---

## 🧱 技术栈概览

### Backend
- Java 17+
- Spring Boot 3.x
- Spring Cloud Gateway
- Spring Data JPA / JDBC

### Infrastructure
- Docker
- Kubernetes
- ArgoCD (GitOps)
- Kafka

### Observability
- OpenTelemetry
- Prometheus
- Grafana
- Tempo / Jaeger

### AI
- LangChain4j
- Vector Database (Milvus / OpenSearch)
- JSON Schema Validation

---

## 🗂️ 项目结构

```text
nova-platform/
├── common/          # 通用组件（无业务逻辑）
├── services/        # 核心业务服务
├── infra/           # Kubernetes / GitOps / Mesh
├── observability/   # 监控与追踪配置
├── ai/              # AI 能力模块（隔离）
├── docs/            # 架构、演进、复盘文档
└── scripts/         # 本地与自动化脚本。
