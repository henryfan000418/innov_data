# Agent Data Management and Lifecycle Architecture

**Version:** 4.0 | **Date:** December 4, 2026 | **Status:** Proposed architecture for implementation review  
**Platform:** Azure Functions, Durable Functions, Azure Cosmos DB for NoSQL, Azure Blob Storage  
**Scope:** Agent Config, Agent Memory, CRUD, per-item expiration, owner notifications, mandatory archival and safe deletion

## 1. Executive summary

This design extends an existing ZIP extraction Function App with a separate Cosmos DB Durable Function App. The existing extraction logic remains intact. The integration is a Blob completion marker published only after all extracted files are successfully persisted. A Blob Trigger in the new application starts a Durable Orchestration. No application HTTP trigger, Service Bus queue, or cross-application Task Hub access is required for the baseline design.

The Cosmos DB Durable Function App centrally manages data classification, ingestion, updates, deletes, TTL refresh, lifecycle evaluation, email notifications, archival, and recovery. Cosmos DB SDK calls occur in Activity Functions; orchestrators coordinate the workflow.

Agent Config is persistent. Agent Memory has an independent business TTL derived from the Cosmos DB system timestamp `_ts`. With the proposed default of 30 days plus a three-day grace period, an item becomes unavailable to normal agent reads on day 30 and becomes eligible for archival and deletion on day 33. Day 33 is **not** an unconditional physical deletion deadline.

**Critical invariant:** No in-scope source item may be deleted unless its exact current version has already been durably archived to Blob Storage, verified, and cleared through the applicable notification and retention controls. Failed archival must leave the source intact. Ordinary lifecycle states are calculated on demand rather than persisted per item.

| Design area | Baseline decision |
|---|---|
| Existing Unzip Function | Preserve trigger and extraction; add completion marker only if needed |
| Integration | Blob Trigger + immutable completion/command marker |
| Data orchestration | Azure Durable Functions, Python v2 |
| Cosmos DB interaction | Azure Cosmos DB Python SDK in activities |
| Agent Config | No time-based expiration |
| Agent Memory | Per-item, last-modified-based business TTL |
| Normal memory lifetime | 30 days; configurable centrally |
| Grace period | 3 days; configurable centrally |
| Native auto-delete | Disabled on source containers to enforce archive-first |
| Ordinary lifecycle state | Computed from `_ts`; no state write-back |
| Notifications | One routine digest per owner per reporting day; required pre-delete gate |
| Archival | Mandatory; verified Blob archive before conditional deletion |
| Concurrency | Item-level ETag, operation IDs, durable receipts |
| Distributed lock / Durable Entity | Not required in baseline independent-item workflow |
| Service Bus | Not required; optional future command transport |

## 2. Requirements and boundaries

### 2.1 Functional requirements

- Accept ZIP uploads and reuse the current extraction process.
- Classify data explicitly as `AGENT_CONFIG` or `AGENT_MEMORY` using trusted metadata, a manifest, or an approved routing rule.
- Support create, update, delete and explicit TTL refresh. Refresh is applicable only to memory.
- Calculate memory lifecycle state from its own last-modified timestamp and shared retention rules.
- Notify data owners as items approach business expiration; aggregate routine reminders rather than emailing per item.
- Stop normal agent access when business TTL expires, permit authorized renewal during grace, and archive eligible memory to Blob Storage before source deletion.
- Preserve exact source identity and version in archive manifests; support controlled restoration and auditing.

### 2.2 Nonfunctional requirements

- Minimal modification to Unzip Function, no mandatory new message broker.
- Retry-safe, observable execution with bounded concurrency and explicit conflict handling.
- No separate lifecycle document for every business item and no periodic state updates to those items.
- Least privilege, approved retention policies, private connectivity where required, no sensitive memory payload in orchestration history or email.
- Source retention on archive failure; alert on growing backlog and retention exceptions.

### 2.3 Design assumptions

Cosmos DB for NoSQL; Python v2 Azure Functions; a single Cosmos DB write region; separate Config and Memory containers; illustrative partition key `/agentId`; last-modified-based retention; existing extracted files can be persisted to Blob Storage. Actual partition key, runtime versions, email provider, archival retention, allowed file formats and maximum retention require approval. Manual deletion is assumed to require archive-first for both categories, unless an explicitly approved erasure policy requires a different process. Config is not subject to scheduled archival.

## 3. Overall system architecture

