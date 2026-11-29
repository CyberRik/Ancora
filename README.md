# Ancora

[![CI](https://github.com/CyberRik/Ancora/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/CyberRik/Ancora/actions/workflows/ci.yml)
[![CodeQL](https://github.com/CyberRik/Ancora/actions/workflows/codeql.yml/badge.svg?branch=main)](https://github.com/CyberRik/Ancora/actions/workflows/codeql.yml)
[![Release](https://img.shields.io/github/v/release/CyberRik/Ancora)](https://github.com/CyberRik/Ancora/releases)
[![License](https://img.shields.io/github/license/CyberRik/Ancora)](LICENSE)
[![OpenSSF Best Practices](https://www.bestpractices.dev/projects/15907/badge)](https://www.bestpractices.dev/projects/15907)
![Python](https://img.shields.io/badge/python-3.11%2B-3776AB)

Ancora is a fault-tolerant runtime for durable AI workflows. It combines [Temporal](https://temporal.io) for durable, event-sourced orchestration with [Ray](https://www.ray.io) for distributed compute, and adds admission control, exactly-once side effects, observability and chaos testing on top.

If an LLM call fails, a GPU worker runs out of memory, a provider rate-limits or a pod is evicted, the run resumes from its last recorded step instead of starting over. A built-in chaos engine kills real workers mid-run and verifies from Temporal history that no state was lost and no side effect ran twice.

Ancora is not an agent framework. It is meant to sit underneath one.

<p align="center">
  <img src="docs/assets/demo-dag.gif" alt="The Ancora dashboard reconstructing a run's DAG live from Temporal history: a search node fans out to three parallel summarize nodes and fans back in to synthesize, with the critical path highlighted." width="820">
</p>

A [2½-minute demo video](https://youtu.be/UVKmMZnP50A) shows the full system, including a live worker kill ([chaos experiment at 2:01](https://youtu.be/UVKmMZnP50A?t=121)).

> **Status:** early (v0.1). APIs and configuration may change between minor versions. Not yet recommended for production use. See [Roadmap](#roadmap).

## Contents

- [Features](#features)
- [Quickstart](#quickstart)
- [Writing a workflow](#writing-a-workflow)
- [Verified fault tolerance](#verified-fault-tolerance)
- [Architecture](#architecture)
- [Built-in nodes](#built-in-nodes)
- [API](#api)
- [Development](#development)
- [Roadmap](#roadmap)
- [Documentation](#documentation)
- [Contributing](#contributing)
- [License](#license)

## Features

- **Durable execution.** Every side-effecting step is recorded as an event. After a crash, deterministic replay restores exact state and the run continues.
- **Distributed compute.** Heavy and GPU work is dispatched to Ray (or an in-process local backend) with async completion, so long jobs don't hold orchestration slots.
- **Admission control.** A scheduler with five governors (deadline, budget, backpressure, fairness, rate limit) turns overload into durable deferral instead of dropped work.
- **Exactly-once effects.** An idempotency inbox ensures a side effect fires once, even if the worker dies mid-effect.
- **Fast failover.** Activity heartbeats detect a dead worker in about 6 s instead of waiting out a 60 s timeout.
- **Chaos engine.** Named experiments kill real worker containers and check durability invariants and recovery time automatically.
- **Execution graphs.** Each run's DAG is reconstructed from Temporal history, with live node state, collapsed retries, the critical path and approval gates.
- **Observability.** End-to-end OpenTelemetry traces (API → workflow → activity → compute → provider), Prometheus metrics, Grafana dashboards, and event-sourced projections streamed to the dashboard over WebSocket.
- **Replay and time travel.** Step through a run's event log, or replay its history against current code to check determinism.
- **Node library.** LLM, HTTP, SQL, Python and human-approval nodes with declared resources, cost accounting and sandboxing.

## Quickstart

Requires [Docker](https://docs.docker.com/get-docker/) with Docker Compose.

```bash
git clone https://github.com/CyberRik/Ancora.git
cd Ancora
make up
```

This starts Temporal, Postgres, Redis, the API, the scheduler, three activity workers, the dashboard, and the observability stack.

| Service | URL |
| --- | --- |
| Dashboard | <http://localhost:3000> |
| Chaos lab | <http://localhost:3000/chaos> |
| REST API (OpenAPI) | <http://localhost:8080/docs> |
| Temporal Web | <http://localhost:8233> |
| Jaeger | <http://localhost:16686> |
| Grafana | <http://localhost:3001> |

Start a run and trigger a chaos experiment from the terminal:

```bash
# Fan-out research workflow: search → 3× summarize → synthesize → approval
curl -sX POST localhost:8080/v1/workflows/research_agent/runs \
  -H 'content-type: application/json' \
  -d '{"input": {"topic": "durable execution"}}'

# Kill a worker mid-run and verify recovery
curl -sX POST localhost:8080/v1/chaos/experiments/fan-out-failover | jq
```

Ray is optional. Without it, workers use the local backend. To enable it:

```bash
docker compose -f deploy/docker/docker-compose.yml --profile ray up --build
```

Chaos injection requires access to the Docker socket. It is disabled unless `ANCORA_CHAOS_ENABLED=true`, which only the local Compose stack sets, and it can only target allow-listed worker services in the same Compose project.

## Writing a workflow

Workflows are deterministic Python classes; activities do the side-effecting work.

```python
from pydantic import BaseModel
from ancora import Workflow, activity, workflow


class GreetInput(BaseModel):
    name: str


class GreetOutput(BaseModel):
    message: str


@activity.defn(name="greet")
async def greet(inp: GreetInput) -> GreetOutput:
    return GreetOutput(message=f"Hello, {inp.name}!")


@workflow.defn(name="hello")
class Hello(Workflow):
    @workflow.run
    async def run(self, params: dict) -> dict:
        out = await self.call(greet, GreetInput(name=params["name"]))
        return {"message": out.message}
```

`workflow` and `activity` re-export the Temporal SDK decorators. `Workflow` adds `self.call(...)` and `self.gather(...)` for sequential and parallel steps. `ancora lint` runs best-effort determinism checks. See the [SDK README](packages/sdk-python/README.md).

## Verified fault tolerance

A chaos experiment starts a run, sends `SIGKILL` to a live activity-worker container mid-flight, waits for recovery, and then checks these invariants against Temporal's event history:

| Invariant | Meaning |
| --- | --- |
| No lost state | The run completed despite the fault. |
| No re-executed activities | Every completed activity ran exactly once; a kill never repeats a checkpointed step. |
| Exactly-once effects | No idempotency-guarded effect was left half-committed. |

The experiment also measures recovery time (RTO) against a configurable SLO. The same invariant checkers run as unit tests in CI against synthetic post-failure histories, so the guarantees are tested without a live cluster.

<p align="center">
  <img src="docs/assets/chaos-experiment-pass.png" alt="A passing chaos experiment: a worker was killed mid-run, a surviving replica completed the work, and all invariants held." width="600">
</p>

## Architecture

```mermaid
flowchart TB
    DEV["Python SDK / REST client"]
    WEB["Dashboard (Next.js)"]
    API["API gateway (FastAPI)<br/>REST + WebSocket"]

    subgraph core["Durability core"]
        T[("Temporal")]
        WW["Workflow workers"]
        AW["Activity workers"]
    end

    SCHED["Scheduler<br/>admission control"]
    RAY["Ray / local backend"]

    subgraph obs["Observability"]
        BUS(["Redis Streams"])
        EC["Event consumer<br/>projections + reconciler"]
        PG[("Postgres")]
        JAEGER["Jaeger"]
        PROM["Prometheus + Grafana"]
    end

    DEV --> API
    WEB <--> API
    API -->|start / signal / replay| T
    T <--> WW
    T <-->|poll / heartbeat| AW
    AW -->|admit?| SCHED
    AW -->|dispatch| RAY
    AW -.->|lifecycle events| BUS
    WW -.->|lifecycle events| BUS
    BUS --> EC --> PG
    EC -->|reconcile| T
    API -->|live tail| BUS
    AW -.-> JAEGER
    WW -.-> JAEGER
    API -.-> JAEGER
    EC -.-> PROM
    API -.-> PROM
```

- **Temporal** stores each run as an immutable event history. Retries, timers, signals and approval gates are all durable.
- **Ray** runs compute off the orchestration path. Long jobs use async completion.
- **The scheduler** decides whether a node should run *now*, based on rate limits, queue depth, tenant fair share, budget and deadline. Deferral is durable. If the scheduler is unavailable, workers fail open.
- **The observability plane** is event-sourced: workers publish lifecycle events to Redis Streams, a consumer projects them into Postgres, and a reconciler repairs projections from Temporal history, which remains the source of truth.

Design rationale and implementation details are in [docs/design-notes.md](docs/design-notes.md) and [RFC-0001](docs/RFC-0001-durable-ai-runtime.md).

## Built-in nodes

Nodes run inside activities, so Temporal can retry and replay them safely. Schemas are available at `GET /v1/plugins`.

| Node | Purpose | Notes |
| --- | --- | --- |
| `llm` | Chat / completion | Provider fallback chain, token and cost accounting, mock provider for tests |
| `http` | REST calls | Honors `Retry-After`; 4xx is terminal, 5xx/429 are retried |
| `database` | Parameterized SQL | Named datasources and bound parameters only; read/write split |
| `python` | Registered callables | Allow-listed by name; optional subprocess isolation and memory cap |
| `approval` | Human-in-the-loop gate | Resolved by signal; optional expiry |

Admission policy is configured in [`deploy/scheduler/policy.yaml`](deploy/scheduler/policy.yaml) and hot-reloaded on change.

## API

All endpoints are under `/v1`. Full reference: <http://localhost:8080/docs>.

| Area | Endpoints |
| --- | --- |
| Runs | `POST /workflows/{name}/runs`, `GET /runs`, `GET /runs/{id}`, `POST /runs/{id}/cancel`, `POST /runs/{id}/signals/{name}` |
| Inspection | `GET /runs/{id}/graph`, `/history`, `/recovery`, `/cost`, `/retries`; `POST /runs/{id}/replay` |
| Streaming | `WS /stream/runs/{id}`, `WS /stream/workers` |
| Fleet | `GET /workers`, `GET /queues` |
| Approvals | `GET /approvals`, `POST /approvals/{id}/decision` |
| Chaos | `GET /chaos`, `POST /chaos/inject`, `GET /chaos/experiments`, `POST /chaos/experiments/{name}` |
| Catalog | `GET /plugins`, `GET /workflows` |
| Health | `GET /healthz`, `GET /readyz`, `GET /metrics` |

## Development

Requires Python 3.11+, [uv](https://docs.astral.sh/uv/), Node.js and pnpm.

```bash
make install                  # uv sync + pnpm install
make lint typecheck test      # same checks as CI
```

The Python workspace is type-checked with `mypy --strict` and linted with `ruff`. Tests cover unit, Temporal integration (replay and worker-kill durability), migrations, and Playwright UI smoke tests.

```
packages/sdk-python/        ancora SDK: workflow, activity and node authoring
packages/common/            shared server library: ORM, event bus, tracing, metrics
packages/cli/               ancora CLI
services/api-gateway/       REST + WebSocket control plane, chaos engine, replay
services/workflow-workers/  orchestration workers
services/activity-workers/  execution workers: nodes, Ray dispatch, heartbeats
services/scheduler/         admission control
services/event-consumer/    projections, reconciler, metrics
web/                        Next.js dashboard
deploy/                     Docker Compose, Prometheus and Grafana config
docs/                       RFCs, ADRs, design notes, implementation plan
```

## Roadmap

Done:

- Durable core with worker-kill recovery
- Ray execution backend with async completion and heartbeat checkpointing
- Scheduler, node library and idempotency inbox
- Observability: projections, live DAG, tracing, metrics, replay
- Chaos experiments with invariant checks and fast failover

Planned:

- Signed third-party plugins
- Kubernetes deployment (Helm, KubeRay, KEDA)
- OIDC/RBAC and tenant isolation
- Declarative SDK and LangGraph adapter

Details are in the [implementation plan](docs/IMPLEMENTATION-PLAN.md).

## Documentation

- [RFC-0001: Vision and architecture](docs/RFC-0001-durable-ai-runtime.md)
- [RFC-0001a: Architecture review](docs/RFC-0001a-architecture-review.md)
- [Design notes](docs/design-notes.md)
- [Architecture decision records](docs/adr/)
- [Changelog](CHANGELOG.md)

## Contributing

Contributions are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request. To report a vulnerability, follow [SECURITY.md](SECURITY.md) rather than opening a public issue.

## License

Licensed under the [Apache License 2.0](LICENSE).
