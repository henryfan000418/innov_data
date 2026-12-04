# Agent Data Management and Lifecycle Architecture

**Technical Design Report | Version 3.0 | December 4, 2026**  
**Status:** Proposed implementation design — not deployment-tested  
**Platform:** Azure Functions, Durable Functions, Cosmos DB for NoSQL, Service Bus and Blob Storage

## 1. Executive Summary

The system uses two Function Apps. The existing Unzip Function extracts uploaded ZIP files, stages the extracted files in Blob Storage, and publishes an ingestion command. A separate Cosmos DB Durable Function App owns data ingestion, updates, deletion, TTL renewal, lifecycle state evaluation, email notifications and archival.

The key decision is to classify data according to its usage:

- **Agent Config:** persistent configuration, no TTL, authorized CRUD only.
- **Agent Memory:** independent per-item logical TTL, time-based lifecycle states, email notifications on state transitions, and archival before source deletion.

The design supersedes container-wide expiration and distributed database writes. No dedicated container-level TTL policy, per-container distributed lock, or custom HTTP trigger is required for the baseline. The Cosmos DB SDK is used inside Activity Functions, not directly in orchestrators. Durable Functions coordinate the workflow; Cosmos DB is the authoritative store for business data and lifecycle state.

### 1.1 Requirements and decisions

| Requirement | Design |
|---|---|
| ZIP ingestion | Blob-triggered Unzip Function; stage extracted files |
| Trigger Cosmos workflow | Service Bus command → Durable Client starter |
| Data operations | SDK-based WRITE, UPDATE, DELETE, REFRESH_TTL; optional READ with asynchronous result |
| Agent Config | No TTL, no automatic lifecycle expiry |
| Agent Memory | Per-item logical TTL and state |
| TTL renewal | Explicit item-level refresh; new memory initializes its own expiry |
| State transitions | Configurable deadlines based on each item's `expiresAt` |
| Email | Notify on lifecycle transitions; pre-action notification gates |
| Expiration handling | Block ordinary access at deadline; grace period; archive, verify, delete |
| Concurrency | Conditional item writes, ETag, generation, durable operation receipts |
| Orchestration | Short-lived workflows, bounded fan-out/fan-in, retries and recovery |
| Security | Managed identities, least privilege, private networking where required |

### 1.2 Scope and assumptions

The report assumes Python v2 Azure Functions, Cosmos DB for NoSQL, a single write region, and a trusted internal command-producing application. The default TTL is 30 days, reminder thresholds are 7 days, 3 days and 24 hours, and the grace period is 3 days. These are proposed, configurable values, not mandated requirements. The organization must approve retention, notification delivery gates, legal holds and recovery policies before deployment. No external indexing integration is in scope.

## 2. System Architecture

```mermaid
flowchart TD
    U[ZIP Upload] --> B[(Upload Blob Container)]
    B --> BT
    subgraph A1[Function App 1 - Unzip]
        BT[Blob Trigger] --> Z[Extract and Validate ZIP]
        Z --> S[Stage Files and Manifest]
        S --> P[Publish WRITE Command]
    end
    S --> STG[(Processed Blob Storage)]
    P --> Q[Service Bus Command Queue]
    I[Authorized Internal Applications] --> Q
    subgraph A2[Function App 2 - Cosmos DB Durable Functions]
        SB[Service Bus Starter] --> DC[Durable Client]
        DC --> DM[Data Management Orchestrator]
        DM --> V[Validate Command and Classify Data]
        V --> C[Config CRUD Activities]
        V --> M[Memory CRUD and TTL Activities]
        T[Timer Trigger] --> LS[Lifecycle Scan Orchestrator]
        LS --> L[Item Lifecycle Orchestrators]
        L --> E[Evaluate and Reserve State Transition]
        L --> N[Notification Activities]
        L --> AR[Archive and Verify Activities]
        L --> CL[Conditional Cleanup Activity]
        CF[Outbox Change Feed Trigger] --> N
    end
    Q --> SB
    STG --> C
    STG --> M
    C --> SDK[Cosmos DB SDK]
    M --> SDK
    E --> SDK
    CL --> SDK
    N --> SDK
    AR --> SDK
    SDK --> CFG[(Agent Config - No TTL)]
    SDK --> MEM[(Agent Memory - Per-Item Logical TTL)]
    SDK --> J[(Jobs and Audit)]
    MEM --> CF
    N --> EMAIL[Approved Email Service]
    EMAIL -. Optional delivery reports .-> N
    AR --> AB[(Archive Blob Storage)]
    DC --- HUB[(Durable Task Hub)]
    DM --- HUB
    L --- HUB
```

All SDK operations occur in Activities or non-orchestrator trigger functions. The Task Hub stores execution history and scheduling state; it is not a replacement for Cosmos DB lifecycle metadata. Service Bus decouples the two apps and supports retries and dead-letter handling. Actual file contents remain in Blob Storage rather than messages or orchestration history. [1–5, 12]

### 2.1 Component responsibilities