```mermaid
flowchart TD
    UP[ZIP upload] --> RAW[(Raw Blob Storage)]
    subgraph F1[Function App 1 - Existing Unzip]
        BT[Existing Blob Trigger] --> UZ[Existing Unzip Logic]
        UZ --> MARK[Write completion marker last]
    end
    RAW --> BT
    UZ --> FILES[(Extracted files)]
    MARK --> CMD[(Completion and command blobs)]
    APP[Authorized management application] -->|Update / Delete / Refresh| CMD
    subgraph F2[Function App 2 - Cosmos DB Durable Functions]
        ST[Blob Trigger starter] --> DC[Durable Client]
        DC --> DM[Data Management Orchestrator]
        DM --> VAL[Validate and classify]
        VAL --> CRUD[Create / Update / Refresh activities]
        VAL -->|Delete request| AO[Archive Orchestrator]
        TIMER[Timer Trigger starter] --> LC[Lifecycle Orchestrator]
        LC --> SC[Read metadata and calculate state]
        SC --> DIG[Aggregate owner digests]
        SC -->|Grace elapsed| AO
        AO --> COPY[Read exact version and export]
        COPY --> VERIFY[Verify durable archive]
        VERIFY --> GATE{Notification and retention gates met?}
        GATE -->|No| WAIT[Retain source and retry / alert]
        GATE -->|Yes| DEL[Conditional delete activity]
        CRUD --> SDK[Cosmos DB SDK]
        DEL --> SDK
        DIG --> MAIL[Email activity]
    end
    CMD --> ST
    FILES --> CRUD
    SDK --> CFG[(Agent Config - no TTL)]
    SDK --> MEM[(Agent Memory - auto-delete off)]
    MEM --> SC
    MEM --> COPY
    CFG --> COPY
    COPY --> ARCH[(Archive Blob Storage)]
    ARCH --> VERIFY
    DIG <--> HIST[(Management history and receipts)]
    AO <--> HIST
    DM <--> HIST
    MAIL --> OWNER[Data owner]
    GATE -->|Request required notice| DIG
    HUB[(Durable Task Hub)] -.-> DM
    HUB -.-> LC
    HUB -.-> AO
```

The Task Hub is the Durable Functions execution backend, not an application-level command queue. The Blob Trigger and Durable Client belong to the **new** Function App; the existing Unzip Function does not require Durable Client or Cosmos DB SDK dependencies. Durable Functions supports client, orchestrator and activity bindings [3–5].

## 4. Integration with the existing Unzip Function

### 4.1 Completion marker pattern

The extraction workflow remains unchanged. If there is already a trustworthy completion manifest, reuse it. Otherwise add a final Blob write after every output is successfully uploaded. Do not trigger ingestion from each extracted file when the ZIP must be processed as a complete batch.

```text
raw/uploads/agent-001.zip
processed/upload-001/config.json
processed/upload-001/memory.jsonl
commands/ready/upload-001.json     # written last
```

Example marker (illustrative):

```json
{
  "schemaVersion": 1,
  "operationId": "upload-001",
  "operation": "WRITE",
  "agentId": "agent-001",
  "files": [
    {"path": "upload-001/config.json", "dataType": "AGENT_CONFIG", "sourceEtag": "etag-a"},
    {"path": "upload-001/memory.jsonl", "dataType": "AGENT_MEMORY", "sourceEtag": "etag-b"}
  ]
}
```

Production markers should also contain source account/container identity or a trusted alias, immutable Blob version IDs where supported, file lengths and checksums. Derive the operation ID from the original ZIP identity and version, not from a fresh random ID on each retry. Use unique, versioned paths and create-only writes; a duplicate marker must reference the same inputs. Validate the path against allowed storage locations and verify the referenced file version before ingestion. ZIP extraction must prevent path traversal, excessive expansion and unsupported formats.

```mermaid
sequenceDiagram
    participant U as Existing Unzip Function
    participant B as Blob Storage
    participant S as New Blob Trigger starter
    participant D as Durable Client / Task Hub
    participant O as Data Orchestrator
    U->>B: Persist all extracted files
    U->>B: Publish completion marker last
    B-->>S: Marker creation event
    S->>S: Validate marker and claim operation ID
    S->>D: Start or reconcile workflow
    D-->>O: Schedule execution
    O->>B: Activities read version-pinned files
    O->>O: Validate, classify and process
```

A trigger failure may be retried and, depending on Blob Trigger configuration, routed to a poison queue [6]. A successful starter invocation does not guarantee the downstream orchestration succeeds. Monitor both stages. A timer-based reconciliation job should find markers without completed or actively progressing jobs and repair the handoff. This closes the gap between marker publication and workflow start, including a crash after registering a job but before starting it. No broker-level exactly-once guarantee is assumed.

### 4.2 Other management requests

Authorized internal applications can publish command JSON to a separate, restricted prefix or container. Example:

```json
{
  "operationId": "refresh-001",
  "operation": "REFRESH_TTL",
  "dataType": "AGENT_MEMORY",
  "agentId": "agent-001",
  "itemId": "memory-001",
  "expectedEtag": "etag-from-authorized-read"
}
```

The new app listens only to command/ready blobs; processed files, archives and results never trigger ingestion. Resolve the owner, target container, partition key and authorization from trusted server-side configuration. Do not treat a user-supplied owner ID or role claim as proof of authority. For asynchronous callers, persist a result receipt or result Blob keyed by operation ID. If interactive high-frequency CRUD is needed later, add an approved API or messaging interface without changing the Unzip integration.

## 5. Cosmos DB model and retention configuration

| Container | Content | Native TTL |
|---|---|---|
| `agent-config` | Configuration documents | Off |
| `agent-memory` | Memory documents | Off (recommended hard guard) |
| `management-history` | Command jobs, digest records, archive references and results | Optional, subject to approved retention |

