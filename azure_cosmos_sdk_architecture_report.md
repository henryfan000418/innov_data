# Azure Cosmos DB — SDK-Based Ingestion and Lifecycle Management

**Technical Architecture Design Report**  
**Revision:** 2.0 — SDK-based redesign  
**Status:** Proposed architecture for engineering review  
**Date:** December 3, 2026

## 1. Executive summary

This report proposes two event-driven architectures for extending an existing Azure Functions ZIP ingestion pipeline to Azure Cosmos DB for NoSQL. Both designs use the **Azure Cosmos DB Python SDK (`azure-cosmos`)** for business data writes and lifecycle metadata operations, rather than Cosmos DB output bindings. The existing Azure AI Search capability is retained.

- **Option A — Direct SDK ingestion:** The existing Unzip Function extracts, transforms, and inserts data directly into Cosmos DB. After a successful, unique ingestion, the same Function refreshes the target container's logical TTL. A second Function App performs administrative CRUD, lifecycle monitoring, notifications, archival and restoration.
- **Option B — Service Bus–driven SDK ingestion:** The Unzip Function extracts and stages files in Blob Storage and publishes a reference to Service Bus. The Cosmos Service Bus Function retrieves, transforms, inserts and refreshes TTL, and owns all business data writes and lifecycle operations.

Both options use one lifecycle policy document per managed container, an event-driven command interface, advance notifications, a configurable grace period, verified archival to Azure Blob Storage, and controlled source cleanup. No application HTTP trigger is required.

**Decision:** Option A is attractive if preserving the existing ingestion flow and minimizing messaging latency are priorities. Option B is preferable when centralizing database write ownership and lifecycle governance is more important. Both support automatic upload-driven TTL refresh without a separate refresh command. Option A requires stronger cross-application coordination; using the same SDK library does not itself solve distributed concurrency.

### 1.1 Scope and requirements

| Requirement | Design response |
|---|---|
| Extend existing ZIP upload pipeline | Retain Blob-triggered Unzip Function |
| Use Azure SDK for ingestion | `azure-cosmos`, with explicit item operations |
| Administrative create, update and delete | Service Bus command handler in Function App 2 |
| Refresh one container independently | Conditional update of its lifecycle policy |
| Refresh automatically after upload | Only after successful, unique ingestion into the target container |
| Notify before lifecycle changes | Durable pre-transition event, delivery receipt, configured waiting/approval gate |
| Archive if TTL expires without renewal | Freeze writes, export current generation, verify, notify, delete source |
| Handle concurrent uploads and CRUD | Item ETags, idempotency, write admission, generation fencing |
| Prevent stale cleanup after refresh | Policy version, generation and transition ID checks |
| Restore archived files and records | Authorized restore into a new generation |
| No HTTP-triggered application API | Blob, Service Bus, Timer and Cosmos DB change feed triggers |

### 1.2 Design assumptions

Cosmos DB for NoSQL, Python Azure Functions v2 programming model, a single Cosmos write region, managed identities, a trusted dataset-to-container mapping, and a unified lifecycle per dataset/container. One upload can target multiple containers; each receives an independent job and TTL refresh only after that target's ingestion succeeds. The baseline assumes one active generation per container. Suggested timing values (30-day TTL, reminders at 7/3/1 days, 3-day grace period) are configurable examples, not approved retention requirements. Existing partition keys, data volume, deployment plan, original file storage requirements and AI Search indexing implementation have not been inspected.

## 2. Architecture A — Direct Cosmos DB SDK ingestion

### 2.1 System architecture

```mermaid
flowchart TD
    U[ZIP upload] --> UP[(Upload Blob container)]
    OP[Authorized command producer] --> Q[Session-enabled Service Bus command queue]
    subgraph A1[Function App 1 - Unzip and direct ingestion]
        BT[Blob trigger] --> UZ[Validate and extract ZIP]
        UZ --> MAP[Resolve container and transform data]
        MAP --> AD1[Register write job and validate policy]
        AD1 --> SDK1[Cosmos SDK ingestion]
        SDK1 --> FIN[Finalize successful ingestion and renew TTL]
    end
    UP --> BT
    UZ --> RAW[(Staged or original files)]
    FIN --> SI[AI Search integration]
    SI --> AS[Azure AI Search]
    subgraph A2[Function App 2 - Cosmos management]
        ST[Service Bus queue trigger] --> DIS[Command dispatcher]
        DIS --> CRUD[Administrative CRUD and manual TTL refresh]
        DIS --> LM[Lifecycle transition manager]
        DIS --> RH[Restore handler]
        TT[Timer trigger]
        CF[Cosmos DB change feed trigger]
        NW[Notification subscription trigger]
        LM --> AR[Archive and verify worker]
        LM --> CL[Verified cleanup worker]
    end
    Q --> ST
    TT -->|Schedule or recover work| Q
    subgraph LIB[Shared versioned SDK library in both apps]
        WC[Write admission, job receipts and fencing]
        OC[Conditional item writes and retries]
        WC --> OC
    end
    SDK1 --> WC
    CRUD --> WC
    RH --> WC
    LM --> WC
    subgraph DB[Azure Cosmos DB]
        DATA[(Business containers A, B, C)]
        CTRL[(Lifecycle control: policy, outbox, job receipts)]
        JOB[(Archive jobs and checkpoints)]
        LEASE[(Change feed leases)]
    end
    OC --> DATA
    WC <--> CTRL
    AD1 <--> CTRL
    FIN --> CTRL
    TT -->|Scan due policies| CTRL
    LM <--> CTRL
    LM <--> JOB
    CTRL --> CF
    CF --> LEASE
    CF --> TOPIC[Service Bus notification topic]
    TOPIC --> NW
    NW --> OWNER[Email, Teams or internal notification system]
    NW -->|Delivery receipt| Q
    DATA -->|Read fenced generation| AR
    RAW --> AR
    AR --> ARCH[(Archive Blob container)]
    ARCH --> AR
    AR --> JOB
    CL -->|ETag conditional delete| DATA
    ARCH --> RH
    Q -.-> DLQ[Dead-letter queue]
    LM -->|Visibility and cleanup events| SI
```

The shared SDK library is a package deployed with both apps, not a new network service. The arrows into Cosmos DB are direct SDK calls; the diagram does not imply a distributed transaction across containers. Notification and archive workers run inside Function App 2. Azure Monitor/Application Insights collect telemetry from all components.

### 2.2 Ingestion workflow and automatic TTL refresh

```mermaid
sequenceDiagram
    participant B as Upload Blob
    participant U as Unzip Function
    participant P as Lifecycle Control
    participant D as Business Container
    participant M as Management Function
    B->>U: ZIP event with immutable source version
    U->>U: Validate, extract, route and transform
    U->>P: Atomically register write job if admission is open
    P-->>U: Generation, job ID and admission token
    loop Bounded batches
        U->>D: SDK fenced create or conditional patch
        D-->>U: Write results and RU charge
        U->>P: Record progress
    end
    U->>P: Atomic finalization: receipt, TTL renewal, outbox
    P-->>U: New policy version and expiration
    M->>P: Recheck expiration before archive transition
    Note over M,P: Stale expiry commands are rejected
```

