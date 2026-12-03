# Azure Cosmos DB — Event-Driven Data Ingestion & Lifecycle Management

**Technical Design Document (TDD)**  
**Version:** 1.0 — Proposed Architecture  
**Date:** 2026-12-02  
**Status:** Design proposal / pending POC validation  
**Scope:** Azure Functions, Cosmos DB for NoSQL, Service Bus, Blob Storage, Azure AI Search, logical TTL, notifications, archival and concurrency control

> 本文整合此前所有设计讨论，以最终采用的方案为准。正文使用中文，架构图、接口、Schema 和代码使用英文，便于 Architecture Review、Confluence 和工程实施。文中的时间、容量、通知渠道等为可配置示例，不代表已经批准的生产配置。

## Contents

1. [Background and requirements](#1-background-and-requirements)
2. [Architecture decisions](#2-architecture-decisions)
3. [System architecture](#3-system-architecture)
4. [Function App 1 — ingestion](#4-function-app-1--ingestion)
5. [Function App 2 — lifecycle management](#5-function-app-2--lifecycle-management)
6. [Data model and policy schema](#6-data-model-and-policy-schema)
7. [Logical TTL and lifecycle state machine](#7-logical-ttl-and-lifecycle-state-machine)
8. [Notification architecture](#8-notification-architecture)
9. [Concurrency and idempotency](#9-concurrency-and-idempotency)
10. [Archive, verification and cleanup](#10-archive-verification-and-cleanup)
11. [Restore workflow](#11-restore-workflow)
12. [Read access and AI Search](#12-read-access-and-ai-search)
13. [Implementation examples](#13-implementation-examples)
14. [Reliability, performance and cost](#14-reliability-performance-and-cost)
15. [Security and governance](#15-security-and-governance)
16. [Deployment and validation](#16-deployment-and-validation)
17. [Open decisions and limitations](#17-open-decisions-and-limitations)
18. [References](#18-references)

---

## 1. Background and requirements

### 1.1 Current architecture

现有 Azure Function App 使用 Blob Trigger 检测上传的 ZIP 文件，执行解压、文件处理以及 Azure AI Search 相关资源创建或 ingestion。现有 AI Search 逻辑应保留，并扩展 Cosmos DB 数据摄入。无需重新构建完整 ingestion pipeline。

```mermaid
flowchart LR
    U[ZIP Upload] --> B[Azure Blob Storage]
    B --> F[Existing Unzip Function]
    F --> S[Azure AI Search]
```

### 1.2 Functional requirements

| ID | Requirement | Proposed implementation |
|---|---|---|
| FR-01 | ZIP upload and unzip | Existing Blob Trigger |
| FR-02 | Insert data into Cosmos DB | Publish insert commands; centralized writer |
| FR-03 | Create, update, delete and bulk operations | Service Bus commands, no HTTP endpoint |
| FR-04 | Independent TTL for each Cosmos DB container | Container Policy Document |
| FR-05 | Refresh TTL without modifying every item | Logical TTL, one policy update |
| FR-06 | Detect approaching expiry | Timer Trigger |
| FR-07 | Notify owners before lifecycle transitions | Transactional Outbox + Notification Topic |
| FR-08 | Allow authorized TTL renewal | ACTIVE / eligible GRACE_PERIOD |
| FR-09 | Archive expired datasets if not refreshed | Export to dedicated Blob container |
| FR-10 | Verify archive before deleting source | Manifest, checksum, record reconciliation |
| FR-11 | Restore archived datasets if authorized | Explicit restore command, new generation |
| FR-12 | Prevent lost updates and stale operations | Sessions, ETag, version, generation, receipts |
| FR-13 | Preserve data access restrictions after expiry | Policy-aware readers and AI Search lifecycle integration |
| FR-14 | Recover failed or interrupted jobs | Checkpoints, retries, DLQ, reconciliation |
| FR-15 | Audit lifecycle changes and retention decisions | Operation receipts and restricted audit logs |

### 1.3 Non-functional requirements

- Event-driven and asynchronous; no inbound HTTP Trigger is required.
- Independent Function App deployment and scaling; least-privilege Managed Identity.
- At-least-once message handling with idempotent business effects, not an exactly-once delivery claim.
- Per-container lifecycle isolation; support concurrent work for different datasets.
- Fail closed on invalid policy, unknown generation or missing archive verification.
- No unverified physical deletion; enforce legal hold, approved retention and deletion deadlines.
- Observable, recoverable processing with bounded retries and auditable outcomes.

## 2. Architecture decisions

| Decision | Selected design | Rationale / trade-off |
|---|---|---|
| ADR-01 | Two Function Apps | Separate ZIP ingestion and data/lifecycle management |
| ADR-02 | No HTTP Trigger | Service Bus commands provide asynchronous control |
| ADR-03 | Single logical Cosmos writer | App 1 produces commands; App 2 executes business mutations |
| ADR-04 | Session-enabled command queue | Serialize operations by dataset under normal lock ownership |
| ADR-05 | Logical TTL | Container-wide extension without N item writes |
| ADR-06 | Native TTL off for business data | Avoid auto-deleting source before archive verification |
| ADR-07 | Notification before transition | Provide notice and opportunity to renew; gate destructive operations |
| ADR-08 | Transactional Outbox | Atomically persist transition intent and notification event |
| ADR-09 | Blob archive first, then source delete | Preserve latest dataset state and recoverability |
| ADR-10 | Generation-based isolation | Prevent stale commands from affecting restored/new data |
| ADR-11 | Conditional writes + durable receipts | Protect against lock loss, redelivery and lost updates |
| ADR-12 | Saga + checkpoint | Cross-service operations are not one ACID transaction |

### 2.1 Native TTL versus logical TTL

Cosmos DB native TTL uses the item last-modification timestamp `_ts`. Container `defaultTtl` defines a default duration, while item `ttl` can override it when TTL is enabled. `null` / absent disables TTL; `-1` enables TTL with no default expiry. Changing the default duration does not reset `_ts`; updating items does. [R1]

| Dimension | Native TTL | Logical TTL (selected) |
|---|---|---|
| Scope | Individual item | Entire logical dataset/container |
| Refresh | Touch each live item, O(N) | Update one policy document, O(1) |
| Ordinary CRUD | Can reset TTL clock | Does not automatically extend deadline |
| Expired read behavior | Native exclusion | Application must enforce policy |
| Automatic deletion | Cosmos DB | Explicit controlled cleanup |
| Pre-delete archival | Not guaranteed by TTL | Required by lifecycle workflow |
| Notification/grace | Extra orchestration | Policy-driven workflow |

Example: a container with one million items requires about one million item mutations to reset every native TTL clock, versus one policy mutation (plus constant-size receipt/outbox writes) for logical TTL. Actual physical archive and cleanup remain O(N).

Native TTL may still be appropriate for disposable operational records, such as expired receipts, subject to replay windows, audit and retention requirements. It must remain disabled for business records that require verified archival. Changing native container configuration under Entra ID typically requires an appropriate ARM management-plane role; this is not needed for ordinary logical TTL refresh.

### 2.2 Trigger alternatives

| Trigger | Role | Decision |
|---|---|---|
| Blob Trigger | Upload ZIP and process files | Selected, App 1 |
| Service Bus Queue Trigger | CRUD, TTL and lifecycle commands | Selected, App 2 |
| Timer Trigger | Check deadlines and repair stuck jobs | Selected, App 2 |
| Cosmos DB Trigger | Change Feed relay of outbox events | Selected, App 2 |
| Service Bus Topic Subscription Trigger | Notification delivery | Selected, App 2 |
| Storage Queue Trigger | Simpler asynchronous queue | Alternative; no equivalent native sessions |
| Blob command JSON trigger | File-based management instructions | Alternative; requires custom ordering/deduplication |
| Cosmos DB command Change Feed | Immutable command documents | Alternative; needs explicit retry/order handling |
| Event Grid Trigger | Resource events / optional rehydration completion | Optional |
| Event Hub Trigger | High-volume streaming ingestion | Out of scope |
| HTTP Trigger | Synchronous REST API | Not selected |

Service Bus Topic and Queue triggers are variants of the same Service Bus trigger type: four distinct trigger types across two apps, with five core trigger functions (plus optional workers). [R2–R6]

## 3. System architecture

### 3.1 High-level architecture

```mermaid
flowchart TD
    UP[ZIP Upload] --> BL[(Blob uploads)]
    AP[Internal Applications / Operators] --> MQ
    subgraph APP1["Function App 1 — Data Ingestion"]
        BT[Blob Trigger] --> UN[Unzip and Validate]
        UN --> DT[Transform and Stage]
    end
    BL --> BT
    DT --> PS[(Blob processed)]
    DT --> AI[Existing Azure AI Search Workflow]
    DT -->|Insert / Import Command| MQ
    subgraph SB["Azure Service Bus"]
        MQ[Session-enabled Management Queue]
        S1[Dataset A Session]
        S2[Dataset B Session]
        S3[Dataset C Session]
        MQ --> S1 & S2 & S3
        NT[Lifecycle Notification Topic]
        NS[Notification Subscription]
        NT --> NS
        DLQ[Dead Letter Queues]
    end
    subgraph APP2["Function App 2 — Data Lifecycle Management"]
        ST[Service Bus Queue Trigger] --> CV[Dispatcher and Policy Validation]
        CV --> CRUD[CRUD / Bulk Handler]
        CV --> TTL[Logical TTL Handler]
        CV --> LC[Lifecycle Transition Handler]
        CV --> AR[Archive / Verify / Cleanup / Restore]
        TT[Timer Trigger]
        CF[Cosmos DB Change Feed Trigger]
        NW[Service Bus Topic Trigger]
    end
    S1 & S2 & S3 --> ST
    NS --> NW
    subgraph DB["Cosmos DB for NoSQL"]
        LCDB[(Lifecycle Control: Policies + Outbox + Receipts)]
        JOB[(Operation Jobs)]
        DATA[(Business Data Containers A / B / C)]
        AUD[(Audit Logs)]
        LEASE[(Change Feed Leases)]
    end
    CRUD --> DATA
    TTL --> LCDB
    LC --> LCDB
    CV <--> LCDB
    CV <--> JOB
    CV --> AUD
    TT -->|Scan deadlines and stuck jobs| LCDB
    TT -->|Schedule commands| MQ
    LCDB -->|Immutable outbox documents| CF
    CF <--> LEASE
    CF --> NT
    NW --> NP[Approved Email / Teams / Notification Provider]
    NW -->|Delivery / acceptance receipt| MQ
    AR <--> DATA
    AR <--> JOB
    AR <--> AB[(Dedicated Archive Blob Container)]
    AR -->|Disable or reconcile indexed generation| AI
    MQ -.-> DLQ
    NS -.-> DLQ
    READER[Policy-aware Read Client] --> LCDB
    READER --> DATA
    READER --> AI
    MON[Application Insights / Azure Monitor] -.-> APP1
    MON -.-> APP2
    classDef fn fill:#0078D4,color:#fff,stroke:#005A9E
    classDef db fill:#E0F2FE,color:#0C4A6E,stroke:#0284C7
    classDef bus fill:#EDE9FE,color:#4C1D95,stroke:#7C3AED
    classDef life fill:#FEF3C7,color:#78350F,stroke:#D97706
    class BT,ST,TT,CF,NW fn
    class LCDB,JOB,DATA,AUD,LEASE db
    class MQ,S1,S2,S3,NT,NS,DLQ bus
    class LC,TTL,AR,AB life
```

**Key point:** `lifecycle-control` is one physical Cosmos DB container. Policy, immutable outbox event and policy-operation receipt documents share the same `/containerId` logical partition for transactional updates. They are not separate physical containers. [R7,R8]

### 3.2 Resource inventory

| Resource | Example name | Role |
|---|---|---|
| Existing Function App | `cosmos-ingestion-app` | Unzip, transform, stage and publish |
| New Function App | `cosmos-management-app` | CRUD, TTL, notification, archival and restore |
| Blob containers | `uploads`, `processed`, `archived-datasets` | Source, staging, verified archive |
| Service Bus queue | `cosmos-management-commands` | Sessions, duplicate detection (where configured), DLQ |
| Service Bus topic | `lifecycle-notifications` | Publish lifecycle notification events |
| Topic subscription | `notification-dispatch` | Notification worker, independent retries and DLQ |
| Cosmos DB | `application-db` | Business data and control records |
| Control container | `lifecycle-control` | Policy, outbox, policy receipts |
| Jobs container | `operation-jobs` | Import/archive/restore checkpoints and status |
| Audit container / sink | `audit-logs` | Governed audit evidence |
| Lease container | `change-feed-leases` | Cosmos DB Trigger checkpoints |
| Existing search service | Azure AI Search | Search/index of permitted active data |
| Notification provider | Approved enterprise email/Teams integration | Send notification and report acceptance/delivery status |
| Monitoring | Application Insights, Azure Monitor | Metrics, traces, alerts |

## 4. Function App 1 — ingestion

### 4.1 Workflow

```mermaid
flowchart TD
    A[ZIP Blob Created] --> B[Blob Trigger]
    B --> C[Validate Blob Version and Import Identity]
    C --> D[Validate ZIP and Extract Safely]
    D --> E[Parse Manifest and Map Container]
    E --> F[Normalize Records and Stable IDs]
    F --> G[Stage Versioned Chunks in Blob]
    G --> H[Publish BULK_INSERT Commands]
    H --> I[Management App Inserts Data]
    F --> J[Preserve Existing AI Search Workflow]
    I --> K[Import Receipt and Reconciliation]
    J --> K
```

App 1 不直接修改业务 Cosmos DB 数据；保留原有 AI Search 处理，但应在对应 generation 可访问之前完成 policy gate 或将索引设为不可见。若需要给新 dataset 分配 generation，先由管理 App 完成 `INITIALIZE_CONTAINER`，再使用返回的 generation 发布导入命令。不要让旧 ZIP 自动初始化或恢复已归档 dataset。

### 4.2 ZIP manifest example

```json
{
  "datasetId": "dataset-001",
  "sourceVersion": 12,
  "files": [
    {"file": "customers.json", "container": "customers"},
    {"file": "transactions.csv", "container": "transactions"},
    {"file": "metadata.json", "container": "metadata"}
  ]
}
```

| Source format | Transformation |
|---|---|
| JSON | Normalize object/array into items |
| CSV | Row-to-JSON mapping |
| Parquet | Stream row groups and map to JSON |
| TXT | Content and metadata document |
| PDF / Word | Extract text/metadata; preserve original blob if needed |
| Images / arbitrary binary | Store original in Blob; Cosmos DB stores versioned pointer and metadata |

Cosmos DB for NoSQL single item limit is 2 MB; Base64 increases binary size. Large raw files should normally stay in Blob Storage. If raw bytes must be stored in Cosmos DB, explicit chunking, integrity validation and reconstruction are needed. [R9]

ZIP validation: allowlisted container names and schemas; block path traversal, symlinks, oversized decompression, nested archives beyond approved depth, malicious files and duplicate paths; set max entry size/count and decompressed size; never trust manifest for tenant authorization. Use immutable source Blob version/ETag and checksums. Do not log raw banking data.

### 4.3 Import identity and jobs

`importId = SHA256(storageAccount + blobPath + blobVersionOrETag)` (use canonical, unambiguous encoding). Stable item identity derives from business key + generation, not a random UUID per retry. Derive stable chunk IDs and command IDs from import ID, dataset and chunk number.

```json
{
  "id": "import-001",
  "type": "import-job",
  "containerId": "dataset-a",
  "generation": 1,
  "sourceBlobPath": "uploads/dataset.zip",
  "sourceBlobVersion": "version-id",
  "status": "PROCESSING",
  "totalRecords": 10000,
  "insertedRecords": 6500,
  "skippedRecords": 1000,
  "failedRecords": 0,
  "cosmosStatus": "PROCESSING",
  "aiSearchStatus": "COMPLETED"
}
```

Import status: `RECEIVED → PROCESSING → COMPLETED / PARTIAL / FAILED`. Independent sink receipts enable replay of unfinished work only. A producer crash between staging and publishing must be repaired by import reconciliation or a durable producer outbox. Cross-service AI Search and Cosmos DB writes are not atomic.

### 4.4 Insert versus upsert

| Operation | Absent item | Existing item |
|---|---|---|
| `create_item` | Create | Conflict (409) |
| `upsert_item` | Create | Replace |
| `replace_item` | Not found | Full replacement |
| `patch_item` | Not found | Partial update |

Default ZIP behavior: create only; on 409 compare immutable source identity, source version and canonical content hash. Same operation = duplicate; divergent content = explicit conflict; tombstone = reject. Do not silently overwrite user edits. If upstream refresh/merge is needed, define field ownership and use expected version/ETag with explicit merge rules.

## 5. Function App 2 — lifecycle management

### 5.1 Trigger inventory

| Trigger function | Input | Responsibility |
|---|---|---|
| `management_command_trigger` | Session-enabled queue message | Dispatch CRUD, TTL, lifecycle, archive, restore, receipt commands |
| `lifecycle_timer` | Example: every 5 minutes | Scan policy deadlines; schedule warnings and transitions; repair unfinished jobs |
| `outbox_change_feed` | New immutable outbox docs | Relay to notification topic or command queue |
| `notification_trigger` | Topic subscription message | Deliver notification; produce durable receipt/acknowledgement |

There is no synchronous HTTP endpoint. Command producers use Azure Service Bus SDK and Entra ID. For point reads and status, authorized applications use a policy-enforcing shared data-access library; optional asynchronous `GET_ITEM`/`GET_JOB` commands can return results via an authorized result channel if needed.

### 5.2 Operations

| Command | Behavior |
|---|---|
| `INITIALIZE_CONTAINER` | Establish policy and first/new generation after authorization |
| `INSERT`, `BULK_INSERT` | Create item(s) for current active generation |
| `UPDATE` | Conditional partial business update |
| `DELETE` | Conditional soft delete or approved hard delete |
| `REFRESH_TTL` | Extend/reset logical deadline, invalidate obsolete transition intents |
| `SET_TTL` | Change policy duration; explicitly specify reset vs preserve-anchor semantics |
| `TTL_REMINDER` | Create warning outbox event |
| `EXPIRE_CONTAINER` | Validate deadline; plan expiry/grace transition |
| `PLAN_ARCHIVE` | Create pre-archive notification intent |
| `NOTIFICATION_RECEIPT` | Validate matching transition/event and acceptance level |
| `ARCHIVE_CONTAINER` | Begin archival after notice/hold/generation checks |
| `ARCHIVE_BATCH` | Export bounded batch to deterministic blob path |
| `VERIFY_ARCHIVE` | Confirm full frozen-generation snapshot and manifest |
| `PLAN_DELETE` | Create pre-delete notification intent |
| `CLEANUP_CONTAINER` | Conditional deletion of verified source items in bounded batches |
| `RESTORE_CONTAINER`, `RESTORE_BATCH` | Authorized restore into new generation |
| `RECONCILE_JOB` | Recover incomplete steps and verify invariants |

### 5.3 Command envelope

```json
{
  "schemaVersion": 1,
  "operationId": "op-00001",
  "operation": "UPDATE",
  "databaseId": "application-db",
  "containerId": "dataset-a",
  "expectedGeneration": 1,
  "expectedPolicyVersion": null,
  "correlationId": "corr-001",
  "requestedAt": "2026-12-02T21:00:00Z",
  "requestedBy": "authorized-service-principal",
  "payload": {
    "id": "g1:item-001",
    "partitionKey": "customer-001",
    "expectedEtag": "etag-v1",
    "updates": {"status": "inactive"}
  }
}
```

`requestedBy` is audit metadata, not proof of identity. The producer must be authorized through trusted identity and server-side dataset authorization. Restrict queue send rights; separate sensitive command types or use a trusted producer service where necessary.

TTL refresh payload example:

```json
{
  "schemaVersion": 1,
  "operationId": "op-00002",
  "operation": "REFRESH_TTL",
  "databaseId": "application-db",
  "containerId": "dataset-a",
  "expectedGeneration": 1,
  "expectedPolicyVersion": 5,
  "requestedAt": "2026-12-02T21:00:00Z",
  "payload": {"ttlSeconds": 2592000}
}
```

Bulk insert payload example (Claim Check Pattern):

```json
{
  "schemaVersion": 1,
  "operationId": "import-001:dataset-b:chunk-001",
  "operation": "BULK_INSERT",
  "databaseId": "application-db",
  "containerId": "dataset-b",
  "expectedGeneration": 1,
  "payload": {
    "importId": "import-001",
    "chunkId": "chunk-001",
    "blobPath": "processed/import-001/chunk-001.jsonl.gz",
    "blobVersion": "version-id",
    "sha256": "example-hash"
  }
}
```

Do not put a whole ZIP or large dataset in a Service Bus message. Staged data is fetched by the worker after validating path, expected Blob version and checksum.

### 5.4 Dispatcher diagram

```mermaid
flowchart TD
    A[Receive Session Message] --> B[Validate Schema and Authorization]
    B --> C{Durable Receipt Exists?}
    C -->|Yes, same payload| D[Return Recorded Outcome]
    C -->|No| E[Read Policy]
    E --> F{Generation and State Valid?}
    F -->|No| R[Record Stale or Rejected Outcome]
    F -->|Yes| G{Command Type}
    G -->|CRUD| H[Conditional Item Mutation]
    G -->|TTL or Transition| I[Conditional Policy Transaction + Outbox]
    G -->|Archive or Restore| J[Execute Bounded Saga Step]
    G -->|Receipt| K[Validate Event and Transition Identity]
    H & I & J & K --> L{Outcome}
    L -->|Success| M[Commit Receipt or Recoverable Checkpoint]
    L -->|Transient| N[Retry with Backoff]
    L -->|Permanent| O[Record Failure / DLQ]
    D & M & R --> P[Complete Message]
```

A reused operation ID with different payload is an integrity conflict, not a duplicate success. Permanent business conflicts should be recorded as terminal job outcomes rather than endlessly retried.

## 6. Data model and policy schema

### 6.1 Physical data layout

```text
Cosmos DB Account
└── application-db
    ├── dataset-a                     # business container, native TTL disabled
    ├── dataset-b
    ├── dataset-c
    ├── lifecycle-control            # partition key /containerId
    │   ├── policy documents
    │   ├── immutable outbox documents
    │   └── policy operation receipts
    ├── operation-jobs               # partition by dataset or job, based on workload
    ├── audit-logs                   # protected audit evidence
    └── change-feed-leases
```

`/containerId` is sufficient only for a single database/account with unique IDs. For multiple databases/accounts, use a canonical composite dataset identity (e.g. `account/database/container`) consistently as the partition and session key. Business partition keys depend on access pattern, distribution, transactional needs and size; do not use a single hot logical partition merely to simplify lifecycle coordination.

### 6.2 Policy document

```json
{
  "id": "policy:dataset-a",
  "type": "container-policy",
  "containerId": "dataset-a",
  "databaseId": "application-db",
  "status": "ACTIVE",
  "generation": 1,
  "policyVersion": 5,
  "ttlSeconds": 2592000,
  "createdAt": "2026-12-01T00:00:00Z",
  "lastRefreshedAt": "2026-12-01T00:00:00Z",
  "expiresAt": "2026-12-31T00:00:00Z",
  "gracePeriodSeconds": 259200,
  "archiveEligibleAt": "2027-01-03T00:00:00Z",
  "maximumRetentionAt": null,
  "legalHold": false,
  "notificationPolicy": {
    "enabled": true,
    "reminderDays": [7, 3, 1],
    "channels": ["email", "teams"],
    "recipients": ["dataset-owner", "data-steward"],
    "notifyBeforeExpiration": true,
    "notifyBeforeArchive": true,
    "notifyBeforeDelete": true,
    "requireNotificationDelivery": true,
    "requiredEvidence": "PROVIDER_ACCEPTED",
    "minimumNoticeSeconds": 86400,
    "requireHumanApproval": false,
    "failureAction": "PAUSE_AND_ESCALATE"
  },
  "archivePolicy": {
    "enabled": true,
    "destinationContainer": "archived-datasets",
    "format": "jsonl.gz",
    "accessTier": "Cool",
    "deleteSourceAfterVerification": true
  },
  "pendingTransition": null,
  "archiveMetadata": null
}
```

| Field | Meaning |
|---|---|
| `generation` | Dataset incarnation; increments on controlled reinitialization/restore |
| `policyVersion` | Monotonic semantic policy revision; invalidates stale intent |
| `_etag` | Cosmos system-managed concurrency token |
| `expiresAt` | Logical access cutoff; independent of `_ts` |
| `archiveEligibleAt` | Earliest archive eligibility after grace |
| `maximumRetentionAt` | Approved maximum retention boundary, if applicable |
| `pendingTransition` | Intent ID, target state, required notification/approval and earliest execution |
| `archiveMetadata` | Archive job identity, manifest path/version/hash, count and verification status |
| `legalHold` | Prohibits unauthorized destruction; access expiry still applies unless policy explicitly says otherwise |

Use UTC timestamps with a single canonical format (or numeric epoch consistently) for queries. `expiresAt` may be null for explicitly non-expiring datasets; do not schedule expiry for those.

### 6.3 Business item

```json
{
  "id": "g1:customer-10001",
  "businessId": "customer-10001",
  "partitionKey": "customer-10001",
  "datasetId": "dataset-a",
  "generation": 1,
  "sourceVersion": 12,
  "version": 1,
  "data": {"name": "Customer A", "status": "active"},
  "metadata": {
    "source": "zip-ingestion",
    "importId": "import-001",
    "contentHash": "sha256-example",
    "createdAt": "2026-12-02T20:00:00Z",
    "updatedAt": "2026-12-02T20:00:00Z"
  },
  "isDeleted": false
}
```

`sourceVersion` = upstream data version; `version` = business mutation revision; `policyVersion` = lifecycle revision; `_etag` = system write token. `generation` is immutable for an item's lifetime and encoded in its physical ID. Never reuse a physical ID across generations. If policy/receipts are co-located with business items for transactional fencing, distinguish types and apply the same data governance rules.

### 6.4 Tombstones and receipts

```json
{
  "id": "g1:customer-10001",
  "businessId": "customer-10001",
  "partitionKey": "customer-10001",
  "generation": 1,
  "isDeleted": true,
  "deletedAt": "2026-12-02T21:00:00Z",
  "sourceVersion": 12,
  "version": 5
}
```

Minimize tombstone data; retain identifiers and deletion version only as allowed. Prevent stale ZIP retries from resurrecting deleted records. Retention must cover the allowed replay interval, and hard-deletion requirements may require a separately governed minimal receipt or rejecting old generations altogether.

```json
{
  "id": "receipt:op-00002",
  "type": "operation-receipt",
  "containerId": "dataset-a",
  "operationId": "op-00002",
  "payloadHash": "canonical-sha256",
  "generation": 1,
  "outcome": "COMPLETED",
  "resultPolicyVersion": 6,
  "completedAt": "2026-12-02T21:00:05Z"
}
```

Policy mutation + receipt + outbox should commit together in the same logical partition. Business mutation receipts should be co-located with their target item in the same business logical partition if atomic deduplication is required. An external jobs receipt alone leaves a crash window and is insufficient for non-idempotent mutations (e.g. increment).

## 7. Logical TTL and lifecycle state machine

### 7.1 TTL semantics

`expiresAt = renewalCommitTime + ttlSeconds`, bounded by any approved maximum retention deadline. Initial lifetime starts when initialization/import is successfully activated (business decision; not necessarily first ZIP upload). Ordinary CRUD does not refresh it. Refresh uses a server-trusted UTC time captured once for the operation, not an unvalidated producer timestamp. On retry, use the original committed receipt, not a fresh expiry. `SET_TTL` must specify whether it changes future duration only, recalculates from the existing anchor, or resets the anchor. Shortening the current deadline requires explicit authorization and appropriate advance notice.

Example: an active 30-day dataset renewed on Day 20 expires on Day 50; other containers remain unchanged. Policy update complexity is O(1) in number of business items.

```mermaid
flowchart TD
    R[REFRESH_TTL: Dataset A] --> P[Conditional policy update]
    P --> A[Policy A: new expiresAt, version + 1]
    A -.-> DA[(Dataset A: no item rewrite)]
    PB[Policy B: unchanged] -.-> DB[(Dataset B)]
    PC[Policy C: unchanged] -.-> DC[(Dataset C)]
```

### 7.2 Example notification and grace timeline

Assumptions: TTL 30 days, warnings at 7/3/1 days, grace 3 days, minimum notice before archive/delete 24 hours. These are policy parameters, not approved SLA values.

| Time | Action | Normal access |
|---|---|---|
| Day 0 | Dataset becomes ACTIVE | Allowed |
| Day 23 | 7-day warning | Allowed |
| Day 27 | 3-day warning | Allowed |
| Day 29 | 24-hour warning | Allowed |
| Day 30 | Logical expiry; enter grace if eligible | Blocked |
| Day 30–33 | Authorized renewal allowed during grace | Blocked until successful renewal |
| Day 33 | Grace ends; archive eligible, subject to notification gate | Blocked |
| After eligible time | Export and verify archive | Blocked |
| After pre-delete notice and verification | Conditional cleanup | Blocked |
| Completion | ARCHIVED; notify owner | Restore required |

`archiveEligibleAt` is not a guarantee of execution. Required notice, minimum wait, legal hold, write-drain and archive verification may postpone the operation. Warning may be sent before Day 33 to avoid unnecessary extra delay. Expiry access cutoff is independent of scheduler, pending state and notification success. Notification failure cannot keep expired data accessible.

### 7.3 State machine

```mermaid
stateDiagram-v2
    [*] --> INITIALIZING
    INITIALIZING --> ACTIVE: Import verified and activated
    ACTIVE --> ACTIVE: Warning or authorized renewal
    ACTIVE --> EXPIRATION_PENDING: Deadline reached / notice intent
    EXPIRATION_PENDING --> GRACE_PERIOD: Expiry notice gate satisfied
    EXPIRATION_PENDING --> ACTIVE: Eligible authorized renewal
    GRACE_PERIOD --> ACTIVE: Authorized renewal before grace ends
    GRACE_PERIOD --> ARCHIVE_PENDING: Grace ends
    ARCHIVE_PENDING --> ARCHIVING: Notice gate and freeze verified
    ARCHIVING --> ARCHIVE_VERIFIED: Complete export verified
    ARCHIVE_VERIFIED --> DELETE_PENDING: Prepare source deletion notice
    DELETE_PENDING --> DELETING: Notice gate and retention permit
    DELETING --> ARCHIVED: Conditional cleanup and reconciliation complete
    ARCHIVED --> RESTORE_PENDING: Authorized restore request
    RESTORE_PENDING --> RESTORING: Notice and authorization satisfied
    RESTORING --> ACTIVE: New generation verified and activated
```

Pending states are internal coordination states; they record intent before the actual external transition. They do not permit expired reads. If notice is delayed until after grace, an eligible renewal is still bounded by `archiveEligibleAt`; do not silently extend grace. A separate failure flag/job status can capture retryable failure without regressing lifecycle state. Expiry does not imply immediate physical deletion.

| State | Normal read / CRUD | TTL refresh | System operation |
|---|---|---|---|
| INITIALIZING | No (internal import only) | No | Stage, verify, activate |
| ACTIVE and not expired | Yes | Yes, authorized | Reminders |
| EXPIRATION_PENDING / GRACE_PERIOD | No | Yes, only before grace cutoff and before archival commitment | Notify, prepare |
| ARCHIVE_PENDING | No | No by default | Notice, approve, drain writes |
| ARCHIVING | No | No | Export current generation |
| ARCHIVE_VERIFIED / DELETE_PENDING | No | No | Verify and notify before delete |
| DELETING | No | No | Conditional source cleanup |
| ARCHIVED | No | No | Authorized restore only |
| RESTORE_PENDING / RESTORING | No | No | Rehydrate, verify, new generation |

If renewal is desired after grace or once archive begins, use a separately authorized recovery/restore process; never simply reset the policy while cleanup is underway. Legal hold blocks prohibited destruction and is checked before destructive steps; its effect on archival copying is governed separately.

## 8. Notification architecture

### 8.1 Notification event catalog

| Event | Timing | Purpose |
|---|---|---|
| `TTL_EXPIRING` | 7/3/1 days before deadline | Renewal reminder |
| `TTL_REFRESHED` | Renewal committed | Confirm new deadline |
| `TTL_CHANGE_PLANNED` | Before a material policy shortening/change where required | Notify impacted owners |
| `EXPIRATION_PLANNED` | Before expiry where feasible, otherwise pending | Explain access cutoff and grace |
| `ARCHIVE_PLANNED` | Before archival starts | Announce migration and deadline |
| `ARCHIVE_STARTED` | After transition committed | Progress notification |
| `ARCHIVE_FAILED` | On exhausted or significant failure | Escalate operational incident |
| `ARCHIVE_VERIFIED` | Verified manifest committed | Confirm durable archive |
| `DELETE_PLANNED` | Before source cleanup | Notify before irreversible action |
| `ARCHIVE_COMPLETED` | After source cleanup reconciled | Confirm result, authorized archive reference |
| `RESTORE_PLANNED` | Before restoration | Notify and seek approval if required |
| `RESTORE_COMPLETED` | After new generation active | Confirm new lifetime |

Notifications should specify dataset identifier, deadline in UTC and appropriate local time, planned action, grace cutoff, approved renewal mechanism, accountable owner and correlation ID. Do not include sensitive data payloads or unrestricted SAS links. `PROVIDER_ACCEPTED`, actual delivery, acknowledgement and human approval are different facts. Configure the required evidence per action and provider capability. If actual delivery/read receipt is mandatory, integrate a provider that supports it and handle missing receipts explicitly. Default example uses provider acceptance and no human approval; it does not claim that the recipient read the message.

### 8.2 Transactional Outbox

Do not update policy then send notification as two unprotected steps. Commit the pending intent, immutable outbox record and operation receipt together in `lifecycle-control`, same logical partition. Change Feed relay publishes the event to a topic. Notification Worker sends and reports evidence through the management command queue. [R7,R8,R10]

```mermaid
sequenceDiagram
    participant T as Timer Trigger
    participant Q as Management Queue
    participant F as Lifecycle Handler
    participant C as Lifecycle Control
    participant R as Change Feed Relay
    participant N as Notification Topic Worker
    participant P as Notification Provider
    T->>Q: PLAN_ARCHIVE with expected generation/version
    Q->>F: Dispatch command
    F->>C: Transactional batch: intent + outbox + receipt
    C-->>F: Committed ARCHIVE_PENDING
    C-->>R: New immutable outbox event
    R->>N: Publish via Service Bus Topic
    N->>P: Send with event ID
    P-->>N: Provider acceptance / supported delivery evidence
    N->>Q: NOTIFICATION_RECEIPT
    Q->>F: Dispatch receipt
    F->>C: Validate transition ID, generation and version
    F->>C: Record evidence and earliest allowed execution
    Note over F,C: Wait outside session until notice window ends
    F->>Q: Schedule archive continuation via durable intent
    Q->>F: ARCHIVE_CONTAINER
    F->>C: Revalidate and conditionally enter ARCHIVING
```

Outbox relay is at-least-once; publish with deterministic message ID, checkpoint only after publish succeeds, and reconcile undelivered events. Filter for `type=outbox` and use append-only events; latest-version Change Feed does not represent every intermediate update to a mutable document. Retain outbox events long enough for recovery. Provider delivery and the receipt write cannot generally be atomic; use provider idempotency key where available and persist attempt/result. If a crash occurs after provider send but before receipt persistence, duplicate notification is possible and must be tolerated or reconciled. [R7,R10]

### 8.3 Outbox document and pending transition

```json
{
  "id": "outbox:dataset-a:g1:v5:archive:transition-001",
  "type": "outbox",
  "eventId": "dataset-a:g1:v5:archive:transition-001",
  "eventType": "ARCHIVE_PLANNED",
  "containerId": "dataset-a",
  "generation": 1,
  "policyVersion": 5,
  "transitionId": "transition-001",
  "expiresAt": "2026-12-31T00:00:00Z",
  "scheduledTransitionAt": "2027-01-03T00:00:00Z",
  "createdAt": "2027-01-02T00:00:00Z"
}
```

```json
{
  "transitionId": "transition-001",
  "targetState": "ARCHIVING",
  "generation": 1,
  "intentPolicyVersion": 5,
  "eventId": "dataset-a:g1:v5:archive:transition-001",
  "requiredEvidence": "PROVIDER_ACCEPTED",
  "notificationStatus": "PENDING",
  "noticeAcceptedAt": null,
  "notBefore": "2027-01-03T00:00:00Z"
}
```

Receipt validates generation, immutable intent version, event and transition ID (not merely an arbitrary current policy version). Distinguish semantic policy changes from recording notification attempts/evidence, so receipt processing does not unintentionally invalidate its own intent. If recording evidence increments the general policy version, retain a separate immutable intent version and use current ETag for mutation. A refresh/cancellation invalidates the old transition identity. Recheck policy immediately before notification send; a race can still deliver an outdated notice, so issue correction when necessary. Stale notification never authorizes a new transition.

### 8.4 Notification failure policy

| Failure | Handling |
|---|---|
| Reminder send fails | Retry with backoff; escalate near deadline |
| Required pre-archive notice fails | Keep pending; block archive and alert |
| Required pre-delete notice fails | Keep verified source; block cleanup and alert |
| Missing human approval when required | Wait in pending state, escalate |
| User takes no action | Proceed after grace and valid notice window, if permitted |
| Duplicate/out-of-order receipt | Validate IDs and evidence; ignore duplicates/stale receipts |
| Retention deadline conflicts with pending notification | Escalate to governance; approved exception procedure, never silently violate policy |

## 9. Concurrency and idempotency

### 9.1 Layered protection

| Layer | Mechanism | Protects against |
|---|---|---|
| 1 | Single logical writer + per-dataset Service Bus Session | Normal concurrent writes to same dataset |
| 2 | ETag conditional write/delete | Lost update and stale item mutation |
| 3 | Durable operation receipt + payload hash | Redelivery, duplicate effects |
| 4 | Policy version + transition ID | Stale lifecycle commands and notice receipts |
| 5 | Immutable generation in physical item IDs | Old archive/cleanup/restore touching new data |
| 6 | Freeze/drain, fencing and reconciliation | In-flight writes, lost lock and cross-container races |

Service Bus Sessions give ordered handling under an exclusive session lock, but lock loss, redelivery and DLQ replay can invalidate an assumption of perfect serialization. All writers must route through the same session-enabled queue for normal serialization. The session ID uses a canonical account/database/container identifier; the message ID is the operation ID. Different datasets run in parallel. Use small commands to avoid starvation and lock expiry. Service Bus duplicate detection is bounded by its configured history window, not a replacement for durable application receipts. [R3,R11,R12]

```mermaid
flowchart LR
    P1[Ingestion Producer] --> Q[Session-enabled Queue]
    P2[Management Producer] --> Q
    T[Timer Producer] --> Q
    Q --> S1[A: Insert then Update then TTL]
    Q --> S2[B: TTL then Archive]
    Q --> S3[C: Delete then Insert]
    S1 --> W1[Worker A]
    S2 --> W2[Worker B]
    S3 --> W3[Worker C]
    W1 & W2 & W3 --> D[(Cosmos DB)]
```

### 9.2 Conflict matrix

| Conflict | Resolution |
|---|---|
| Insert vs insert | Stable ID, create-only, compare source/version/hash |
| Update vs update | Expected ETag; stale update recorded as conflict; no blind replay with new ETag |
| ZIP retry vs manual update | Preserve latest manual edits; explicit merge only |
| Delete vs update | Conditional delete or soft delete with expected ETag |
| Delete vs old ZIP replay | Tombstone or durable operation receipt; reject stale generation |
| Refresh vs refresh | Expected policy version; receipt and conditional update |
| Refresh vs expiry/archive | Fresh policy check; obsolete command rejected; after archival commitment no ordinary renewal |
| Archive vs in-flight write | Freeze, drain/fence, stable scan, ETag and re-reconcile |
| Cleanup vs restore | Never reuse physical IDs; generation check + ETag |
| Retry after external effect | Deterministic keys, per-step checkpoint, verify actual destination |
| Notification receipt vs cancelled transition | Verify generation, intent version and transition ID |

```mermaid
sequenceDiagram
    participant A as Dataset Worker A
    participant D as Cosmos DB
    participant B as Stale or Concurrent Worker
    A->>D: Read item
    D-->>A: ETag v1
    B->>D: Read item
    D-->>B: ETag v1
    A->>D: PATCH with If-Match v1
    D-->>A: Success, ETag v2
    B->>D: PATCH with If-Match v1
    D-->>B: 412 Precondition Failed
    Note over B: Re-read only for safe system retry; user conflict is explicit
```

```mermaid
sequenceDiagram
    participant T as Timer
    participant Q as Dataset A Session
    participant F as Management Worker
    participant P as Policy
    participant O as Owner Application
    T->>P: Read version 5 / candidate deadline
    O->>Q: REFRESH_TTL expected v5
    Q->>F: Refresh before eligible cutoff
    F->>P: Conditional renewal and invalidate old intent
    P-->>F: Version 6, new deadline
    T->>Q: Stale PLAN_ARCHIVE expected v5
    Q->>F: Dispatch old command
    F->>P: Re-read current policy
    P-->>F: Version 6
    F-->>Q: Record stale command; no archive
```

### 9.3 Cross-container consistency and fencing — critical limitation

Cosmos DB transactions are scoped to one logical partition within one container; policy and business items in different containers cannot be atomically checked/updated together. A simple `read policy → write item` has a race if an old worker loses its session lock or pauses before writing. Generation checks prevent cross-generation identity confusion but do not by themselves prevent a late insert into the old generation. [R8,R13]

**Baseline POC:** restrict business writes to App 2; require one message at a time per session; use bounded operations, ETag, stable generation-specific IDs, durable receipts; stop new writes at archive commitment; drain known in-flight work; reconcile the old generation after archive and before/after cleanup. Do not claim this provides strict cross-partition ACID or hard fencing. A late unarchived record must trigger re-export/verification, not unconditional deletion.

**Production gate:** if strict no-write-after-freeze is required, implement a database-enforced fence per business logical partition. Co-locate a partition control record and business item/receipt in the same container and partition. A transaction conditionally updates/checks the fence record (ETag and expected epoch/state) while mutating the item. At freeze, close all registered partition fences and verify closure before final scan. Prevent new partition registration during freeze via a durable registration protocol or pre-provisioned partition set; enumerate all registered partitions, including those in flight. An expired worker with stale fence ETag then cannot commit. Use a single write region or explicitly validate multi-region conflict semantics. This is an additional design/implementation workstream, not a feature already guaranteed by Service Bus.

Alternative for sufficiently small datasets: co-locate policy and business items in a single logical partition and use transactional operations, accepting partition size/throughput limits. Do not force that layout for large datasets. If strong fencing cannot be verified, do not enable unattended irreversible cleanup.

### 9.4 Transactional batches

Use for policy + receipt + outbox, and for same-partition business mutation + receipt/fence. Cosmos DB limits transactional batches to the same partition key/container and currently up to 100 operations, 2 MB request and 5-second execution; validate current SDK/limits. Cross-partition imports, Blob export and AI Search updates use recoverable sagas. [R8,R9]

## 10. Archive, verification and cleanup

### 10.1 End-to-end workflow

```mermaid
flowchart TD
    A[Timer finds archive-eligible policy] --> B[Publish PLAN_ARCHIVE]
    B --> C[Validate deadline, generation, version, hold]
    C --> D[Persist pending intent and notification outbox]
    D --> E{Required notice and wait satisfied?}
    E -->|No| F[Retry / escalate / wait outside session]
    F --> E
    E -->|Yes| G[Commit ARCHIVING; freeze and drain writes]
    G --> H[Export frozen generation in bounded batches]
    H --> I[Upload deterministic Blob chunks and original files]
    I --> J[Verify counts, identities, versions and checksums]
    J --> K{Complete and consistent?}
    K -->|No| L[Repair / retry; preserve source]
    L --> H
    K -->|Yes| M[Commit verified manifest and archive receipt]
    M --> N[PLAN_DELETE and notify]
    N --> O{Notice, hold and retention allow deletion?}
    O -->|No| P[Pause / escalate]
    P --> O
    O -->|Yes| Q[Conditional delete exact archived item versions]
    Q --> R{Reconciliation complete?}
    R -->|No| S[Re-export changed/late records or retry cleanup]
    S --> J
    R -->|Yes| T[Mark ARCHIVED and notify owner]
```

Export is a controlled copy then conditional delete, not an atomic move. Use `ARCHIVE_CONTAINER` to establish durable job, then small `ARCHIVE_BATCH` commands. Work can interleave with other datasets. Do not hold a session lock while waiting for notification, grace period, external provider or archive rehydration. All lifecycle state mutations flow back through management queue. Check current job ID, generation, transition/fencing epoch and state in every continuation. A restart resumes existing checkpoint.

### 10.2 Archive storage layout

```text
Storage Account
├── uploads/                            # original source ZIPs
├── processed/                          # staged immutable chunks
└── archived-datasets/                  # separate Blob container
    └── application-db/
        └── dataset-a/
            ├── generation-001/
            │   └── archive-job-001/
            │       ├── data-00001.jsonl.gz
            │       ├── data-00002.jsonl.gz
            │       ├── originals/
            │       ├── policy.json
            │       └── manifest.json
            └── generation-002/
```

The Unzip Trigger must listen only to the `uploads` container/prefix; archive and restore staging must not trigger accidental re-ingestion. Keep a separate storage account if required by network, retention, key or immutability policy. Archive current Cosmos records, not only original ZIP, because CRUD may have changed them. Preserve required original binary files and their versioned pointers (copy and verify bytes if source retention is insufficient). Do not blindly retain original files that contain data already required to be erased; follow approved retention and deletion policy. JSONL.GZ is default for nested JSON and streaming; Parquet may suit analytic use cases. Store Cosmos system ETags as export metadata, not as writable system properties for restore.

### 10.3 Archive manifest

```json
{
  "schemaVersion": 1,
  "archiveJobId": "archive-job-001",
  "databaseId": "application-db",
  "containerId": "dataset-a",
  "generation": 1,
  "fenceEpoch": 8,
  "format": "jsonl.gz",
  "recordCount": 10000,
  "files": [
    {
      "path": "data-00001.jsonl.gz",
      "blobVersion": "version-id",
      "recordCount": 5000,
      "sha256": "sha256-of-stored-bytes"
    },
    {
      "path": "data-00002.jsonl.gz",
      "blobVersion": "version-id",
      "recordCount": 5000,
      "sha256": "sha256-of-stored-bytes"
    }
  ],
  "originalFiles": [],
  "policySnapshotPath": "policy.json",
  "verificationStatus": "VERIFIED",
  "verifiedAt": "2027-01-03T12:00:00Z"
}
```

Archive each record together with physical item ID, complete partition key, generation and source ETag. Record original file name, MIME type, blob path/version and hash for required files. Manifest includes or points to per-item version inventory, policy snapshot and source-file inventory. Manifest itself is written after verification and its version/hash stored in the job/policy. Use deterministic names and conditional create (e.g. `If-None-Match: *` semantics); if already exists verify bytes/version instead of overwriting. [R14]

### 10.4 Verification criteria and deletion invariant

| Check | Required evidence |
|---|---|
| Count and set completeness | Compare frozen source ID + partition key + generation inventory against exported inventory; counts alone insufficient |
| Item version | Record exact source ETag, compare before deletion |
| File integrity | Validate stored-byte SHA-256, sizes and existence; read-back or equivalent approved integrity process |
| Original files | Verify every required binary or durable versioned pointer |
| Manifest | Immutable/versioned committed manifest with hash and verification receipt |
| Retention | Archive protected from unauthorized overwrite/delete until source cleanup and applicable retention complete |
| Lifecycle gate | Matching generation, job, fence, notice, legal hold and approved policy |

**Deletion invariant:** delete only an item whose exact archived identity and ETag are present in a verified archive, while current job/generation and destruction authority are valid. `404` during idempotent cleanup may be acceptable after reconciling identity; `412` means data changed and must not be deleted based on stale verification. Re-export/reverify changed data and refresh any required notice authorization. Before ARCHIVED, verify no unaccounted live items in the target generation and ensure required AI Search visibility/index cleanup. If a crash occurs after partial source deletion, resume from the manifest inventory, never re-create already deleted source records as a side effect of cleanup.

### 10.5 Blob tiers and lifecycle policy

| Tier | Access | Recommended role |
|---|---|---|
| Hot | Online | Frequent access / staging |
| Cool | Online | Default initial verified archive, if access pattern fits |
| Cold | Online | Rare access, longer retention |
| Archive | Offline; rehydration required | Long-term retention where permitted |

```mermaid
flowchart LR
    C[(Cosmos DB)] -->|Logical expiry, notify, verify| B[Blob Cool]
    B -->|Eligible lifecycle rule| K[Blob Cold]
    K -->|Eligible lifecycle rule| A[Blob Archive]
    B & K --> R[Authorized restore]
    A --> H[Rehydrate to online tier]
    H --> R
    R --> N[(New Cosmos generation)]
```

Use Blob Lifecycle Management for eligible tier transitions and approved final deletion. Filter by archive prefixes/tags, not source uploads. Validate account redundancy, encryption scope, tier availability, early deletion/retrieval charges and rehydration time. Archive tier is offline, unlike Cool/Cold, so do not immediately tier data that may need quick restore or read-back verification. [R15–R17]

## 11. Restore workflow

```mermaid
flowchart TD
    A[Authorized RESTORE_CONTAINER] --> B[Validate archived generation and manifest]
    B --> C[Notify and obtain required approval]
    C --> D{Blob online?}
    D -->|No| E[Start rehydration and persist checkpoint]
    E --> F[Timer or optional Event Grid continuation]
    F --> D
    D -->|Yes| G[Allocate new generation and RESTORING state]
    G --> H[Validate and import archive chunks]
    H --> I[Restore required files and rebuild search index]
    I --> J[Verify counts, hashes and access policy]
    J --> K[Atomically activate new policy generation]
    K --> L[Notify owner of new TTL]
```

Restore is explicit, never an automatic consequence of old ZIP retry. Validate access/retention/hold requirements and current target availability. Recreate business records with new generation-specific IDs, remove system properties (`_etag`, `_ts`, `_rid`, etc.) from writable payloads, preserve business/source versions as policy allows, and stage the index until activation. Do not make partial restored data visible. Old archive remains protected according to its retention policy. Rehydration is asynchronous; do not hold a Function invocation or session lock waiting for it. [R16]

## 12. Read access and AI Search

Logical TTL is application-level, not a Cosmos DB native filter. Direct Cosmos DB reads can still see expired data until physical cleanup. All application reads must go through a governed library/service that checks policy, current UTC cutoff, state and generation; deny on missing/stale/unavailable policy. Use appropriate consistency, short-lived caching with expiry caps or no cache for sensitive boundaries, and revalidate before returning long-running results if strict cutoff applies. Prevent direct data-plane bypass via authorization/network boundaries; a voluntary SDK convention alone is insufficient.

```mermaid
flowchart TD
    A[Read / Search Request] --> P[Read current policy]
    P --> C{ACTIVE and before expiresAt?}
    C -->|No| D[Deny or route to authorized restore]
    C -->|Yes| G[Query current generation only]
    G --> H{Policy still valid at response?}
    H -->|Yes| R[Return permitted data]
    H -->|No| D
```

AI Search currently exists as an independent sink. If it contains the same datasets, every index record needs dataset/generation metadata (or isolated generation-specific index). Query clients must validate policy and filter active generation, and lifecycle worker disables/removes expired indexed content as approved. If direct search access is allowed, implement a controlled access boundary or do not claim expiry enforcement. On restore, build a new index generation and expose only when policy activates. Reconcile Cosmos DB, Blob and AI Search separately; no shared transaction.

## 13. Implementation examples

> Illustrative Python V2 snippets/pseudocode, not deployable end-to-end. Helper functions, SDK versions, authentication, error classification, fencing and atomic receipt implementations require integration tests. No actual Azure resources have been modified.

### 13.1 Function repository structure

```text
cosmos-ingestion-app/
├── function_app.py
├── triggers/unzip_trigger.py
├── services/
│   ├── unzip_service.py
│   ├── transformation_service.py
│   ├── ai_search_service.py
│   └── command_publisher.py
├── config/container_mapping.json
├── host.json
└── requirements.txt

cosmos-management-app/
├── function_app.py
├── triggers/
│   ├── management_queue.py
│   ├── lifecycle_timer.py
│   ├── outbox_change_feed.py
│   └── notification_subscription.py
├── handlers/
│   ├── crud.py
│   ├── ttl.py
│   ├── lifecycle.py
│   ├── archive.py
│   ├── cleanup.py
│   └── restore.py
├── services/
│   ├── cosmos_service.py
│   ├── policy_service.py
│   ├── concurrency_service.py
│   ├── idempotency_service.py
│   ├── service_bus_service.py
│   ├── blob_archive_service.py
│   ├── notification_service.py
│   └── audit_service.py
├── models/command.py
├── models/container_policy.py
├── host.json
└── requirements.txt

shared-data-library/                  # versioned schemas, policy-aware reads, helpers
infra/                               # Terraform / approved IaC and CI/CD
```

Dependencies: `azure-functions`, `azure-identity`, `azure-cosmos`, `azure-servicebus`, `azure-storage-blob`, plus approved notification SDK and telemetry. Pin tested versions. `azure-mgmt-cosmosdb` is optional for separately authorized provisioning, not normal logical TTL.

### 13.2 Publish session message

```python
import json
from azure.servicebus import ServiceBusMessage


def publish_command(sender, command):
    dataset_key = f"{command['databaseId']}:{command['containerId']}"
    sender.send_messages(ServiceBusMessage(
        json.dumps(command),
        message_id=command['operationId'],
        session_id=dataset_key,
        correlation_id=command.get('correlationId'),
        content_type='application/json',
    ))
```

### 13.3 Queue and timer triggers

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
def management_command_trigger(message: func.ServiceBusMessage):
    command = json.loads(message.get_body().decode('utf-8'))
    # Validate schema, trusted producer authorization, session routing,
    # operation receipt, state, expected generation and relevant version.
    dispatch_idempotently(command)
    # Return successfully only for durably recorded outcomes.
    # Raise transient errors for configured retry/redelivery.


@app.timer_trigger(
    schedule='0 */5 * * * *',
    arg_name='timer',
    run_on_startup=False,
    use_monitor=True,
)
def lifecycle_timer(timer: func.TimerRequest):
    # Read-only scan; actual mutations go through the same session queue.
    for intent in find_due_lifecycle_intents():
        publish_deterministic_command(intent)
    recover_incomplete_jobs()
```

The Timer Trigger does not perform destructive actions. It queries policy deadlines (including pending notices, grace cutoff and due continuation), emits deterministic operation IDs, and repairs lost scheduling. Example expiry query (UTC timestamps must use canonical representation):

```sql
SELECT c.id, c.containerId, c.generation, c.policyVersion, c.expiresAt
FROM c
WHERE c.type = "container-policy"
  AND c.status = "ACTIVE"
  AND IS_STRING(c.expiresAt)
  AND c.expiresAt <= @now
```

Do not exclude legal hold from expiry detection: held data can still expire logically; hold gates destruction separately. Index relevant deadline/type fields; use pagination. Timer schedule is an example, not an exact execution SLA. [R4]

### 13.4 Conditional data update

```python
from azure.core import MatchConditions


def patch_business_item(container, item_id, pk, expected_etag, new_status):
    # Caller must enforce current lifecycle policy, generation and fencing.
    return container.patch_item(
        item=item_id,
        partition_key=pk,
        patch_operations=[
            {'op': 'set', 'path': '/data/status', 'value': new_status},
            {'op': 'incr', 'path': '/version', 'value': 1},
        ],
        etag=expected_etag,
        match_condition=MatchConditions.IfNotModified,
    )
```

This SDK example demonstrates ETag, not full atomic idempotency. For production, the increment and durable operation receipt must be committed in one same-partition transaction (and include the fence check if required). Patch supports up to 10 operations per request; validate field allowlists and partition/generation immutability. [R13,R18,R19]

### 13.5 Policy renewal pseudocode

```python
from datetime import timedelta


def refresh_ttl(command, control_store, clock):
    # Pseudocode: transaction helper commits within /containerId partition.
    receipt = control_store.find_receipt(command['operationId'])
    if receipt:
        return assert_same_payload_and_return(receipt, command)

    policy = control_store.read_policy(command['containerId'])
    now = clock.utc_now()
    assert_authorized(command, policy)
    assert_expected_generation_and_version(command, policy)
    assert_refresh_eligible(policy, now)  # ACTIVE or eligible grace, not archiving
    ttl = validate_ttl_seconds(command['payload']['ttlSeconds'], policy)
    new_expiry = now + timedelta(seconds=ttl)
    enforce_maximum_retention(new_expiry, policy)

    new_policy = build_renewed_policy(
        policy, ttl_seconds=ttl, expires_at=new_expiry, refreshed_at=now,
        next_version=policy['policyVersion'] + 1,
        status='ACTIVE', cancel_pending_transition=True,
    )
    # Also recalculate grace/notification dates and cancel old intents.
    return control_store.atomic_policy_receipt_outbox(
        expected_etag=policy['_etag'],
        policy=new_policy,
        receipt=build_receipt(command, new_policy),
        event=build_ttl_refreshed_event(command, new_policy),
    )
```

On transaction conflict, distinguish existing same-operation receipt from stale policy version. Do not automatically reinterpret a stale user command as a fresh renewal. Use a server-controlled time and bounded request validity; enforce deadline at commit according to approved precision semantics.

### 13.6 Conditional cleanup pseudocode

```python
def cleanup_batch(job, control, archive, data):
    policy = control.read_policy(job.container_id)
    assert_cleanup_authorized(policy, job)  # state, generation, fence, hold, notice
    manifest = archive.load_verified_manifest(job.manifest_path, job.manifest_hash)
    for entry in next_manifest_entries(job, manifest):
        assert entry.generation == job.generation
        # Revalidate current destruction authority per bounded batch / as required.
        try:
            data.delete_item(
                item=entry.id,
                partition_key=entry.partition_key,
                etag=entry.source_etag,
                match_condition=MatchConditions.IfNotModified,
            )
        except ResourceNotFound:
            reconcile_already_absent(entry)
        except PreconditionFailed:
            record_changed_item_for_reverification(entry)
            continue
        persist_cleanup_checkpoint(job, entry)
```

Exception names and helper objects above are conceptual placeholders, not imported SDK classes. A production implementation must check error codes (404/412 etc.), implement partition fence transaction where required, persist checkpoint safely and reconcile before setting ARCHIVED.

### 13.7 Outbox relay and notification trigger pseudocode

```python
# Cosmos DB Trigger: receive change feed batch from lifecycle-control.
# For each immutable outbox document:
#   publish to lifecycle-notifications with deterministic eventId
#   or route command-continuation events to the management queue
# Return success only after required publishes succeed; replay safely.

# Service Bus Topic Subscription Trigger:
#   load durable notification receipt / attempt
#   validate transition and generation still relevant
#   send via approved provider, with idempotency key if supported
#   persist evidence (accepted / delivered / acknowledged as supported)
#   publish NOTIFICATION_RECEIPT with stable operation ID
#   reconcile crash window between send, receipt persistence and publish
```

### 13.8 Host configuration example

For a compatible Service Bus extension version (verify installed extension bundle/settings): [R2,R20]

```json
{
  "version": "2.0",
  "concurrency": {"dynamicConcurrencyEnabled": false},
  "extensions": {
    "serviceBus": {
      "prefetchCount": 0,
      "maxConcurrentSessions": 8,
      "maxAutoLockRenewalDuration": "00:05:00",
      "autoCompleteMessages": true
    }
  }
}
```

`maxConcurrentSessions` is per scaled instance, not a global cap. Use single-message session dispatch and verify that the installed binding processes one message at a time per session. No long-running archival work should rely solely on auto-lock renewal. Set max delivery count, message TTL, DLQ handling and lock duration intentionally. Configure notification concurrency independently where supported; split into another app only if isolation/scaling requires it. Automatic completion occurs after successful function execution; permanent business failures can be recorded and acknowledged, while poison messages require an approved DLQ strategy.

## 14. Reliability, performance and cost

### 14.1 Recovery scenarios

| Failure | Recovery |
|---|---|
| ZIP trigger repeats / source upload changes | Stable import ID, versioned source and chunk receipts |
| Cosmos writes partially complete | Resume per chunk/item; idempotent create and receipts |
| AI Search and Cosmos disagree | Separate sink status and reconciliation |
| Policy committed but notification not published | Transactional Outbox + Change Feed retry |
| Provider sent but receipt lost | Provider idempotency if available; durable attempt reconciliation; possible duplicate |
| Archive chunk uploaded but checkpoint lost | Deterministic path, check checksum/version, advance checkpoint |
| Archive verification fails | Preserve source, repair export; no deletion |
| Source cleanup partially fails | Resume from verified manifest; conditional delete |
| Late write detected | Quarantine/re-export/verify; do not silently delete |
| Session lock lost | Stop work when detected; fence/ETag/receipts protect mutations; reconcile |
| Poison or stale message replay | Validate generation/intent/receipt; authorized replay tooling |
| Timer delayed or missed | Read policy expiry still enforced; repair scanner catches up |

### 14.2 Error handling

| Code / condition | Behavior |
|---|---|
| 400 | Validate schema, reject permanently |
| 401 / 403 | Alert identity/authorization issue; no blind retry |
| 404 | Interpret in operation context; reconcile absent records |
| 409 | Compare duplicate identity/hash or record conflict |
| 412 | Stale ETag; safe bounded system retry or explicit user conflict |
| 429 | Respect SDK/service retry guidance and Retry-After; throttle workers |
| 408 / 503 / transport failure | Bounded backoff and jitter for idempotent operation |
| Repeated failure | DLQ / failed job, alert and authorized recovery |

Blob Trigger and Service Bus can retry; do not rely on exactly-once execution. [R11,R21,R22]

### 14.3 Capacity planning

| Setting | POC starting point (not a production commitment) |
|---|---|
| Per-instance concurrent sessions | 8 |
| Per-batch internal independent item operations | 8–16, if RU budget permits and fencing valid |
| Query page size | 100–500, measure actual response sizes |
| System ETag retry | Up to 3 for safe retryable system changes |
| Archive jobs per dataset | 1 active job per generation |
| Different dataset jobs | Parallel, throttled |
| Cosmos SDK client | Reuse per process |
| Timer | Every 5 minutes |

`RU_total ≈ N × (scan/read RU + mutation RU)`. For a hypothetical million items, read cost 2 RU and patch cost 5 RU, native TTL reset would consume ~7 million RU; at 2,000 RU/s dedicated budget this is ~58 minutes theoretical, excluding latency/throttling. Logical TTL avoids this full scan/write on renewal. Archive still incurs query/read RU, Blob writes, verification reads, deletes, network/compute, storage and possible AI Search costs. Measure real item sizes, indexing, partition skew, p95 latency and RU charge; reserve capacity for online workloads. No price estimate is asserted without region, tier, throughput and retention data.

## 15. Security and governance

### 15.1 Least privilege

| Permission | Ingestion App | Management App |
|---|---|---|
| Upload/staged Blob access | Read source; write staging | Read staged, access archive as required |
| Business Cosmos data write | No | Scoped create/read/update/delete |
| Control policy/receipt write | No (optional scoped read) | Scoped read/write |
| Service Bus | Send commands | Receive commands; send continuation/notification; receive subscription |
| Archive Blob write/read | No by default | Scoped write/read; separate destruction authorization |
| Notification provider | No | Approved send permission |
| AI Search | Existing scoped role | Lifecycle/index reconciliation role as needed |
| ARM container configuration/delete | No | No by default; separate IaC/operator identity |

Use Managed Identity/Entra ID, private endpoints/network rules where required, scoped data-plane RBAC, encryption and approved secret management. Separate high-privilege operations such as policy shortening, restore, retention exceptions and destructive cleanup; broker-send access alone is not sufficient application authorization. Restrict access to management data and archive manifests. [R23]

### 15.2 Retention, legal hold and archival safeguards

- Logical TTL is an operational access/lifetime deadline, not automatically the legal retention period.
- Archive retention and final deletion are separate policy decisions; migration must not circumvent mandatory deletion.
- Legal hold must prevent prohibited destruction of source and archive; use approved immutability/hold controls where necessary and recheck before destructive steps.
- If requirements demand deletion rather than archive, an approved policy exception must define that distinct lifecycle. Do not archive prohibited data by default.
- Audit who requested renewal/shortening/restore, old and new policy versions, event evidence, manifest hash, job ID, counts, exceptions and completion.
- Audit logs and original files may themselves contain sensitive information; minimize, classify and apply retention.
- Test backup/restore, data residency, encryption, archive recovery objectives and restricted access with security/governance owners. Blob archive alone is not a complete backup/DR strategy.

## 16. Deployment and validation

### 16.1 Implementation roadmap

| Phase | Deliverable |
|---|---|
| 1 — Core POC | Existing Blob integration, session queue, centralized CRUD, policy schema, logical TTL refresh, read gate |
| 2 — Lifecycle | Timer, notification topic, transactional outbox, grace/transition state machine, durable receipts |
| 3 — Archival | Bounded export, manifest, version/hash verification, Blob storage, conditional cleanup, restore |
| 4 — Production hardening | Enforced fencing, security review, failure injection, audit, monitoring, Terraform/CI/CD, load and DR tests |

Do not enable unattended physical deletion in a POC until verification, notification gating, fencing/reconciliation and governance criteria are satisfied. Deploy resources via environment-specific IaC; verify bindings/identities; migrate existing containers to disabled native TTL only after impact review; backfill generation and policy safely; activate writes and reads through the controlled path before enabling scheduler.

### 16.2 Monitoring and alerting

Track import/CRUD/renewal outcomes, queue age/backlog, DLQ depth, session lock loss, 409/412/429 rates, RU by operation/partition, expiry scheduler lag, pending notification age and failure, archive export bytes/count, manifest verification failures, cleanup backlog/late writes, restore duration and policy access denials. Use correlation IDs across Service Bus, Cosmos DB, Blob and provider. Alert on stuck lifecycle states, imminent retention breach, required notification failure, unexpected source disappearance and archive/cleanup mismatches. Define SLOs and escalation owners before production.

### 16.3 Acceptance checklist

- [ ] ZIP upload inserts into approved target containers and preserves existing AI Search behavior.
- [ ] Duplicate ZIP/chunk/message produces no duplicate business effect.
- [ ] Two updates to the same item cannot silently lose a change.
- [ ] Old ZIP does not overwrite newer manual change or resurrect deleted record.
- [ ] Refresh A changes only A policy; no business item rewrites, B unchanged.
- [ ] Ordinary CRUD does not extend logical TTL.
- [ ] Read/search fails closed at expiry even when Timer is delayed.
- [ ] 7/3/1-day warning schedule and grace eligibility work with configured policy.
- [ ] Renewal during grace invalidates old expiry/archive intent and notification receipt.
- [ ] Required notice failure blocks destructive transition; provider acceptance is not misrepresented as human reading.
- [ ] Duplicate notification receipt cannot authorize another transition.
- [ ] Archive includes current mutated data and required original files, not only original ZIP.
- [ ] Missing chunk, mismatched checksum or source count prevents deletion.
- [ ] Partial archive/cleanup crashes recover without loss or unintended duplicate effect.
- [ ] Forced Session lock loss plus late write cannot lead to unarchived deletion.
- [ ] ETag mismatch at cleanup prevents deleting a changed record.
- [ ] Different datasets can process concurrently; same dataset follows valid lifecycle ordering.
- [ ] Legal hold and maximum retention policy are enforced on source and archive.
- [ ] Restore uses new generation, does not expose partial data; stale cleanup cannot delete it.
- [ ] 429 throttling, transient failures and DLQ replay are tested.
- [ ] Unauthorized producer, cross-dataset access and direct read/write bypass are rejected.
- [ ] Archive tier restore is tested if enabled; AI Search lifecycle reconciled.
- [ ] Audit evidence and alerts are available without exposing sensitive payloads.

## 17. Open decisions and limitations

| Decision required | Current proposal / assumption |
|---|---|
| Dataset granularity | One Cosmos business container per independent logical dataset |
| Account/API/language | Cosmos DB for NoSQL, Python Functions V2, single write region baseline |
| Existing ZIP source | Exact code, format, schema and current identity not inspected |
| Partition key and volume | Not yet known; select based on workload and fencing needs |
| Notification channel | Approved email/Teams provider; actual provider and evidence semantics TBD |
| Notice timing | 7/3/1-day warnings, 3-day grace, 24-hour minimum notice example |
| Human approval | Not required by default; configurable per transition |
| Grace semantics | Normal access blocked; authorized refresh before cutoff |
| Initial TTL anchor | Activation after import verification; confirm business rule |
| Archive format/tier | JSONL.GZ, Cool initially; validate recovery requirements |
| Raw binary storage | Prefer Blob references; archive original bytes if required and allowed |
| Retention and legal hold | Must be approved by data governance; no actual policy supplied |
| Exact concurrency guarantee | Session + ETag baseline; strict partition-level fencing design and test required |
| Restore | Explicit authorized command; new generation |
| Existing read/AI Search paths | Need enforcement review to prevent logical TTL bypass |
| Availability/SLO/cost | Requires actual scale, region, workload, recovery targets and Azure configuration |

This is a proposed technical design, not a deployed implementation or an assertion of regulatory compliance. SDK snippets are illustrative; no source code, account settings, actual notification system, load tests or failure-injection results were provided. The final design intentionally supersedes earlier direct-write/HTTP and immediate-delete options. Diagrams use Mermaid and require a compatible renderer (e.g. GitHub or a configured Confluence Mermaid integration).

## 18. References

Official Microsoft documentation for the Azure capabilities used in this proposal. Design-specific time windows, data schemas, workflows and safety gates above are engineering recommendations rather than claims that Azure provides them automatically.

- **R1.** [Expire data with time to live — Azure Cosmos DB](https://learn.microsoft.com/en-us/azure/cosmos-db/time-to-live)
- **R2.** [Azure Service Bus bindings for Azure Functions](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-service-bus)
- **R3.** [Azure Service Bus trigger for Azure Functions](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-service-bus-trigger)
- **R4.** [Timer trigger for Azure Functions](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-timer)
- **R5.** [Azure Blob Storage trigger for Azure Functions](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-storage-blob-trigger)
- **R6.** [Azure Cosmos DB trigger for Azure Functions](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-cosmosdb-v2-trigger)
- **R7.** [Implement the Transactional Outbox pattern using Azure Cosmos DB](https://learn.microsoft.com/en-us/azure/architecture/databases/guide/transactional-out-box-cosmos)
- **R8.** [Transactional batch operations in Azure Cosmos DB](https://learn.microsoft.com/en-us/azure/cosmos-db/transactional-batch)
- **R9.** [Azure Cosmos DB service quotas and default limits](https://learn.microsoft.com/en-us/azure/cosmos-db/concepts-limits)
- **R10.** [Azure Cosmos DB change feed modes](https://learn.microsoft.com/en-us/azure/cosmos-db/change-feed-modes)
- **R11.** [Azure Service Bus message sessions](https://learn.microsoft.com/en-us/azure/service-bus-messaging/message-sessions)
- **R12.** [Azure Service Bus duplicate detection](https://learn.microsoft.com/en-us/azure/service-bus-messaging/duplicate-detection)
- **R13.** [Database transactions and optimistic concurrency control](https://learn.microsoft.com/en-us/azure/cosmos-db/database-transactions-optimistic-concurrency)
- **R14.** [Manage concurrency in Blob Storage](https://learn.microsoft.com/en-us/azure/storage/blobs/concurrency-manage)
- **R15.** [Access tiers for blob data](https://learn.microsoft.com/en-us/azure/storage/blobs/access-tiers-overview)
- **R16.** [Blob rehydration from the archive tier](https://learn.microsoft.com/en-us/azure/storage/blobs/storage-blob-rehydration)
- **R17.** [Azure Blob Storage lifecycle management overview](https://learn.microsoft.com/en-us/azure/storage/blobs/lifecycle-management-overview)
- **R18.** [Azure Cosmos DB partial document update](https://learn.microsoft.com/en-us/azure/cosmos-db/partial-document-update)
- **R19.** [Azure Cosmos DB Python client library](https://learn.microsoft.com/en-us/python/api/overview/azure/cosmos-readme)
- **R20.** [Concurrency in Azure Functions](https://learn.microsoft.com/en-us/azure/azure-functions/functions-concurrency)
- **R21.** [Azure Service Bus dead-letter queues](https://learn.microsoft.com/en-us/azure/service-bus-messaging/service-bus-dead-letter-queues)
- **R22.** [Troubleshoot Azure Cosmos DB 429 exceptions](https://learn.microsoft.com/en-us/azure/cosmos-db/troubleshoot-request-rate-too-large)
- **R23.** [Azure Cosmos DB for NoSQL data-plane security reference](https://learn.microsoft.com/en-us/azure/cosmos-db/reference-data-plane-security)
- **R24.** [Azure Service Bus queues, topics and subscriptions](https://learn.microsoft.com/en-us/azure/service-bus-messaging/service-bus-queues-topics-subscriptions)
- **R25.** [Azure Blob Storage lifecycle management policy structure](https://learn.microsoft.com/en-us/azure/storage/blobs/lifecycle-management-policy-structure)

---

**Final design summary:** Two Azure Function Apps, four trigger types, zero inbound HTTP endpoints. Ingestion publishes commands; one logical writer handles business changes. Each dataset has an independently renewable logical TTL. Lifecycle notification gates precede archival and source deletion. Expired data is exported to a dedicated Blob container, verified, and then conditionally removed from Cosmos DB. Durable receipts, outbox, session ordering, ETag, generation and tested fencing/reconciliation form the concurrency and reliability strategy.
