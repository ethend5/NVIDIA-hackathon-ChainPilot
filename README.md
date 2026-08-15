# ChainPilot

**An autonomous supply-chain simulation platform for AI agent experiments — built for the NVIDIA hackathon.**

ChainPilot is a world model and consequence engine for a multi-tier enterprise supply chain, not an optimizer. Agents decide what to test; the backend returns state changes, KPI deltas, constraint failures, and tradeoffs. A Red / Blue / Executor agent loop runs on top of it end-to-end, with a live dashboard to watch the whole thing play out.

## Architecture

The project is split into three pieces that run independently and talk to each other over HTTP:

| Piece | What it is | Stack |
|---|---|---|
| `backend/` | Simulation engine — source of truth for supply-chain state | FastAPI, Uvicorn |
| `frontend/` | Live dashboard | Vite, React, TypeScript, Tailwind |
| `agents/` | Red / Blue / Executor runners | Python, OpenClaw |

No endpoint in the backend decides what the "best" action is. Instead, it's built around a simulate-before-execute loop:

1. Observe `GET /state`, `GET /graph`, `GET /kpis`, and `GET /alerts/history`.
2. Propose a candidate action.
3. Compare consequences with a non-mutating `POST /simulate/...` call (deep-copied state).
4. Execute approved actions with `POST /execute/...` (mutates state, appends to action history).
5. Advance time with `POST /tick` or `POST /simulation/start`.
6. Audit outcomes through the history and KPI endpoints.

The `agents/` runners implement this loop as three roles: **Red** observes state and proposes one inefficiency fix per cycle, **Blue** validates and revises Red's plan, and **Executor** applies Blue-approved plans against the backend.

## Repo structure

```
NVIDIA-hackathon/
├── backend/                    simulation engine (FastAPI)
├── frontend/                   dashboard (Vite + React + TS + Tailwind)
└── agents/
    ├── agent_common.py         shared HTTP + OpenClaw helpers
    ├── red_agent.py            proposes one inefficiency fix per cycle
    ├── blue_agent.py           validates and revises Red's plans
    ├── executor_agent.py       applies Blue-approved plans
    ├── prompts/
    │   ├── red-agent.md        OpenClaw system prompt
    │   ├── blue-agent.md       OpenClaw system prompt
    │   └── executor-agent.md   OpenClaw system prompt
    └── requirements.txt        just `requests`
```

## The sandbox

The simulated network is a multi-tier enterprise supply chain:

- **Tier 0 — sourcing:** `domestic_oat_co_op`, `import_cocoa_port`
- **Tier 1 — production:** `central_factory`, `co_packer_plant`
- **Tier 2 — distribution:** `chicago_hub`, `west_coast_dc`, `overflow_3pl`
- **Tier 3 — demand:** `big_box_retail`, `direct_to_consumer`

Two SKUs move through it — `sku_standard` (Standard Energy Bar Case) and `sku_bulk_pack` (Bulk Retail Pack). Warehouse capacity is tracked in cubic meters, so the bulk pack eats more space per unit than standard.

## Quickstart

Clone the repo:

```bash
git clone https://github.com/SanjivSimha/NVIDIA-hackathon.git
cd NVIDIA-hackathon
```

### 1. Backend

```bash
cd backend
source .venv/bin/activate
uvicorn main:app --host 0.0.0.0 --port 8000 --reload
```

Interactive API docs: http://127.0.0.1:8000/docs

### 2. Frontend

```bash
cd frontend
npm install
npm run dev -- --host 0.0.0.0 --port 5173
```

Open http://localhost:5173. Copy `.env.example` to `frontend/.env` and point it at the backend:

```bash
VITE_API_BASE_URL=http://localhost:8000
```

