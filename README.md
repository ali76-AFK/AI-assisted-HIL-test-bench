# AI-Assisted Hardware-in-the-Loop (HIL) Test Bench Prototype

A modular Python prototype of a HIL test platform for a **smart-trailer ECU** (tire pressure, axle load,
reefer cooling temperature). It combines a hardware abstraction layer, a declarative test runner, a REST API
and an **AI agent (LangGraph)** that can read sensors, inject faults, run test scenarios from natural-language
prompts and explain failures.

Runs fully in Docker, on CPU, with **zero cost** (open-source stack, local LLM via Ollama, no cloud, no API keys).

```
 natural language ─►  AI Agent (LangGraph + Ollama | rule-based fallback)
                              │ tool calls
 REST client ─► FastAPI ─┐    ▼
 CLI ────────────────────┴─► HILService (thread-safe facade) ──► TestRunner ◄── scenarios/*.yaml
                                   │                               │
                                   ▼                               ▼
                         HardwareInterface (ABC)           reports (JSON / Markdown / JUnit XML)
                                   │
                       VirtualCANHAL ──► virtual CAN bus ──► Virtual ECU
                       (swap for python-can / vendor HIL API)   plant → sensor model(+faults) → firmware → CAN frames
```

## Quick start

```bash
cp .env.example .env            # (already created) choose firmware v1.0 or v1.1, model, ...
make demo                       # end-to-end showcase in the terminal
make up                         # API + Swagger UI on http://localhost:8000/docs
make test                       # unit tests inside the container (see docs/STATUS.md for the expected count)
```

Optional local LLM (CPU):

```bash
make up-llm                     # starts api + ollama
make pull-model                 # downloads qwen2.5:3b (~2 GB, once)
curl localhost:8000/health      # "agent_mode": "llm" (the API re-checks every 15 s, no restart needed)
```

Without the LLM the agent automatically falls back to a deterministic rule-based planner that uses
exactly the same tools, so every demo works offline.

### Web GUI (v3.2)

Start the stack (`make up`, or `make up-llm`) and open **http://localhost:8000/** (it redirects to `/ui/`). Static HTML/CSS/vanilla JS served
by the same FastAPI app: same origin, no CORS, no Node/npm build, no CDN or web fonts, works offline, light/dark by OS setting.

| Screen | What it shows |
|---|---|
| Rig | live sensors (4 tires, 3 axles, cooling temp/setpoint/compressor, sparklines), DTCs, faults, rig time, firmware, agent mode, rig clock (+1 s ... / Auto) |
| Control | stimuli, setpoint, fault injection (forms built from `/meta`), wait, reset, clear faults/DTCs; validation messages are the API's own |
| Scenarios | library with tags/requirements/steps; run one / tag / all; per-step results; deterministic failure analysis; md/json/xml downloads |
| Traceability | requirement -> scenarios matrix with per-scenario status from any run |
| Agent | chat with an **executed-action receipt** (tool, args, status, observed rig change) next to the model text, labelled "not authoritative"; live activity log; optional **confirm before every state-changing action** (default on) |
| Generate | request -> job with progress per model attempt -> pending list -> YAML edit/validate/dry-run (v1.1 and v1.0) -> approve (requirement id + approver required) / reject |
| Evaluation | read-only viewer for `reports/eval/*.md` and `*.csv` (filterable table) |
| CAN bus | candump-like trace |

The agent page shows whether the model is warm. The API warms it once at start-up (`HIL_WARMUP=0` disables this); the button repeats it
(Ollama unloads an idle model after its keep-alive time, then the next turn pays about 17 s of cold prefill on the target laptop).

**Security: the API has no authentication.** Keep the host port on loopback in your own `docker-compose.yml`
(`"127.0.0.1:8000:8000"`; check with `docker compose port api 8000` and `ss -ltn | grep 8000`). The app additionally refuses
non-loopback `Host` headers and cross-origin writes; set `HIL_ALLOWED_HOSTS=my-host,localhost` (or `*`) in `.env` if you
deliberately access it under another name.

### Real CAN path (v3.4)