The Unzip Function resolves the target container from validated metadata or a manifest. It must not trust arbitrary container names supplied by uploaders. The ingestion ID derives from immutable source identity (storage account, blob path, version ID or ETag, target container). Register once, create or merge records according to the approved source-version policy, and persist partial progress. A retry of the same upload must not renew TTL twice. Renew the policy only once the configured target ingestion completion criterion is met. Indexing status is tracked separately; whether successful AI Search indexing is also a prerequisite for TTL renewal is a business decision.

### 2.3 Ownership and advantages

| Function App 1 | Function App 2 |
|---|---|
| Blob trigger, extraction, mapping | Service Bus CRUD command trigger |
| Direct SDK create/controlled merge | SDK create, patch, delete and restore |
| Register and finalize ingestion jobs | Expiry monitoring and transition control |
| Automatic TTL renewal after success | Manual TTL renewal and policy changes |
| Preserve existing AI Search integration | Notification, archive, verification and cleanup |

This option avoids a Service Bus hop for data ingestion. It does not remove the need for Service Bus management commands or notification events. Both apps need scoped Cosmos write permissions and must enforce the same write protocol. Existing writes that bypass that protocol must be migrated before lifecycle automation is enabled.

### 2.4 Cross-app write coordination

A read of an ACTIVE policy followed by a separate item insert is vulnerable to a time-of-check/time-of-use race. ETags on the policy alone do not protect writes to other containers [3,4]. The proposed strict implementation combines a control-level admission barrier and data-partition-level fences.

```mermaid
flowchart TD
    U[Unzip SDK writer] --> A[Atomic write job admission]
    M[Management SDK writer] --> A
    A --> OPEN{Admission open and generation valid?}
    OPEN -->|No| REJ[Reject or defer]
    OPEN -->|Yes| JOB[Durable admitted job]
    JOB --> F[Read local partition fence]
    F --> TX[Transactional batch: conditional fence touch and item operation]
    TX --> DONE[Checkpoint or finalize job]
    L[Lifecycle manager] --> N[Pre-archive notification gate]
    N --> CLOSE[Close admission atomically]
    CLOSE --> DRAIN[Drain or reconcile admitted jobs]
    DRAIN --> DEC{TTL renewed by admitted job?}
    DEC -->|Yes| REOPEN[Cancel stale transition and reopen if authorized]
    DEC -->|No| FC[Close every registered generation fence]
    FC --> CHECK{All fences closed and jobs resolved?}
    CHECK -->|No| PAUSE[Pause, reconcile and alert]
    CHECK -->|Yes| EXPORT[Export frozen generation]
```

**Strict fencing implementation:**

1. Use a finite, deterministic and provisioned set of logical write partitions per dataset generation (for example a partition key value `g17:b03` where the number of buckets is sized to the workload). Create a fence item in each bucket before publishing the generation as ACTIVE. Existing arbitrary partition-key layouts may instead require a durable partition registry and a race-safe registration protocol; this is a migration/design decision.
2. Atomically register jobs under the same lifecycle-control partition as the policy. Closing admission is an ETag-protected transaction against that same policy. Admitted jobs use an immutable generation and job identity. Never infer that a job finished solely from an expired heartbeat.
3. Every business mutation uses a same-partition transactional batch containing a conditional fence update and the data mutation. The fence must be open for the job generation and its ETag must match. Closing a fence updates that same item. A stale writer cannot commit a mutation after its fence has been closed. A fence is a real database item, not merely a token in memory.
4. Stop new admissions and drain existing bounded jobs. Before the archive fence is committed, re-evaluate policy expiration because an already-admitted successful ingestion may have extended TTL under the approved completion rule. If renewed, cancel the proposed archival. Otherwise close all generation fences and reconcile outstanding operations; only export once all fences are confirmed closed. If closure fails, keep the dataset blocked and retry. Do not automatically reopen a partially closed fence set.
5. A crashed job is resolved by checking deterministic operation receipts and data writes. Ambiguous operations block the final archive decision until reconciled or formally aborted with appropriate data handling. Do not reset an active-job counter or release a lock as a substitute for fencing.

Fencing updates create contention within a partition and consume RU. Benchmark bucket count, hot partitions and transaction size. A container-wide Blob lease may be an operational coordination aid but does not make a Cosmos mutation conditional on that lease. A strict freeze requires a database-side enforcement mechanism. The same principle applies to Option B when session locks are lost.

## 3. Architecture B — Service Bus–driven Cosmos DB SDK ingestion

### 3.1 System architecture

```mermaid
flowchart TD
    U[ZIP upload] --> UP[(Upload Blob container)]
    subgraph A1[Function App 1 - Unzip service]
        BT[Blob trigger] --> UZ[Validate and extract ZIP]
        UZ --> STG[Persist immutable extracted files and manifest]
        STG --> PUB[Publish ingestion command]
    end
    UP --> BT
    STG --> PB[(Processed Blob container)]
    PUB -->|Claim check: Blob version and target| Q[Session-enabled Service Bus command queue]
    OP[Authorized command producer] --> Q
    subgraph SB[Independent sessions in one command queue]
        SA[Session: dataset A]
        SB2[Session: dataset B]
        SC[Session: dataset C]
    end
    Q --> SA
    Q --> SB2
    Q --> SC
    subgraph A2[Function App 2 - Cosmos Service Bus management]
        ST[Service Bus queue trigger] --> DIS[Command dispatcher and validation]
        DIS --> IH[Ingestion handler]
        DIS --> CRUD[Administrative CRUD handler]
        DIS --> TL[Manual TTL refresh handler]
        DIS --> LM[Lifecycle transition manager]
        DIS --> RH[Restore handler]
        IH --> SDK[Shared Cosmos SDK service]
        CRUD --> SDK
        RH --> SDK
        SDK --> WC[Write admission, ETag and generation fencing]
        IH --> FIN[Finalize ingestion and renew TTL]
        TT[Timer trigger]
        CF[Cosmos DB change feed trigger]
        NW[Notification subscription trigger]
        LM --> AR[Archive and verify worker]
        LM --> CL[Verified cleanup worker]
        FIN --> SI[AI Search integration]
    end
    SA --> ST
    SB2 --> ST
    SC --> ST
    PB -->|Retrieve immutable payload| IH
    SI --> AS[Azure AI Search]
    subgraph DB[Azure Cosmos DB]
        DATA[(Business containers A, B, C)]
        CTRL[(Lifecycle control: policy, outbox, job receipts)]
        JOB[(Archive jobs and checkpoints)]
        LEASE[(Change feed leases)]
    end
    WC --> DATA
    WC <--> CTRL
    FIN --> CTRL
    TL --> CTRL
    LM <--> CTRL
    LM <--> JOB
    TT -->|Scan due policies| CTRL
    TT -->|Schedule or recover work| Q
    CTRL --> CF
    CF --> LEASE
    CF --> TOPIC[Service Bus notification topic]
    TOPIC --> NW
    NW --> OWNER[Email, Teams or internal notification system]
    NW -->|Delivery receipt| Q
    DATA -->|Read fenced generation| AR
    PB --> AR
    AR --> ARCH[(Archive Blob container)]
    ARCH --> AR
    AR --> JOB
    CL -->|ETag conditional delete| DATA
    ARCH --> RH
    LM -->|Visibility and cleanup events| SI
    Q -.-> DLQ[Dead-letter queue]
```

