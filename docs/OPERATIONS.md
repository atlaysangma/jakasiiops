# Operating JAKASII Ops on a store server

This guide covers connecting JAKASII Ops to a real, authorized store setup:
a SQL Server database, an existing camera collector and, optionally, staff-role
metadata. For a first look, start with the synthetic demo in the
[README](../README.md).

## Discover a live SQL Server schema

For a local main-server installation, JAKASII can first discover both connection
scopes without receiving a database name or camera folder:

```powershell
jakasii-ops --data-root data bootstrap-store `
  --store-id your_store `
  --store-name "Your Store"

jakasii-ops --data-root C:\JakasiiData auto-watch-store `
  --store-id your_store `
  --store-name "Your Store"
```

The bounded bootstrap checks accessible local SQL Server instances, enumerates
user databases with a fixed metadata query, ranks their generic operational
roles, and scans approved local roots for compatible camera-channel JSON. By
default the approved root is the current user's home folder, with depth/file
limits and exclusions for AppData, Git, virtual environments, and
`node_modules`. It never returns camera passwords, RTSP URLs, business rows, or
credential contents. A staff credential still requires explicit authorization
through the option or environment because JAKASII must not search for secrets.

On a Windows host with `sqlcmd` installed, JAKASII can inspect an authorized
database through the current Windows account:

```powershell
jakasii-ops --data-root data onboard-sqlserver `
  --server localhost `
  --database YourDatabase `
  --store-id your_store `
  --store-name "Your Store"
```

The connector runs fixed `sys.tables`/`sys.columns` catalog queries, discovers
all user tables and columns, then sends that raw metadata through the same
mapping and readiness engine used by fixture onboarding. It does not contain
store-specific table names, execute arbitrary SQL, modify the source database,
or sample business rows during automatic discovery. Any unresolved meaning is
returned as a setup question instead of being silently accepted. The metadata
catalog is retained in local SQLite and `store-memory/<store>/Learning/` without
row samples, passwords, or authentication tokens.

After discovery, JAKASII can validate a small allowlist of high-impact meanings
using aggregate shape checks only:

```powershell
jakasii-ops --data-root data validate-sql-mappings `
  --server localhost `
  --database YourDatabase `
  --store-id your_store `
  --store-name "Your Store"
```

These checks retain only counts and ratios such as null coverage, uniqueness,
positive-value coverage, and structural-role confidence. They do not return or
persist product codes, row values, names, prices, amounts, or personal fields.
Weak or empty meanings stay unresolved for a human instead of being guessed.

## Discover a complete store setup

Point JAKASII at an authorized SQL database and the existing local camera
collector directory. These are connection scopes, not schema hints:

```powershell
jakasii-ops --data-root data onboard-store `
  --server localhost `
  --database YourDatabase `
  --camera-root C:\path\to\camera-collector `
  --staff-service-account C:\secure\firebase-credential.json `
  --store-id your_store `
  --store-name "Your Store"
```

JAKASII scans the SQL catalog, declared relationships, table sizes, camera
channel configuration, device-port reachability, compatible local camera event
schemas, and (when authorized) aggregate staff routing roles. It creates
`Learning/Store-Awareness.md` plus a structured JSON artifact containing role
and relationship hypotheses. The service-account path and contents are never
persisted. An authorized camera or staff connector may declare the exact
meaning of its own fields through a semantic contract; SQL meanings still need
strong aggregate validation or human confirmation.

Import new observation metadata from the existing collector:

```powershell
jakasii-ops --data-root data ingest-camera-events `
  --camera-root C:\path\to\camera-collector `
  --store-id your_store

jakasii-ops --data-root data awareness your_store
```

The event adapter imports channel, time, detector and count metadata only. It
does not import images or snapshot paths, log in to the DVR, or turn an
observation into a stock transaction. Live RTSP collection remains the job of
the shop's authorized camera collector.

Import already-verified collector labels and SQL facts without merging their
truth categories:

```powershell
jakasii-ops --data-root data ingest-verified-operations `
  --collector-root C:\path\to\camera-collector `
  --store-id your_store
```