| Component | Responsibility | Does not do |
|---|---|---|
| Unzip Function | Validate ZIP, extract, stage, publish manifest reference | Cosmos CRUD, TTL, lifecycle state changes |
| Service Bus starter | Validate message envelope, durably admit command and start/reconcile orchestration | Perform bulk data writes |
| Data management orchestrator | Sequence command validation, CRUD activities, TTL renewal and completion | Direct network I/O |
| Lifecycle scan orchestrator | Find due memory items in bounded pages and dispatch work | Archive all data in one invocation |
| Item lifecycle orchestrator | Coordinate state transition, notification, archival and cleanup | Assume exclusive ownership merely by running |
| Cosmos activities | SDK CRUD, conditional transitions, transactional receipts | Trust unvalidated client routing or lifecycle values |
| Notification worker | Send email, persist status, retry/reconcile | Treat provider acceptance as proof of delivery |
| Archive activities | Export fenced item, verify immutable archive, delete conditionally | Delete unverified or renewed memory |

## 3. Data Classification and Ingestion

### 3.1 Upload manifest

An uploaded ZIP may contain JSON, CSV or other approved formats. Each staged file has an explicit mapping to an agent, usage category, schema and dataset. The service must validate the mapping against its server-side registry. File names or untrusted manifest values alone must not determine data type or authorization.

```json
{
  "schemaVersion": 1,
  "agentId": "agent-001",
  "files": [
    {"path": "config.json", "dataType": "AGENT_CONFIG", "format": "json"},
    {"path": "memory.jsonl", "dataType": "AGENT_MEMORY", "format": "jsonl", "requestedTtlDays": 30}
  ]
}
```

The Unzip Function rejects path traversal, oversized decompressed files, unexpected file types and invalid manifests; applies compression-ratio and file-count limits; writes staged objects using stable paths and checksums; and publishes a command only when staging is complete. Malware scanning and classification follow internal policy. The downstream service validates each file and transforms it into Cosmos DB JSON items. Large binary content should remain in approved Blob storage unless a separate size-aware representation is required.

### 3.2 Command envelope

```json
{
  "schemaVersion": 1,
  "operationId": "import-001",
  "operation": "WRITE",
  "agentId": "agent-001",
  "payload": {
    "manifestBlob": "processed/import-001/manifest.json",
    "manifestVersionId": "<version-id>",
    "manifestSha256": "<sha256>"
  }
}
```

`UPDATE`, `DELETE` and `REFRESH_TTL` additionally specify the target item ID, partition key, expected generation and, for conflicting edits, expected ETag. Derive operation IDs from a trusted request ID or source object version plus operation scope; never include sensitive memory text in identifiers. Session ID may be the agent ID or item scope, but sessions do not serialize an entire orchestration after its starter completes. Authorization is checked for each operation and item. Store results or receipts for asynchronous clients; a queue acknowledgment is not proof of successful ingestion. [5, 6]

```mermaid
sequenceDiagram
    participant B as Upload Blob
    participant U as Unzip Function
    participant S as Staging Blob
    participant Q as Service Bus
    participant D as Durable Starter
    participant O as Data Orchestrator
    participant A as SDK Activity
    participant C as Cosmos DB
    B->>U: ZIP created
    U->>S: Extract and persist files plus manifest
    U->>Q: Publish operation and manifest reference
    Q->>D: Deliver command
    D->>D: Admit or reconcile duplicate command
    D->>O: Start orchestration
    O->>A: Validate and resolve files
    A->>S: Read pinned blob version and verify hash
    O->>A: Write bounded batches
    A->>C: Create items and operation receipts
    C-->>A: Commit results
    A-->>O: Return counts and references
    O->>A: Finalize ingestion job
```

## 4. Cosmos DB Data Model

### 4.1 Physical layout

| Container | Partition key (initial proposal) | Content | Native TTL |
|---|---|---|---|
| `agent-config` | `/agentId` | Configuration records and optional operation receipts | Off |
| `agent-memory` | `/agentId` | Memory records, colocated notification events, receipts and tombstones | Off |
| `operation-jobs` | `/jobId` | Batch job progress, summary and reconciliation metadata | Off or approved retention |
| `audit` | Chosen for audit query patterns | Minimal immutable audit records | Approved retention only |
| `outbox-leases` | As required by change feed processor | Change feed checkpoints | As required by processor |

The `/agentId` partition key is illustrative. Validate RU distribution, logical partition size, tenant isolation and hot agents before deployment. If necessary, use a stable composite/synthetic scope or hierarchical key with full key values on every point operation; transaction boundaries must still be respected. For atomicity, a memory record and its outbox/receipt documents must share the same container and logical partition, regardless of the chosen key. An external job record is not part of that transaction. [7–9]

### 4.2 Agent Config example

```json
{
  "id": "config-001",
  "agentId": "agent-001",
  "docType": "CONFIG",
  "dataType": "AGENT_CONFIG",
  "state": "PERSISTENT",
  "generation": 1,
  "data": {"model": "approved-model", "instructions": "Example instructions"}
}
```

No TTL, `expiresAt`, or `nextActionAt` is needed. Explicit deletion is still governed by authorization, retention and legal hold. Configuration change notifications, if desired, are separate from TTL notifications.

### 4.3 Agent Memory example