Function App 1 does not need access to business Cosmos DB or its policies. The command producer supplies a trusted dataset mapping and a target generation or a previously issued ingestion/admission identifier. A new dataset is initialized by an authorized management operation; an old message must never silently bind to the newest generation. If the extractor cannot know generation, use an immutable upload registration/cutoff recorded by the management service and validate it on first admission. This avoids requiring the extractor to read Cosmos DB.

### 3.2 Claim Check and command processing

Store the extracted files and an immutable manifest in Blob Storage before publishing the command. Service Bus carries references rather than large datasets [8]. Use deterministic message IDs and immutable blob version or ETag plus content hash. For large files, split into bounded units, persist a durable parent job, and send child commands with stable IDs. A single container's parent TTL is renewed once at successful completion, not once per chunk. The staging retention period must exceed the maximum supported replay window; the timer/reconciler detects staged manifests not yet associated with an accepted job. The queue is not the permanent source of record for pending work.

```mermaid
sequenceDiagram
    participant U as Unzip Function
    participant B as Processed Blob
    participant Q as Service Bus
    participant C as Cosmos SB Function
    participant D as Business Container
    participant P as Lifecycle Control
    U->>B: Persist files and immutable manifest
    U->>Q: Send BULK_INSERT with blob reference
    Q->>C: Receive session message
    C->>P: Validate generation and admit job
    C->>B: Retrieve and verify payload
    loop Bounded ingestion batches
        C->>D: SDK fenced writes
        C->>P: Persist checkpoints
    end
    C->>P: Finalize receipt and renew policy once
    C-->>Q: Complete message after durable result
```

### 3.3 Session-based concurrency

Set `SessionId` to a stable canonical dataset identity (account/database/container, or a unique registry key). Use a session-enabled Standard or Premium queue. Process a single message at a time within each session, and allow different sessions to run in parallel [6,7]. Keep the same session identity for ingestion, administrative mutations, TTL renewal, expiration and cleanup. A lifecycle command must not block a session while waiting for a human, notification receipt or a long archive operation; persist pending state and return, allowing the next command to run. Long jobs issue resumable bounded commands. Timer and notification workers publish commands rather than directly modifying business data.

```mermaid
flowchart LR
    P[Upload and management producers] --> Q[Command queue]
    Q --> A1[A: insert] --> A2[A: update] --> A3[A: TTL renew]
    Q --> B1[B: insert] --> B2[B: archive gate] --> B3[B: archive batch]
    Q --> C1[C: update] --> C2[C: delete] --> C3[C: TTL renew]
    A3 --> W[Cosmos SDK worker pool]
    B3 --> W
    C3 --> W
    W --> D[(Cosmos DB)]
```

This represents normal ordered processing, not exactly-once delivery or strict ordering after DLQ replay. Session locks can be lost; the worker must stop on lock loss where observable, and use operation receipts, item ETags, generation checks and enforceable fences for stale-writer safety. An expired session lock alone cannot stop an already-issued SDK call. Use the same strict fence implementation described in Option A for a guaranteed immutable archival boundary. Option B reduces the number of independent writers but does not remove the Cosmos transaction boundary.

## 4. Common SDK data access design

Use `azure-functions`, `azure-cosmos`, `azure-identity`, `azure-storage-blob` and `azure-servicebus`. Pin compatible tested versions in the deployment lockfile. AI Search can use the existing integration or `azure-search-documents` where appropriate. Cosmos SDK operations are explicit; the Cosmos change feed trigger is still a trigger binding and is compatible with this architecture [1,2,12].

```text
shared_cosmos/
  client.py              # process-scoped clients and authentication
  routing.py             # trusted dataset mapping
  ingestion.py           # deterministic create and controlled merge
  crud.py                # conditional patch and delete
  lifecycle.py           # policy reads and state transitions
  fencing.py             # admission and partition fence batches
  idempotency.py         # durable operation receipts
  archival.py            # export, manifest, verification and cleanup
  telemetry.py           # RU, operation IDs and structured logging
unzip_app/
  function_app.py
  ingestion_handler.py   # Option A only
  claim_check.py         # Option B only
cosmos_management_app/
  function_app.py
  command_dispatcher.py
  lifecycle_scheduler.py
  outbox_relay.py
  notification_worker.py
  archive_worker.py
```

### 4.1 Authentication and client reuse

```python
import os
from azure.cosmos import CosmosClient
from azure.identity import DefaultAzureCredential

credential = DefaultAzureCredential()
client = CosmosClient(os.environ['COSMOS_ENDPOINT'], credential=credential)
database = client.get_database_client(os.environ['COSMOS_DATABASE'])
control = database.get_container_client('lifecycle-control')
```

Use one client per worker process and separate managed identities per app. Production may explicitly use `ManagedIdentityCredential` to constrain the credential chain. Provision containers with IaC, not implicitly on each upload. Use an async SDK client for an async handler if needed; cap concurrent requests and reuse clients [1,2].

| SDK method | Intended use |
|---|---|
| `create_item` | Insert-only operations, stable item IDs |
| `read_item` | Point read by item ID and partition key |
| `patch_item` | Conditional field update, TTL policy update |
| `replace_item` | Intentional full replacement with expected ETag |
| `delete_item` | Conditional cleanup of verified source version |
| `query_items` | Policy scans and paginated export |
| `execute_item_batch` | Same-container, same-partition atomic operations |

Do not use unconditional `upsert_item` for ingestion by default: a replay can overwrite a newer manual update or resurrect deleted records. Use create plus duplicate/hash checks; allow merge only with explicit source version and field ownership. Cosmos items are limited to 2 MB; large binaries normally remain in Blob with references, or use an approved chunking/reassembly format when all file bytes must be in Cosmos [5].

### 4.2 Example conditional data update

```python
from azure.core import MatchConditions

# Illustrative item-level operation only. Production handlers must also
# enforce the same-partition fence transaction described in section 2.4.
result = container.patch_item(
    item=item_id,
    partition_key=partition_key,
    patch_operations=[
        {'op': 'set', 'path': '/data/status', 'value': 'inactive'},
        {'op': 'incr', 'path': '/version', 'value': 1},
    ],
    etag=expected_etag,
    match_condition=MatchConditions.IfNotModified,
)
```