`HIL_HAL=can` swaps the in-memory rig for `PythonCanHAL` on a python-can bus (SocketCAN/vcan, or PEAK/Vector via `HIL_CAN_INTERFACE`); `python -m hilbench.rig.responder`
is the matching ECU simulator (same ECU model, wall-clock paced) with a loopback control channel for stimulus, fault injection and power cycling.
`scripts/can_demo.sh` runs the whole thing on `vcan0` in two containers. Guide, acceptance steps and an honest list of limits: [docs/REAL_CAN.md](docs/REAL_CAN.md).
Settings: `HIL_HAL` (virtual|can), `HIL_CAN_CHANNEL` (vcan0), `HIL_CAN_INTERFACE` (socketcan), `HIL_SIM_CONTROL` (127.0.0.1:9100).

### Example API flow

```bash
curl -s localhost:8000/sensors | head
curl -s -X POST localhost:8000/faults -H 'content-type: application/json' \
     -d '{"type":"tire_leak","target":"tire_2","magnitude":2.0}'
curl -s -X POST localhost:8000/wait   -H 'content-type: application/json' -d '{"seconds":90}'
curl -s localhost:8000/dtcs                                  # -> TPMS-01 on tire_2
curl -s -X POST localhost:8000/runs   -H 'content-type: application/json' -d '{"tag":"smoke"}'
curl -s -X POST localhost:8000/runs   -H 'content-type: application/json' -d '{}'   # full regression
curl -s localhost:8000/runs/<run_id>/report                  # Markdown report
curl -s -X POST localhost:8000/agent/chat -H 'content-type: application/json' \
     -d '{"prompt":"Run the full suite and explain what failed"}'
```

| Method & path | Purpose |
|---|---|
| `GET /health` | rig info, firmware, agent mode |
| `GET /sensors`, `GET/DELETE /dtcs` | telemetry (decoded from CAN) / diagnostic trouble codes |
| `POST /stimulus`, `POST /setpoint` | drive simulated world (cargo mass, ambient temp) / write ECU setpoint |
| `GET/POST/DELETE /faults` | fault injection |
| `POST /wait`, `POST /reset`, `GET /bus/trace` | advance rig time, power-cycle, candump-style trace |
| `GET /scenarios`, `POST /runs`, `GET /runs[/{id}[/failures|/report]]` | test execution and reports |
| `POST /agent/chat` | natural-language agent |

## Project layout

```
src/hilbench/
  hal/        base.py (HardwareInterface ABC, channels, DTCs, faults) · can_frame.py (codecs)
              virtual_can.py (bus, sim clock) · virtual_ecu.py (plant+sensors+firmware) · virtual_hal.py
  core/       models.py · scenario_loader.py (YAML) · runner.py · analysis.py · report.py · replay.py
  service.py  HILService – the one facade shared by CLI, API and agent
  api/        app.py – FastAPI (+ GUI routes) · logic.py (framework-free helpers) · jobs.py · chat_jobs.py
              static/ – the GUI (index.html, app.css, lib.js, api.js, view_*.js, app.js)
  rig/        responder.py (ECU on a real bus) · control.py (stimulus/fault/power channel) · factory.py (HIL_HAL=can)
  agent/      tools.py (13 tools) · graph.py (LangGraph) · offline.py (rule planner) · factory.py
              gate.py (confirm-before-execute proxy) · receipt.py (executed-action receipt)
  cli.py      demo / list / run / sensors / agent / serve
scenarios/    declarative test cases (YAML)          data/   replay profile (CSV)
tests/        unit tests (stdlib unittest)
eval/         labelled prompt set for the agent evaluation
generated/    LLM-generated scenarios (pending/approved/rejected) - git-ignored
docs/         THESIS_OUTLINE.md
```

### Design decisions worth discussing in the thesis

* **HAL boundary:** nothing above `HardwareInterface` knows CAN exists. A real rig = one new subclass
  (e.g. `python-can` + SocketCAN/PEAK/Vector, or a vendor HIL/XIL API).
* **Signal chain with fault injection at the right place:** plant → sensor model (noise, quantisation, *faults*) →
  ECU firmware (plausibility, debounce, DTCs) → CAN. Faults are therefore diagnosed (or not) by the ECU logic like on hardware.
* **Virtual time:** `wait(600)` is instant and deterministic (seeded noise); `HIL_REALTIME=true` runs at wall-clock speed.
* **Declarative scenarios (YAML)** – testers add cases without Python; the runner is extensible via an action table.
  Failures are `FAIL` (requirement not met) vs `ERROR` (could not execute) – a distinction CI dashboards need.