```json
{
  "id": "memory-001",
  "agentId": "agent-001",
  "docType": "MEMORY",
  "dataType": "AGENT_MEMORY",
  "ownerId": "owner-001",
  "generation": 1,
  "data": {"content": "Example memory content"},
  "lifecycle": {
    "ttlDays": 30,
    "createdAt": "2026-12-04T12:00:00.000Z",
    "lastRefreshedAt": "2026-12-04T12:00:00.000Z",
    "expiresAt": "2027-01-03T12:00:00.000Z",
    "nextActionAt": "2026-12-27T12:00:00.000Z",
    "state": "ACTIVE",
    "expirationVersion": 1,
    "stateVersion": 1,
    "pendingTransition": null,
    "archiveJobId": null,
    "legalHold": false
  }
}
```

Use UTC timestamps with consistent fixed precision and timezone notation, or integer epoch timestamps, to make range comparisons reliable. Resolve owners from an approved registry rather than trusting email addresses in a ZIP. A small central configuration for defaults and permitted thresholds is optional; it is not a per-container TTL policy document.

### 4.4 Why logical per-item TTL?

Cosmos DB native TTL is a duration in seconds measured from the item's last modification (`_ts`). Item-level overrides require TTL to be enabled on the container (for example `defaultTtl = -1`). Updating an item's state would also modify `_ts`; the original countdown would not remain fixed unless compensated. At native expiration, data can disappear from reads before an archival workflow can safely retrieve it. [10, 11]

| Feature | Native per-item TTL | Logical per-item TTL |
|---|---|---|
| Independent expiration | Yes | Yes |
| Stable absolute deadline across metadata updates | Requires compensation | Yes |
| Automatic physical deletion | Yes | No; explicit workflow |
| Pre-transition email | External coordination | Designed into workflow |
| Archive-before-delete guarantee | Not inherent | Enforced by application gates |
| Grace period and authorized renewal | External coordination | Supported |

**Decision:** disable native TTL for live config and memory containers. Store explicit `expiresAt` for each memory item, and use the Durable lifecycle workflow to enforce expiration, notify, archive and delete. This makes the application responsible for enforcing expiry on every ordinary read path, including queries and direct SDK consumers. Do not grant agents unrestricted direct data-plane access that bypasses the checks. Native TTL may be evaluated separately for disposable receipts or other data with an approved deletion policy; it is not a fallback that can delete live memory before archival.

## 5. Lifecycle State Machine

Let `remaining = expiresAt - now` and `graceUntil = expiresAt + gracePeriod`. The following non-overlapping intervals use the proposed defaults.

| State | Condition or entry criterion | Ordinary access | Refresh | Notification |
|---|---|---|---|---|
| PERSISTENT | Config only | Allowed | N/A | No TTL email |
| ACTIVE | Remaining > 7 days | Allowed | Yes | Initialization or recovery if configured |
| EXPIRING_SOON | 3 days < remaining <= 7 days | Allowed | Yes | 7-day warning |
| WARNING | 1 day < remaining <= 3 days | Allowed | Yes | 3-day warning |
| CRITICAL | 0 < remaining <= 1 day | Allowed | Yes | Urgent reminder |
| GRACE_PERIOD | expiresAt <= now < graceUntil | Blocked | Authorized only | Expiration notice and renewal deadline |
| ARCHIVE_PENDING | Grace ended; archive eligibility confirmed | Blocked | No by default | Pre-archive notice |
| ARCHIVING | Archive reservation committed | Blocked | No | Archive started |
| ARCHIVE_VERIFIED | Archive validated and manifest committed | Blocked | No | Verification notice |
| DELETE_PENDING | Source removal proposed | Blocked | No | Pre-deletion notice |
| DELETING | Deletion gate satisfied | Blocked | No | Source cleanup started |
| ARCHIVED | Source removed, archive receipt retained | Archive only | Restore workflow | Completion notice |

`GRACE_PERIOD` is the stable expired-but-renewable state; a separate `EXPIRED` event marks the deadline without requiring an instantaneous persisted state. `ARCHIVE_PENDING` and later are workflow states and must not be overwritten by time-based recalculation. A legal hold or an approved exception can block archive/delete without extending the ordinary access deadline. A pending transition is metadata, not an extra business state.

```mermaid
stateDiagram-v2
    [*] --> PERSISTENT: Config
    [*] --> ACTIVE: Memory with sufficient TTL
    ACTIVE --> EXPIRING_SOON: 7 days remaining
    EXPIRING_SOON --> WARNING: 3 days remaining
    WARNING --> CRITICAL: 24 hours remaining
    CRITICAL --> GRACE_PERIOD: Expiration reached
    EXPIRING_SOON --> ACTIVE: TTL renewed
    WARNING --> ACTIVE: TTL renewed
    CRITICAL --> ACTIVE: TTL renewed
    GRACE_PERIOD --> ACTIVE: Authorized renewal
    GRACE_PERIOD --> ARCHIVE_PENDING: Grace ended
    ARCHIVE_PENDING --> ARCHIVING: Notice gate and CAS
    ARCHIVING --> ARCHIVE_VERIFIED: Verify archive
    ARCHIVE_VERIFIED --> DELETE_PENDING: Request source cleanup
    DELETE_PENDING --> DELETING: Notice and retention gates
    DELETING --> ARCHIVED: Conditional delete confirmed
    ARCHIVED --> ACTIVE: Authorized restore with new generation
```