Return/record conflict for stale user edits; do not automatically reapply a stale user mutation with a new ETag. System maintenance may re-read and retry only after revalidating the intended state [3].

## 5. Container Lifecycle Policy and upload-driven Logical TTL

### 5.1 Why use a policy document?

Cosmos DB native TTL is based on each item's last modification timestamp, so a new upload does not reset existing records' expiration. Native expiration also does not wait for an external archive verification. The SDK exposes database operations, not a container-wide expiration clock [9]. The application-level policy therefore stores a shared logical deadline, status, notification requirements and archive rules. Disable native TTL on managed business containers and on critical control documents. Optional native TTL for expendable receipts is allowed only after the replay, audit and retention requirements are met.

| Day | Native TTL (30 days) | Logical TTL (30 days) |
|---|---|---|
| 0 | Original items expire on day 30 | Container expires on day 30 |
| 20, successful upload | New items expire on day 50; original items still expire on day 30 | Entire container expires on day 50 |
| 30 | Original items become expired | All active-generation data remains active |
| 50 | New items expire, unless modified | Logical access expires; controlled lifecycle begins |

### 5.2 Physical model

```mermaid
flowchart TD
    DB[Cosmos database] --> A[(Dataset A)]
    DB --> B[(Dataset B)]
    DB --> C[(Dataset C)]
    DB --> CT[(Lifecycle-control container)]
    DB --> J[(Archive jobs and checkpoints)]
    DB --> LE[(Change feed leases)]
    CT --> P1[Partition A: policy, admission jobs, receipts, outbox]
    CT --> P2[Partition B: policy, admission jobs, receipts, outbox]
    CT --> P3[Partition C: policy, admission jobs, receipts, outbox]
    P1 -.-> A
    P2 -.-> B
    P3 -.-> C
```

Use `/datasetKey` for `lifecycle-control`, with canonical identity unique across account/database/container. Co-locate the policy, admission job, completion receipt and outbox event under the same logical partition for transactional finalization. Large per-item checkpoints may live in separate job partitions; do not claim atomicity with those records. Monitor control partition size and throughput and retain receipts according to approved replay and retention horizons.

```json
{
  "id": "policy",
  "type": "container-policy",
  "datasetKey": "appdb:dataset-a",
  "databaseId": "appdb",
  "containerId": "dataset-a",
  "generation": 1,
  "policyVersion": 5,
  "status": "ACTIVE",
  "ttlSeconds": 2592000,
  "lastSuccessfulIngestionAt": "2026-12-03T20:00:00Z",
  "lastRefreshedAt": "2026-12-03T20:00:00Z",
  "expiresAt": "2027-01-02T20:00:00Z",
  "maxRetentionAt": null,
  "legalHold": false,
  "refreshPolicy": {
    "onSuccessfulUpload": true,
    "onManualInsert": false,
    "onUpdate": false,
    "allowManualRefresh": true
  },
  "writeControl": {
    "acceptNewWrites": true,
    "fenceEpoch": 12
  },
  "notificationPolicy": {
    "reminderDays": [7, 3, 1],
    "gracePeriodSeconds": 259200,
    "requirePreArchiveReceipt": true,
    "requirePreDeleteReceipt": true,
    "requireHumanApproval": false,
    "failureAction": "PAUSE_AND_ESCALATE"
  },
  "archivePolicy": {
    "destinationContainer": "archived-datasets",
    "format": "jsonl.gz",
    "initialAccessTier": "Cool",
    "deleteSourceAfterVerification": true
  },
  "pendingTransition": null,
  "archiveMetadata": null
}
```

`policyVersion` changes when lifecycle decisions change; `generation` changes only when a new dataset incarnation is initialized. `_etag` is the database-managed concurrency version for the individual control item. Do not substitute a user-visible business version for `_etag`.

### 5.3 TTL renewal algorithm

1. Resolve the target dataset and verify the upload/job has not previously finalized.
2. Verify the expected generation, permitted lifecycle state, successful ingestion outcome and configured retention limits.
3. Use a trusted successful-completion timestamp, captured once and reused on retry. Set `candidate = completedAt + ttlSeconds`. For a renewal-only operation use `max(currentExpiresAt, candidate)` to prevent an older job from shortening the deadline. Reject or cap any extension beyond the approved maximum retention date according to governance rules.
4. Atomically commit the policy update, finalization receipt and immutable notification outbox event in the same control partition. If the policy ETag changed, re-read, validate and retry or reject. Never blindly overwrite a pending archive state.
5. Recalculate reminder deadlines and invalidate obsolete transitions by policy version. `generation` does not change on renewal. A replay returns the recorded outcome rather than calculating a new deadline.

The baseline renews the **whole container** after a successful new upload. A failed or duplicate ingestion does not renew. A manual refresh is a separate command. Normal item updates do not extend TTL. The control operation is O(1) with respect to number of business items; initial ingestion, actual archival and physical cleanup are not.

```python
# Simplified illustration of conditional policy update, not the production
# finalization transaction. Production must combine receipt and outbox writes
# with the policy mutation and enforce the admission/retention rules above.
from datetime import datetime, timedelta, timezone
from azure.core import MatchConditions

p = control.read_item(item='policy', partition_key=dataset_key)
completed_at = datetime.now(timezone.utc)  # persist once in the real job
old_expiry = datetime.fromisoformat(p['expiresAt'])
new_expiry = max(old_expiry, completed_at + timedelta(seconds=p['ttlSeconds']))
control.patch_item(
    item='policy', partition_key=dataset_key,
    patch_operations=[
        {'op': 'set', 'path': '/expiresAt', 'value': new_expiry.isoformat()},
        {'op': 'set', 'path': '/lastRefreshedAt', 'value': completed_at.isoformat()},
        {'op': 'incr', 'path': '/policyVersion', 'value': 1},
    ], etag=p['_etag'], match_condition=MatchConditions.IfNotModified,
)
```

For a real implementation, use `execute_item_batch` with a conditional policy replacement/patch, completion receipt creation and outbox creation in the same partition; see the SDK batch contract [4]. Do not use this illustrative patch as a standalone production handler.

## 6. Event-driven management and command contract

| Trigger (Function App) | Responsibility |
|---|---|
| Blob trigger (App 1) | Process a new immutable ZIP version; reject invalid or unsafe archives |
| Service Bus queue trigger (App 2) | Dispatch authorized commands, process bounded batches, record results |
| Timer trigger (App 2) | Query due policies, schedule reminders and lifecycle commands, recover incomplete jobs |
| Cosmos DB change feed trigger (App 2) | Relay committed outbox events to the relevant Service Bus destination |
| Service Bus topic subscription trigger (App 2) | Deliver notifications; publish durable receipts or failure outcomes |

The trigger bindings initiate execution; all explicit business and policy database operations use the SDK. A separate HTTP endpoint is not needed. The producer can be an internal application, scheduled process or other authorized Azure service. Administrative reads can use a policy-enforcing internal SDK service or a request/reply message with a correlation ID; no unrestricted direct business-container reads should be exposed.

