# Kiln — Project Context

> Read this first. It is short on purpose. If something is unclear, ask. Do not invent scope. Full vision: `specs/VISION.md`.

## What this is
A **durable AI coding harness**. Give it a repo and a task. It runs an AI agent inside an isolated sandbox that analyses the repo, writes code, runs tests, and returns a patch. Runs survive crashes of the orchestrator, a worker or a container: they resume, with nothing lost or duplicated.

- **Two cores:** durability (journal + replay, leases, idempotency, recovery) and harness quality (tools, edit format, context, self-verification).
- **Constraints:** $0, runs on the owner's laptop (Mac, 24 GB RAM).
- **Stack:** Go (orchestrator, worker, harness), Postgres, Docker, Ollama (local LLM); React UI last.

## Project series (separate projects)
1. **Kiln**: durable agent runtime + harness (this repo).
2. **Rollout and verification runner**: runs agents on many tasks via Kiln and verifies them with hidden tests.
3. **KV-cache-aware inference router**: a proxy that routes model calls by prompt prefix.

**Owner:** 3rd-year CS student , new to AI infra and distributed systems.

## The real goal
**Learning first.** I want to get into the AI infra / distributed systems / backend lane by building a series of projects. This is project #1.

Success means: I understand every layer and can explain it, there is a working demo, and the numbers are measured. It does not mean users, a hosted product, or polish.

## Principles (how we work)
1. **Learning first.** Understanding beats shipping. Explain concepts as we go.
2. **Speed over perfection.** Decide fast on cheap, reversible things. Slow down only on costly ones (event schema, stack).
3. **Dumb version first.** Get the simplest thing working end to end, then build on top, then optimise.
4. **Don't over-plan, don't over-complicate.** Plan only what is costly and needed to start. Learn and plan as we go.
5. **Production hardening is the last step.** Not now.
6. **I keep control.** Fewer automations. Build from first principles.

## Coding principles
1. **Bare minimum first.** The smallest code that works. No speculative features.
2. **Build black boxes.** Each module hides its internals behind a small interface so it can be swapped or rewritten.
3. **Use external vendors where useful.** For non-core pieces (hosting, auth, DB, logging, UI components, the LLM API itself). Build by hand the layers I'm here to learn: agent loop, sandbox lifecycle, event log, queue and concurrency.
4. **Build vertical slices.** Each slice goes end to end (API → agent → sandbox → events → output), thin but complete. Independent slices can be built in parallel. Avoid building a whole layer before another exists.
5. **Build deep modules.** A simple interface on the outside, real work on the inside. Few functions, doing a lot.
6. **Use AI, the internet and real-world data.** Search docs, read open-source code (OpenHands, SWE-agent), and scrape real repos and GitHub issues as test tasks, instead of toy examples.

## Working agreement for Claude Code
- Before each stage: 3–5 lines on the concept and what we're about to build. Then build the smallest version. Then tell me how to run it.
- Don't add a dependency, framework, queue or database without saying why and checking with me.
- Don't abstract until something is used twice. 
- On the open decisions , show options and trade-offs briefly. Don't pick silently.
- If I'm over-planning or over-complicating, say so.
- Claims like "100+ concurrent agents" and "startup under 5s" are targets. They count only when measured (e.g. p95 at N concurrent).

## Status
- **Spec set (locked, in order):** VISION ✅ → REQUIREMENTS ✅ → SPIKES → DESIGN + DATA_MODEL → ADRs (as costly decisions arise) → PLAN → build v1
- **Now:** spikes (`specs/SPIKES.md`)
- **Next:** design + data model
- Update this section at the end of each stage.