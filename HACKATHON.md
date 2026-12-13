# OpenAI Build Week 2026

## Entry

- Project: **JAKASII Ops**
- Track: **Work & Productivity**
- Entrant: individual
- Repository license: **MIT**

## One-command judge demo

After installing the package with `python -m pip install -e .`:

```text
jakasii-ops --data-root judge-data demo --fixture legacy_mart
```

Expected proof:

1. JAKASII inspects an unfamiliar, deliberately messy schema.
2. It proposes mappings and exposes uncertainty.
3. A human corrects the unsafe purchase-quantity mapping.
4. All five readiness checks pass.
5. Camera observation and purchase-system evidence remain separate.
6. A receiving event with no destination creates a DEO task.
7. Missing receiver corroboration creates a godown-staff task.
8. SQLite audit state and Markdown store memory are written locally.

Run the second independently shaped fixture to show the core is not hardcoded:

```text
jakasii-ops --data-root judge-data-modern demo --fixture modern_shop
```

## How Codex and GPT-5.6 contributed

The product direction, store workflows, safety boundaries, and the decision to
keep observations separate from confirmed business facts came from Atlay's
experience operating physical retail systems. Codex with GPT-5.6 was used as a
collaborative engineering agent during the Build Week submission period to:

- turn that operational model into the canonical event, evidence, task,
  authority, onboarding, and memory architecture;
- implement the headless Python service, synthetic fixtures, tests, API, and
  documentation;
- challenge unsafe assumptions—for example, refusing to treat camera activity
  as an exact stock transaction;
- test two independently structured schemas and expose a plausible but wrong
  `BillQty` purchase mapping instead of hiding it;
- run a threaded end-to-end API test, identify a real SQLite worker-thread
  defect, implement locking, and add a regression test.

Atlay made the key product decisions: JAKASII Ops must work across stores,
onboarding is only the beginning, all official business changes require human
authority, existing store apps should be reused, and receiving/godown work is
the first concrete proof. Codex accelerated implementation and verification;
it did not replace the owner's domain judgment.

The current runtime uses deterministic reasoning and optionally a local Ollama
model. Codex/GPT-5.6 was the required Build Week development agent. An OpenAI
runtime provider remains a deliberate extension because promotional Codex
credits are separate from Platform API billing.

## New work versus prior systems

Created during OpenAI Build Week in this repository:

- universal schema discovery and mapping;
- temporary onboarding questions and correction learning;
- readiness reports and store-owned memory;
- the verified evidence/event/task model;
- operational workflow rules and authority-gated actions;
- the headless API, fixtures, tests, and documentation.

Pre-existing and not claimed as Build Week work:

- the pilot store's existing POS and databases;
- the pilot store's camera collector;
- existing staff, boss/admin, and customer applications;
- earlier JAKASII research experiments.

## Product boundary

JAKASII Ops is the new headless brain. Existing POS, camera, staff, boss, and
customer systems are not included or claimed as hackathon implementation. New
generic adapters in this repository may discover their authorized metadata or
consume their normalized event contracts; that integration layer is hackathon
work, while the external systems and their historical data remain pre-existing.