The previous architecture proposed `defaultTtl = -1` for memory. That setting enables TTL overrides without a default expiration; a positive per-item `ttl` could still cause premature deletion. Because archival is mandatory, **this report recommends turning native TTL completely off on source containers** (`defaultTtl` absent/null). If the team retains `-1` instead, reject all positive item TTL values, strictly control container configuration and audit for violations. Native TTL may still be used for eligible operational receipts, but not for unarchived business data [1–2].

### 5.1 Agent Config example

```json
{
  "id": "config-001",
  "agentId": "agent-001",
  "ownerId": "owner-001",
  "dataType": "AGENT_CONFIG",
  "data": {"model": "approved-model", "instructions": "Example"}
}
```

### 5.2 Agent Memory example

```json
{
  "id": "memory-001",
  "agentId": "agent-001",
  "ownerId": "owner-001",
  "dataType": "AGENT_MEMORY",
  "data": {"content": "Example memory"},
  "_ts": 1796385600,
  "_etag": "system-generated-version"
}
```

`_ts` and `_etag` are system-generated examples, not fields clients should populate. The real item identity is container + full partition key + item ID. Use non-reusable IDs or an explicit generation identity where IDs may be restored/reused. A partition key of `/agentId` is illustrative; validate logical partition growth, hot partitions and tenant isolation before deployment [7].

### 5.3 Shared retention settings

```json
{
  "businessTtlDays": 30,
  "gracePeriodDays": 3,
  "warningDays": [7, 3, 1],
  "digestTimeZone": "America/Chicago",
  "digestLocalTime": "08:00",
  "archiveBeforeDelete": true
}
```

Store this configuration once per approved retention class in application settings or a controlled configuration store. Do not replicate it across every memory item. If independent durations are required, an optional `businessTtlSeconds` field or retention-class identifier can override the default within approved bounds; this is not the native `ttl` field. Keep the retention policy stable for a lifecycle evaluation and revalidate its effective version before deletion. Retroactive policy changes require explicit governance approval.

No separate lifecycle document, `expiresAt`, `nextActionAt` or ordinary `state` is needed for each item. Operational records are generated only for actual commands, digest jobs or archive work; strict mutation idempotency may require small same-partition receipts, described in Section 10.

## 6. Per-item business TTL and dynamic states

`_ts` is the UTC Unix timestamp (seconds) of the item's last successful modification. Native TTL uses this value as its starting point [1–2]. Here the application uses the same timestamp to compute expiration, without enabling native source deletion.

```text
business_expires_at = _ts + business_ttl_seconds
archive_eligible_at = business_expires_at + grace_seconds
```

```mermaid
flowchart LR
    A[ACTIVE] -->|7 days left| B[EXPIRING_SOON]
    B -->|3 days left| C[WARNING]
    C -->|1 day left| D[CRITICAL]
    D -->|Business expiration| E[GRACE_PERIOD]
    E -->|Grace ends| F[ARCHIVE_PENDING]
    F --> G[Archive and verify]
    G -->|Failure| H[Retain and retry]
    H --> G
    G -->|Verified + notified| I[Conditional delete]
    I --> J[ARCHIVED]
    E -->|Authorized refresh| A
    D -->|Authorized refresh| A
```

| Age since `_ts` (30-day policy) | Computed state | Agent access | Workflow action |
|---|---|---|---|
| 0 to <23 days | ACTIVE | Allowed | None |
| 23 to <27 days | EXPIRING_SOON | Allowed | Digest |
| 27 to <29 days | WARNING | Allowed | Digest |
| 29 to <30 days | CRITICAL | Allowed | Digest / escalate if required |
| 30 to <33 days | GRACE_PERIOD | Blocked | Digest; authorized renewal |
| >=33 days | ARCHIVE_PENDING | Blocked | Schedule mandatory archival |
| Archive verified and gates passed | READY_TO_DELETE | Blocked unless renewed under policy | Delete exact version |
| Source removed | ARCHIVED | No source access | Restore only when authorized |

The last two are archive **job states**, not time-derived item properties. They are tracked in archive job manifests and receipts. `AGENT_CONFIG` is `PERSISTENT` and is excluded from the scheduled memory scan.

```python
DAY = 86400

def calculate_state(item, now_epoch, business_ttl=30 * DAY, grace=3 * DAY):
    if item["dataType"] == "AGENT_CONFIG":
        return "PERSISTENT"
    ttl = item.get("businessTtlSeconds", business_ttl)
    remaining = item["_ts"] + ttl - now_epoch
    if remaining <= -grace:
        return "ARCHIVE_PENDING"
    if remaining <= 0:
        return "GRACE_PERIOD"
    if remaining <= DAY:
        return "CRITICAL"
    if remaining <= 3 * DAY:
        return "WARNING"
    if remaining <= 7 * DAY:
        return "EXPIRING_SOON"
    return "ACTIVE"
```

A normal content update renews the lifetime because `_ts` changes. Reads, digest computation and archive export do not change it. A dedicated refresh operation may patch a small `lastRenewalOperationId` or other approved business field to ensure an actual mutation; the ID is optional audit/idempotency metadata, not a lifecycle policy document. Repeated delivery of the same refresh must not reset the clock again. If reads should renew memory or ordinary edits should not renew it, the `_ts`-only design must change (e.g., an explicit renewal timestamp).

### 6.1 Enforce access at the business deadline

