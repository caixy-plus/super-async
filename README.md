<div align="center">

<h1>SuperAsync</h1>

<p><strong>High-Throughput Distributed Async Task Scheduler &amp; DAG Workflow Engine</strong></p>

<p>Production-ready async scheduling for Java 21 &amp; Spring Boot 3.2 powered by PostgreSQL <code>FOR UPDATE SKIP LOCKED</code> — supporting local eager-poll execution, remote HTTP workers, Cron jobs, and DAG workflows with zero extra message broker.</p>

<p>
  <img src="https://img.shields.io/badge/Stack-Java_21_%2B_Spring_Boot_3.2-6DB33F?style=flat-square" alt="Java 21 + Spring Boot 3.2" />
  <img src="https://img.shields.io/badge/Storage-PostgreSQL_16-336791?style=flat-square" alt="PostgreSQL 16" />
  <img src="https://img.shields.io/badge/Throughput-5%2C186_tasks%2Fs-7c3aed?style=flat-square" alt="5,186 tasks/s" />
  <a href="LICENSE"><img src="https://img.shields.io/github/license/caixy-plus/super-async?style=flat-square&label=License" alt="Apache 2.0 License" /></a>
</p>

<p>
  <strong>English</strong> ·
  <a href="README.zh-CN.md">简体中文</a>
</p>

<p>
  <a href="#highlights">Highlights</a> ·
  <a href="#quick-start">Quick Start</a> ·
  <a href="#for-developers">For Developers</a> ·
  <a href="#community--license">Community</a>
</p>

</div>

---

## Highlights

- **Broker-Free Concurrency via `FOR UPDATE SKIP LOCKED`** — Coordinates high-concurrency task claiming natively in PostgreSQL 14+ with zero RabbitMQ or Kafka operational overhead.
- **Dual Execution Modes (Local + Remote Worker)** — Run handlers in-process inside `super-async-server` (`@TaskHandler` with millisecond eager polling) or scale out horizontally over HTTP via `super-async-sdk` (`@SuperAsyncWorker` with batch claiming).
- **Priority, Millisecond Delay & Exponential Retry** — Supports priority queues, exact millisecond delayed execution, configurable timeouts with rollback, and exponential backoff retries.
- **Cron Scheduled Jobs & REST Management** — Built-in second-level Cron parser (`JobSchedulerEngine`) with full CRUD, manual trigger, and enable/disable REST endpoints.
- **DAG Workflow Orchestration (Beta)** — Coordinates multi-step directed acyclic task pipelines via `WorkflowEngine`.
- **Spring Boot Auto-Configuration & Flyway Migrations** — Drop-in Maven modules with automatic schema migration on startup and a built-in benchmark suite reaching **5,186.72 tasks/s** on 10,000-task bursts.

---

## Quick Start

### Prerequisites

- **Java** `21+` & **Maven** `3.8+`
- **PostgreSQL** `14+` (PostgreSQL `16` recommended)

```bash
# 1. Start a local PostgreSQL 16 instance
docker run -d --name superasync-pg \
  -e POSTGRES_DB=superasync \
  -e POSTGRES_USER=superasync \
  -e POSTGRES_PASSWORD=superasync \
  -p 5432:5432 postgres:16-alpine

# 2. Clone and build all Maven modules
git clone https://github.com/caixy-plus/super-async.git
cd super-async
mvn clean install -DskipTests

# 3. Start SuperAsync Server (default http://localhost:8080; Flyway runs automatically)
cd super-async-server
mvn spring-boot:run

# 4. (Optional) Run the benchmark suite to print a Markdown latency/throughput report
cd ../super-async-benchmark
mvn spring-boot:run
```

---

## For Developers

<details>
<summary><b>Architecture Overview</b></summary>

```mermaid
%%{init: {'theme': 'neutral'}}%%
flowchart LR
  Client["TaskDispatcher.submit()"] -->|"INSERT PENDING + Eager Poll"| PG["PostgreSQL (async_tasks / scheduled_jobs)"]
  Scheduler["TaskPollingScheduler / JobSchedulerEngine"] -->|"FOR UPDATE SKIP LOCKED"| PG
  Scheduler --> LocalExec["TaskExecutorEngine (@TaskHandler)"]
  Worker["SuperAsyncWorkerEngine (SDK)"] -->|"HTTP /v1/worker/poll (Batch Claim)"| ServerAPI["SuperAsync Server REST API"]
  ServerAPI <--> PG
  Worker -->|"Execute & Callback"| CompleteAPI["/v1/worker/complete"]
```

