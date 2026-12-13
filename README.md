# JAKASII Ops

[![tests](https://github.com/atlaysangma/jakasiiops/actions/workflows/tests.yml/badge.svg)](https://github.com/atlaysangma/jakasiiops/actions/workflows/tests.yml)
![Python](https://img.shields.io/badge/python-3.11%2B-blue)
![License: MIT](https://img.shields.io/badge/license-MIT-green)

**A headless, self-onboarding operations agent for physical stores.**

*Jakasi* means "left hand" in Garo: a second hand for the owner. JAKASII Ops
learns how an unfamiliar store keeps its records, asks a person only when a
meaning is unsafe to guess, and routes everyday operational exceptions, such as
stock that arrived with no destination, to the right member of staff.

It keeps camera observations, database records, staff confirmations and
manager decisions separate, instead of treating every AI inference as a
business fact. Official changes always wait for a person with the authority to
approve them.

Built by [JAKASII](https://jakasii.com), an independent AI research company
from Tura in the Garo Hills of Meghalaya.

## What it does

- **Self-onboarding.** Reads an authorized store schema, proposes how its
  tables map to common operational concepts, and asks short clarification
  questions where a guess would be unsafe. Human corrections become verified
  store memory.
- **Operational workflows.** Receiving, purchase normalisation, godown-to-shelf
  movement, stock counts, damage, expiry, attendance, sales and returns.
- **Role-routed tasks.** Sends precise verification tasks to data entry,
  godown staff, shelf staff or managers.
- **Separate kinds of evidence.** Camera observations, system records, human
  confirmations and manager decisions are stored and reported separately.
- **Store-owned memory.** Exact state and an audit log in SQLite, plus an
  explainable, Obsidian-compatible Markdown memory for each store.
- **Policy gate.** Local memory updates are allowed, external or official
  changes are held for approval, and prohibited actions are refused.
- **Headless by design.** A localhost JSON API and a CLI. No dashboard; existing
  boss and staff apps connect through the API.
- **Works offline.** Deterministic reasoning out of the box, with an optional
  local model through Ollama.
- **Privacy-minimised connectors.** SQL Server catalog discovery, an existing
  camera collector, and optional staff-role metadata, each reading only the
  fields it needs and never storing credentials, names or camera media.

## Quick start

Python 3.11 or newer is required. The core has no third-party dependencies.

```bash
git clone https://github.com/atlaysangma/jakasiiops.git
cd jakasiiops
python -m venv .venv
source .venv/bin/activate        # Windows: .\.venv\Scripts\Activate.ps1
python -m pip install -e .
python -m unittest discover -s tests -v
```

Run the demo on the two synthetic stores included in `fixtures/`:

```bash
jakasii-ops --data-root data demo --fixture legacy_mart
jakasii-ops --data-root data demo --fixture modern_shop
```

The legacy store is deliberately messy. JAKASII proposes a plausible but wrong
purchase-quantity column (`BillQty`), a person corrects it, and that correction
becomes verified store memory. The demo shows failure recovery rather than a
hard-coded perfect mapping. The second store is shaped independently, to show
the core is not tied to one schema.

What the demo walks through:

```text
unfamiliar store schema
→ discover operational concepts
→ expose and correct an unsafe mapping
→ produce a verified readiness report
→ combine a synthetic camera observation with a purchase record
→ detect a missing destination and receiving confirmation
→ route precise tasks to data entry and godown staff
→ leave an evidence-linked audit trail and store memory
```

## Run as a headless service

```bash
jakasii-ops --data-root data serve --host 127.0.0.1 --port 8765
curl http://127.0.0.1:8765/health
```

Start onboarding from a schema export:

```bash
curl -X POST http://127.0.0.1:8765/onboarding \
  -H "Content-Type: application/json" \
  -d '{"schema_path": "fixtures/legacy_mart/schema.json"}'
```

Useful read endpoints:

```text
GET /stores/{store_id}/status       GET /stores/{store_id}/schema
GET /stores/{store_id}/readiness    GET /stores/{store_id}/awareness
GET /stores/{store_id}/questions    GET /stores/{store_id}/snapshot
GET /stores/{store_id}/tasks        GET /stores/{store_id}/agent
GET /stores/{store_id}/actions      GET /stores/{store_id}/memory
                                    GET /stores/{store_id}/audit
```

Write endpoints and payloads are in [docs/API.md](docs/API.md). The server
binds to localhost and has no network authentication yet, so keep it on a
trusted machine.

## Reasoning providers

The core works without any API key:

```bash
jakasii-ops --provider deterministic --data-root data demo
```

With [Ollama](https://ollama.com) installed, ambiguous mapping proposals and
summaries can use a local model of your choice:

```bash
jakasii-ops --provider ollama --model <local-model> --data-root data demo
```

Further providers plug into the same `ReasoningProvider` boundary. No API key
belongs in source control or store memory.

## Connecting a real store

For live SQL Server discovery, camera collector ingestion, staff-role routing
and continuous operation on a store server, see
[docs/OPERATIONS.md](docs/OPERATIONS.md). To install on a Windows main server
as a reviewed, disabled-by-default scheduled task, see
[docs/MAIN_SERVER_DEPLOYMENT.md](docs/MAIN_SERVER_DEPLOYMENT.md).

## Trust rules

1. A camera event is an observation, not a stock transaction.
2. A POS or SQL row is a system record, not proof that physical work happened.
3. Important mappings are either strongly validated or confirmed by a person.
4. Official stock, attendance, purchase and transaction changes require an
   authorised person's approval.
5. JAKASII never grants itself wider filesystem, browser, computer or database
   authority.
6. Every evidence record, task, answer, action request and approval is audited.

## Repository layout

```text
src/jakasii_ops/
  onboarding.py   schema discovery, mapping, questions, readiness
  awareness.py    structural store roles, relationships and capability model
  workflows.py    operational verification rules
  brain.py        headless coordinator and task/action outbox
  storage.py      exact SQLite records and audit log
  memory.py       explainable per-store Markdown vault
  reasoning.py    deterministic and optional local Ollama providers
  actions.py      authority and approval policy gate
  connectors.py   contracts for databases, cameras, apps and future hands
  validation.py   aggregate-only SQL mapping verification
  situational.py  evidence coverage and operational snapshots
  proof.py        strict real-operation evidence bundles
  agent.py        continuous, failure-isolated store loop
  bootstrap.py    bounded autonomous local connection discovery
  api.py          localhost JSON service
fixtures/         two synthetic, independently shaped stores
tests/            onboarding, workflow, evidence and policy tests
docs/             architecture, API, operations and deployment guides
deployment/       Windows main-server packaging scripts
```

## Documentation

- [Architecture](docs/ARCHITECTURE.md): system boundary, evidence model and
  authority.
- [API](docs/API.md): headless JSON endpoints with examples.
- [Operations](docs/OPERATIONS.md): connecting and running against a real store.
- [Main-server deployment](docs/MAIN_SERVER_DEPLOYMENT.md): offline Windows
  package, install, review and rollback.

## Origin

JAKASII Ops began as an entry to OpenAI Build Week 2026 (Work & Productivity
track). The product direction, store workflows and safety boundaries came from
hands-on experience running physical retail systems. Codex was used as an
engineering collaborator to turn that model into the tested headless service.
Existing store POS systems, camera collectors and staff apps were built before
the event and are not part of this repository. See [HACKATHON.md](HACKATHON.md)
for the full account of what was built during the event and how.

## Status

Early and actively developed. The onboarding demo, workflows, API and
connectors work today; the deterministic demo and test suite run on Windows,
Linux and macOS.

## License

MIT. See [LICENSE](LICENSE).