Without native expiration, expired items remain visible to direct Cosmos DB reads. All normal agent reads must use a trusted access layer or equivalent enforced filter, including point reads, cached memory and query paths. For a uniform 30-day policy:

```sql
SELECT * FROM c
WHERE c.agentId = @agentId
  AND c.dataType = "AGENT_MEMORY"
  AND c._ts > @cutoff
```

`@cutoff = now_epoch - 30 * 86400`. Check point-read results before returning them. For variable retention, apply the correct policy or duration per item. Do not grant uncontrolled raw Cosmos DB access to agents if access expiration is mandatory. Authorized management activities can inspect grace/expired data for renewal or archival. Do not silently treat ordinary writes after grace as renewal; require an approved exception or restoration path.

## 7. Durable Functions execution model

| Component | Type | Purpose |
|---|---|---|
| `command_starter` | Blob Trigger + Durable Client | Start validated command workflow |
| `data_management_orchestrator` | Orchestrator | Dispatch write, update, refresh, explicit delete |
| `lifecycle_scheduler` | Timer Trigger + Durable Client | Schedule bounded lifecycle processing |
| `lifecycle_orchestrator` | Orchestrator | Find due items, compute states, coordinate digests and archival |
| `archive_orchestrator` | Sub-orchestrator | Export, verify, notify and conditionally remove source |
| `validate_command`, `write_chunk`, `update_item`, `refresh_item` | Activities | SDK and business logic |
| `query_due_page`, `build_digest`, `send_digest` | Activities | Read metadata and notify owners |
| `export_chunk`, `verify_archive`, `delete_verified_items` | Activities | Archive-first deletion |
| `reconcile_jobs` | Timer / activities | Recover missed starts, partial jobs and uncertain results |

Orchestrators are replayed. External I/O, SDK calls and nondeterministic wall-clock reads belong in activities; use the orchestration context's deterministic clock for workflow timing. Activities may execute more than once; make every side effect retry-safe [3–5,8]. Keep raw memory and large result sets out of persisted Task Hub history: pass references, counts, job IDs and bounded chunk IDs [9].

```mermaid
flowchart TD
    A[Command received] --> B[Validate route, identity and operation]
    B --> C{Operation}
    C -->|WRITE| D[Parse and create bounded chunks]
    C -->|UPDATE| E[Conditional update]
    C -->|REFRESH_TTL| F[Validate memory and conditionally renew]
    C -->|DELETE| G[Mandatory archive sub-orchestrator]
    D --> H[Persist outcome]
    E --> H
    F --> H
    G --> H
```

Create new items with deterministic IDs. Avoid blind upserts that could overwrite a newer memory or unintentionally reset `_ts`. Validate the expected version for updates, refresh and manual deletes. An explicit deletion request follows the archive gate even if the item has not reached its scheduled expiration (subject to legal policy). A scheduled deletion additionally requires that the item is still past grace.

Illustrative Python v2 orchestration structure (not deployment-ready):

```python
import azure.durable_functions as df

app = df.DFApp()

@app.orchestration_trigger(context_name="context")
def data_management_orchestrator(context):
    command = yield context.call_activity("validate_command", context.get_input())
    op = command["operation"]
    if op == "DELETE":
        result = yield context.call_sub_orchestrator("archive_orchestrator", command)
    elif op in ("WRITE", "UPDATE", "REFRESH_TTL"):
        handlers = {"WRITE": "write_chunk", "UPDATE": "update_item", "REFRESH_TTL": "refresh_item"}
        result = yield context.call_activity(handlers[op], command)
    else:
        raise ValueError("Unsupported operation")
    yield context.call_activity("record_command_outcome", {"operationId": command["operationId"], "result": result})
    return result
```

The example assumes `WRITE` has already been partitioned into bounded work. In production, ingestion plans a batch and fans out over chunk references with limits and per-chunk receipts. Configure retries by error class, not unlimited retries for validation or authorization errors.

## 8. Lifecycle scheduling and owner notifications

### 8.1 Query strategy

Use a Timer Trigger in the new app to start short-lived lifecycle orchestrations. Schedule archival eligibility checks independently from daily digest delivery; for example, evaluate archive candidates hourly and send routine digests once a day. A failed digest must not halt unrelated processing, but any required pre-delete notice must still be satisfied before deletion. No 30-day orchestration instance per item is necessary.

For a uniform retention duration, query timestamp ranges using parameters computed once per scan. For example, at the default policy, candidate reminders include memory aged at least 23 days:

```sql
SELECT c.id, c.agentId, c.ownerId, c._ts, c._etag
FROM c
WHERE c.dataType = "AGENT_MEMORY"
  AND c._ts <= @warningCutoff
```

Archive candidates have `_ts <= now_epoch - 33 * 86400`. Use continuation tokens, bounded pages, controlled parallelism and point reads before mutation. Project only metadata for evaluation; fetch full content only for archival. For custom durations, use a finite set of retention classes with corresponding cutoffs or another measured query strategy; the uniform cutoff alone is not sufficient. Retain suitable indexing and inspect actual RU charges and query metrics [10]. An hourly scan is not an exact clock-based transition guarantee; business reads must independently enforce the deadline.

### 8.2 Daily digest design

