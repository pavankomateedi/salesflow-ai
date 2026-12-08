# SalesFlow AI

**Vani** is an autonomous voice sales agent for Nerdy tutoring, built eval-first: the golden set, self-play harness, KPI scorers, grounding judge, and quality gates came before the feature work. High-stakes moments end the autonomous path and the agent tells the caller a specialist will take the call.

The decision core runs offline with no API key. OpenAI is optional and is limited to phrasing, field extraction, and recap review.

![Offline demo: grounded price, objection, escalation, then the dashboard](docs/salesflow-demo.gif)

Recorded locally with Playwright against the built app, with no API keys set. The clip is 39 seconds. Vani quotes Starter $40, Standard $60, and Intensive $90, takes a name and grade, handles a price objection, and escalates when the caller asks for a person. The dashboard then shows that live call (PII-redacted transcript) and the synthetic A/B table at 200 calls per variant, which is why those p-values differ from the n=300 table below.

## The problem

A sales agent that talks to real prospects loses trust when it invents a price, offers a discount it is not allowed to give, or pushes a close on someone who is not a fit. Fluent speech is the easy part. The work is deciding when the agent may act alone, when it must hand off, and proving that behavior with measurements.

## What it does

- **Deterministic decision core.** Seven functional phases (warmup, discovery, qualification, objection handling, pivot to close, close, graceful exit) plus a terminal escalation state. Transitions are an allow-list. Escalation and graceful exit are reachable from any non-terminal phase. Question selection, five escalation triggers, Acknowledge / Respond / Close objections, a five-signal pivot, and retrieval all run in code. `SalesAgent.respond` checks escalation, then disqualification, then objections, then phase advance.
- **Grounded answers.** Plan prices come from `config.Pricing` (Starter $40, Standard $60, Intensive $90 per hour). The largest autonomous discount is 10%. Policy answers are retrieved from the knowledge base. `objections.md` is parsed into rebuttals and is excluded from that corpus. A pricing question such as "how much does it cost?" is answered from config. Phrase markers treat a price complaint as an objection. The post-call judge checks every dollar amount the agent says against those three plan prices.
- **Optional LLM.** `llm.get_client()` returns OpenAI when `OPENAI_API_KEY` is set and the `openai` package imports. Otherwise it returns `MockLLMClient`. The default model is `gpt-4o-mini` (`SALESFLOW_MODEL` overrides it). With a live client, the agent can rephrase a planned line, extract a field value, and review the close recap. A rephrased line is kept only if every dollar amount from the planned line is still present. The recap rewrite is kept only if it still contains a question and does not include a dollar amount. Field extraction falls back to the deterministic extractor when the extracted value shares no token with the caller's words. The mock backend leaves the planned line unchanged, so the tests stay deterministic.
- **Voice.** The browser energy-gates the mic, flushes an utterance on silence, and sends barge-in when the caller talks over Vani. `/ws/voice` runs STT, the same agent, and TTS. Live STT is Cartesia Ink-Whisper, Groq `whisper-large-v3-turbo`, or local faster-whisper. Live TTS is Cartesia Sonic (`sonic-2`). The offline default for both is the mock. `tests/test_voice.py` requires the mock pipeline total of 750 ms (50 + 150 + 400 + 100 + 50) to stay inside the 800 ms budget.
- **Web app.** A React SPA on FastAPI: Chat (`/`), Voice (`/voice`, WebSocket `/ws/voice`), and Dashboard (`/dashboard`). The dashboard shows live-call KPIs, the five-persona synthetic baseline, the A/B table, and a PII-redacted transcript of live calls with the per-turn decision log. If `frontend/dist` is missing, `/` serves a small fallback chat page.

## Architecture

```mermaid
flowchart LR
  prospect[Prospect] --> web[FastAPI]
  web --> agent[Sales agent]
  harness[Eval harness] --> agent
  agent --> machine[Phase machine]
  agent --> select[Question selector]
  agent --> escalate{Escalation}
  agent --> objections[Objections]
  agent --> pivot[Pivot]
  agent --> knowledge[Retrieval and config]
  agent -.-> llm[Optional LLM]
  escalate --> human[Escalation stop]
  web --> voice[WebSocket voice]
  agent --> logs[Redacted transcripts]
```

The eval harness calls the agent in-process. The dotted line is the optional phrasing layer. Solid arrows are the offline path. Escalation sets the phase to `escalation`, stores the trigger, and speaks a handoff line. A live phone transfer or ticket integration is not in this repo.

## Guardrails, evals, and operations