* **Latency measurement:** `expect_dtc` keeps observing after the deadline to report the *actual* latency (e.g. 44.9 s vs 30 s).
* **Agent safety:** tools never raise (errors are returned as data), the LLM can only call whitelisted bench actions,
  and failure analysis is computed deterministically (`core/analysis.py`) – the LLM *explains*, it does not *judge*.
* **Regression demo:** firmware `v1.0` has two seeded defects (slow over-temperature alarm: 45 s debounce vs 30 s
  requirement; no stuck-sensor detection). `v1.1` fixes both. Switch with `ECU_FIRMWARE`.
  Expected: v1.0 → 10/12 pass (TC-COOL-002, TC-SNS-003 fail), v1.1 → 12/12.

## Evaluating the agent (thesis experiment)

```bash
make eval         # rule-based planner on eval/prompts.yaml (30 labelled prompts)  -> reports/eval/*.csv|md
make eval-both    # planner + LLM agent (forced LLM mode, no silent fallback)
```

Metrics: strict tool-selection (names + args), names/order only, first tool, **outcome** (rig state after the run),
latency, LLM calls and input tokens (when Ollama reports them), with Wilson 95 % intervals. A fresh session and a
reset rig per prompt. `--agent oracle` replays the labels and must give 100 % (it validates the ground truth).
Caveat: prompts and planner were written by the same author; add your own held-out prompts before drawing conclusions.

### Evaluation v2 (variants, repeats, full logs)

```bash
make eval-llm REPEATS=3                     # LLM only, 3 passes: per-case consistency (no run-level CI: runs are not independent)
make eval-llm VARIANT=names+guard           # agent variants (A/B factors: names, tagrule, ask, guard, slim, compact; 'all')
make eval-misses                            # only the 8 first-run misses, with full tool args/results/final text in the CSV
make eval-gen                               # scenario-generation evaluation (scratch store, 11 requests)
make probe && make api-smoke                # what Ollama really reports / black-box API check (run on the host)
```
A warm-up call precedes the first LLM case (reported separately; `--no-warmup` disables it). The baseline variant is frozen.
Protocol, hypotheses and threats to validity: `docs/EVALUATION.md`; what is verified vs open: `docs/STATUS.md`.

## LLM-assisted scenario generation (human approval)

```bash
python -m hilbench.cli gen-scenario "Verify a stuck axle 1 sensor raises SNS-02 within 60 s"   # -> generated/pending/
python -m hilbench.cli pending
python -m hilbench.cli approve TC-GEN-001 --requirement REQ-SNS-009 --approver <you>          # -> joins the suite
```

The LLM only proposes the scenario body. Ids are assigned by the system, `replay_profile` is forbidden, every step is
validated (actions, parameters, ranges, channels, DTC codes, time cap), the scenario is dry-run on a scratch rig
(firmware v1.1) and staged as *pending*; nothing is part of the suite until a human approves. API: `POST /scenarios/generate`,
`GET /scenarios/pending`, `POST /scenarios/pending/{id}/approve|reject`.

## Using real data (Kaggle or any CSV)