For hosted deployments, set this to the deployed backend URL instead. On [Brev](https://brev.dev), expose/open the secure link for port `5173`.

### 3. Agents

```bash
cd agents
pip install -r requirements.txt
export BACKEND_URL=https://backend-supply-utfs.onrender.com   # or your own backend URL
```

Each runner blocks, so run one per terminal or machine (tmux, nohup, or screen):

```bash
AGENT_ID=red_agent                python3 red_agent.py       # teammate's Brev box
AGENT_ID=blue_agent               python3 blue_agent.py      # your Brev box, terminal 1
AGENT_ID=executor_narrator_agent  python3 executor_agent.py  # your Brev box, terminal 2
```

No `openclaw` binary on `PATH`? Each runner falls back to a small mock so you can still see the full flow on the dashboard. To run the real agents, install OpenClaw and register the `.md` files in `agents/prompts/` wherever your OpenClaw setup expects agent definitions to live, then the runners invoke them as:

```bash
openclaw agent --agent red-agent      --message "<json blob>"
openclaw agent --agent blue-agent     --message "<json blob>"
openclaw agent --agent executor-agent --message "<json blob>"
```

Runners parse the first JSON object or array out of stdout (ignoring banner/log noise) and submit the corresponding events to the backend.

## API reference

**Read state**
`GET /state` · `GET /graph` · `GET /kpis` · `GET /actions/history` · `GET /events/history` · `GET /alerts/history`

**Control the simulation**
`POST /tick` · `POST /reset` · `POST /simulation/start` · `POST /simulation/stop` · `GET /simulation/status`

**Simulate** — non-mutating, deep-copied state
`POST /simulate/transfer-inventory` · `POST /simulate/update-production-schedule` · `POST /simulate/update-supplier-allocation` · `POST /simulate/update-reorder-point`

**Execute** — mutates state, appends to action history
`POST /execute/transfer-inventory` · `POST /execute/update-production-schedule` · `POST /execute/update-lane` · `POST /execute/update-supplier-allocation` · `POST /execute/update-reorder-point`

> Supplier allocation and reorder point endpoints are kept for API compatibility but currently return validation errors in the industrial sandbox model.

<details>
<summary><strong>Example — simulate an inventory transfer</strong></summary>

```bash
curl -X POST http://127.0.0.1:8000/simulate/transfer-inventory \
  -H "Content-Type: application/json" \
  -d '{
    "product_id": "sku_standard",
    "from_node": "chicago_hub",
    "to_node": "west_coast_dc",
    "units": 500,
    "lane_id": "chicago_to_west_rail",
    "weeks_to_simulate": 1
  }'
```

Returns before/after KPIs, KPI deltas, constraint violations, a tradeoff summary, and a state preview.

</details>

<details>
<summary><strong>Example — simulate a production schedule change</strong></summary>

```bash
curl -X POST http://127.0.0.1:8000/simulate/update-production-schedule \
  -H "Content-Type: application/json" \
  -d '{
    "production_node_id": "central_factory",
    "new_product_id": "sku_bulk_pack",
    "weeks_to_simulate": 2
  }'
```

Surfaces setup fees, changeover delay, production output loss, service effects, and downstream financial consequences.

</details>

## Environment variables

**Frontend** — `frontend/.env`

| Variable | Default | Purpose |
|---|---|---|
| `VITE_API_BASE_URL` | `http://localhost:8000` | Backend base URL |

**Agents**

| Variable | Default | Purpose |
|---|---|---|
| `BACKEND_URL` | `http://localhost:8000` | Base URL of the backend |
| `AGENT_ID` | `anon-agent` | String written into every event |
| `OPENCLAW_BIN` | `openclaw` | Path to the OpenClaw binary |
| `AGENT_TIMEOUT` | `180` | Seconds to wait for OpenClaw |
| `RED_INTERVAL_SECONDS` | `60` | How often Red scans |
| `BLUE_POLL_INTERVAL` | `2` | How often Blue polls |
| `EXECUTOR_POLL_INTERVAL` | `2` | How often Executor polls |

## Build

```bash
cd frontend
npm run build
```

Static output is written to `frontend/dist/`.