TTL granularity is per item; notification granularity is per owner. Use one routine email per owner per reporting day, containing counts and agent-level breakdowns. The routine digest includes all currently relevant items; therefore an item may appear on successive days as a reminder, but never causes its own individual email. State labels must be mutually exclusive in a digest to avoid double counting. If a true transition-only policy is required, compare version-bound item/state snapshots in Blob manifests and include only newly transitioned items. No additional per-item lifecycle document is necessary.

```mermaid
flowchart TD
    T[Daily Timer] --> O[Lifecycle Orchestrator]
    O --> Q[Query candidate metadata in pages]
    Q --> S[Calculate mutually exclusive states]
    S --> G[Group by trusted owner]
    G --> A[Owner A digest]
    G --> B[Owner B digest]
    G --> C[Owner N digest]
    A --> D[Claim digest ID and revalidate]
    B --> D
    C --> D
    D --> R[Send through approved email provider]
    R --> H[(Digest status and report reference)]
```

Example routine email (illustrative counts):

**Subject:** Daily Agent Memory Lifecycle Summary — December 4, 2026

| Agent | 3–7 days | 1–3 days | <24 hours | Grace period | Archive pending |
|---|---:|---:|---:|---:|---:|
| Agent A | 300 | 100 | 50 | 20 | 5 |
| Agent B | 150 | 80 | 30 | 20 | 2 |
| Agent C | 50 | 20 | 20 | 10 | 3 |
| **Total** | **500** | **200** | **100** | **50** | **10** |

Please renew memory that is still required. Expired memory is not available to normal agents. Eligible items will be archived and verified before being removed from Cosmos DB. Review the authorized internal report for details.

A digest key is `ownerId + reportingDate + notificationType` (plus tenant/environment if necessary). Store a create-only claim, send status, attempt timestamps, provider receipt and a pointer to a versioned report manifest. Do not store memory content in the email. If detailed tracking is needed, store item identity, ETag, `_ts`, state and policy version in the report manifest rather than a separate Cosmos document for each item.

### 8.3 Notification guarantees and gating

- Routine digest: at most one logical digest per owner per reporting day. Revalidate items before building the message; a concurrent refresh after revalidation can still make an already-sent message stale.
- Required pre-delete notification: include exact source item/version references in an authorized digest or a separate owner-level archive notice. A digest only satisfies this gate if its manifest covers the exact version being deleted and the required notice lead time has elapsed.
- If the gate cannot be satisfied, keep the source. Urgent notices may be grouped and rate-limited, but the required notification must not be suppressed by the routine digest limit.
- Email submission acceptance is not the same as delivery or acknowledgement. Use the organization-approved provider and define which receipt is sufficient. Azure Communication Services can emit delivery reports via Event Grid [11].
- Persist claim/outbox state before sending and use a stable provider idempotency key where supported. If a send succeeds but its receipt is lost, reconcile with the provider; do not blindly resend. Exactly-once physical email delivery is not guaranteed without a compatible provider contract.
- A daily timer cannot strictly guarantee notification before every computed time-based state change. If the business requires advance notification for every threshold, schedule earlier reminders with a sufficient lead-time buffer and monitor delivery; keep computed access expiry independent of email availability.

Store historical job and notification records for the approved audit period. An example 90-day operational TTL is only acceptable if it satisfies retention, replay and audit requirements; longer-term evidence may need protected Blob storage.

## 9. Mandatory data archival and source cleanup

### 9.1 Invariants

1. Archive the current Cosmos DB document, not simply the originally uploaded ZIP. The document may have been changed after ingestion.
2. Archive references must identify the exact container, full partition key, item ID and source ETag. Do not substitute the latest ETag at deletion time for the archived ETag.
3. No source delete until a committed, verified archive exists and required notification, authorization, retention and hold checks pass.
4. Archive failure, missing receipt, stale ETag or uncertain archive integrity must fail closed: retain the source and retry or escalate.
5. Day 33 is eligibility for the workflow, not permission for the database to delete independently.

### 9.2 Archive workflow

```mermaid
flowchart TD
    A[Past grace or approved manual delete] --> B[Validate scope and deletion authorization]
    B --> C[Read current item and capture ETag]
    C --> D[Build immutable chunk and manifest]
    D --> E[Upload Blob without overwrite]
    E --> F[Read back and verify checksum and coverage]
    F --> V{Archive verified?}
    V -->|No| R[Keep source, retry and alert]
    V -->|Yes| N[Record verified archive receipt]
    N --> P[Required owner notification and waiting period]
    P --> Q[Revalidate exact version, policy and holds]
    Q --> G{Still eligible?}
    G -->|No| S[Retain source, mark snapshot superseded]
    G -->|Yes| X[Conditional delete using archived ETag]
    X --> Y{Deletion outcome}
    Y -->|412 conflict| S
    Y -->|Success| Z[Commit result and reconcile archive index]
    Y -->|Timeout or uncertain| J[Reconcile durable receipt and current item]
```

Use batch exports for efficiency, not a blob per item. Fan-out over bounded chunks and fan-in to verify results. A chunk may contain multiple agents only when allowed by the archive access model; prefer tenant/owner/agent boundaries that preserve authorization and retention isolation. Retry only failed chunks. Partial verification must not authorize deletion of unverified members.