### 6.1 Commands

| Command | Purpose | Key validation |
|---|---|---|
| `INITIALIZE_DATASET` | Initialize policy and fences | Authorization, new generation |
| `BULK_INSERT` | Ingest staged file (B) | Immutable source, generation, parent job |
| `INSERT` | Create item | Stable ID, admission, generation |
| `UPDATE` | Change item fields | Expected item ETag, allowed fields |
| `DELETE` | Administrative item deletion | Expected ETag, retention rules, tombstone |
| `REFRESH_TTL` | Renew target container | Policy version, state, retention limits |
| `SET_TTL` | Modify configured duration | Governance, impact review, policy version |
| `PLAN_TRANSITION` | Schedule expiration, archive or deletion | Deadline, policy version, generation |
| `NOTIFICATION_RECEIPT` | Record outcome | Event ID, transition ID, policy version |
| `ARCHIVE_BATCH` | Export bounded batch | Frozen generation, archive job ID |
| `VERIFY_ARCHIVE` | Validate committed artifact | Manifest, source inventory and checksums |
| `CLEANUP_BATCH` | Remove verified data | Notification gate, governance, archived ETags |
| `RESTORE` | Rebuild archived dataset | Authorization, archive integrity, new generation |

Example Option B ingestion command:

```json
{
  "schemaVersion": 1,
  "operationId": "ingest-042:dataset-a:part-001",
  "operation": "BULK_INSERT",
  "datasetKey": "appdb:dataset-a",
  "expectedGeneration": 1,
  "correlationId": "ingest-042",
  "payload": {
    "parentJobId": "ingest-042:dataset-a",
    "blobContainer": "processed",
    "blobPath": "ingest-042/customers.jsonl",
    "blobVersionId": "immutable-source-version",
    "sha256": "expected-content-hash",
    "chunkId": "part-001"
  }
}
```

Use Service Bus `MessageId = operationId` and `SessionId = canonical dataset identity` (a bounded-length stable hash if needed). Broker duplicate detection is an optional extra guard within its configured window; it does not replace durable operation receipts. Never put customer data, access tokens or unrestricted SAS URLs in the message. Use identity-based authorization for referenced files. For an administrative item mutation include the item ID, complete partition key and expected item ETag. Record the requesting principal and authorization context from trusted producer infrastructure, not an unverified message field.

Example Python trigger (dispatcher is application code):

```python
import json
import azure.functions as func

app = func.FunctionApp()

@app.service_bus_queue_trigger(
    arg_name='message',
    queue_name='cosmos-management-commands',
    connection='ServiceBusConnection',
    is_sessions_enabled=True,
)
def command_worker(message: func.ServiceBusMessage):
    command = json.loads(message.get_body().decode('utf-8'))
    dispatch_with_durable_receipt(command)

@app.timer_trigger(
    schedule='0 */5 * * * *', arg_name='timer',
    run_on_startup=False, use_monitor=True,
)
def lifecycle_scheduler(timer: func.TimerRequest):
    schedule_due_work_and_reconcile()
```

This is a wiring example, not a deployable implementation; dispatcher and scheduler must be implemented. For permanent business rejections, record a terminal result and complete the message; for invalid or repeatedly failing messages use a supported dead-letter or poison-message process. Configure the Python trigger's settlement and retry capabilities against the deployed extension version [7,12,13].

## 7. Lifecycle transitions and advance notification

### 7.1 State machine

```mermaid
flowchart TD
    A[ACTIVE] -->|Reminder deadline| R[Notify upcoming expiration]
    R --> A
    A -->|TTL deadline| EP[EXPIRATION_PENDING]
    EP -->|Expiration notice condition met| G[GRACE_PERIOD]
    G -->|Authorized renewal| A
    G -->|Grace deadline| AP[ARCHIVE_PENDING]
    AP --> N[Pre-archive notification and wait gate]
    N -->|Failure| HOLD[Pause destructive work and escalate]
    HOLD --> N
    N -->|Receipt and waiting condition met| F[Close admission, drain and fence]
    F -->|Valid renewal wins before fencing| A
    F -->|No renewal and all fences closed| AR[ARCHIVING]
    AR --> V{Archive verified?}
    V -->|No| RETRY[Retry and alert; keep source]
    RETRY --> AR
    V -->|Yes| AV[ARCHIVE_VERIFIED]
    AV --> DP[DELETE_PENDING]
    DP --> DN[Pre-delete notification and governance gate]
    DN -->|Not satisfied| DP
    DN -->|Satisfied| DE[DELETING]
    DE -->|Reconcile source cleanup| AD[ARCHIVED]
    AD --> CN[Completion notification]
    AD --> RP[RESTORE_PENDING]
    RP -->|Authorization and advance notice| RS[RESTORING]
    RS -->|Verified new generation| A
```

Pending states are internal coordination intents; do not interpret them as permission to begin the irreversible transition. Normal access stops at `expiresAt` even if the scheduler or notification is late. The grace period permits authorized renewal but does not automatically permit normal data reads/writes. The baseline permits renewal until archive fencing begins, subject to the approved deadline; any already-admitted ingestion that crosses expiration follows a bounded completion rule, with no new ordinary admissions after logical expiration. Explicitly choose whether pending-archive refresh remains allowed; if allowed it must cancel the matching transition atomically before fencing starts. After fencing begins, ordinary renewal is rejected and restoration becomes the recovery path. Reopening after a partially completed fence closure requires a separately governed recovery procedure.

### 7.2 Notification schedule and transition gates

| Time / event (illustrative) | Notification or action |
|---|---|
| Day 23 of 30-day TTL | First expiration warning (7 days remaining) |
| Day 27 | Second warning (3 days remaining) |
| Day 29 | Final warning (1 day remaining) |
| Day 30 | Logical expiration; notify before external status transition, start grace workflow |
| Day 33 | Grace ends; send pre-archive notice and enforce receipt/wait gate |
| Archive verified | Send pre-delete notice; enforce receipt/wait and retention gate |
| Cleanup complete | Send completion notification and controlled archive reference |
| Authorized restore | Notify before restoration and again after completion |

Each pre-transition notification specifies proposed action, effective deadline, owner, dataset identifier, renewal/approval instructions, and correlation ID. Do not include sensitive business data. A delivery receipt must mean a defined observable outcome: provider acceptance is not proof of mailbox delivery or human reading. Where human awareness is mandatory, require explicit acknowledgment or approval. Configure a minimum notice period for destructive transitions if required; sending a notification immediately before an action is not equivalent to giving the owner time to act.

Renewal that changes an expiration or reactivates an expired dataset should also follow the organization's pre-change notification/approval rules if required. Routine successful-upload renewals can be pre-authorized by policy with an optional planned-renewal notice and a durable completion event. Administrative item deletes should follow separate deletion authorization rules; the pre-cleanup notification described here is for lifecycle-driven source deletion.

