# Kiln — Requirements

> Derived from `specs/VISION.md`. v1 is detailed; later stages are headlines only and get detailed when we reach them.
> **FR** = functional (what Kiln does). **NFR** = non-functional (limits and qualities). **AC** = acceptance criteria (the checks that prove v1 is done).

## v1: thin full slice (one run, no recovery)

### Functional requirements

| ID | Requirement |
|---|---|
| FR1 | `kiln run --repo <path> --task "<text>" --test "<command>"` submits a job. The repo must be a git repo |
| FR2 | `kiln server` (orchestrator) and `kiln worker` run as **separate processes**. The CLI talks to the server |
| FR3 | The server stores the job in Postgres with a status: `queued → running → succeeded / failed`. `failed` always has a reason |
| FR4 | A worker picks up the queued job and marks it `running` |
| FR5 | The worker starts a fresh Docker container with a **copy** of the repo (no mount). The original folder is never modified |
| FR6 | The worker runs the agent loop against a local Ollama model, with the tools `read_file`, `edit_file`, `run_shell`, `finish`. The loop runs in the worker and acts on the container via `docker exec` |
| FR7 | Every LLM call and tool call (input + output) is appended to an event log in Postgres, and saved **before** the next step starts (write-ahead) |
| FR8 | Budgets: the run stops at **30 steps** or **15 minutes**, whichever comes first → `failed` (reason: budget). Both limits are configurable |
| FR9 | After the agent calls `finish`, Kiln itself runs the `--test` command in the container: pass → `succeeded`, fail → `failed` (reason: tests) |
| FR10 | When the run ends, Kiln stores the `git diff` from the container and the CLI prints the job ID, final status, reason and diff |
| FR11 | The container is removed when the run ends, whatever the outcome |

### Non-functional requirements

| ID | Requirement |
|---|---|
| NFR1 | $0: runs entirely on the laptop (Mac, 24 GB). No paid services |
| NFR2 | Isolation: agent actions run only inside the run's container |
| NFR3 | Stack: Go, Postgres, Docker, Ollama |
| NFR4 | The event log is append-only: events are never edited or deleted |

### Acceptance criteria (v1 is done when all pass)

Test target: a tiny repo the owner creates, with one bug and one failing test.

| ID | Check | Proves |
|---|---|---|
| AC1 | Run Kiln on the tiny repo → the job ends `succeeded` or `failed` with a reason, and the CLI prints the diff | FR1–FR4, FR9, FR10 |
| AC2 | The original repo folder is byte-for-byte unchanged after the run | FR5, NFR2 |
| AC3 | The event log holds every LLM and tool call of the run, in order, with no gaps | FR7, NFR4 |
| AC4 | A task the agent cannot solve stops at ≤ 30 steps or ≤ 15 minutes with reason `budget` | FR8 |
| AC5 | No Kiln container is left running after the run | FR11 |
| AC6 | Server and worker run as two processes; stopping and starting either one doesn't require rebuilding the other | FR2 |

## Later stages (headlines only)

| Stage | Adds |
|---|---|
| v1.1 | Naive recovery: on restart, rerun interrupted jobs from scratch (at-least-once). Measure the duplicated work |
| v1.2 | Journal + replay: resume from the last completed step, with no repeated LLM or tool calls |
| Later: durability | Leases + heartbeats, idempotent steps, reconciliation loop, conversation + filesystem recovery |
| Later: scale | 10 concurrent runs (stretch 20), simple scheduler, cancel, timeouts |
| Later: harness | Better edit format, context management (repo map / search), stronger self-verification |
| Later: sandbox | Resource limits, cleanup of leaked containers, warm pool |
| Later: observability | Live streaming, basic metrics, JSONL trajectory export, React UI last |
| Later: test tasks | 3–5 small real repos with failing tests |
| Proof | 10 concurrent runs; kill the orchestrator, a worker and a container mid-run → completed / lost / duplicated = 10 / 0 / 0, with recovery time and repeated work measured |