```text
archive/agent-memory/2027/01/06/agent-001/job-<stable-id>/
  chunk-0001.jsonl.gz
  chunk-0002.jsonl.gz
  manifest.json
```

Archive format: versioned JSONL with gzip compression; manifest records schema version, archive job ID, source resource identities, full partition keys, item IDs, source `_ts`, source ETags, per-item canonical content hash, chunk checksums, record counts, byte lengths, exact Blob versions or immutable object identifiers, creation time and retention class. Preserve all business fields needed for restoration, including any source schema version. The source ETag is historical evidence, not a value to write into a restored Cosmos item.

### 9.3 Verification and storage protection

Use stable job IDs and create-only Blob writes (`overwrite=False`). If the object exists on retry, verify that it matches the expected immutable content; do not silently overwrite. Verify the actual persisted bytes or equivalent validated integrity evidence, parse the content, compare record identities, counts and hashes against the export plan, and commit the manifest only after all referenced content is durable. A successful upload response alone is not adequate. Blob SDK supports create/overwrite control [12].

Protect verified blobs and manifests against accidental deletion or replacement through least-privilege roles, versioning/soft delete, and approved retention or immutability policies as appropriate [13–14]. Pin the exact version referenced by the deletion gate. Ensure Blob lifecycle rules cannot purge required archive evidence during the retention period or while a delete is pending. If WORM retention applies, confirm that privacy erasure and regulatory requirements permit it. Blob Storage is the destination; its access tier (Hot, Cool, Cold or Archive) is a separate decision.

### 9.4 Concurrent renewal or update during export

```mermaid
sequenceDiagram
    participant A as Archive Activity
    participant C as Cosmos DB
    participant B as Archive Blob
    participant R as Refresh Activity
    A->>C: Read item, ETag V1
    A->>B: Export V1 and verify
    R->>C: Conditional renewal using V1
    C-->>R: Success, ETag V2
    A->>C: Delete If-Match V1
    C-->>A: 412 Precondition Failed
    Note over A,C: Retain renewed V2; re-evaluate or cancel
    Note over B: V1 is a historical snapshot, not completed migration
```

If deletion wins the race instead, a concurrent refresh receives a conflict/not-found outcome and must not recreate the item through an upsert. If the item is already beyond grace, ordinary refresh is disallowed by default. Any exceptional renewal must be authorized and remains subject to ETag checks. The scenario also applies to approved manual deletion or an update after the export read.

### 9.5 SDK cleanup example

```python
from azure.core import MatchConditions
from azure.cosmos.exceptions import CosmosHttpResponseError

def delete_verified_item(container, archive_entry, gate):
    # This gate must be loaded from trusted durable records, not caller input.
    if not (gate.archive_verified and gate.notification_satisfied
            and gate.retention_authorized and not gate.legal_hold):
        return "BLOCKED"
    # Caller must also validate archive identity, eligibility, policy and job version.
    try:
        container.delete_item(
            item=archive_entry["id"],
            partition_key=archive_entry["partitionKey"],
            etag=archive_entry["sourceEtag"],
            match_condition=MatchConditions.IfNotModified,
        )
        return "DELETED"
    except CosmosHttpResponseError as exc:
        if exc.status_code == 412:
            return "STALE_VERSION_REEVALUATE"
        if exc.status_code == 404:
            return "RECONCILIATION_REQUIRED"
        raise
```

This snippet illustrates ETag usage, not the full transactional receipt implementation. SDK support for conditional deletion is documented in [15–16]. In production, use a same-partition atomic deletion receipt where strict outcome attribution is required (Section 10). A missing item alone does not prove that this job deleted it safely. Never retry a delete by fetching a new ETag without archiving and verifying the corresponding new version.

### 9.6 Restoration

Restore only through an authorized workflow. Locate the committed archive manifest, verify the Blob version and checksum, validate the schema and retention policy, and create a new item identity or controlled generation without overwriting existing active data. Cosmos assigns new `_ts` and `_etag`; the restored item's business lifetime begins under the approved restore policy. Record who restored which archive version and why. Test restoration before releasing the architecture to production.

## 10. Concurrency, idempotency and failure recovery

`_ts` determines time-based eligibility. `_etag` protects a particular version from concurrent changes. `operationId` distinguishes a new business request from an Activity retry. They solve different problems. Durable Functions does not serialize all orchestrations automatically [3,8,15].

| Scenario | Required control |
|---|---|
| Create replay | Deterministic ID + create-only semantics + source fingerprint/receipt |
| Update versus update | Expected ETag; reject or explicitly re-evaluate stale changes |
| Refresh replay | Stable operation ID and atomic receipt; avoid second renewal |
| Archive versus update/refresh | Exact archived ETag used in conditional delete |
| Concurrent archive jobs | Deterministic job/version IDs, immutable Blob objects, conditional claims |
| Repeated digest execution | Owner/date/type claim; provider receipt and reconciliation |
| Delete timeout / missing source | Reconcile durable deletion receipt, source identity and archive manifest |
| Archive service unavailable | Retain source; retry with backoff, alert and reconcile |

### 10.1 Idempotency implementation

