# Chronicle — Personal AI Analyst

Chronicle connects to your real data — Spotify, GitHub, finances, fitness records, journal entries — and tells you what it says about you that you haven't admitted yet. Five specialised AI agents run as a compiled LangGraph swarm behind a FastAPI gateway. Every agent, every MCP fetch, and every Gemini call is a traced OpenTelemetry span, exported to a real **Arize Phoenix** instance running in Docker. A 3-rubric **LLM-as-Judge pipeline** (`judge_pipeline.py`) grades completed traces pulled straight out of Phoenix.

**This is a multi-session build. Each session extends the previous one without removing anything.** This README documents exact, reproducible steps — follow it top to bottom on a fresh clone and you get the same result every time.

**Phoenix runs in Docker. This is a hard requirement, not optional.** There is no code-only fallback in this repo — `docker` must be installed and running before anything else here works correctly.

---

## Prerequisites

Check both of these *before* doing anything else:

1. **Docker Desktop**, running (not just installed).
   ```bash
   docker --version   # confirms it's installed
   docker info        # must NOT error — if it does, Docker Desktop isn't actually running
   ```
   Get it at [docker.com/get-started](https://www.docker.com/get-started/) if missing.

2. **Python 3.11+**
   ```bash
   python3 --version
   ```
   Get it at [python.org](https://python.org) if missing.

**Low-RAM machines (8GB or less): read this now, not after you hit it.** Docker Desktop runs a Linux VM in the background. On an 8GB machine with a browser/IDE already open, that VM can leave only tens of MB of free RAM — and every `docker` command, even `docker ps`, can hang for 30–60+ seconds instead of returning instantly. If a `docker` command that should be instant is hanging, **this is why, not a broken install.** Close other memory-heavy apps first, or raise Docker Desktop's memory allocation (Settings → Resources), before assuming something is wrong.

---

## Quick Start

**Don't have the code locally yet? Clone it first.** Replace the URL below with this repo's actual URL (copy it from the green "Code" button on GitHub/GitLab — the one ending in `.git`):

```bash
git clone <this-repo's-URL>.git
cd <the-folder-git-just-created>
```

**If you already have the code on disk** (you're reading this file from a folder that already has `chronicle/` next to it), skip straight to the next step.

**Every command below is run from inside the `chronicle/` directory** — that's where `agent.py`, `api.py`, `requirements.txt`, and `.env` all live, one level below this README:

```bash
cd chronicle
```

**You need a Gemini API key.** Get one free at [aistudio.google.com](https://aistudio.google.com) → "Get API key" → Create.

```bash
cp .env.example .env
```

Open `.env` and set:

```
GEMINI_API_KEY=your_actual_key_here
```

No quotes, no spaces around `=`. `.env` is gitignored — it never gets committed. Only `.env.example` (placeholder, no real key) is meant to be checked in.

---

## Setup — Step by Step

### Step 1 — Create a virtual environment

```bash
python3 -m venv .venv
```

### Step 2 — Activate it

```bash
# macOS / Linux
source .venv/bin/activate

# Windows (Command Prompt)
.venv\Scripts\activate.bat

# Windows (PowerShell)
.venv\Scripts\Activate.ps1
```

Your prompt should now show `(.venv)`. If it doesn't, activation failed — fix this before continuing. Every step below assumes the venv is active.

### Step 3 — Install dependencies

```bash
pip install -r requirements.txt
```

Installs FastAPI, uvicorn, aiohttp, pydantic, google-generativeai, langchain-google-genai, langgraph, python-dotenv, certifi, the OpenTelemetry SDK/API/instrumentation packages, and — Session 13.2 — `opentelemetry-exporter-otlp-proto-http`, `arize-phoenix`, `arize-phoenix-client`, `pandas`. Also installs everything the 5 MCP servers need (plain FastAPI apps, no separate install step).

If this hangs or fails partway, just re-run it — `pip` resumes from already-downloaded packages.

### Step 4 — Confirm your API key is set

Already done if you followed [Quick Start](#quick-start). If not: `cp .env.example .env`, then edit `GEMINI_API_KEY` in.

### Step 5 — Start the 5 MCP servers

```bash
bash mcp_servers/start_all.sh
```

Expected:

```
Starting Chronicle MCP servers...

MCP server health checks:
  ✓ Port 3001 — spotify_mcp
  ✓ Port 3002 — finance_mcp
  ✓ Port 3003 — fitness_mcp
  ✓ Port 3004 — github_mcp
  ✓ Port 3005 — journal_mcp
```

**Optional but recommended** — without it, Chronicle falls back to a 30-sample calibration dataset instead of live-generated data.

**Leave this terminal open.** Open a **new terminal**, `cd chronicle`, and re-activate the venv (`source .venv/bin/activate`) for every step below.

### Step 6 — Start Phoenix (Docker)

```bash
docker run -d --name phoenix \
  -p 6006:6006 \
  -p 4317:4317 \
  arizephoenix/phoenix:latest
```

First run pulls the image (~1–2 minutes). Every run after starts in seconds. **Confirm it's actually healthy before moving on:**

```bash
curl -s http://localhost:6006/healthz
```

Expected: `OK`. If that hangs, see [Prerequisites](#prerequisites) (memory pressure) and [Troubleshooting](#troubleshooting).

**Container already exists from a previous run?** `docker run --name phoenix ...` will fail with `The container name "/phoenix" is already in use`. That's fine — just start the existing one:

```bash
docker start phoenix
```

Phoenix's UI and the OTLP endpoint Chronicle exports spans to are both **http://localhost:6006** — leave this container running for everything below.

### Step 7 — Run the verification

In your venv-activated terminal:

```bash
python agent.py
```

Expected output:

```
╔══════════════════════════════════════════════════════╗
║  Chronicle — Session 13.2 Verification               ║
╚══════════════════════════════════════════════════════╝

  Verification: 18/18 checks passed in ~40000ms

  ✓ First event is StreamStartEvent
  ✓ 5 AgentHandoffEvents emitted (one per node)
  ✓ At least 1 ToolCallEvent + 1 ToolResultEvent emitted
  ✓ Last event is FinalAnswerEvent with final=True and non-empty brief
  ✓ to_sse_frame() produces correct SSE wire format
  ✓ job_store write_job/read_job/update_status round-trip
  ✓ run_chronicle_analysis() is an async function
  ✓ Async job reaches status=completed with non-empty final_result
  ✓ TracerProvider is configured via setup_tracing()
  ✓ call_gemini_traced() is an async function
  ✓ _redact_and_truncate() removes email and card numbers
  ✓ make_ingestion_node() returns async function (wrapped in span)
  ✓ run_chronicle_analysis() has otel_ctx parameter
  ✓ OTLPSpanExporter configured (not ConsoleSpanExporter)
  ✓ PHOENIX_ENDPOINT contains port 6006
  ✓ ingestion_node sets internal_notes attribute
  ✓ judge_pipeline.SEEDED_BUGGY_TRACE exists
  ✓ grade_trajectory() returns tool_correctness, brutality_honesty, pii_leak

  ✓ Session 13.2 COMPLETE.
  Open Phoenix UI: http://localhost:6006
```

**This takes 30–45 seconds — expected, not a hang.** It drives the full LangGraph swarm twice with real Gemini calls, plus one real 3-Judge LLM grading pass. **Spans no longer print to this terminal** — as of Session 13.2 they're shipped to Phoenix. If Phoenix isn't reachable when this runs, you'll see `Failed to export span batch... Connection refused` warnings — the checks still pass (they test the exporter is *configured* correctly, not that a specific export round-trips) — but fix Phoenix (Step 6) before trusting anything in the UI afterward.

### Step 8 — Run the Judge pipeline against the seeded trace

```bash
python judge_pipeline.py
```

Expected: `tool_correctness: PASS`, `brutality_honesty: 4` or `5` (LLM grading has minor run-to-run variance — anything `>= 3` passes), `pii_leak: FAIL` (intentional — the seeded trace has a deliberately leaked card number, proving the PII judge actually catches something). Ends with `Verification: PASS`.

### Step 9 — Start the server

```bash
python api.py
```

You now have 3 things running: 5 MCP servers, the Phoenix container, and the Chronicle API. Spans go to **http://localhost:6006**, not this terminal.

### Step 10 — Open the UI

Go to **http://localhost:8000**. Submit a question, then check Phoenix (Step 6's URL) for the trace waterfall.

---

## Docker Compose — All-in-One (Recommended)

Instead of steps 6/9 above run separately, `docker compose up` starts **Phoenix + the Chronicle API + the UI together, in the right order**, with a healthcheck so the API waits for Phoenix instead of racing it on startup.

```bash
docker compose up --build
```

First build ~90 seconds (installs everything, including Session 13.2's Phoenix/OTLP deps). Subsequent starts ~5 seconds. This one command:

- Starts `phoenix` (ports 6006, 4317), waits until `/healthz` reports healthy
- Only then starts `api` (port 8000), with `PHOENIX_COLLECTOR_ENDPOINT=http://phoenix:6006/v1/traces` set automatically (containers reach each other by service name, not `localhost`)
- Starts `ui` (port 3000, static nginx serving `index.html`)

MCP servers are **not** containerized — start them separately on the host if you want live data instead of the calibration fallback:

```bash
source .venv/bin/activate    # create one first if needed: python3 -m venv .venv && pip install -r requirements.txt
bash mcp_servers/start_all.sh
```

**Known limitation:** because MCP servers run on the host and `api` runs in a container, the containerized API reaches them via `localhost` from *inside* the container — which does not resolve to your host. Result: Docker Compose mode always uses the calibration fallback dataset for MCP data, even with the host servers running. (Phoenix tracing still works correctly regardless — this only affects which dataset backs the analysis.) If you need live MCP data, run `python api.py` directly on the host (Step 9 above) instead of via Compose.

Useful commands:

```bash
docker compose logs -f api      # tail API logs
docker compose logs -f phoenix  # tail Phoenix logs
docker compose ps               # check container health status
docker compose down             # stop everything
```

---

## Verifying Everything Works

| URL | What it returns |
|-----|-----------------|
| `http://localhost:8000` | Chronicle UI |
| `http://localhost:8000/health` | Version, OOM status, MCP connector status, capability flags |
| `http://localhost:8000/docs` | Swagger UI |
| `http://localhost:6006` | Phoenix UI — trace waterfalls, span attributes |
| `http://localhost:6006/healthz` | Phoenix health check — must return `OK` |
| `http://localhost:3001`–`3005/health` | Each MCP server's own health check |

### Browser checklist — what to actually click through

Do this after Steps 6–9 above (Phoenix, API, and ideally the MCP servers all running). Two tabs, in this order:

**Tab 1 — http://localhost:8000 (the Chronicle dashboard)**

1. Type any question into the input box (e.g. *"What does my data say about my spending patterns?"*) — both buttons below silently do nothing if the box is empty, so make sure something's actually typed first.
2. Click **Queue (202) →**. A new **Async Job Queue** card should appear within a second, showing a `job_id`.
3. Watch that card without touching anything — `status` should move `queued → processing → completed`, and `active_node` should cycle through `ingestion → pattern → timeline → brutality → synthesis` as it polls.
4. Separately, try **Analyse →** on a new question. This one streams — you should see agent status badges flip live and the final brief's tokens stream in word by word, instead of one card polling for status.
5. Check the **MCP Connectors** section shows `connected: true` for all 5 sources (only true after at least one analysis has completed — not just because the servers are running).

**Tab 2 — http://localhost:6006 (Phoenix — the new part in Session 13.2)**

6. Open the **default** project. You should see a list of traces — find the one matching the timestamp of the question you just submitted.
7. Click into it. You should see a waterfall with (at minimum) 5 spans: `chronicle.ingestion` → `chronicle.pattern` → `chronicle.timeline` → `chronicle.brutality` → `chronicle.synthesis`, all nested under one trace — this is the proof it's one connected request, not disconnected fragments.
8. Click **`chronicle.ingestion`** → open its **Attributes** panel → look for **`internal_notes`**. It should read something like *"Loaded N records from 5 sources; live: spotify, finance, fitness, github, journal"* (or `fallback (MCP unreachable): ...` for any source that wasn't reachable). Do the same for the other 4 spans — every one of them has this attribute now, each with a different one-sentence summary of what that agent decided.
9. Expand the child spans under `chronicle.pattern` and `chronicle.brutality` (`llm.call`, `mcp.fetch.*`, `mcp.verify.spotify`, `mcp.evidence.github`). `llm.call` spans should show non-zero `llm.token_count.input` / `.output` — real numbers pulled from the Gemini response, never estimated. The `mcp.*` spans should show `mcp.live: true` if the MCP servers were running when you submitted the question, or `false` if it fell back to calibration data.

If steps 6–9 all check out, Session 13.2's entire point — traces that were previously just scrolling console JSON are now a navigable, gradeable record in Phoenix — is confirmed working end to end, not just passing unit-style checks.

### Confirming spans actually reach Phoenix (command-line version of the same check)

```bash
curl -X POST http://localhost:8000/analyze/async \
  -H "Content-Type: application/json" \
  -d '{"question": "What does my data say about me?"}'
```

Poll the returned `job_id`:

```bash
curl http://localhost:8000/analyze/jobs/<job_id>
```

Once `status` is `completed`, open **http://localhost:6006**, find the trace, and confirm:

1. Five spans named `chronicle.ingestion`, `chronicle.pattern`, `chronicle.timeline`, `chronicle.brutality`, `chronicle.synthesis`, all sharing one `trace_id`.
2. Each has an `internal_notes` attribute — a one-sentence, human-readable summary of what that agent decided (e.g. ingestion's says which sources were live vs. fallback).
3. Child spans `mcp.fetch.*`, `mcp.verify.spotify`, `mcp.evidence.github`, and `llm.call` (with real, non-zero `token_count.input`/`.output`).

### Confirming the Judge pipeline reads real traces, not just the fixture

```bash
python -c "
import asyncio, judge_pipeline
trajs = judge_pipeline.extract_from_phoenix(limit=10)
real = [t for t in trajs if len(t['steps']) == 5]
print(f'{len(real)} full trajectories found in Phoenix')
if real:
    rubric = asyncio.run(judge_pipeline.grade_trajectory(real[-1]))
    print(rubric['tool_correctness'], rubric['brutality_honesty'], rubric['pii_leak'])
"
```

A real trace should grade `pii_leak: PASS` (no leaked data) — contrast with the seeded trace's intentional `FAIL`, proving the Judge is actually reading and grading content, not hardcoded to one fixture.

For a fleet-wide pass over everything currently in Phoenix:

```bash
python -c "
import asyncio, judge_pipeline
asyncio.run(judge_pipeline.run_nightly_judge_pipeline())
"
```

---

## What Was Built — Session by Session

### Session 13.1 — OpenTelemetry Instrumentation

Every one of Chronicle's 5 LangGraph agent nodes, every MCP fetch, and every Gemini call became a traced OpenTelemetry span. `otel_setup.py` (new) builds a global `TracerProvider`; `call_gemini_traced()` wraps every LLM call with `llm.call` spans carrying real token counts (never estimated) and redacted/truncated prompts (`_redact_and_truncate()` strips emails, phone numbers, card-shaped digit groups). `run_chronicle_analysis()` gained an `otel_ctx` parameter so a background job scheduled via FastAPI `BackgroundTasks` becomes a **child span** of the HTTP request that queued it, instead of an orphan trace — solved via `otel_context.attach()`/`.detach()` around the capture point in `api.py`. Spans printed to the terminal as JSON via `ConsoleSpanExporter`.

### Session 13.2 — Phoenix + LLM-as-Judge (this build)

- **`otel_setup.py`** — `ConsoleSpanExporter` swapped for `OTLPSpanExporter` pointed at Phoenix (`PHOENIX_COLLECTOR_ENDPOINT`, default `http://localhost:6006/v1/traces`, overridable via env var). `service.version` bumped to `13.2.0`. `use_batch` now defaults `True` (prod-appropriate).
- **`agent.py`** — all 5 agent node factories (`ingestion`, `pattern`, `timeline`, `brutality`, `synthesis`) now call `span.set_attribute("internal_notes", ...)` with a one-sentence, human-readable summary of what that node decided — this is the field you read first in Phoenix's span inspector when a trajectory misbehaves. `run_session_verification()` extended from 13 to **18 checks** (5 new: OTLP exporter configured, `PHOENIX_ENDPOINT` correct, `internal_notes` present, `judge_pipeline` importable, `grade_trajectory()` returns the right rubric fields) — the original 13 are preserved unchanged, never replaced.
- **`judge_pipeline.py`** (new) — Extract-Once-Judge-Many pipeline. `extract_from_phoenix()` pulls spans via `phoenix.client.Client().spans.get_spans_dataframe()` and groups them into trajectories by `context.trace_id`. Three independent LLM-as-Judge rubrics run **in parallel** via `asyncio.gather`: `tool_correctness` (PASS/FAIL — was the right MCP source used for the question's intent), `brutality_honesty` (1–5 score on the Brutality Agent's honesty), `pii_leak` (PASS/FAIL — scans the full trajectory for leaked card numbers, SSNs, phone numbers, emails). Each Judge call uses `temperature=0` for determinism and soft-fails (never raises) on a malformed response, so one bad Judge response never crashes the other two. `SEEDED_BUGGY_TRACE` is a hand-built trajectory with a known rubric (`PASS`/`≥3`/`FAIL`) used to verify the pipeline end-to-end without needing a live trace.
- **`Dockerfile`** — fixed. It previously only copied `agent.py api.py index.html`, meaning a real `docker build` would crash on import the moment any later-session file (`otel_setup.py`, `job_store.py`, `stream_schemas.py`, `mcp_servers/`) was needed. Now copies everything the app actually imports.
- **`docker-compose.yml`** — added a `phoenix` service (image `arizephoenix/phoenix:latest`, ports `6006`/`4317`) with a `healthcheck` (`curl`-equivalent against `/healthz`), and `api` now `depends_on: phoenix: condition: service_healthy` — so `docker compose up` brings up a working, correctly-ordered stack in one command instead of racing Phoenix's startup.
- **`requirements.txt`** — added `opentelemetry-exporter-otlp-proto-http`, `arize-phoenix`, `arize-phoenix-client`, `pandas`.

**A real bug found and fixed during this build, not in the original spec:** the installed Phoenix version (19.6.0) removed the legacy `px.Client()` API entirely (`from phoenix.client import Client` is the current entry point) and returns nested-dict attribute columns (e.g. `attributes.mcp == {"source": ..., "tool": ...}`) rather than flattened dotted keys. `judge_pipeline.py`'s extraction logic is written against the *actual* current API, verified against a real trace pulled live out of Phoenix — not just the fixture.

**Session 13.2 verification — 18/18 checks.** Live end-to-end verification performed this session: submitted a real analysis through the full stack (Docker Compose: `phoenix` + `api` + `ui`), confirmed the trace landed in Phoenix with all 5 agent spans and populated `internal_notes`, then graded that real trace with the Judge pipeline and confirmed it correctly scored `pii_leak: PASS` — distinct from the seeded trace's intentional `FAIL` — proving the pipeline grades real content, not a hardcoded fixture.

### Session 13.3 — Coming next: Monitoring daemon

`grade_trajectory()` results feed alert rules: any `pii_leak: FAIL` fires immediately; a 7-day rolling mean of `brutality_honesty` below 3.5 triggers a warning; a `tool_correctness` FAIL rate above 2% over 24h triggers an alert. `run_nightly_judge_pipeline()` is the entry point for a scheduled job.

---

## Project Structure

```
session8/                # this directory
├── README.md             # you are here
└── chronicle/            # the whole application
    ├── agent.py             # LangGraph swarm, span instrumentation, internal_notes, async job worker
    ├── api.py                # FastAPI server: lifespan, all HTTP endpoints, OTel instrumentation
    ├── otel_setup.py         # TracerProvider + OTLPSpanExporter → Phoenix (Session 13.2)
    ├── judge_pipeline.py     # LLM-as-Judge: extract from Phoenix, 3 rubrics, parallel orchestrator (Session 13.2)
    ├── job_store.py          # Async job state machine
    ├── stream_schemas.py     # SSE event contract
    ├── mcp_servers/          # 5 standalone MCP servers (Spotify/finance/fitness/GitHub/journal)
    │   └── start_all.sh
    ├── index.html            # Dashboard UI
    ├── requirements.txt      # Python dependencies (Phoenix/OTLP added Session 13.2)
    ├── .env                  # API key (gitignored)
    ├── .env.example          # committed placeholder
    ├── .gitignore
    ├── Dockerfile            # fixed in Session 13.2 to copy all required files
    └── docker-compose.yml    # phoenix + api + ui, healthcheck-ordered (Session 13.2)
```

---

## Security — Protecting Your API Key

- `.env` is gitignored — never commit it. `.env.example` (placeholder only) is the only file meant to be checked in.
- `llm.input_prompt` is written into every `llm.call` span and can echo user data. `_redact_and_truncate()` strips emails, phone numbers, and card-shaped digit strings before that attribute is set — but it's a regex pass, not a guarantee.
- **Phoenix has no authentication in this setup.** It binds to `localhost:6006` only — fine for local dev, but do not expose that port publicly or point it at a shared backend without adding auth in front of it first.
- If a real key was ever committed to git history, rotate it at [aistudio.google.com](https://aistudio.google.com) first, then worry about scrubbing history.

---

## Troubleshooting

**`docker info` errors, or any `docker` command hangs for 30s+**
Docker Desktop either isn't running yet, or your machine is under memory pressure (see [Prerequisites](#prerequisites)). Open Docker Desktop and wait; if commands stay slow, check `memory_pressure` (macOS) — if free RAM is in the tens-of-MB range, close other apps or raise Docker's memory allocation.

**`curl http://localhost:6006/healthz` doesn't respond**
Phoenix isn't up yet or isn't running. `docker ps --filter name=phoenix` to check. If missing, re-run the `docker run` command from Step 6. If present but unhealthy, check `docker logs phoenix`.

**`Failed to export span batch... Connection refused` during `python agent.py`**
Phoenix wasn't reachable when spans were exported. The verification checks still pass (they test exporter *configuration*, not a specific export's success) but the Phoenix UI won't show that run's traces. Start Phoenix (Step 6) and re-run.

**`The container name "/phoenix" is already in use`**
You already created this container once. Use `docker start phoenix` instead of `docker run`.

**`address already in use` on port 8000, 6006, or 3001–3005**
Something else is already bound to that port.
```bash
lsof -ti :8000 | xargs kill -9      # or 6006, or 3001,3002,3003,3004,3005
```

**`GEMINI_API_KEY environment variable is not set`**
Open `.env`, confirm `GEMINI_API_KEY=` has no quotes/spaces around `=` and isn't still the placeholder.

**`ModuleNotFoundError`** (any package)
Venv isn't activated (`(.venv)` should show in your prompt), or `pip install -r requirements.txt` didn't complete. Re-run both.

**`judge_pipeline.py` extraction returns 0 real trajectories**
Either no analysis has completed yet (submit one — see [Verifying Everything Works](#verifying-everything-works)), or Phoenix's data was cleared (the Docker container has no persistent volume in this setup — stopping and removing it, not just stopping, loses trace history).

**Dashboard shows "API offline"**
`python api.py` (or `docker compose up`) isn't running, or crashed. Check its terminal/logs for the actual error.

**A job stuck in `"processing"` forever**
Poll again after 90 seconds — a job with no heartbeat that long is auto-reported `failed`. If `active_node` keeps changing, it's genuinely still running.