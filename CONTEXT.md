# Kiln — Context

> Only decisions the project owner has actually made go here. Everything else stays an open question until it's decided.

## 1. Purpose
- Learning project to get into **AI infrastructure**.
- A **benchmark project**: results should be measurable and worth writing up.
- **Don't abstract away important learning layers.** Build them yourself where that teaches something and makes the project better.

## 2. What Kiln is (in progress)
A cloud-native AI coding harness. *The idea itself is still being formed. See §5.*

## 3. Decisions made

| # | Decision |
|---|---|
| D1 | Interfaces: **CLI** + **web UI** (agent outputs, traces, etc.) |
| D2 | Differentiators: **ablation lab** (benchmark harness design choices against each other) + **time-travel sessions** (snapshot, fork, replay runs) |
| D3 | Core language: **Go** |

## 4. Goals stated by the owner
- Orchestrate **100+ concurrent agents** in **isolated cloud sandboxes**.
- **Autonomous execution loop**: repo analysis → code generation → testing → patch delivery.
- **Environment startup under 5 s** (e.g. prebuilt images, repo caching).
- **React control plane** streaming live execution traces, agent reasoning, terminal output and generated changes.

## 5. Open questions (to work through, one topic at a time)

| # | Topic | Question | Status |
|---|---|---|---|
| 0 | Idea | What exactly are we building, for whom, and what's the smallest first version? | in progress |
| 1 | Agent loop | Loop shape, stop conditions, error handling | in progress |
| 2 | Tools | Which tools, and how file editing works | open |
| 3 | Sandbox isolation | Containers vs gVisor vs microVMs | open |
| 4 | Loop placement | Agent loop inside or outside the sandbox? | open |
| 5 | Fast startup | Images, caches, warm pools, snapshots | open |
| 6 | Orchestration | Kubernetes vs Nomad vs custom | open |
| 7 | State & events | DB rows vs event log vs both | open |
| 8 | Streaming to UI | Polling vs SSE vs WebSockets | open |
| 9 | Evals | How to measure "better" | open |
| 10 | Time-travel | Snapshot, fork, replay | open |