A separate management-history record is useful for workflow observability, but a check-before-write followed by a receipt in another container is not atomic. A crash between the two may repeat the mutation. For operations requiring strict once-only mutation effects (especially refresh and delete), create a compact operation receipt in the **same business container and logical partition** and commit it together with the conditional mutation via Cosmos DB Transactional Batch [17]. Receipt IDs are derived from the command ID and item identity; distinguish receipt documents with a reserved ID prefix and `docType`. Exclude receipts from all agent reads, lifecycle scans and archive exports. No receipt is created merely because an item exists; they are generated for actual commands. Apply approved cleanup to receipts, retaining them at least as long as the maximum replay horizon. With native TTL off in source containers, their removal is an explicit maintenance operation, not a positive TTL override.

```text
Transactional batch, one logical partition:
  CREATE operation receipt (create-only; unique command ID)
  PATCH or DELETE target item (If-Match expected ETag)
  COMMIT both or neither
```

On replay, read and validate the existing receipt. For archive cleanup, the receipt references the verified immutable archive and the exact ETag; create the receipt and delete the source atomically. For an ingestion chunk, track individual mutation outcomes or use bounded same-partition batches. Cross-partition and cross-container workflows are not ACID transactions. Blob upload and Cosmos deletion are separate service operations; the archive-first sequence and durable evidence implement safe recovery, not distributed transactions.

### 10.2 Governance race conditions

ETag protects the item version, not independently stored legal-hold or policy documents. Where deletion can race with a change in legal hold or an explicit stop-delete instruction, an authoritative hold check must be serialized with deletion. For example, use same-partition guard/hold state and a conditional guard operation in the same deletion batch, or an approved governance coordination mechanism. A separate read of a hold flag followed by deletion is insufficient for a strict hold guarantee. The exact hold design depends on the bank's governance scope and is an implementation gate. No distributed container lock is needed for independent item CRUD under the assumed single-write-region architecture, but cross-item atomicity and multi-region writes require separate evaluation.

### 10.3 Recovery matrix

| Failure point | Recovery |
|---|---|
| Extraction partially completes | No completion marker; re-extract or repair |
| Marker published but workflow never started | Reconciliation finds and starts pending operation |
| Activity succeeds but acknowledgment lost | Read atomic receipt or immutable archive result; do not blindly repeat mutation |
| Blob uploaded but verification fails | Do not delete source; retry verification/export |
| Archive verified but notification unavailable | Keep source and retry notification |
| Conditional delete returns 412 | Mark stale snapshot; re-evaluate latest item |
| Delete succeeds but external job status not updated | Recover from same-partition deletion receipt |
| Long outage past day 33 | Expired data stays in Cosmos; catch up on archive backlog after recovery |

For pre-existing memory containers with active native TTL, disable TTL and verify effective configuration before migration or production ingestion. Items already expired or deleted may need recovery from a separately validated backup. Restrict data-plane delete permissions to the approved deletion path and management-plane changes to trusted infrastructure roles; direct administrator deletion and external retention tools are outside the guarantee unless governed as well.

## 11. Security, scaling and operations

| Area | Recommendation |
|---|---|
| Authentication | Managed identities for both apps; use Entra ID and native Cosmos data-plane RBAC [18] |
| Existing Unzip App | Write only raw/processed/marker locations needed by its workflow; no Cosmos write permission |
| New Durable App | Read immutable inputs; tightly scoped Cosmos and archive permissions; Task Hub access; approved email sending |
| Agent access | Trusted read path with owner/tenant authorization and mandatory time filtering |
| Archive access | Separate roles for export, verification, restore and retention administration where feasible |
| Network | Private endpoints, approved routing/DNS and egress controls as applicable |
| Sensitive information | Keep payloads out of logs, emails and Task Hub; secure diagnostics and evidence |
| Scaling | Bound activity concurrency, page sizes and archive chunks; respect Cosmos RU and 429 backoff |
| Monitoring | Application Insights, structured job correlation and actionable alerts |

Key operational metrics: marker-to-start lag; orchestration success/failure and age; Cosmos RU/429 rate; 412 conflicts; number and age of expired items awaiting archive; archive bytes, verification failures and deletion coverage; digest counts and unknown delivery outcomes; restore success and retention violations. Use separate alerts for failed archiving and overdue pre-delete notifications. Never solve a backlog by enabling unconditional native TTL on business data.

The timestamp-range queries still cost RUs, especially across partitions. Measure real data distribution, index behavior and throughput with representative volumes. The design avoids routine state-write amplification and one-lifecycle-document-per-item overhead, not all operational metadata or query costs.

## 12. Implementation plan and acceptance criteria

| Phase | Deliverable | Acceptance test |
|---|---|---|
| 1 | Completion marker and starter | Existing extraction behaves unchanged; one complete marker starts one logical operation; duplicates and incomplete ZIPs handled |
| 2 | SDK-based data management | Config and memory routed correctly; same command retry does not overwrite or renew again; stale ETags rejected |
| 3 | Expiration and reads | Correct 7/3/1-day and 30/33-day boundaries; read filtering works even when scheduler is offline |
| 4 | Email digest | Multiple items and agents for same owner generate one routine digest per day; send failures recover safely |
| 5 | Mandatory archival | Verified exact version is archived before deletion; corrupt or missing Blob blocks cleanup |
| 6 | Recovery and restore | Archive outage past day 33 retains source; update/refresh during archive cancels stale delete; lost delete acknowledgment reconciled |
| 7 | Governance and scale | Hold races fail closed; retention/access controls approved; RU and throughput measured; restore tested |