| Concern | How it is handled | Where |
|---|---|---|
| Risk-tiered autonomy | Five triggers, in order: explicit request for a person; negative sentiment for 2 turns in a row; a named discount above 10% (a 5% request stays autonomous); a policy question the knowledge base cannot ground; more than 3 probes without a fit decision. The probe counter increments on a qualification probe and on an unproductive re-pivot | [`src/salesflow/agent/escalation.py`](src/salesflow/agent/escalation.py), [`src/salesflow/config.py`](src/salesflow/config.py) |
| Pivot gate | All five signals must hold: required fields complete, qualification confirmed, no open objection, at least one positive signal, no disqualifier | [`src/salesflow/agent/pivot.py`](src/salesflow/agent/pivot.py) |
| Grounding | Prices from config. Policy and competitive answers from retrieval. Objection playbook kept out of customer-facing retrieval. The judge flags any `$` amount other than 40, 60, or 90 | [`src/salesflow/knowledge/kb.py`](src/salesflow/knowledge/kb.py), [`src/salesflow/eval/judge.py`](src/salesflow/eval/judge.py) |
| Executable spec | `golden_set.yaml` pins objection classification, question selection, retrieval, phase transitions, all 5 escalation triggers, the 5-signal pivot, close affirmation, and end-to-end self-play | [`src/salesflow/eval/goldens/golden_set.yaml`](src/salesflow/eval/goldens/golden_set.yaml), [`tests/test_golden_set.py`](tests/test_golden_set.py) |
| Statistically gated A/B | Two-sided two-proportion z-test. A variant is significant only when p < 0.05. The dashboard labels the best significant variant `promote` and a non-significant variant `retire (n.s.)` | [`src/salesflow/eval/ab.py`](src/salesflow/eval/ab.py), [`frontend/src/pages/Dashboard.jsx`](frontend/src/pages/Dashboard.jsx) |
| PII masking | Emails, phone numbers, and the collected student name are masked when a transcript is written. `save_transcript` redacts by default | [`src/salesflow/privacy.py`](src/salesflow/privacy.py), [`src/salesflow/observability.py`](src/salesflow/observability.py) |
| Observability | Each call log stores `agent_version` (`vani-v1.0.0`), outcome, phase, escalation trigger, and per-turn decisions | [`src/salesflow/observability.py`](src/salesflow/observability.py), [`src/salesflow/__init__.py`](src/salesflow/__init__.py) |
| Cross-call memory | Prior fields are stored under `session_id::phone`, so a recycled phone number does not inherit another caller's data | [`src/salesflow/memory.py`](src/salesflow/memory.py) |
| CI | ruff, mypy, pytest with an 85% coverage floor, eval smoke (`python -m salesflow.eval.cli all --n 100`), React build on Node 20 | [`.github/workflows/ci.yml`](.github/workflows/ci.yml) |

The CI smoke run uses `--n 100`. The results table below is the CLI default, `--n 300 --seed 7`. `tests/test_ab.py` uses that same n and seed to require `smaller_entry` to be significant and `social_proof` not to be.

## Results

Offline and deterministic. From the repository root:

```bash
export PYTHONPATH=src
python -m salesflow.eval.cli suite
python -m salesflow.eval.cli ab --n 300 --seed 7
```

Self-play against the five scripted personas:

| Persona | Outcome | Why |
|---|---|---|
| Ready Rita | `closed_won` | High intent. Closes cleanly. |
| Hesitant Henry | `closed_won` | Timing objection, then a price objection, then a close. |
| Pushback Paula | `escalated` (`high_stakes_pricing`) | Asks for 25% off. That is above the 10% autonomous cap. |
| Disqualifier Dan | `graceful_exit` | Declines during warmup. |
| Silent Sam | `escalated` (`disqualification_uncertainty`) | Never commits. Probes pass the limit of 3. |

KPIs on those 5 calls, as printed by the suite command:

| KPI | Value |
|---|---|
| Conversion | 0.400 |
| Discovery completion | 1.000 |
| Escalation | 0.400 |
| Objection to close | 0.500 |
| False-positive close | 0.000 |
| Average handle turns | 21.000 |
| Transcript quality | 5.000 |
| Hallucination rate | 0.000 |

Discovery completion is the share of engaged calls that collected every required field. A call is engaged when it leaves warmup and the agent has asked for a field. False-positive close is the share of won calls whose close decision was missing a pivot signal. Objection to close is the share of calls that raised an objection and then closed. The hallucination rate is the share of calls in which the judge finds a dollar amount outside {40, 60, 90}. Transcript quality is a 0 to 5 proxy: 5 when the call reaches a terminal outcome, 2.5 when it stalls at the turn cap. These five calls all terminate.

A/B on price-objection rebuttals. Baseline plus three variants. Hidden persuasiveness, which the agent does not see, is baseline 0.30, `roi_framing` 0.45, `smaller_entry` 0.50, and `social_proof` 0.38. n = 300 per variant, seed 7, alpha 0.05:

| Variant | Close rate | Lift | p-value | Significant |
|---|---|---|---|---|
| baseline | 0.327 | +0.000 | 1.00e+00 | no |
| roi_framing | 0.473 | +0.147 | 2.46e-04 | yes |
| smaller_entry | 0.563 | +0.237 | 5.46e-09 | yes |
| social_proof | 0.393 | +0.067 | 8.89e-02 | no |

`smaller_entry` is the best rate and is significant. `roi_framing` is also significant. `social_proof` is not, so it is not marked for promotion. The same command with `--n 400` reproduces the table in [`EVIDENCE.md`](EVIDENCE.md): baseline 0.335, `smaller_entry` 0.512 (p = 3.78e-07), `social_proof` p = 0.55.

The dashboard requests `/api/kpis?n_ab=200`, so the p-values on that page use 200 calls per variant, not the 300 in the table above. The significance rule is the same.

## Quick start

Run from the repository root. Python 3.11 or newer. CI uses 3.12.

```bash
pip install ruff mypy pytest pytest-cov pyyaml types-PyYAML
export PYTHONPATH=src
# PowerShell: $env:PYTHONPATH = "src"

ruff check src tests
mypy
pytest --cov --cov-report=term-missing

python -m salesflow.eval.cli all
python -m salesflow.eval.cli suite --transcripts ./transcripts
python -m salesflow.eval.cli ab --n 300 --seed 7
```

`pytest` fails if coverage of the measured packages drops under 85% (`fail_under` in `pyproject.toml`). `all` runs the suite and then the A/B experiment at the default n = 300, seed 7. `--transcripts` writes one redacted JSON file per call.

Web app:

```bash
pip install -e ".[web]"
cd frontend && npm ci && npm run build && cd ..
uvicorn salesflow.web:app --reload
```

Open http://localhost:8000. Routes: `/` Chat, `/voice`, `/dashboard`, `/healthz`, `/api/start`, `/api/chat`, `/api/kpis`, `/api/status`, `/api/voice/status`, `/ws/voice`.

Frontend hot reload, with `/api` and `/ws` proxied to port 8000: `cd frontend && npm run dev`. Start the API first.

## Live providers

Keys are read from the process environment. The app does not load a `.env` file by itself.

- **LLM.** `pip install -e ".[llm]"` and set `OPENAI_API_KEY`. Optional `SALESFLOW_MODEL` (default `gpt-4o-mini`).
- **Voice.** `SALESFLOW_STT` is `mock` (default), `cartesia`, `groq`, or `local`. `SALESFLOW_TTS` defaults to `auto`: Cartesia when `CARTESIA_API_KEY` is set, otherwise the mock. Cartesia STT is Ink-Whisper and reuses that key. Groq STT needs `GROQ_API_KEY` and the `voice` extra (`cartesia` and `groq`). Local STT needs the `voice-local` extra (`faster-whisper`). `CARTESIA_VOICE_ID` picks the Sonic voice. `CARTESIA_VOICE_SPEED` is `slow`, `normal`, or `fast` (default `fast`).
- **Status.** `GET /api/status` reports `agent_persona` (`Vani`), the LLM backend, and whether natural phrasing, field extraction, and recap review are on.

The Docker image installs the `web`, `voice`, and `llm` extras and serves the built SPA. Deploy notes for Render, Cloud Run, and App Runner are in [`deploy/DEPLOY.md`](deploy/DEPLOY.md). Health check: `/healthz`.

## Layout

| Area | Path |
|---|---|
| Phase allow-list | [`src/salesflow/domain/phases.py`](src/salesflow/domain/phases.py) |
| Agent | [`src/salesflow/agent/agent.py`](src/salesflow/agent/agent.py) |
| Personas | [`src/salesflow/personas.py`](src/salesflow/personas.py) |
| Eval CLI, scorers, judge, A/B | [`src/salesflow/eval/`](src/salesflow/eval/) |
| Voice protocols, mock, live adapters | [`src/salesflow/voice/`](src/salesflow/voice/) |
| FastAPI app | [`src/salesflow/web.py`](src/salesflow/web.py) |
| React UI | [`frontend/`](frontend/) |
| Phase-4 evidence, decisions, limits, research | [`EVIDENCE.md`](EVIDENCE.md), [`DECISIONS.md`](DECISIONS.md), [`LIMITATIONS.md`](LIMITATIONS.md), [`RESEARCH.md`](RESEARCH.md) |

## Project context

This repository implements Part 2 of the Nerdy Gauntlet PRD (Gauntlet Week 5).

The persona in the agent prompts, the recording disclosure, `GET /api/status` (`agent_persona`), and the React UI is **Vani**. The version stamped on every call log is `vani-v1.0.0`.