### 7.3 Reliable notification delivery

```mermaid
sequenceDiagram
    participant L as Lifecycle manager
    participant C as Lifecycle control partition
    participant F as Change feed relay
    participant S as Notification topic
    participant N as Notification worker
    participant Q as Management queue
    L->>C: Atomic pending transition and immutable outbox event
    C-->>F: Committed outbox change
    F->>S: Publish event with stable event ID
    S->>N: Deliver notification event
    N->>C: Check matching version and transition
    N->>N: Send notification and persist provider outcome
    N->>Q: Publish delivery receipt
    Q->>L: Resume transition command
    L->>C: Validate receipt, waiting period, version and governance
    Note over L,C: Execute only if all gates pass
```

A policy transition intent and its outbox event are committed together using a Cosmos transactional batch. The change feed relay publishes immutable events and records relay progress. Implement periodic reconciliation of unsent events because trigger failures, checkpoint behavior and ambiguous publishes require recovery; do not assume exactly-once delivery from the change feed. Notification workers deduplicate by event ID and provider idempotency key where available. A provider success followed by a crash can still produce duplicate delivery if the provider has no idempotency facility. Monitor and document this limitation [10,11,12].

```json
{
  "id": "event:dataset-a:g1:v5:archive-planned:transition-09",
  "type": "notification-outbox",
  "datasetKey": "appdb:dataset-a",
  "eventType": "ARCHIVE_PLANNED",
  "generation": 1,
  "policyVersion": 5,
  "transitionId": "transition-09",
  "scheduledTransitionAt": "2027-01-05T20:00:00Z",
  "deliveryCondition": "PROVIDER_ACCEPTED"
}
```

Old event versions and receipts cannot authorize a new transition. If a notification is sent just as a refresh supersedes it, issue a correction/renewal notice; suppress stale events when detectable but do not claim external delivery and Cosmos policy updates are atomic. On mandatory notification failure, pause archive or cleanup and escalate. Expired data remains unavailable to ordinary readers. A compliance-mandated deadline may require a specifically approved escalation/override procedure; indefinite blocking cannot override legal deletion obligations.

## 8. Archival, verification, cleanup and restoration

### 8.1 Archive workflow

```mermaid
flowchart LR
    A[Verified notice gate and closed fences] --> E[Export current generation]
    E --> B[(Blob archive: immutable parts)]
    B --> V[Verify inventory and checksums]
    V --> M[Commit verified manifest]
    M --> N[Pre-delete notification gate]
    N --> D[Conditional Cosmos source cleanup]
    D --> R[Reconcile remaining source items]
    R --> C[ARCHIVED and completion event]
```

Export the current state of the Cosmos dataset, not merely the original ZIP. User CRUD operations may have changed data since initial ingestion. Include original or referenced file bytes where required by the recovery contract. Store archive parts with deterministic names and conditionally create them; verify any existing object against its expected hash and version before accepting it [14]. Use JSONL.GZ by default to preserve nested records and allow streaming. Parquet is an alternative for analytical consumers, subject to schema fidelity and restore tests.

```text
archived-datasets/
  appdb/dataset-a/generation-000001/archive-job-009/
    manifest.json
    policy.json
    data/part-000001.jsonl.gz
    data/part-000002.jsonl.gz
    files/original-file.pdf
```

The committed manifest must contain dataset identity, generation, job ID, source item count, item IDs and complete partition keys, source ETags (inline or referenced inventory), file counts, SHA-256 checksums, immutable Blob versions, export format/schema, and verification time. Inventory should independently reconcile against the fenced source, not merely count the exported output. Verify referenced file bytes and durable availability; compare content hashes and record counts; test deserialization. Do not count fence or internal receipt items as business records. Tombstones may need separate handling to preserve replay protection without retaining unnecessary payloads.

After successful verification, obtain pre-delete notification receipt and apply the retention/legal-hold gate. Delete only exact archived item versions using the full partition key and ETag. If any item version changed, do not delete it; stop and reconcile or re-export and verify the changed version under a valid freeze. Source deletion is resumable: a 404 after an ambiguous delete is accepted only after the archive and exact target identity have been validated. Mark ARCHIVED only after all intended records and required file references have been reconciled. Keep the policy and generation history. Physical business-container deletion is not part of the baseline; it would need a separate ARM operation, permission boundary and approval.

### 8.2 Archive tiers and storage lifecycle

Start with Cool Blob storage as a proposed default where archive reads or restores need to remain online. Cold and Archive tiers are options subject to account support, retention duration, access charges and recovery objectives. The Archive access tier is offline and requires rehydration before reads. Logical archival into a Blob container does not require choosing the Archive access tier [15]. Use Blob lifecycle rules for later tier transitions and policy-approved deletion, independent of Cosmos logical TTL. Ensure versioning/immutability settings do not conflict with required destruction and legal hold.

### 8.3 Restore workflow

Restore is an authorized event-driven job, not an ordinary TTL refresh. Verify the manifest and required file availability; allocate a new generation, provision its fences, ingest through a restricted restore path, rebuild AI Search if applicable, reconcile the result, and atomically activate the new policy with a new expiration deadline. Do not expose partially restored data. Use generation-scoped storage IDs and partition keys so old cleanup commands cannot affect restored data. Preserve archive copies according to their own retention policy.

## 9. Concurrency, idempotency and failure handling

| Scenario | Required behavior |
|---|---|
| Two ZIP uploads target the same item | Deterministic identity, insert-only by default, controlled source-version merge |
| Two administrative updates | Expected ETag; stale edit returns a conflict, not blind retry |
| Upload vs manual update (A) | Same partition fence protocol and item ETags; explicit field ownership |
| Upload vs expiry | Revalidate policy and admitted jobs; no archive until writes are fenced |
| TTL renewal vs planned archive | Conditional policy update; stale version/transition rejected |
| Notification receipt after renewal | Receipt cannot authorize a superseded transition |
| Session lock loss (B) | No assumption of exclusivity after loss; durable receipts and database fences |
| Function crash after SDK write | Reconcile deterministic item/operation receipt before retry |
| Delete vs replayed import | Tombstone or replay ledger; generation-scoped identity |
| Archive upload fails | Preserve Cosmos source; retry bounded parts |
| Verification fails | No source deletion; investigate and re-export |
| Partial cleanup | Retain verified archive; resume conditional deletion |
| Old cleanup vs restore | Reject mismatched generation and job; never retarget old IDs |
| AI Search sync fails | Fail closed for expired generation; reconcile index updates or deletes |