Suggested project structure:

```text
existing-unzip-app/
  existing_extraction_code.py
  completion_marker.py             # only if not already supported
cosmos-durable-app/
  function_app.py
  starters/                        # command_blob, timer, reconciliation
  orchestrators/                   # data_management, lifecycle, archive, restore
  activities/                      # SDK CRUD, state queries, export, verify, email, delete
  services/                        # cosmos, blob, retention, notifications, receipts
  models/                          # command, archive manifest, operation result
  tests/                           # unit, integration, concurrency, failure injection
  host.json
  requirements.txt
infrastructure/                    # approved IaC and RBAC configuration
```

## 13. Open decisions and limitations

- Confirm that the existing Unzip Function already persists extracted files and has a reliable completion marker. Otherwise add one final Blob write; no refactor of extraction is assumed.
- Approve default TTL (30 days), grace (3 days), warning thresholds (7/3/1 days), optional per-item business TTL overrides, and whether regular edits renew memory. `_ts` is last-modified time, not last-read or original creation time.
- Confirm archive-first applies to explicitly requested Config and Memory deletes; privacy erasure, legal holds and approved retention schedules can require different handling.
- Choose owner registry, reporting time zone, digest schedule, pre-delete lead time, and whether provider acceptance, delivery or owner acknowledgement is required. Daily digest is not strict pre-transition delivery.
- Approve Blob archive retention, access tier, version protection and hold coordination. Define maximum acceptable archival backlog and escalation process; day 33 is not a guaranteed deletion time.
- Validate partition key, single-write-region assumption, network/identity design, activity limits and recovery windows using production-like data. Exact infrastructure settings and all sample code are untested design examples.
- Native TTL is disabled on source data as a deliberate safety decision. An optional alternative is `defaultTtl = -1` with strict enforcement against positive per-item TTL; it provides no advantage for the recommended conditional-delete flow.

**Final recommendation:** Keep the existing Unzip Function substantially unchanged; centralize management in the new Durable Function App; calculate independent Memory lifetimes from `_ts`; send owner-level digests; and use a verified, version-bound Blob archive as the prerequisite for ETag-conditional Cosmos DB deletion. No separate per-item lifecycle document, Service Bus queue or container-wide distributed lock is necessary for the baseline.

## 14. Microsoft official documentation

The following references support Azure platform behavior. Timing thresholds, notification policy, completion-marker protocol and archive-first controls are proposed application design decisions, not built-in Azure guarantees.

1. [Configure and manage time to live in Azure Cosmos DB](https://learn.microsoft.com/en-us/azure/cosmos-db/how-to-time-to-live)
2. [Time to live (TTL) in Cosmos DB](https://learn.microsoft.com/en-us/cosmos-db/time-to-live)
3. [Durable Task programming model: orchestrators, activities and entities](https://learn.microsoft.com/en-us/azure/azure-functions/durable/durable-functions-types-features-overview)
4. [Durable Functions triggers and bindings](https://learn.microsoft.com/en-us/azure/azure-functions/durable-functions/durable-functions-bindings)
5. [Durable orchestrator code constraints](https://learn.microsoft.com/en-us/azure/azure-functions/durable/durable-functions-code-constraints)
6. [Azure Blob Storage trigger for Azure Functions](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-storage-blob-trigger)
7. [Partitioning and horizontal scaling in Azure Cosmos DB](https://learn.microsoft.com/en-us/azure/cosmos-db/partitioning)
8. [Durable orchestrations overview](https://learn.microsoft.com/en-us/azure/azure-functions/durable/durable-functions-orchestrations)
9. [Data persistence and serialization in Durable Functions](https://learn.microsoft.com/en-us/azure/azure-functions/durable-functions/durable-functions-serialization-and-persistence)
10. [Cosmos DB indexing policies](https://learn.microsoft.com/en-us/cosmos-db/indexing-policies)
11. [Azure Communication Services email events](https://learn.microsoft.com/en-us/azure/event-grid/communication-services-email-events)
12. [Upload a blob with Python](https://learn.microsoft.com/en-us/azure/storage/blobs/storage-blob-upload-python)
13. [Blob versioning in Azure Storage](https://learn.microsoft.com/en-us/azure/storage/blobs/versioning-overview)
14. [Version-level immutable Blob policies](https://learn.microsoft.com/en-us/azure/storage/blobs/immutable-version-level-worm-policies)
15. [Database transactions and optimistic concurrency control](https://learn.microsoft.com/en-us/azure/cosmos-db/database-transactions-optimistic-concurrency)
16. [Python Cosmos DB ContainerProxy API](https://learn.microsoft.com/en-us/python/api/azure-cosmos/azure.cosmos.container.containerproxy?view=azure-python)
17. [Transactional batch operations](https://learn.microsoft.com/en-us/azure/cosmos-db/transactional-batch)
18. [Connect using role-based access control and Microsoft Entra ID](https://learn.microsoft.com/en-us/azure/cosmos-db/how-to-connect-role-based-access-control)