The diagram shows the normal sequence. Short TTLs or delayed scheduling can enter/skip directly to the correct time band. Renewal recomputes the actual state, which might not be ACTIVE if the chosen TTL is short. Record skipped thresholds in audit but send the currently relevant notice rather than a burst of obsolete warnings. Never allow stale persisted state to grant access after `expiresAt`.

### 5.1 Scheduler and next action

| Time-based state | nextActionAt |
|---|---|
| ACTIVE | expiresAt - 7 days |
| EXPIRING_SOON | expiresAt - 3 days |
| WARNING | expiresAt - 1 day |
| CRITICAL | expiresAt |
| GRACE_PERIOD | graceUntil |
| Pending notification or archive failure | Retry/reconciliation deadline |
| ARCHIVED / PERSISTENT | null or absent |

A Timer Trigger (proposed every five minutes) starts a bounded lifecycle scan; the scan pages through due item references and starts item workflows. A durable receipt or conditional claim prevents repeated scans from duplicating work. The scheduler catches up after downtime; an independent read gate enforces the actual deadline. Use an indexed range query, and monitor cross-partition RU costs. At larger scale consider partition-specific schedules or a separate due-time index with reconciliation, not an unverified index as the source of truth.

```sql
SELECT c.id, c.agentId, c.generation,
       c.lifecycle.expirationVersion, c.lifecycle.nextActionAt
FROM c
WHERE c.docType = "MEMORY"
  AND IS_STRING(c.lifecycle.nextActionAt)
  AND c.lifecycle.nextActionAt <= @now
```

```mermaid
flowchart TD
    T[Timer Trigger] --> Q[Query Due References - Bounded Page]
    Q --> O[Lifecycle Scan Orchestrator]
    O --> A[Item Workflow A]
    O --> B[Item Workflow B]
    O --> C[Item Workflow N]
    A --> F[Fan-in Summaries]
    B --> F
    C --> F
    F --> P[Checkpoint and Continue if Needed]
```

## 6. Data Management Workflow

### 6.1 Command behavior

| Operation | Agent Config | Agent Memory |
|---|---|---|
| WRITE | Create persistent item | Create item and initialize its own TTL |
| UPDATE | Conditional patch or replace | Conditional patch; preserve expiry by default |
| DELETE | Authorized explicit deletion | Authorized deletion with applicable notification/retention rules |
| REFRESH_TTL | Reject as not applicable | Renew one specified item |
| SET_TTL | Reject as not applicable | Change duration/deadline under approved policy |
| READ | Authorized read | Authorized read plus expiry and state check |
| RESTORE | Separate backup policy | Restore verified archive with new generation and TTL |

A new memory does not renew unrelated items. An update is not a renewal unless an explicit, authorized rule says otherwise. A request to refresh multiple items is a bounded collection of independent item operations, not an atomic container-wide renewal.

```mermaid
flowchart TD
    C[Command] --> V[Validate Authorization and Idempotency]
    V --> O{Operation}
    O -->|WRITE| D{Data Category}
    D -->|Config| W1[Create Persistent Config]
    D -->|Memory| W2[Create Memory and Initialize TTL]
    O -->|UPDATE| U[Conditional Update]
    O -->|DELETE| X[Authorized Delete Workflow]
    O -->|REFRESH_TTL| R[Validate Memory and Renew TTL]
    W1 --> F[Persist Result]
    W2 --> F
    U --> F
    X --> F
    R --> F
```

### 6.2 Durable starter and orchestrator (illustrative Python v2)

Dependencies: `azure-functions`, `azure-functions-durable`, `azure-cosmos`, `azure-identity`, `azure-storage-blob`, `azure-servicebus` and the approved email client package. Pin and validate compatible versions in CI.

```python
import json
import azure.functions as func
import azure.durable_functions as df

app = df.DFApp()

@app.service_bus_queue_trigger(
    arg_name="message", queue_name="cosmos-commands",
    connection="ServiceBusConnection")
@app.durable_client_input(client_name="client")
async def command_starter(message: func.ServiceBusMessage,
                          client: df.DurableOrchestrationClient):
    command = json.loads(message.get_body().decode("utf-8"))
    # Application-specific durable admission/reconciliation helper.
    # Do not start a second active orchestration for the same admitted operation.
    admission = await admit_command(command)
    await ensure_orchestration_started(client, admission)

@app.orchestration_trigger(context_name="context")
def data_management_orchestrator(context):
    command = yield context.call_activity("validate_command", context.get_input())
    operation = command["operation"]
    handlers = {
        "WRITE": "write_manifest",
        "UPDATE": "update_item",
        "REFRESH_TTL": "refresh_memory_ttl",
        "SET_TTL": "set_memory_ttl",
    }
    if operation == "DELETE":
        result = yield context.call_sub_orchestrator("authorized_delete", command)
    elif operation in handlers:
        result = yield context.call_activity(handlers[operation], command)
    else:
        return {"status": "UNSUPPORTED_OPERATION"}
    yield context.call_activity("record_operation_result", {
        "operationId": command["operationId"], "result": result
    })
    return result
```