1. **Eager Poll**: Submitting a task triggers `pollAndDispatch` immediately so local handlers run in milliseconds even with a `5s` fallback poll interval.
2. **Batch Claiming**: Remote workers fetch up to 10 tasks per HTTP poll round-trip before dispatching to their local thread pool.

</details>

<details>
<summary><b>Integration Guide (Local Server, Remote Worker &amp; Cron)</b></summary>

#### 1. Server Local Mode (`@TaskHandler` + `TaskDispatcher`)

```java
@Component
public class OrderTaskHandler {
    @TaskHandler("ORDER_PAYMENT")
    public TaskResult handlePayment(TaskContext ctx) {
        String orderId = ctx.getPayload();
        return TaskResult.ok("paid");
    }
}

// Submit with priority, delay, timeout & retry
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

#### 2. Worker Remote Mode (`super-async-sdk`)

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

#### 3. Scheduled Jobs &amp; REST Management API

| Method | Path | Description | Body / Query |
| :--- | :--- | :--- | :--- |
| `GET` | `/v1/scheduled-jobs` | List scheduled jobs | `?enabled=&page=&size=` |
| `GET` | `/v1/scheduled-jobs/{id}` | Get job detail | — |
| `POST` | `/v1/scheduled-jobs` | Create job | `{jobName, taskType, taskKey, cronExpression, payload?, workerTag?, description?, enabled?}` |
| `PUT` | `/v1/scheduled-jobs/{id}` | Update job | Partial fields |
| `DELETE` | `/v1/scheduled-jobs/{id}` | Delete job | — |
| `POST` | `/v1/scheduled-jobs/{id}/trigger` | Trigger immediately | — |
| `POST` | `/v1/scheduled-jobs/{id}/toggle` | Enable or disable job | `{enabled: true/false}` |

</details>

<details>
<summary><b>Performance Benchmark Report &amp; Tuning</b></summary>

> Environment: Apple Silicon 8-Core, Java 21, PostgreSQL 16 (Docker), running `super-async-benchmark`.

| Scenario | Mode | Tasks | Mean Latency | P50 | P95 | P99 | Throughput |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| Simple task latency | Worker poll | 100 | `253.00 ms` | `245 ms` | `434 ms` | `489 ms` | — |
| Simple task throughput | Local eager poll | 1,000 | `34.30 ms` | `33 ms` | `54 ms` | `76 ms` | `3,937 tasks/s` |
| 10K burst throughput | Local eager poll | 10,000 | `348.42 ms` | `376 ms` | `483 ms` | `493 ms` | **`5,186.72 tasks/s`** (`0` failed, `1.93s` total) |
| Blocking task stress | Local (1000ms sleep) | 200 | `2650.30 ms` | `3002 ms` | — | — | — |

| Property | Default | Production Advice | Notes |
| :--- | ---: | :--- | :--- |
| `superasync.scheduler.poll-interval-ms` | `5000` | `200 ~ 1000` | Fallback interval alongside eager poll |
| `superasync.job-scheduler.poll-interval-ms` | `10000` | `1000 ~ 5000` | Bounds Cron trigger precision |
| `superasync.worker.poll-interval-ms` | `3000` | `1000 ~ 3000` | Too low raises DB lock QPS |
| `superasync.worker.core-pool-size` / `executor` | `16` | `CPU cores × 2` | Execution pool concurrency |

</details>

<details>
<summary><b>Configuration Reference, Modules &amp; Maven SDK Publishing</b></summary>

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
├── super-async-sdk/         # SuperAsyncClient, SuperAsyncWorkerEngine, @SuperAsyncWorker
├── super-async-server/      # TaskPollingScheduler, TaskExecutorEngine, JobSchedulerEngine, WorkflowEngine, REST API
├── super-async-benchmark/   # Multi-scenario benchmark orchestrator & Markdown reporter
├── k8s/                     # Kubernetes deployment manifests
└── Dockerfile
```

```xml
<dependency>
    <groupId>com.superasync</groupId>
    <artifactId>super-async-sdk</artifactId>
    <version>1.1.2</version>
</dependency>
```

Deploy `super-async-sdk` via `cd super-async-sdk && mvn clean deploy`.

</details>

---

## Community & License

- Feedback, bug reports, and ideas: [GitHub Issues](https://github.com/caixy-plus/super-async/issues)
- Pull requests are welcome! SuperAsync is in active pre-1.0 development; benchmark and verify fault-tolerance settings before production rollouts.

Licensed under the [Apache License 2.0](LICENSE).
