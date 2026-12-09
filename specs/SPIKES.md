# Kiln — Spikes

> A **spike** is a small throwaway experiment that removes one unknown before design. The code is not kept; the **result** below is.
> Each spike: the question → how to test it → what counts as a pass → the result → what it changes in the design.

## Summary

| ID | Question | Blocks | Status |
|---|---|---|---|
| S1 | Can a local Ollama model do reliable tool calling from Go, and which size is usable? | Harness design (FR6) | Not started |
| S2 | Can Go drive a Docker container fast enough per tool call (start, copy repo, exec, diff)? | Sandbox design (FR5, FR6, FR10, FR11) | Not started |
| S3 | Can workers safely claim jobs from one Postgres table with no double pickup? | Orchestration design (FR3, FR4) | Not started |
| S4 | How many LLM requests can Ollama serve in parallel on this Mac, and how fast? | Scale stage only. **Not needed for v1** | Later |

---

## S1: Ollama tool calling from Go

| | |
|---|---|
| **Unknown** | Small local models may produce broken or missing tool calls. If they can't call tools, the harness design has to change |
| **Method** | A Go program sends prompts + 2 tool definitions (`read_file`, `finish`) to Ollama, tries ~10 simple tasks, and counts the results. Compare 2 model sizes (~7B and ~14B coder models with tool support in the Ollama library at spike time) |
| **Measure** | % valid tool calls (right tool, valid JSON arguments) · tokens/sec · RAM used |
| **Pass** | ≥ 90% valid tool calls on at least one size, at a speed that is bearable for a 30-step run |
| **Candidate dependency** | Ollama's official Go client (`github.com/ollama/ollama/api`) vs plain HTTP calls |
| **Result** | _TBD_ |
| **Design impact** | _TBD_ (model choice; whether the loop needs retries or repair for bad tool calls) |

## S2: Docker from Go

| | |
|---|---|
| **Unknown** | Each agent step is a `docker exec`. If that is slow, a 30-step run is slow. Copying the repo in and getting the diff out must also work |
| **Method** | A Go program: start a container → copy a small git repo in → run `ls`, `cat` and a test command via exec → `git diff` → remove the container |
| **Measure** | Container start time · exec round-trip time · copy time · whether the container is gone afterwards |
| **Pass** | Exec round trip well under 1 s; start + copy within a few seconds; nothing left over |
| **Candidate dependency** | Docker's official Go SDK vs calling the `docker` CLI from Go |
| **Result** | _TBD_ |
| **Design impact** | _TBD_ (SDK or CLI; how files move in and out) |

## S3: Safe job pickup in Postgres

| | |
|---|---|
| **Unknown** | With 2+ workers reading one job table, two workers might grab the same job → duplicated work |
| **Method** | Insert 100 jobs. Run 2–3 Go workers at once, each claiming jobs with `SELECT … FOR UPDATE SKIP LOCKED` |
| **Measure** | How many times each job was claimed |
| **Pass** | Every job claimed exactly once |
| **Candidate dependency** | Postgres running in Docker; Go driver `pgx` |
| **Result** | _TBD_ |
| **Design impact** | _TBD_ (whether a Postgres table is enough as the queue, or a separate queue is needed) |

## S4: Ollama concurrency (later, before the scale stage)

| | |
|---|---|
| **Unknown** | The scale target (10 concurrent runs) shares one Ollama. How many requests run in parallel, and how much slower each gets |
| **Method** | Send 1, 2, 4, 8 requests at once and time them |
| **Measure** | Latency per request and total tokens/sec at each level |
| **Result** | _TBD_ |