The named handlers are interfaces, not fully implemented functions. Admission must persist operation identity, command hash and starter status; a reconciliation job retries commands stuck between admission and orchestration start. An instance ID alone is not an exactly-once guarantee. Use replay-safe orchestrator code, deterministic control flow and durable time APIs; keep SDK calls, random IDs and external side effects in Activities. Activity retries may re-execute side effects, so each handler must be idempotent. [1–4]

Large imports should use a planning Activity and bounded chunk sub-orchestrations, return only references and summary counts, and maintain progress checkpoints. A partial import is reported as partial or retryable, not falsely committed as a single cross-partition transaction.

### 6.3 SDK initialization and item creation

```python
import os
from datetime import datetime, timedelta, timezone
from azure.cosmos import CosmosClient
from azure.identity import DefaultAzureCredential

client = CosmosClient(os.environ["COSMOS_ENDPOINT"],
                      credential=DefaultAzureCredential())
db = client.get_database_client(os.environ["COSMOS_DATABASE"])
memory = db.get_container_client("agent-memory")
config = db.get_container_client("agent-config")

def utc_string(dt):
    return dt.astimezone(timezone.utc).isoformat(timespec="milliseconds").replace("+00:00", "Z")

def initial_lifecycle(now, ttl_days):
    expiry = now + timedelta(days=ttl_days)
    state, next_action = time_state(now, expiry, timedelta(days=3))
    return {
        "ttlDays": ttl_days,
        "createdAt": utc_string(now),
        "lastRefreshedAt": utc_string(now),
        "expiresAt": utc_string(expiry),
        "nextActionAt": utc_string(next_action),
        "state": state,
        "expirationVersion": 1,
        "stateVersion": 1,
        "pendingTransition": None,
        "archiveJobId": None,
        "legalHold": False,
    }

def time_state(now, expiry, grace):
    remaining = expiry - now
    if now >= expiry + grace:
        return "ARCHIVE_PENDING", now
    if now >= expiry:
        return "GRACE_PERIOD", expiry + grace
    if remaining <= timedelta(days=1):
        return "CRITICAL", expiry
    if remaining <= timedelta(days=3):
        return "WARNING", expiry - timedelta(days=1)
    if remaining <= timedelta(days=7):
        return "EXPIRING_SOON", expiry - timedelta(days=3)
    return "ACTIVE", expiry - timedelta(days=7)

# After validation of route, owner, TTL and stable identity:
now = datetime.now(timezone.utc)
example = {
    "id": "memory-001", "agentId": "agent-001", "docType": "MEMORY",
    "dataType": "AGENT_MEMORY", "generation": 1, "ownerId": "owner-001",
    "data": {"content": "Example memory"},
    "lifecycle": initial_lifecycle(now, 30),
}
# Illustrative SDK call; production uses a colocated receipt and optional outbox batch.
# memory.create_item(body=example)
```

Create-only operations must not silently overwrite existing items. On conflict, compare the operation receipt and intended identity; a different operation is a conflict unless explicit overwrite semantics apply. Use conditional patch/replace/delete for existing records. [7–9, 13]

## 7. Per-Item TTL Refresh and Access Enforcement

An authorized refresh computes `newExpiresAt = max(currentExpiresAt, now + approvedTtl)` for extension-only renewal. If the business chooses exact reset semantics, remove the `max` after approval. Do not exceed applicable maximum retention. A shortened TTL is a separate SET_TTL action.

### 7.1 Refresh algorithm

1. Point-read the target memory item using its ID and partition key.
2. Verify category, permissions, expected generation, operation receipt, legal/retention policy and current time.
3. Reject if the grace period has ended or archive/delete has been reserved. Do not rely only on the persisted state.
4. Compute new expiry and desired time state; increment `expirationVersion` and invalidate obsolete pending transitions and outbox events logically.
5. Commit the conditional renewal, operation receipt and any required notification event in one same-partition transaction. A committed refresh must never execute twice because an Activity was retried.
6. Re-evaluate notification requirements and compute the next action date. If a required pre-transition notification is pending, retain a recoverable pending transition; do not grant access based on the old state alone.

The following helper shows the conditional SDK write itself, not the full transactional workflow:

```python
from azure.core import MatchConditions

# item, new_expiry and next_action are validated/computed by the Activity.
def patch_expiration(container, item, new_expiry, next_action, now):
    return container.patch_item(
        item=item["id"], partition_key=item["agentId"],
        patch_operations=[
            {"op": "set", "path": "/lifecycle/expiresAt", "value": utc_string(new_expiry)},
            {"op": "set", "path": "/lifecycle/lastRefreshedAt", "value": utc_string(now)},
            {"op": "incr", "path": "/lifecycle/expirationVersion", "value": 1},
            {"op": "set", "path": "/lifecycle/nextActionAt", "value": utc_string(next_action)},
            {"op": "set", "path": "/lifecycle/pendingTransition", "value": None},
        ],
        etag=item["_etag"], match_condition=MatchConditions.IfNotModified,
    )
```

Replace this standalone patch with a conditional transactional batch when receipts/outbox must be written atomically. On a 412 conflict, re-read and revalidate; do not blindly retry using the new ETag. [7–9, 13]

### 7.2 Read gate