Use same-partition business operation receipts where atomicity is required (especially non-idempotent increments or changes). A control-plane completion receipt alone cannot prove a separate business write happened exactly once. For each item mutation, co-locate a receipt and the business item/fence in the same logical partition where feasible. Keep bounded retry backoff with jitter; respect SDK/server throttling guidance. Retry 429 or transient 408/503 according to a bounded policy; treat 412 as a concurrency conflict and 409 as a create conflict requiring identity reconciliation. Do not blindly retry authorization or schema failures. A durable reconciler reclaims stalled jobs and republishes unprocessed work with stable IDs. Service Bus dead-letter replay requires explicit generation, source and policy revalidation [3,4,6,7,13,16].

Cosmos and Blob do not participate in one shared ACID transaction. Use checkpointed workflows with explicit recovery actions, not distributed rollback assumptions [17]. For example, a partial ingestion may leave committed items: resume to completion, or quarantine/compensate according to the approved business rule; an all-or-nothing ZIP visibility requirement needs staging plus an activation pointer and is not provided by normal item-by-item ingestion.

## 10. Read access, AI Search and security

- **Read access:** Logical TTL is enforced by application logic. Before serving data, validate current policy status, expiration and active generation. Do not grant unrestricted business data reads to consumers that can bypass this gate. Define behavior for requests already in flight at expiry; if strict cutoff is required, revalidate before response and use an appropriately consistent policy read. Cached ACTIVE policies must not outlive the allowed staleness or expiration. If policy cannot be checked, fail closed.
- **AI Search:** Option A preserves its existing integration in App 1; Option B assigns indexing to App 2 so App 1 remains extraction-only. Track indexing separately with durable jobs or outbox events, tag indexed documents with dataset/generation, and enforce current lifecycle status at search access. Index deletion is asynchronous and cannot by itself guarantee immediate access revocation. Reconcile index cleanup and restore. Do not allow direct search access that bypasses policy.
- **Identity:** Separate managed identities, least-privilege Cosmos data-plane RBAC, scoped Blob access, Service Bus send/receive roles, private networking and authorized notification channels. Use trusted infrastructure for authorization of management commands. Keep credentials out of messages and logs [18].
- **ZIP safety:** Validate archive size, decompressed-size budget, file count, names and paths; reject path traversal, archive bombs and unsupported content. Scan for malware when required. Route only to approved containers.
- **Retention:** Apply data classification, maximum/minimum retention, legal holds, audit retention and authorized disposition across Cosmos, original/staged files, archive versions, AI Search and backups. A legal hold is not automatically a reason to permit normal read access or extend TTL. Resolve regulatory requirements with the data owner and compliance team.

| Permission | Option A App 1 | Option B App 1 | App 2 (both) |
|---|---|---|---|
| Upload Blob read | Yes | Yes | As needed |
| Processed Blob write | As needed | Yes | As needed |
| Business Cosmos create | Yes, scoped | No | Yes, scoped |
| Business Cosmos patch/delete | Only approved ingestion merge; no lifecycle delete | No | Yes, scoped |
| Lifecycle policy mutation | Admission and successful-ingestion renewal | No | Yes |
| Service Bus send | As needed for integration/outbox workflow | Yes | Yes |
| Service Bus receive | No | No | Yes |
| Archive Blob access | No by default | No | Read/write as needed |

Provision infrastructure and permissions separately using IaC. SDK data access does not require giving both apps administrative ARM rights. Pre-provision the change feed lease container and appropriate permissions. Host storage permissions are separate from business data permissions [12,18].

## 11. Capacity, operations and cost considerations

Use bounded batches, checkpointed export, reusable SDK clients, and bounded per-worker concurrency. Initial POC configuration: 8 concurrent sessions per Function instance, prefetch 0, 5-minute lock renewal window, timer scan every 5 minutes. These are examples, not capacity guarantees. Configure lock duration, function execution limits and batch size together; split tasks to finish comfortably inside the permitted window. The current extension/hosting plan should be verified before deployment [7,13].

Track RU consumption separately for ingestion, business mutations, policy refresh, fence transactions and archive reads/deletes. If 1 million items share one lifecycle, the renewal writes one policy plus a fixed number of receipts/outbox records instead of touching 1 million items; cost is not necessarily one RU or one total write. A shared control partition or fence item can be hot, and a single container session can constrain throughput. Tune partition count and session strategy with real data. If splitting a container across sessions for performance, retain an enforceable container-wide archive barrier and do not assume per-container FIFO across sessions.

| Operational metric | Why it matters |
|---|---|
| Ingestion duration and success rate | Upload processing and TTL renewal correctness |
| RU charge, 429 rate and partition skew | Capacity and hot-key detection |
| Session backlog, age and DLQ count | Delayed commands and failure visibility |
| ETag conflicts and fence rejections | Concurrency contention and stale writer detection |
| Active jobs and oldest unresolved admission | Archive blocking and crash recovery |
| Notification age and receipt failure | Pre-transition compliance gate |
| Expired-but-unarchived dataset age | Storage accumulation and retention risk |
| Archive verification failures and pending cleanup | Data loss prevention |
| AI Search reconciliation lag | Stale search visibility risk |

Use Application Insights and Azure Monitor with operation ID, dataset key, generation, policy version, transition ID and archive job ID. Do not log sensitive payloads. Define alert thresholds and service-level objectives with owners; no price or performance benchmark is asserted without region, hosting plan, workload and measured RU data.

## 12. Architecture comparison and recommendation

| Dimension | Option A: direct SDK | Option B: Service Bus SDK |
|---|---|---|
| Unzip responsibility | Extract, transform, insert, renew TTL | Extract, stage, publish |
| Business DB writer apps | 2 | 1 logical owner, multiple instances possible |
| Automatic renewal location | App 1 | App 2 |
| Separate renewal command on upload | No | No |
| Renewal complexity | O(1) in item count | O(1) in item count |
| Ingestion scheduling latency | No queue hop for database ingestion | Additional queue/staging hop |
| Existing code modification | Potentially lower | Potentially higher |
| Concurrency control | Shared cross-app admission and fences | Session ordering plus admission and fences |
| Hot container throughput | Direct parallel batches subject to RU/fence contention | Session serialization may limit throughput |
| Failure isolation | Ingestion and lifecycle separate, but shared coordination | Extraction and database processing decoupled |
| Access management | Two scoped writing identities | Centralized business write identity |
| Operational risks | Stale direct writer, distributed job reconciliation | Queue delay, replay and session lock loss |
| Pre-change notification and archival | Same policy and workflow | Same policy and workflow |
| HTTP application triggers | None | None |

**Recommended decision framework:** If upload-triggered refresh and existing direct SDK ingestion are the dominant requirements, Option A offers a practical extension, provided the strict write protocol can be applied to every existing mutation and the partition model permits enforceable fences. If the existing data layout cannot safely support this coordination, do not enable destructive lifecycle automation until a suitable design is validated. Option B is a cleaner ownership boundary for a new implementation or long-term operating model, but it still needs explicit fence and recovery controls when strict archival safety is required. Do not select Option A solely because renewal follows upload: Option B can do exactly the same renewal as part of its ingestion completion.

## 13. Delivery plan and acceptance tests

