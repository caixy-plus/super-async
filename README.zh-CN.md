<div align="center">

<h1>SuperAsync</h1>

<p><strong>高吞吐、低延迟的分布式异步任务调度与 DAG 工作流引擎</strong></p>

<p>基于 Java 21 + Spring Boot 3.2 与 PostgreSQL <code>FOR UPDATE SKIP LOCKED</code> 构建，零额外消息队列依赖，原生支持本地即时调度、远程 Worker 水平扩展、Cron 定时任务与 DAG 编排。</p>

<p>
  <img src="https://img.shields.io/badge/Stack-Java_21_%2B_Spring_Boot_3.2-6DB33F?style=flat-square" alt="Java 21 + Spring Boot 3.2" />
  <img src="https://img.shields.io/badge/Storage-PostgreSQL_16-336791?style=flat-square" alt="PostgreSQL 16" />
  <img src="https://img.shields.io/badge/Throughput-5%2C186_tasks%2Fs-7c3aed?style=flat-square" alt="5,186 tasks/s" />
  <a href="LICENSE"><img src="https://img.shields.io/github/license/caixy-plus/super-async?style=flat-square&label=License" alt="Apache 2.0 License" /></a>
</p>

<p>
  <a href="README.md">English</a> ·
  <strong>简体中文</strong>
</p>

<p>
  <a href="#核心亮点">核心亮点</a> ·
  <a href="#快速上手">快速上手</a> ·
  <a href="#开发者参考">开发者参考</a> ·
  <a href="#社区与开源协议">社区与协议</a>
</p>

</div>

---

## 核心亮点

- **零额外 MQ 的高并发抢占** — 直接利用 PostgreSQL 14+ 原生 `FOR UPDATE SKIP LOCKED` 实现高并发无锁竞争任务抢占，无需部署 Kafka 或 RabbitMQ。
- **本地执行 + 远程 Worker 双模式** — 既可在 `super-async-server` 同进程通过 `@TaskHandler` 配合即时调度（eager poll）毫秒级执行，也可引入 `super-async-sdk` 通过 HTTP 批量抢锁水平扩展远程 Worker。
- **优先级、毫秒级延迟与退避重试** — 支持多级任务优先级、精确到毫秒的延迟投递、超时自动回滚与指数退避重试。
- **秒级 Cron 定时调度与 REST API** — 内置 `JobSchedulerEngine` 解析 Cron 表达式，并提供完整的定时任务增删改查、立即触发与启停接口。
- **DAG 工作流编排（Beta）** — 通过 `WorkflowEngine` 支持复杂有向无环多步骤任务依赖编排。
- **Spring Boot 自动装配与压测验证** — 启动自动执行 Flyway 建表迁移，内置压测模块在万级空任务突发测试中取得 **5,186.72 tasks/s** 峰值吞吐。

---

## 快速上手

### 环境准备

- **Java** `21+` & **Maven** `3.8+`
- **PostgreSQL** `14+`（推荐 PostgreSQL `16`）

```bash
# 1. 启动本地 PostgreSQL 16 实例
docker run -d --name superasync-pg \
  -e POSTGRES_DB=superasync \
  -e POSTGRES_USER=superasync \
  -e POSTGRES_PASSWORD=superasync \
  -p 5432:5432 postgres:16-alpine

# 2. 克隆仓库并编译全部模块
git clone https://github.com/caixy-plus/super-async.git
cd super-async
mvn clean install -DskipTests

# 3. 启动调度服务端（默认 http://localhost:8080，自动执行 Flyway 迁移）
cd super-async-server
mvn spring-boot:run

# 4. （可选）运行基准压测，在控制台输出 Markdown 性能报告
cd ../super-async-benchmark
mvn spring-boot:run
```

---

## 开发者参考

<details>
<summary><b>系统架构与调度流程</b></summary>

```mermaid
%%{init: {'theme': 'neutral'}}%%
flowchart LR
  Client["TaskDispatcher.submit()"] -->|"写入 PENDING 并即时唤醒"| PG["PostgreSQL (async_tasks / scheduled_jobs)"]
  Scheduler["TaskPollingScheduler / JobSchedulerEngine"] -->|"FOR UPDATE SKIP LOCKED"| PG
  Scheduler --> LocalExec["TaskExecutorEngine (@TaskHandler)"]
  Worker["SuperAsyncWorkerEngine (SDK)"] -->|"HTTP /v1/worker/poll (批量抢锁)"| ServerAPI["SuperAsync Server REST API"]
  ServerAPI <--> PG
  Worker -->|"执行并回写结果"| CompleteAPI["/v1/worker/complete"]
```

1. **即时调度（eager poll）**：任务落库后立即异步触发一次 `pollAndDispatch`，使本地任务即便在 `5s` 兜底轮询下仍具备毫秒级触发延迟。
2. **Worker 批量抢锁**：新版 SDK 单次 HTTP 轮询可拉取最多 10 条任务到本地线程池分发，大幅降低网络往返开销。

</details>

<details>
<summary><b>接入指南（Server 本地模式 / Worker 远程模式 / 定时任务）</b></summary>

#### 1. Server 本地模式（`@TaskHandler` + `TaskDispatcher`）