Ordinary access to memory requires authorization, a live generation, a permitted business state and `now < expiresAt`. A pending pre-action notice must not permit expired memory to remain available. Conversely, an authorized renewal can reopen ordinary access only once the required lifecycle transition is finalized. Archive workers use a separate restricted access path. Config access is independent of TTL. Avoid stale cached access decisions beyond the expiry deadline.

## 8. State Transition Notifications

### 8.1 Notification reliability

Every committed memory lifecycle state transition generates an auditable event. To preserve the requirement to notify before state changes, reserve a pending transition and write an outbox event atomically with the memory record, send the notice, then finalize the transition conditionally. Emails state that the transition is scheduled/proposed, not that it has already happened. Completion notices are sent after completion. Expiration access enforcement is independent of email delivery.

```mermaid
sequenceDiagram
    participant L as Item Lifecycle Orchestrator
    participant C as Cosmos DB
    participant N as Outbox Notification Worker
    participant E as Email Service
    L->>C: CAS reserve pending transition and create outbox
    C-->>L: Pending transition ID
    C->>N: Change feed or due-outbox recovery scan
    N->>C: Claim event and validate expiration version
    N->>E: Submit reminder email
    E-->>N: Provider operation result
    N->>C: Persist send or delivery receipt
    L->>C: Re-read and validate receipt, version and deadline
    L->>C: CAS commit state and nextActionAt
    Note over L,C: Cancel obsolete transition after renewal
```

An outbox entry resides in the same partition as its memory item:

```json
{
  "id": "notice:memory-001:g1:e1:EXPIRING_SOON",
  "agentId": "agent-001",
  "docType": "NOTIFICATION_OUTBOX",
  "memoryId": "memory-001",
  "generation": 1,
  "expirationVersion": 1,
  "transitionId": "transition-001",
  "fromState": "ACTIVE",
  "toState": "EXPIRING_SOON",
  "status": "PENDING",
  "attempts": 0,
  "nextAttemptAt": "2026-12-27T12:00:00.000Z"
}
```

The event ID must uniquely represent the transition; repeated operational transitions may require an additional state version or attempt scope. Store event status, claim lease, provider message ID, timestamps and sanitized errors. A change feed worker and a periodic recovery scan process pending events and reclaim abandoned leases. Both paths use conditional claims to prevent routine duplicates. [9]

- Use the enterprise-approved email provider; Azure Communication Services Email is an optional implementation.
- Provider acceptance and delivery reports are different. Configure which satisfies each transition gate. The proposal requires an approved positive receipt before destructive actions, with stronger delivery/approval requirements where mandated. Delivery does not prove reading. [14, 15]
- If sending fails, retry with backoff and escalate after the configured limit. Keep archive/delete blocked when its gate is unmet; enforce logical expiry regardless.
- A crash after a provider accepts a message but before receipt persistence can cause duplicate emails. Use provider idempotency if available; otherwise reconcile and tolerate identifiable duplicates. A stale notice may race with refresh, so recheck versions immediately before sending and before committing the transition.
- Aggregate reminders by verified owner/agent, severity and deadline window where appropriate; retain per-item event receipts and do not mark an item notified unless it was actually included in the submitted notification.

### 8.2 Email template

```text
Subject: [CRITICAL] Agent memory expires within 24 hours

Agent: agent-001
Memory reference: memory-001
Expiration (UTC): 2027-01-03 12:00
Renewal deadline (UTC): 2027-01-06 12:00

Please submit an authorized TTL refresh if this memory is still needed.
If it is not renewed, normal access ends at expiration and archival is
scheduled after the grace period. Source deletion follows verification
and the applicable notification and retention gates.

Do not include sensitive memory contents in email.
```

## 9. Archive, Verification and Cleanup

Archival applies only to expired memory in the automatic TTL workflow. Explicit deletion of config or memory follows separately approved deletion/retention rules; it must not silently bypass legal holds or other required notification gates.

```mermaid
flowchart TD
    A[Grace Period Ends] --> B[Check Current Expiry and Legal Hold]
    B --> N[Pre-archive Notification Gate]
    N --> C[CAS Reserve ARCHIVING]
    C --> D[Read Frozen Item Snapshot]
    D --> E[Write Versioned Blob Archive]
    E --> F[Verify Hash and Identity]
    F --> G{Verified?}
    G -->|No| H[Retry or Escalate - Keep Source]
    G -->|Yes| I[Commit Archive Receipt]
    I --> J[Pre-delete Notification Gate]
    J --> K[Recheck Generation, ETag and Hold]
    K --> L[Conditional Delete + Tombstone Batch]
    L --> M[Completion Email and Audit]
```

The CAS transition to ARCHIVING acts as an item-level write barrier. All writers must validate the state and use the ETag obtained from that validation. A writer that read an earlier state cannot overwrite the reservation with its stale ETag. Re-read the fenced item for export, and bind the archive receipt to its generation and frozen payload version/hash. Operational metadata changes may produce new ETags; cleanup must validate that the payload remains the verified version and use the current ETag for the conditional delete. Do not blindly delete on a conflict.

