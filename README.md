# AgentOrchestrator

> **Distributed multi-agent workflow orchestration — Python, CLI, structured observability.**

[![Python](https://img.shields.io/badge/python-3.10%2B-blue)](https://python.org)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen)](CONTRIBUTING.md)

AgentOrchestrator is an open-source framework for building, running, and observing
multi-agent pipelines in distributed Python systems. It provides:

- **CLI (`agentctl`)** — run pipelines, inspect status, manage workspaces, start workers
- **Pipeline engine** — sequential, parallel, and fail-fast execution modes
- **Lifecycle routing** — per-agent timeout, retries, status tracking, and result emission
- **Structured JSON output** — machine-readable logs and results for CI/automation
- **Nested workspaces** — isolated artifact storage per run, per agent
- **Distributed scheduler** — job queue with stall detection and dead-letter routing
- **In-process metrics** — counters and duration samples, exportable as JSON

---

## Installation

```bash
pip install agent-orchestrator
```

Or from source:

```bash
git clone https://github.com/your-org/AgentOrchestrator
cd AgentOrchestrator
pip install -e ".[dev]"
```

---

## Quick Start

```python
import asyncio
from agent_orchestrator import Orchestrator
from agent_orchestrator.core.pipeline import ExecutionMode

async def fetch(ctx=None):
    return {"rows": 100}

async def transform(ctx=None):
    return {"processed": ctx.get("fetch", {}).get("rows", 0)}

async def main():
    orch = Orchestrator(name="etl")

    result = await orch.run_pipeline(
        "etl",
        [
            orch.agent("fetch",     fetch,     timeout=10),
            orch.agent("transform", transform, timeout=10),
        ],
        mode=ExecutionMode.SEQUENTIAL,
    )
    print(result.status, result.total_duration_ms)

asyncio.run(main())
```

---

## CLI

```bash
# Run a pipeline from a module
agentctl run pipeline my_project.pipelines.etl --fn main

# Emit structured JSON logs + result
agentctl --json run pipeline my_project.pipelines.etl

# Show runtime status
agentctl status show

# Manage workspaces
agentctl workspace list .orch/etl
agentctl workspace clean .orch/etl --yes

# Start a distributed worker
agentctl worker start --concurrency 8
```

---

## Execution Modes

| Mode         | Behaviour |
|---|---|
| `SEQUENTIAL` | Agents run one after another; context flows between them |
| `PARALLEL`   | All agents run concurrently; failures are captured, not propagated |
| `FAIL_FAST`  | First failure aborts the pipeline immediately |

---

## Nested Workspaces

```python
run_ws  = orch.nested_workspace("runs/run-001")
agent_ws = run_ws.nested("agent-fetch")

agent_ws.write_json("result.json", {"rows": 42})
print(agent_ws.read_json("result.json"))
```

---

## Structured JSON Output

All components emit structured JSON when `--json` is passed:

```json
{
  "pipeline_name": "etl",
  "status": "success",
  "total_duration_ms": 312.4,
  "agent_results": [
    { "agent_name": "fetch", "status": "success", "duration_ms": 104.2, "attempt": 1 },
    { "agent_name": "transform", "status": "success", "duration_ms": 208.2, "attempt": 1 }
  ],
  "failed_agents": []
}
```

---

## Distributed Scheduler

```python
from agent_orchestrator.distributed.scheduler import Scheduler
from agent_orchestrator.distributed.worker import Worker

scheduler = Scheduler(stall_timeout=30.0)
worker = Worker(scheduler, concurrency=4)

worker.register("my-job", my_handler)

await scheduler.submit("my-job", {"key": "value"})
await worker.start()
```

Stall detection — jobs dispatched but never ack'd within `stall_timeout` are flagged:

```python
stalled = await scheduler.detect_stalls()
```

---

## Observability

```python
from agent_orchestrator.observability.logger import configure_logging

configure_logging(json_output=True, level="INFO")  # structured JSON to stderr
```

Metrics snapshot:

```python
print(orch.metrics.snapshot())
# {
#   "counters": { "etl.pipeline.started{pipeline=etl,mode=sequential}": 1, ... },
#   "samples":  { "etl.pipeline.duration_ms{pipeline=etl}": { "avg": 312.4, ... } }
# }
```

---

## Project Structure

```
AgentOrchestrator/
├── agent_orchestrator/
│   ├── core/           # Orchestrator, Agent, Pipeline, Registry
│   ├── distributed/    # Scheduler, Worker
│   ├── observability/  # Structured logger, Metrics
│   ├── workspace/      # Nested workspace manager
│   ├── cli/            # agentctl CLI (Typer + Rich)
│   └── utils/          # Errors, JSON output helpers
├── tests/              # pytest suite (async)
├── examples/           # Runnable demos
└── pyproject.toml
```

---

## Running Tests

```bash
pytest --cov=agent_orchestrator --cov-report=term-missing
```

---

## Contributing

PRs welcome. Please open an issue first for significant changes.

```bash
pip install -e ".[dev]"
ruff check .
mypy agent_orchestrator
pytest
```

---

## License

MIT © AgentOrchestrator Contributors