```java
@Component
public class OrderTaskHandler {
    @TaskHandler("ORDER_PAYMENT")
    public TaskResult handlePayment(TaskContext ctx) {
        String orderId = ctx.getPayload();
        return TaskResult.ok("paid");
    }
}

// 提交任务（支持优先级、延迟、超时与最大重试次数）
TaskRequest request = TaskRequest.builder()
        .taskType("ORDER_PAYMENT")
        .taskKey("order_" + orderId)
        .payload(orderId)
        .priority(Priority.HIGH)
        .delay(Duration.ofSeconds(30))
        .timeout(Duration.ofMinutes(5))
        .maxRetry(3)
        .build();
taskDispatcher.submit(request);
```

#### 2. Worker 远程模式（`super-async-sdk`）

```yaml
superasync:
  worker:
    enabled: true
    worker-id: worker-node-1
    server-url: http://localhost:8080
    core-pool-size: 16
    poll-interval-ms: 3000
    tags:
      - PAYMENT_WORKER
```

```java
@Component
public class PaymentWorker {
    @SuperAsyncWorker("ORDER_PAYMENT")
    public TaskResult handle(TaskContext ctx) {
        return TaskResult.ok("done");
    }
}
```

#### 3. 定时任务管理 REST API

| Method | Path | 说明 | 请求体 / 参数 |
| :--- | :--- | :--- | :--- |
| `GET` | `/v1/scheduled-jobs` | 分页查询定时任务 | `?enabled=&page=&size=` |
| `GET` | `/v1/scheduled-jobs/{id}` | 获取任务详情 | — |
| `POST` | `/v1/scheduled-jobs` | 创建定时任务 | `{jobName, taskType, taskKey, cronExpression, payload?, workerTag?, description?, enabled?}` |
| `PUT` | `/v1/scheduled-jobs/{id}` | 更新定时任务 | 需更新的部分字段 |
| `DELETE` | `/v1/scheduled-jobs/{id}` | 删除定时任务 | — |
| `POST` | `/v1/scheduled-jobs/{id}/trigger` | 立即触发一次 | — |
| `POST` | `/v1/scheduled-jobs/{id}/toggle` | 启用 / 禁用任务 | `{enabled: true/false}` |

</details>

<details>
<summary><b>性能压测报告与调优建议</b></summary>

> 测试环境：Apple Silicon 8 核、Java 21、PostgreSQL 16（Docker），运行 `super-async-benchmark` 模块。

| 测试场景 | 模式 | 任务数 | 平均延迟 | P50 | P95 | P99 | 吞吐量 |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | :--- |
| 简单任务延迟 | Worker 轮询 | 100 | `253.00 ms` | `245 ms` | `434 ms` | `489 ms` | — |
| 简单任务吞吐 | 本地即时调度 | 1,000 | `34.30 ms` | `33 ms` | `54 ms` | `76 ms` | `3,937 tasks/s` |
| 万级突发吞吐 | 本地即时调度 | 10,000 | `348.42 ms` | `376 ms` | `483 ms` | `493 ms` | **`5,186.72 tasks/s`**（零失败，总耗时 `1.93s`） |
| 耗时任务压力 | 本地（休眠 1000ms） | 200 | `2650.30 ms` | `3002 ms` | — | — | — |

| 配置项 | 默认值 | 生产建议 | 说明 |
| :--- | ---: | :--- | :--- |
| `superasync.scheduler.poll-interval-ms` | `5000` | `200 ~ 1000` | eager poll 兜底轮询间隔 |
| `superasync.job-scheduler.poll-interval-ms` | `10000` | `1000 ~ 5000` | 决定 Cron 触发扫描精度 |
| `superasync.worker.poll-interval-ms` | `3000` | `1000 ~ 3000` | 过低会提高数据库抢锁 QPS |
| `superasync.worker.core-pool-size` / `executor` | `16` | `CPU 核数 × 2` | 执行线程池核心并发度 |

</details>

<details>
<summary><b>完整配置参考、模块说明与 SDK 发布</b></summary>

```yaml
superasync:
  node: server-node-1
  scheduler:
    poll-interval-ms: 5000
    batch-size: 200
  executor:
    core-pool-size: 16
    max-pool-size: 32
  retry:
    base-delay-seconds: 5
    max-delay-minutes: 10
  timeout:
    check-interval-ms: 30000
    default-timeout-minutes: 10
  job-scheduler:
    poll-interval-ms: 10000
  retention:
    enabled: true
    cron: "0 0 2 * * ?"
    async-tasks-days: 30
    executions-days: 30
    scheduler-logs-days: 30
```

```text
super-async/
├── super-async-sdk/         # SuperAsyncClient、SuperAsyncWorkerEngine、@SuperAsyncWorker
├── super-async-server/      # TaskPollingScheduler、TaskExecutorEngine、JobSchedulerEngine、WorkflowEngine、REST API
├── super-async-benchmark/   # 多场景压测编排器与 Markdown 报告生成
├── k8s/                     # Kubernetes 部署清单
└── Dockerfile
```

```xml
<dependency>
    <groupId>com.superasync</groupId>
    <artifactId>super-async-sdk</artifactId>
    <version>1.1.2</version>
</dependency>
```

通过 `cd super-async-sdk && mvn clean deploy` 可直接将 SDK 发布至配置的 Maven 仓库。

</details>

---

## 社区与开源协议

- 问题反馈与功能建议：[GitHub Issues](https://github.com/caixy-plus/super-async/issues)
- 欢迎通过 Issue 和 Pull Request 参与贡献；目前项目处于 1.0 正式版前的积极演进期，生产上线前建议充分压测与容错校验。

基于 [Apache License 2.0](LICENSE) 开源。