Archive objects use stable paths such as `archive/agent-001/memory-001/generation-1/<archiveJobId>.json.gz`. Record source ID, partition key, generation, content hash, format version, archive blob version, timestamps and retention class. Use conditional creation or immutable/versioned objects as approved; verify decompression, content hash and identity by reading the archived content. Do not use the original uploaded ZIP as the authoritative archive if memory has subsequently changed.

After verification and notification, delete the source and create a minimal tombstone plus completion outbox event in the same logical partition where feasible. The tombstone records the final ARCHIVED state, last generation and archive receipt pointer; no full memory content remains in Cosmos DB. A stale import cannot resurrect a deleted item. A restore is an explicit authorized workflow that uses a new generation and approved TTL, verifies the archive, updates tombstone/receipt state and emits a notification. Blob retention and disposal must follow policy; a legal deletion request may require removing archived copies as well.

Cosmos DB and Blob Storage have no shared atomic transaction in this design. Use a recoverable saga with deterministic archive identities, persistent checkpoints, conditional operations and reconciliation. If any gate fails, preserve source data and report the actual status. Archive storage access and retention are distinct from ordinary memory access.

## 10. Concurrency, Idempotency and Failure Recovery

| Scenario | Control |
|---|---|
| Two concurrent updates | Item ETag and business version checks |
| Refresh vs lifecycle transition | ETag, expirationVersion, revalidation of current deadline |
| Update vs archival | ARCHIVING reservation, validated state and conditional write |
| Delayed old command | Generation and durable operation receipt |
| Duplicate queue delivery or Activity retry | Stable operation ID, command hash and idempotent side effects |
| Concurrent scans | Conditional per-item transition claim; bounded work |
| Duplicate notifications | Unique event IDs, conditional claims and receipt reconciliation |
| Archive succeeds, source cleanup fails | Preserve archive receipt; retry validated cleanup |
| Source cleanup succeeds, worker fails | Tombstone/receipt/outbox committed atomically with source deletion |
| Partial batch import | Per-item receipts, durable progress and reconciliation |

```mermaid
sequenceDiagram
    participant R as Refresh Activity
    participant C as Cosmos Memory Item
    participant L as Lifecycle Activity
    L->>C: Read ETag v1 and expirationVersion 5
    R->>C: Read same version
    R->>C: Conditional refresh using v1
    C-->>R: Commit v2, expirationVersion 6
    L->>C: Conditional archive reservation using v1
    C-->>L: 412 Precondition Failed
    L->>C: Re-read deadline and version
    Note over L: Abort obsolete archive task
```

A Service Bus Session is optional for reducing contention and preserving delivery order within its scope; it does not hold a lock across the independently running Durable orchestration. A Durable Entity is not required for single-item operations and is not a database transaction. Add a coordinator only for a genuine multi-item invariant. All normal writers must use the same conditional-write rules; unrestricted external SDK writers would invalidate the safety guarantees. [5, 7–9]

## 11. Deployment, Security and Operations

| Azure resource | Configuration / responsibility |
|---|---|
| Unzip Function App | Blob trigger; input read, staging write, command send; no Cosmos write role |
| Cosmos Durable Function App | Service Bus starter, Timer, orchestrators, activities, outbox processing |
| Durable Task Hub | Approved durable backend, unique hub per environment, restricted access |
| Service Bus | Command queue, retry/dead-letter policy, optional sessions |
| Cosmos DB | Separate config/memory containers, indexes, data-plane RBAC |
| Blob Storage | Upload, processed, archive; approved encryption and retention |
| Email provider | Approved sender domain, restricted service identity, delivery reporting |
| Application Insights | Correlation IDs, operational metrics, sanitized traces |
| Key Vault | Approved secret storage where identity-based access is unavailable |

Use managed identities and least-privilege data-plane roles. Separate development/test/production resources and task hubs; verify private endpoint routing, DNS, network connectivity and approved egress. Avoid passing full agent memories, secrets or raw files into orchestration inputs/outputs, because the Task Hub persists history. Apply history purging and audit retention according to policy, not merely for cost optimization. [12, 16]

### 11.1 Operational metrics and alerts

Monitor queue backlog and oldest message age, dead-letter count, operation latency/failure rates, Cosmos RU consumption and 429 rates, ETag conflict frequency, due-item lag, pending-notification age, email failures, archive verification failures, cleanup backlog and stuck workflow count. Correlate operation ID, orchestration ID, memory reference and expiration version without logging sensitive content. Scale bounded activity parallelism according to RU and email quotas. Never treat a successful orchestration status as proof of business completion without its durable receipts.

### 11.2 Suggested project structure

```text
agent-data-platform/
  unzip-function-app/
    function_app.py
    services/{extract,stage,publish}.py
  cosmos-durable-function-app/
    function_app.py
    starters/{command_starter,lifecycle_timer,outbox_trigger}.py
    orchestrators/{data_management,lifecycle_scan,item_lifecycle,archive,restore}.py
    activities/{validate,ingest,crud,refresh_ttl,evaluate_state,notify,archive,cleanup}.py
    services/{cosmos,blob,email,idempotency,authorization}.py
    models/{commands,memory,lifecycle,notification}.py
    host.json
    requirements.txt
  infrastructure/terraform/
  tests/{unit,integration,failure_injection}/
```

Use registered Python v2 blueprints or explicit imports as appropriate; the directory layout alone does not register Functions.

