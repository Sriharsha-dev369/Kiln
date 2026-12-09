# Kiln — Vision

> Project #1 of 3 AI infra projects. Status: vision drafted, not yet built.

## One-liner
**Kiln runs AI coding agents in isolated sandboxes, so that long tasks finish reliably, even when the orchestrator, a worker, or a container crashes mid-run.**

## Problem
- An LLM alone is text in → text out. A **harness** (loop + tools + context + sandbox) turns it into a coding agent.
- One agent on a laptop is a script. Many long-running agents, isolated and crash-safe, is a **system**.
- Agent runs take minutes. A crash today loses the work or runs it twice.
- Resuming an agent is harder than resuming a normal job:
  - LLM output is non-deterministic: re-calling the model changes the run's path.
  - Tools have side effects: re-running an edit or a test can corrupt state.
  - State lives in two places: the conversation and the container's filesystem.

## Identity
**Durable agent runtime + strong harness.** Two cores: durability (D) and harness quality (A). Every other layer supports them.

## Layers

| Layer | Mark | In scope | Out of scope (for now) |
|---|---|---|---|
| **A. Harness** | **Core** | Agent loop, good tools, solid edit format, context management (repo map / search), self-verification (runs tests), budgets and stop conditions | Sub-agents |
| **B. Sandbox** | Thin → Medium | Docker, lifecycle (create → run → destroy), resource limits, cleanup; warm pool later | Firecracker / gVisor |
| **C. Orchestration** | Medium | Job API, Postgres-backed queue, simple scheduler, cancel, timeouts | Fairness, quotas |
| **D. Durability** | **Core** | Journal + replay, leases + heartbeats, idempotent steps, reconciliation loop, recovery of conversation + filesystem together | Leader election / multiple orchestrators |
| **E. Observability** | Medium | Event model (= the journal), live streaming, basic metrics; React UI last | Advanced dashboards |
| **F. Security** | Thin | Container isolation, no secrets inside the sandbox | Prompt-injection defence |
| **G. Interfaces** | Thin | CLI, REST API | GitHub integration |

## Central design idea: one event log, three uses

```
              ┌─▶ Durability: replay after a crash
Event log  ───┼─▶ Live streaming: UI tails the log
              └─▶ Trajectories: export as JSONL (input for project #2)
```

## Proof
Kill the orchestrator, a worker, or a container mid-run → every run resumes → none lost, none duplicated. Measured, not claimed.

## Constraints
- **Budget:** $0.
- **Runs on:** the owner's laptop (Mac, 24 GB RAM).

## Boundaries (other projects)

| Not Kiln | Belongs to |
|---|---|
| Running many tasks to score them, verifying with hidden tests, catching reward hacks | #2 Rollout and verification runner (built on Kiln) |
| Routing model calls across inference servers by prompt prefix | #3 KV-cache-aware inference router (Kiln traffic as test load) |

## Decisions

| # | Decision | Choice | Why |
|---|---|---|---|
| 1 | LLM | **Local via Ollama** (for now). The harness reaches the model through one small interface, so a cloud API can be added later | $0 and no rate limits during repeated crash tests; a weaker model makes harness quality matter more. Cost: low LLM concurrency (agents queue for the model) |
| 2 | Scale target | **10 concurrent runs; stretch 20** | Enough for real contention (shared LLM, many containers) without running out of laptop memory. Report runs completed / lost / duplicated, recovery time, repeated work |
| 3 | Sandbox | **Yes: every run gets its own Docker container** | Agent code can't touch the host or other runs. Docker-level isolation, not VM-level |
| 4 | v1 scope | **Thin full slice**: CLI → orchestrator (Postgres job table) → worker → Docker container → agent loop (tools: `read_file`, `edit_file`, `run_shell`, `finish`) → every step appended to an event log → `git diff`. One run, no recovery | Touches every layer; the event log exists from day one. Next: v1.1 naive rerun-from-scratch recovery (measure duplicates) → v1.2 journal + replay |
| 5 | Stack | **Go for everything (orchestrator, worker, harness/agent loop); React only for the UI, last**. Postgres, Docker. The agent loop runs **in the worker**, outside the container, and drives it via `docker exec` | One language owns both the loop and its journal, so durability stays in one place. Go is the main infra language. A container crash doesn't kill the loop |

## Open questions
1. ~~**LLM**~~: decided, see Decisions.
2. ~~**Stack**~~: decided, see Decisions.
3. ~~**v1 scope**~~: decided, see Decisions.
4. ~~**Scale target**~~: decided, see Decisions.
5. **Filesystem recovery:** container snapshot vs replaying tool calls vs something else. **Postponed to the design step** (depends on the journal design).