Use `python -m hilbench.cli prep-data` (explicit time format, columns, units, licence, source URL; writes a
`.meta.json` provenance sidecar; drops and counts dirty/out-of-range rows). Example shape (adapt to YOUR file's header):

```bash
python -m hilbench.cli prep-data data/raw/stations.csv data/ambient_real.csv --sep ';' \
  --time-col MESS_DATUM --time-format %Y%m%d%H --col ambient_temp_c=TT_TU --const cargo_mass_kg=18000 \
  --license "CC BY 4.0" --source-url <dataset page> --attribution "<required credit>"
```


No model training is required, so the project does not depend on a dataset. Real data is used for **scenario replay**:
drive the simulated world (ambient temperature, cargo mass) from a recorded profile.

1. Download a suitable dataset (e.g. search Kaggle for *refrigerated transport / cold-chain temperature* or
   *truck telematics*). Check its licence before using it in a thesis.
2. Put the CSV in `data/`. The time column must be numeric seconds (resample/convert once with pandas if needed).
3. Edit the `TC-REPLAY-001` step in `scenarios/trailer_ecu.yaml`:
   `file`, `time_col` and `mapping: {ambient_temp_c: <your column>, cargo_mass_kg: <your column>}`.
   Dirty rows are skipped automatically. The bundled `data/sample_trip_profile.csv` is **synthetic**
   (`scripts/make_sample_profile.py`) – replace it before claiming results on real data.

## Intel Arc / hardware notes

The default setup is CPU-only and needs no GPU: the ECU simulation is lightweight and the LLM is a 3B model.
Ollama's Intel GPU support (Vulkan) is experimental; if you want to try it, uncomment the `devices`/`environment`
lines of the `ollama` service in `docker-compose.yml`. If it misbehaves, stay on CPU – results are identical, only slower.
Larger models (`OLLAMA_MODEL=qwen2.5:7b`) give more reliable tool calling if you have ≥16 GB RAM.

## Python vs C++ vs C# for HIL test platforms

| Criterion | Python | C++ | C# (.NET) |
|---|---|---|---|
| **Hard real-time** | Poor: GIL, garbage collector and interpreter give millisecond-scale, unbounded jitter. Unsuitable for closed-loop plant models at ≥1 kHz. | Best: no GC, deterministic memory, runs on RTOS / Linux PREEMPT_RT; used inside vendor real-time kernels. | Middling: managed GC (tunable, low-latency modes) but typically on Windows, which is not real-time. Fine for soft real-time. |
| **Soft real-time / test orchestration (10–1000 ms)** | Sufficient. Test sequencing, logging and assertions are not latency-critical. | Sufficient, more effort. | Sufficient. |
| **Bus / HW access** | `python-can`, `cantools`, `pyvisa`, vendor Python bindings; C libraries via `ctypes`/`cffi`/`pybind11`. | Native vendor SDKs (e.g. Vector XL, PEAK PCAN-Basic) with full control and no wrapper layer. | Mature vendor .NET APIs; strong on Windows measurement/automation toolchains. |
| **Ecosystem for testing** | Excellent: pytest, Robot Framework, pandas, Jupyter, CI-friendly. | GoogleTest/Catch2; slower authoring. | NUnit/xUnit/MSTest; good IDE support. |
| **AI / agents** | Clear lead: LangGraph/LangChain, Ollama clients, ML libraries, data analysis. | Possible (ONNX Runtime, llama.cpp) but tool-calling agent frameworks are immature. | Semantic Kernel, ML.NET – viable but smaller community. |
| **Maintainability** | Fast iteration, readable, low barrier for test engineers; dynamic typing needs discipline (type hints, mypy, pydantic, tests). | Highest cost: build systems, memory safety, longer compile cycles; strongest when performance is the requirement. | Strong static typing, great refactoring/tooling, good for large teams; cross-platform since .NET Core, but ecosystems differ per OS. |
| **Deployment** | Containers/venv; trivial. Interpreter overhead. | Single native binary; cross-compile pain. | Self-contained publish; runtime dependency otherwise. |

**Conclusion for this thesis.** A HIL platform has two timing domains. *Hardware-near, hard real-time* work (plant
simulation, signal conditioning, bus gateways) belongs on dedicated real-time hardware or in C/C++. The *platform layer* –
test orchestration, scenario management, reporting, APIs and AI agents – is not latency-critical and benefits most from
Python's ecosystem and iteration speed. C# is the strongest alternative where the surrounding toolchain is Windows/.NET-centric.
The prototype therefore uses a **strict HAL boundary** so the real-time part can later be replaced by C++/vendor
components (via gRPC, shared memory or `pybind11`) without touching test logic. *Verify against the target team's actual
tool landscape (CANoe/VeriStand/dSPACE/in-house) before finalising this argument.*

## Known limitations (be transparent in the thesis)

* The ECU is a simplified simulation, not real firmware; physics are first-order models.
* The virtual bus is single-process and synchronous (no arbitration, error frames, or bus load modelling).
* Small local LLMs (≤3B) can mis-select tools on complex multi-step prompts; the rule-based planner is the reference
  behaviour. Evaluating LLM-agent accuracy vs. the planner on a prompt set is a natural thesis experiment.
* The GUI has no authentication and no multi-user support (one shared rig, one agent conversation at a time, in-memory jobs).
* Only classic CAN 2.0A is modelled; no CAN FD, J1939 or UDS ISO-TP segmentation.

## Extension ideas

Real adapter via `python-can`; J1939/EBS (trailer braking) signals; GitHub Actions/Jenkins using the JUnit XML;
prompt-based scenario *generation* (LLM → YAML, validated by `Step`); Prometheus metrics; requirement traceability matrix.