This adapter drops staff identities, names, free-text notes, monetary amounts,
and raw source document IDs. It keeps only the minimum operational fields and a
short hash that can detect repeated source records locally.

After onboarding, let JAKASII derive a bounded read-only transaction plan from
its learned model and route newly observed lines through the workflows:

```powershell
jakasii-ops --data-root data run-sql-cycle `
  --server localhost `
  --database YourDatabase `
  --store-id your_store `
  --store-name "Your Store" `
  --limit 5

jakasii-ops --data-root data snapshot your_store --window-minutes 15
jakasii-ops --data-root data proofs your_store --window-minutes 15
```

The cycle selects only product code, quantity, pack size, destination, and
timestamp. Source record identifiers are hashed before persistence. Customer,
supplier, staff, product-name, price, and amount fields are not selected.
Unconfirmed mappings keep resulting events in `needs_verification`; successful
query execution is not treated as proof of business meaning.

The proof report is stricter than the snapshot. It becomes
`evidence_complete` only when one operational event has an exact linked SQL
record, a camera observation inside the time window, and a positive answer to
the role-routed staff task. It never claims that camera timing identified the
product or quantity, and it never treats the bundle as an official stock write.

## Run continuously on a store server

`watch-store` combines onboarding, camera polling, verified-label polling, SQL
mapping validation, fact discovery, workflow routing, deduplication and
snapshot refresh. Omit
`--max-cycles` for continuous operation:

```powershell
jakasii-ops --data-root C:\JakasiiData watch-store `
  --server localhost `
  --database YourDatabase `
  --camera-root C:\path\to\camera-collector `
  --staff-service-account C:\secure\firebase-credential.json `
  --store-id your_store `
  --store-name "Your Store" `
  --poll-seconds 30 `
  --rescan-seconds 3600
```

On its first production start, watch mode records source cursors without
creating evidence, events, or tasks for old rows. Only records appearing after
that baseline are acted on. Use `--backfill-existing` deliberately when a
historical review is wanted; the deterministic demo and one-shot
`run-sql-cycle` remain available for judge testing.

Each cycle persists a privacy-safe health record available at
`GET /stores/{store_id}/agent`. Credential paths, connection secrets and raw
connector error messages are excluded. The agent remains read-only toward SQL,
Firestore and camera systems; official actions still require approval through
the existing policy boundary.

For a real Windows store deployment, build and transfer the offline package
instead of running the development checkout directly. The installer creates an
isolated runtime, registers a disabled user-scoped scheduled task, and requires
an explicit review/start step. See
[the main-server deployment guide](MAIN_SERVER_DEPLOYMENT.md). A laptop that
does not have the live camera collector is a build/test machine, not a
production watcher.

Camera configuration and live camera runtime are different states. The agent
checks a sanitized collector heartbeat and event-store freshness every cycle.
If the collector is stopped or stale, it says that fresh physical proof is
unavailable and creates one deduplicated `pending_approval` action asking the
owner to authorize and start the collector. That action never contains or asks
JAKASII to store DVR/database secret values.

Inspect and approve the request locally when the owner is ready:

```powershell
jakasii-ops --data-root C:\JakasiiData actions your_store
jakasii-ops --data-root C:\JakasiiData approve-action your_store action_... `
  --actor owner
```

Approval alone does not supply a password. On the next agent start/cycle, the
generic manifest launcher executes only an approved collector action and only
when every required environment variable is available to that process. It uses
no shell, accepts only a relative Python entry point inside the discovered
collector root, and persists no secret value.

Provision the required value through a hidden prompt on the store PC—not chat,
source code, JSON, or a batch file:

```powershell
jakasii-ops --data-root C:\JakasiiData configure-camera-access `
  --store-id your_store `
  --store-name "Your Store"
```

The command autonomously rediscovers the collector manifest and writes each
required secret to the current Windows user's Credential Manager. Output and
audit state contain variable names only. `auto-watch-store` reads available
values into process memory and passes them to the approved collector child;
the values never enter JAKASII SQLite, Markdown memory, logs, or action payloads.