## 12. Implementation Roadmap and Acceptance Criteria

| Phase | Deliverables |
|---|---|
| 1. Core ingestion | ZIP staging, manifest validation, queue starter, config/memory CRUD, operation receipts |
| 2. Lifecycle | Per-item expiry, authorized refresh, read gate, scheduler, state transitions |
| 3. Notifications | Transactional outbox, approved email, receipts, retry and reconciliation |
| 4. Archive | Frozen item snapshot, immutable/versioned Blob export, verification, conditional cleanup and restore |
| 5. Hardening | Load tests, security review, failure injection, retention approval, operational runbooks |

Minimum acceptance tests:

- Config remains accessible indefinitely unless explicitly modified/deleted or blocked by authorization.
- Two memories in one container have independent expiry times; renewal of one does not modify the other.
- An ordinary update or state change does not extend logical expiry.
- Time boundaries at exactly 7, 3, 1 and 0 days and end of grace produce the correct state; short TTL and delayed scheduling are covered.
- Ordinary access stops at the actual deadline even with stale state or failed email.
- A failed or duplicate ingestion does not falsely renew an unrelated item.
- Refresh races with state transition and archival; stale ETag/expiration version cannot commit.
- Duplicate Service Bus messages and replayed Activities do not create duplicate business items or apply a renewal twice.
- Email failure blocks required destructive transitions; obsolete reminders are canceled when possible; duplicate provider sends are reconciled.
- Failed archive verification leaves source intact; cleanup cannot delete unverified or changed data.
- Legal hold prevents prohibited deletion even after expiry and archive verification.
- Restore creates a new generation and rejects old operations.
- Load tests demonstrate acceptable scheduler lag, RU usage, partition balance and queue recovery.

## 13. Open Decisions and Limitations

The following must be confirmed before production:

| Decision | Proposed default / question |
|---|---|
| Memory TTL | 30 days; define allowed minimum, maximum and retention cap |
| Reminder thresholds | 7/3/1 days; choose notification aggregation interval |
| Grace period | 3 days; determine who can renew during grace |
| Renewal semantics | Extend-only; ordinary update does not renew by default |
| Notification gate | Provider acceptance or delivery report; approval for destructive actions if required |
| Archive retention | Business/records-management approval, legal hold and disposal rules |
| Partition strategy | Start with `/agentId` only after load and tenancy validation |
| Explicit DELETE | Define notification, approval, retention and whether archival is required |
| Recovery objectives | Confirm workflow backend, backup, RPO/RTO and disaster recovery |
| Email provider | Choose the organization's approved service and identity |

Code snippets are illustrative and have not been deployed or integration-tested. The architecture assumes a controlled single-writer application boundary, not a globally atomic workflow across Azure services. Exactly-once email delivery cannot be guaranteed without suitable provider support. Native TTL is deliberately disabled on live memory; the scheduler and access gate are operationally critical.

## 14. References — Microsoft Learn

Official documentation supporting the platform capabilities; lifecycle thresholds and business policies are design proposals rather than Azure defaults.

1. [Durable Functions triggers and bindings](https://learn.microsoft.com/en-us/azure/azure-functions/durable/durable-functions-bindings)
2. [Orchestrator code constraints](https://learn.microsoft.com/en-us/azure/azure-functions/durable/durable-functions-code-constraints)
3. [Durable orchestrations overview](https://learn.microsoft.com/en-us/azure/durable-task/common/durable-task-orchestrations)
4. [Durable Task programming model and activity execution semantics](https://learn.microsoft.com/en-sg/azure/azure-functions/durable/durable-functions-types-features-overview)
5. [Azure Service Bus message sessions](https://learn.microsoft.com/en-us/azure/service-bus-messaging/message-sessions)
6. [Claim-check pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/claim-check)
7. [Cosmos DB transactions and optimistic concurrency control](https://learn.microsoft.com/en-us/azure/cosmos-db/database-transactions-optimistic-concurrency)
8. [Cosmos DB transactional batch REST API](https://learn.microsoft.com/en-us/rest/api/cosmos-db/transactional-batch)
9. [Transactional outbox with Cosmos DB](https://learn.microsoft.com/en-us/azure/architecture/databases/guide/transactional-out-box-cosmos)
10. [Cosmos DB time to live](https://learn.microsoft.com/en-us/cosmos-db/time-to-live)
11. [Configure and manage item TTL](https://learn.microsoft.com/en-us/azure/cosmos-db/how-to-time-to-live)
12. [Durable Functions data persistence and serialization](https://learn.microsoft.com/en-us/azure/azure-functions/durable/durable-functions-serialization-and-persistence)
13. [Azure Cosmos DB Python SDK reference](https://learn.microsoft.com/en-us/python/api/overview/azure/cosmos-readme)
14. [Send email with Azure Communication Services](https://learn.microsoft.com/en-us/azure/communication-services/quickstarts/email/send-email)
15. [Azure Communication Services email events](https://learn.microsoft.com/en-us/azure/event-grid/communication-services-email-events)
16. [Cosmos DB role-based access control](https://learn.microsoft.com/en-us/azure/cosmos-db/nosql/security/how-to-grant-data-plane-role-based-access)