1. **Foundation:** confirm partitioning, source identity, retention rules and read access; provision both Function Apps, Service Bus, control storage and managed identities; implement the shared SDK and explicit CRUD semantics.
2. **Ingestion and renewal POC:** implement both paths against the same fixtures; test stable IDs, duplicate uploads, partial batches, target-specific renewal and manual conflict handling.
3. **Lifecycle controls:** implement admission/fence transactions, versioned state machine, outbox and notification gates, timer and recovery workers. Use non-destructive dry runs before enabling archive cleanup.
4. **Archival and restore:** implement immutable manifest, export verification, conditional deletion and generation-isolated restoration. Prove AI Search access enforcement.
5. **Production readiness:** benchmark RU and session throughput, test crashes and lock loss, confirm compliance/RBAC, deploy through IaC and controlled rollout with monitoring.

| Acceptance test | Pass condition |
|---|---|
| Successful ZIP for A only | A's expiration advances; B unchanged; no old business item rewritten for TTL |
| Duplicate event / replay | No duplicate item or TTL extension |
| Failed/partial upload | No successful-ingestion renewal; recoverable job state |
| Same-item concurrent update | No silent lost update |
| Upload in flight when expiry is detected | Archive waits for reconciliation; valid renewal cancels stale transition |
| Old writer after fence closed | Business transaction rejected by database |
| Session lock lost mid-operation | Retry reconciles, no duplicate effect or late write beyond closed fence |
| Archive notice not delivered | No archive starts; alert and persistent pending state |
| Old notice receipt arrives after refresh | No obsolete transition authorized |
| Archive hash/count mismatch | No source deletion |
| Crash after archive upload or partial cleanup | Resume safely from verified manifest/checkpoint |
| Restore plus old cleanup replay | Restored generation unaffected |
| Expired policy with delayed timer | Ordinary Cosmos/AI Search access denied |
| Legal hold or retention conflict | Prohibited destructive action blocked and escalated |

## 14. Open decisions and limitations

- Confirm whether a successful upload should renew all existing records in the target container or only a newly imported dataset. This report assumes container-wide renewal.
- Confirm whether source files must be physically stored in Cosmos DB, or whether documents may reference immutable Blob files; determine original-file archival obligations.
- Confirm existing partition keys, whether migration to provisioned generation/bucket partitions is feasible, and the actual fence transaction implementation. Strict fencing is a proposed design, not a tested guarantee for the existing deployment.
- Define the allowed completion window for already-admitted uploads at expiry; determine whether to allow refresh during grace and archive-pending states.
- Define notification delivery evidence, minimum advance-notice interval, approval requirements, owner resolution and escalation for mandatory deletion deadlines.
- Decide whether AI Search indexing success is part of ingestion completion, and validate all downstream read paths.
- Validate hosting plan, SDK versions, RU capacity, storage tier, recovery objectives, archive retention and multi-region requirements.

No source code, infrastructure configuration, actual file schema, workload statistics or existing Azure resources were inspected. All code snippets are illustrative and have not been executed against Azure. The report describes the proposed system; it is not a deployed or certified production solution. The single-write-region baseline is intentional; multi-region writes need a separate consistency and conflict-resolution design.

## 15. References — Microsoft Learn

1. [Azure Cosmos DB Python SDK overview](https://learn.microsoft.com/en-us/python/api/overview/azure/cosmos-readme?view=azure-python) — client operations, authentication and batch API.
2. [Serverless database computing with Azure Functions](https://learn.microsoft.com/en-us/azure/cosmos-db/serverless-computing-database) and [Python ContainerProxy API](https://learn.microsoft.com/en-us/python/api/azure-cosmos/azure.cosmos.containerproxy) — SDK integration and conditional operations.
3. [Database transactions and optimistic concurrency control](https://learn.microsoft.com/en-us/azure/cosmos-db/database-transactions-optimistic-concurrency) — ETags, transaction scope and write region considerations.
4. [Transactional batch operations](https://learn.microsoft.com/en-us/azure/cosmos-db/transactional-batch) and [Partitioning and horizontal scaling](https://learn.microsoft.com/en-us/azure/cosmos-db/partitioning) — same logical partition transaction boundary.
5. [Service quotas and default limits](https://learn.microsoft.com/en-us/azure/cosmos-db/concepts-limits) — item size and partition limits.
6. [Service Bus message sessions](https://learn.microsoft.com/en-us/azure/service-bus-messaging/message-sessions) — ordered session processing and locks.
7. [Service Bus bindings for Azure Functions](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-service-bus) and [Service Bus trigger](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-service-bus-trigger) — trigger and host settings.
8. [Claim Check pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/claim-check) — separate message payload storage.
9. [Cosmos DB time to live](https://learn.microsoft.com/en-us/cosmos-db/time-to-live) and [Configure TTL](https://learn.microsoft.com/en-us/azure/cosmos-db/how-to-time-to-live) — native item TTL semantics.
10. [Transactional Outbox with Cosmos DB](https://learn.microsoft.com/en-us/azure/architecture/databases/guide/transactional-out-box-cosmos) — durable event publishing.
11. [Change feed with Azure Functions](https://learn.microsoft.com/en-us/azure/cosmos-db/change-feed-functions) and [Troubleshoot the change feed trigger](https://learn.microsoft.com/en-us/azure/cosmos-db/troubleshoot-changefeed-functions) — change feed behavior and failure handling.
12. [Functions triggers and bindings](https://learn.microsoft.com/en-us/azure/azure-functions/functions-triggers-bindings), [Cosmos DB trigger](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-cosmosdb-v2-trigger), and [Timer trigger](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-timer) — non-HTTP execution and trigger configuration.
13. [Service Bus message transfers, locks and settlement](https://learn.microsoft.com/en-us/azure/service-bus-messaging/message-transfers-locks-settlement) and [Functions concurrency](https://learn.microsoft.com/en-us/azure/azure-functions/functions-concurrency) — lock loss, delivery and instance concurrency.
14. [Manage concurrency in Blob Storage](https://learn.microsoft.com/en-us/azure/storage/blobs/concurrency-manage) — ETag and conditional writes.
15. [Blob access tiers](https://learn.microsoft.com/en-us/azure/storage/blobs/access-tiers-overview) — online and offline storage tier characteristics.
16. [Azure Functions error handling and retry guidance](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-error-pages) and [Prevent Service Bus message loss and duplicate processing](https://learn.microsoft.com/en-us/azure/service-bus-messaging/service-bus-message-loss-and-duplicates) — retry and duplicate processing considerations.
17. [Compensating Transaction pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/compensating-transaction) — cross-service recovery workflows.
18. [Cosmos DB data plane security reference](https://learn.microsoft.com/en-us/azure/cosmos-db/reference-data-plane-security) — granular data-plane roles and permissions.

The references substantiate Azure platform capabilities. The proposed lifecycle policy schema, fencing protocol, notification gates and architecture choices are application-specific engineering recommendations rather than native Azure features.
