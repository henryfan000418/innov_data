# Azure Cosmos DB — System Architecture Options

**Architecture design | English | Proposed design**

## 1. Overview

Both options support event-driven ZIP ingestion, Cosmos DB CRUD, independent container-level logical TTL refresh, pre-transition notifications, verified archival to Azure Blob Storage, and authorized restoration. Neither option requires an HTTP-triggered Function endpoint.

- **Option A — Direct Cosmos DB Ingestion:** the existing Unzip Function writes directly to Cosmos DB; a second Function App manages CRUD and lifecycle operations.
- **Option B — Service Bus Driven Cosmos DB Ingestion:** the Unzip Function extracts and stages files and publishes ingestion commands; the Cosmos Service Bus Function performs all database writes.

Both retain Azure AI Search integration and use a shared lifecycle policy model. The diagrams describe proposed components, not an already deployed system.

## 2. Option A — Direct Cosmos DB Ingestion

### 2.1 System architecture

```mermaid
flowchart TD
    UP[ZIP File Upload] --> BL[(Upload Blob Container)]
    USER[Internal Applications] --> CQ

    subgraph APP1["Function App 1 - Data Ingestion"]
        BT[Blob Trigger] --> UZ[Unzip and Validate]
        UZ --> DT[Data Transformation]
        DT --> DI[Direct Cosmos DB Insert]
    end
    BL --> BT
    DT --> SEARCH[Azure AI Search]

    subgraph SB["Azure Service Bus"]
        CQ[Session-enabled Command Queue]
        NT[Lifecycle Notification Topic]
        CQ -. Failed messages .-> DLQ[Dead Letter Queue]
    end

    subgraph APP2["Function App 2 - Cosmos DB Management"]
        ST[Service Bus Queue Trigger] --> CD[Command Dispatcher]
        CD --> CR[CRUD Handler]
        CD --> TR[TTL Refresh Handler]
        CD --> LM[Lifecycle Manager]
        CD --> RH[Restore Handler]
        TT[Timer Trigger]
        CF[Cosmos DB Change Feed Trigger]
        NW[Notification Subscription Trigger]
        AW[Archive Handler] --> AV[Archive Verification]
        AV --> DG[Pre-delete Notification Gate]
        DG --> CL[Cleanup Handler]
    end
    CQ --> ST
    NT --> NW

    subgraph WC["Shared Write Coordination"]
        WA[Write Admission and Job Registration]
        WB[Write Barrier and Active Job Tracking]
        FC[Enforced Fencing and ETag]
        GI[Generation and Idempotency]
        WA --> FC --> GI
    end
    DI --> WA
    CR --> WA
    RH --> WA
    LM --> WB
    WB -->|Writers drained and fenced| AW

    subgraph COSMOS["Azure Cosmos DB for NoSQL"]
        subgraph DATA["Business Data Containers - Native TTL Off"]
            D1[(Container A)]
            D2[(Container B)]
            D3[(Container C)]
        end
        subgraph CTRL["Lifecycle Control Container - Shared Partition per Target"]
            PO[Container Policy Documents]
            OB[Notification Outbox Documents]
            OR[Operation Receipts]
        end
        JOB[(Operation Jobs)]
        AUD[(Audit Logs)]
    end
    GI --> DATA
    WA <--> PO
    WB <--> JOB
    FC --> DATA
    TR --> PO
    LM --> PO
    LM --> OB
    LM -->|Pre-archive notification gate| WB
    DG <--> PO
    CD --> OR
    CD --> AUD
    TT -->|Scan lifecycle deadlines| PO
    TT -->|Publish lifecycle commands| CQ
    OB --> CF --> NT
    NW --> NOTIFY[Email / Teams / Internal Systems]
    NW -->|Notification receipt command| CQ
    DATA -->|Export frozen generation| AW

    subgraph ARC["Azure Blob Archive Storage"]
        AB[(Archived Datasets)]
        MF[Archive Manifest and Checksums]
        AB --- MF
    end
    AW --> AB
    AB --> AV
    CL -->|Conditional deletion of verified items| DATA
    AB --> RH
    LM -. Lifecycle access and index synchronization .-> SEARCH

    classDef azure fill:#0078D4,stroke:#005A9E,color:#FFFFFF
    classDef storage fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E
    classDef messaging fill:#EDE9FE,stroke:#7C3AED,color:#4C1D95
    classDef control fill:#FEF3C7,stroke:#D97706,color:#78350F
    classDef archival fill:#DCFCE7,stroke:#16A34A,color:#14532D
    class BT,ST,TT,CF,NW,SEARCH azure
    class BL,D1,D2,D3,JOB,AUD storage
    class CQ,NT,DLQ messaging
    class WA,WB,FC,GI,PO,OB,OR,DG control
    class AW,AV,CL,AB,MF,RH archival
```

### 2.2 Simplified architecture

```mermaid
flowchart TD
    B[ZIP Upload to Blob Storage] --> U[Unzip Function App]
    U --> I[Direct Insert]
    U --> S[Azure AI Search]
    A[Internal Applications] --> Q[Service Bus Command Queue]
    Q --> M[Cosmos Management Function App]
    T[Timer Trigger] --> M
    I --> W[Shared Write Admission and Fencing]
    M --> W
    W --> D[(Cosmos DB Business Containers)]
    M <--> P[(Lifecycle Control)]
    M --> N[Lifecycle Notification Service]
    D -->|Export and Verify| Z[(Blob Archive)]
    M -->|Conditional Cleanup| D
```

### 2.3 Component responsibilities

| Component | Responsibility |
|---|---|
| Unzip Function App | Extract ZIP files, validate and transform data, directly insert into Cosmos DB, retain the existing AI Search integration. |
| Cosmos Management Function App | Execute CRUD, refresh TTL, coordinate lifecycle transitions, notifications, archival, cleanup and restoration. |
| Service Bus | Deliver management commands and provide session-based ordering for queued operations. |
| Shared write coordination | Enforce admission, track in-flight jobs, drain and fence writers before archival. |
| Lifecycle Control | Maintain independent container policies, notification outbox documents and operation receipts. |
| Archive Storage | Retain verified snapshots and required original files. |

### 2.4 Concurrency and write barrier

A simple read of the policy followed by an insert is insufficient: the policy can change between the two operations. Both Function Apps must use the same enforced write protocol.

```mermaid
sequenceDiagram
    participant U as Unzip Function
    participant P as Lifecycle Control
    participant D as Business Container
    participant M as Management Function
    U->>P: Atomically register write job if admission is open
    P-->>U: Admission granted for generation and fence
    M->>P: Close admission after pre-archive notification
    U->>D: Conditional write using enforced partition fence
    U->>P: Record job completion
    M->>P: Drain and reconcile registered write jobs
    M->>D: Advance or close partition fences
    M->>D: Export frozen generation
    Note over M,D: Verify archive and pre-delete notice before cleanup
```

Use ETags for conditional item modifications, deterministic IDs for inserts, durable operation receipts for idempotency, generation-scoped identities, and tombstones to prevent stale ZIP retries from recreating deleted items. Register write jobs and check admission atomically in the lifecycle-control logical partition. A durable job record is required; a counter alone cannot prove that all writes have completed.

For strict fencing, the actual business write must validate a fence in its own logical partition atomically with the write (for example, a conditional fence update and business mutation in a transactional batch). A token stored only in the policy is not sufficient. Partition enrollment must be controlled, and ambiguous or expired jobs must be reconciled before archival. If this cannot be enforced, do not claim a guaranteed frozen snapshot.

## 3. Option B — Service Bus Driven Cosmos DB Ingestion

### 3.1 System architecture

```mermaid
flowchart TD
    UP[ZIP File Upload] --> BL[(Upload Blob Container)]
    USER[Internal Applications] --> CQ

    subgraph APP1["Function App 1 - Unzip Service"]
        BT[Blob Trigger] --> UZ[Unzip and Validate]
        UZ --> PS[Save Extracted Files]
        PS --> PUB[Publish Ingestion Command]
    end
    BL --> BT
    PS --> PB[(Processed Blob Container)]
    PUB -->|Blob reference and metadata| CQ

    subgraph SB["Azure Service Bus"]
        CQ[Session-enabled Command Queue]
        CQ --> S1[Container A Session]
        CQ --> S2[Container B Session]
        CQ --> S3[Container C Session]
        NT[Lifecycle Notification Topic]
        CQ -. Failed messages .-> DLQ[Dead Letter Queue]
    end

    subgraph APP2["Function App 2 - Cosmos Service Bus Management"]
        ST[Service Bus Queue Trigger] --> CD[Command Dispatcher]
        CD --> PV[Policy and Generation Validation]
        PV --> CC[Concurrency and Idempotency Control]
        CC --> IH[Ingestion Handler]
        CC --> CR[CRUD Handler]
        CC --> TR[TTL Refresh Handler]
        CC --> LM[Lifecycle Manager]
        CC --> RH[Restore Handler]
        IH --> IX[AI Search Integration]
        TT[Timer Trigger]
        CF[Cosmos DB Change Feed Trigger]
        NW[Notification Subscription Trigger]
        LM -->|Pre-archive notice and write barrier| AW[Archive Handler]
        AW --> AV[Archive Verification]
        AV --> DG[Pre-delete Notification Gate]
        DG --> CL[Cleanup Handler]
    end
    S1 --> ST
    S2 --> ST
    S3 --> ST
    PB -->|Retrieve extracted files| IH
    IX --> SEARCH[Azure AI Search]
    NT --> NW

    subgraph COSMOS["Azure Cosmos DB for NoSQL"]
        subgraph DATA["Business Data Containers - Native TTL Off"]
            D1[(Container A)]
            D2[(Container B)]
            D3[(Container C)]
        end
        subgraph CTRL["Lifecycle Control Container - Shared Partition per Target"]
            PO[Container Policy Documents]
            OB[Notification Outbox Documents]
            OR[Operation Receipts]
        end
        JOB[(Operation Jobs)]
        AUD[(Audit Logs)]
    end
    IH --> DATA
    CR --> DATA
    RH --> DATA
    PV <--> PO
    CC <--> OR
    CC <--> JOB
    TR --> PO
    LM --> PO
    LM --> OB
    DG <--> PO
    CD --> AUD
    TT -->|Scan lifecycle deadlines| PO
    TT -->|Publish lifecycle commands| CQ
    OB --> CF --> NT
    NW --> NOTIFY[Email / Teams / Internal Systems]
    NW -->|Notification receipt command| CQ
    DATA -->|Export frozen generation| AW

    subgraph ARC["Azure Blob Archive Storage"]
        AB[(Archived Datasets)]
        MF[Archive Manifest and Checksums]
        AB --- MF
    end
    AW --> AB
    AB --> AV
    CL -->|Conditional deletion of verified items| DATA
    AB --> RH
    LM -. Lifecycle access and index synchronization .-> SEARCH

    classDef azure fill:#0078D4,stroke:#005A9E,color:#FFFFFF
    classDef storage fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E
    classDef messaging fill:#EDE9FE,stroke:#7C3AED,color:#4C1D95
    classDef control fill:#FEF3C7,stroke:#D97706,color:#78350F
    classDef archival fill:#DCFCE7,stroke:#16A34A,color:#14532D
    class BT,ST,TT,CF,NW,SEARCH azure
    class BL,PB,D1,D2,D3,JOB,AUD storage
    class CQ,S1,S2,S3,NT,DLQ messaging
    class PV,CC,PO,OB,OR,DG control
    class AW,AV,CL,AB,MF,RH archival
```

### 3.2 Simplified architecture

```mermaid
flowchart TD
    B[ZIP Upload to Blob Storage] --> U[Unzip Function App]
    U --> P[(Processed Blob Storage)]
    U -->|Publish blob reference| Q[Session-enabled Service Bus Queue]
    A[Internal Applications] --> Q
    Q --> M[Cosmos Service Bus Function App]
    P -->|Read extracted files| M
    M --> D[(Cosmos DB Business Containers)]
    M <--> L[(Lifecycle Control)]
    T[Timer Trigger] --> M
    M --> S[Azure AI Search]
    M --> N[Lifecycle Notification Service]
    D -->|Export and Verify| Z[(Blob Archive)]
    M -->|Conditional Cleanup| D
```

### 3.3 Component responsibilities

| Component | Responsibility |
|---|---|
| Unzip Function App | Extract and validate ZIP files, stage files in Blob Storage, publish ingestion commands; no direct Cosmos DB writes. |
| Processed Blob Container | Store extracted files referenced by commands (Claim Check Pattern). |
| Service Bus | Deliver ingestion and management commands and coordinate container sessions. |
| Cosmos Service Bus Function App | Own data transformation, ingestion, CRUD, TTL refresh, lifecycle management, archive and restore. |
| Lifecycle Control | Maintain independent policies, notification outbox and operation receipts. |
| Archive Storage | Retain verified snapshots and required original files. |

Example ingestion command:

```json
{
  "operationId": "import-001-chunk-001",
  "operation": "BULK_INSERT",
  "databaseId": "application-db",
  "containerId": "dataset-a",
  "expectedGeneration": 1,
  "payload": {
    "blobContainer": "processed",
    "blobPath": "import-001/customers.json",
    "blobVersionId": "source-version",
    "checksum": "sha256-example"
  }
}
```

Set the Service Bus `MessageId` to the operation ID and `SessionId` to a canonical database/container identifier. Generation information must be supplied by an authorized import context or explicitly bound by the management service under a validated import registration. The Unzip Function does not require database write access to obtain this context.

### 3.4 Session-based concurrency

```mermaid
flowchart LR
    Q[Command Queue] --> A1[Session A: Insert] --> A2[Update] --> A3[TTL Refresh]
    Q --> B1[Session B: Insert] --> B2[Delete] --> B3[Update]
    Q --> C1[Session C: Update] --> C2[Archive] --> C3[Cleanup]
    A3 --> D[(Cosmos DB)]
    B3 --> D
    C3 --> D
```

Process one command at a time within each session while allowing different sessions to run concurrently. Break large imports and archives into bounded, checkpointed commands. Service Bus session locks do not guarantee exactly-once execution and cannot fence a worker that continues after lock loss; use conditional writes, durable receipts, generation checks and enforceable fencing where strict isolation is required. All business mutation paths must respect the same admission barrier.

## 4. Shared Data Lifecycle Architecture

```mermaid
flowchart TD
    A[ACTIVE] --> B[Monitor Logical TTL]
    B --> C{Approaching Expiration?}
    C -->|No| B
    C -->|Yes| D[Send Expiration Warning]
    D --> E{TTL Refresh Requested?}
    E -->|Yes| F[Conditional Policy Update]
    F --> A
    E -->|No| G{TTL Expired?}
    G -->|No| B
    G -->|Yes| H[GRACE PERIOD - Normal Access Blocked]
    H --> I{Refresh Before Cutoff?}
    I -->|Yes| F
    I -->|No and grace ended| J[ARCHIVE PENDING - Pre-archive Notification]
    J --> K{Notification Requirement Satisfied?}
    K -->|No| L[Pause and Escalate]
    L --> J
    K -->|Yes| M[Close Write Admission]
    M --> N[Drain and Fence Active Writers]
    N --> O[ARCHIVING]
    O --> P[Export Current Data to Blob]
    P --> Q{Archive Verified?}
    Q -->|No| R[Retry and Alert]
    R --> P
    Q -->|Yes| S[ARCHIVE VERIFIED]
    S --> T[DELETE PENDING - Pre-deletion Notification]
    T --> U{Notification and Governance Checks Passed?}
    U -->|No| V[Pause Deletion and Escalate]
    V --> T
    U -->|Yes| W[DELETING]
    W --> X[Conditional Cosmos DB Cleanup and Reconciliation]
    X --> Y[ARCHIVED]
    Y --> Z[Completion Notification]
    Y --> RA[Authorized Restore Request]
    RA --> RN[Pre-restore Notification and Approval]
    RN --> RB[RESTORING]
    RB --> RC[Initialize and Verify New Generation]
    RC --> A
```

### 4.1 Logical TTL

Native Cosmos DB TTL is item-based and tied to the item's last modification timestamp (`_ts`). Disable native TTL for business containers to prevent deletion before notification and archival. Instead, maintain a policy document for every business container.

```mermaid
flowchart TD
    M[Management Function] -->|Refresh A only| PA
    subgraph L["Lifecycle Control Container"]
        PA[Policy A: expiresAt and version]
        PB[Policy B: expiresAt and version]
        PC[Policy C: expiresAt and version]
    end
    PA -. Governs .-> A[(Container A)]
    PB -. Governs .-> B[(Container B)]
    PC -. Governs .-> C[(Container C)]
```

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
  "lastRefreshedAt": "2026-12-01T00:00:00Z",
  "expiresAt": "2026-12-31T00:00:00Z",
  "gracePeriodSeconds": 259200,
  "legalHold": false,
  "notificationPolicy": {
    "reminderDays": [7, 3, 1],
    "requireNotificationReceipt": true,
    "requireHumanApproval": false
  },
  "archivePolicy": {
    "destinationContainer": "archived-datasets",
    "format": "jsonl.gz",
    "accessTier": "Cool",
    "deleteSourceAfterVerification": true
  },
  "pendingTransition": null,
  "archiveMetadata": null
}
```

The refresh handler validates status, allowed refresh window, generation, policy version, authorization and retention limits, then conditionally updates `expiresAt = refreshTime + ttlSeconds`, `lastRefreshedAt` and `policyVersion`. Use a fixed operation timestamp for retries; do not inadvertently shorten the current expiration or extend beyond the retention maximum. Atomically record the operation receipt and notification outbox entry with the policy update when required.

**Refresh complexity: O(1) relative to business item count.** One policy update, zero business item updates; additional control-document writes are constant-sized. Physical archival and cleanup still scale with dataset size.

A Timer Trigger scans policy deadlines rather than scanning business containers. All normal reads and writes, including search access, must enforce logical expiration independently of timer delays. During the grace period, normal access remains blocked while authorized refresh is allowed until the configured cutoff. Once archival admission is closed, ordinary refresh is rejected; restoration is a separate operation.

### 4.2 Reliable lifecycle notifications

```mermaid
flowchart TD
    L[Lifecycle Manager] --> TX[Transactional Batch]
    TX --> P[Pending Transition in Policy]
    TX --> O[Immutable Notification Outbox Event]
    O --> C[Cosmos DB Change Feed Trigger]
    C --> S[Service Bus Notification Topic]
    S --> N[Notification Subscription Worker]
    N --> U[Email / Teams / Internal Systems]
    N --> R[Notification Receipt Command]
    R --> Q[Management Command Queue]
    Q --> V[Validate Transition ID, Generation and Policy Version]
    V --> G{Notification and Approval Requirements Met?}
    G -->|Yes| E[Authorize Actual Transition]
    G -->|No| H[Pause, Retry and Escalate]
```

Store policy, outbox and operation receipts in the **same physical control container and logical partition** to enable atomic transactional batches. A partition key such as `/containerId` works if container identifiers are unique within the managed database; otherwise use a canonical database/container key. The change feed relay and notification worker must tolerate duplicate delivery.

| Event | Timing |
|---|---|
| TTL_EXPIRING | Example: 7, 3 and 1 day before expiry |
| EXPIRATION_PLANNED | Before planned expiration transition |
| TTL_REFRESHED | After successful refresh |
| ARCHIVE_PLANNED | Before archival |
| ARCHIVE_FAILED | On export or verification failure |
| ARCHIVE_VERIFIED | After verified export |
| DELETE_PLANNED | Before source cleanup |
| ARCHIVE_COMPLETED | After successful cleanup |
| RESTORE_PLANNED | Before authorized restoration |
| RESTORE_COMPLETED | After successful restoration |

Define the notification gate precisely: provider acceptance, delivery confirmation and human acknowledgment are different. Do not assume a provider acceptance means a person read the message. Use versioned transition IDs and idempotent event IDs to prevent stale notification receipts authorizing new transitions. Notification failure must not silently extend logical access. Pause and escalate destructive work subject to mandatory retention/deletion rules. Human approval can be configured separately from notification requirements.

### 4.3 Archival and restoration

```mermaid
flowchart LR
    A[(Cosmos DB)] -->|Export frozen generation| B[(Blob Cool or Cold)]
    B --> V[Verify counts, identities, checksums and manifest]
    V --> N[Pre-delete Notification Gate]
    N --> D[Conditional Source Cleanup]
    B -->|Optional Blob lifecycle tiering| C[(Blob Archive Tier)]
    B --> R[Authorized Restore]
    C -->|Rehydrate first| R
    R --> G[(Cosmos DB New Generation)]
```

Use deterministic archive paths, immutable/version-pinned files, checksums and a completion manifest. Archive the latest Cosmos DB state, not merely the originally uploaded ZIP. Preserve original files if necessary for recovery. Validate record counts, item IDs, partition keys, generation, item ETags, blob versions and content checksums. Delete only the exact verified source versions after the notification and governance gates. If an ETag changes or reconciliation finds a late record, stop and reconcile rather than deleting an unarchived version.

Example storage layout:

```text
archived-datasets/
  application-db/
    dataset-a/
      generation-001/
        manifest.json
        policy.json
        data-00001.jsonl.gz
        data-00002.jsonl.gz
        original-files/
```

Archive and cleanup span separate Azure services, so use a checkpointed saga rather than assuming a shared transaction. Keep verified archives protected against mutation or deletion during cleanup. On restoration, initialize a new generation, verify restored data, synchronize AI Search, then enable normal access. Cool and Cold are online tiers; Archive is offline and requires rehydration.

## 5. Architecture Comparison

| Evaluation criterion | Option A — Direct Ingestion | Option B — Service Bus Ingestion |
|---|---|---|
| Function Apps | 2 | 2 |
| Cosmos DB writing apps | 2 | 1 logical writer |
| HTTP-triggered endpoints | None required | None required |
| Unzip direct insert | Yes | No |
| Ingestion latency | Generally lower scheduling overhead | Additional messaging overhead |
| Existing code modification | Typically lower | Typically higher |
| Application coupling | Higher | Lower |
| Cross-app write coordination | Required | No independent ingestion writer |
| Concurrency complexity | Higher | Lower, but not eliminated |
| Container-level ordering | Additional shared coordination required | Service Bus Sessions for all commands |
| Scaling | Independent apps; shared write admission | Independent apps; parallel sessions |
| Failure recovery | Distributed | Centralized command handling |
| Database write permissions | Both apps | Management app only |
| Logical TTL refresh | O(1) | O(1) |
| Pre-transition notifications | Supported | Supported |
| Verified Blob archival | Supported | Supported |
| Restore to a new generation | Supported | Supported |

## 6. Resource and Trigger Inventory

| Azure component | Option A | Option B |
|---|---|---|
| Unzip Function App | 1 | 1 |
| Cosmos Management Function App | 1 | 1 |
| Blob Trigger | Yes | Yes |
| Service Bus Queue Trigger | Yes | Yes |
| Timer Trigger | Yes | Yes |
| Cosmos DB Change Feed Trigger | Yes | Yes |
| Service Bus Topic Subscription Trigger | Yes | Yes |
| Session-enabled command queue | 1 | 1 |
| Notification topic and subscription(s) | 1 topic | 1 topic |
| Business Cosmos DB containers | As required | As required |
| Lifecycle Control container | 1 | 1 |
| Operation Jobs and Audit Logs containers | As required | As required |
| Upload Blob container | 1 | 1 |
| Processed Blob container | Optional | Recommended |
| Archive Blob container | 1 | 1 |
| Change Feed lease container | Required | Required |
| Azure AI Search | Existing integration | Existing integration |
| Shared cross-app write protocol | Required | Centralized protocol |

There are four trigger families (Blob, Service Bus, Timer, Cosmos DB), with two Service Bus trigger bindings. Apply Managed Identity, scoped RBAC, monitoring, retry policies, dead-letter handling, and audit logging to both designs.

## 7. Recommendation and Open Decisions

**Option B is recommended for long-term production deployment** because centralized database write ownership simplifies coordination between ingestion, CRUD, TTL refresh and archival. Option A remains appropriate when preserving direct insertion and minimizing refactoring are more important, provided shared write fencing is enforceable.

Assumptions and items requiring validation:

- Single-write-region Cosmos DB baseline; multi-region writes require separate conflict-resolution design.
- All access paths are controlled, including AI Search and direct database readers.
- Native TTL is disabled on managed business containers.
- The 7/3/1-day warnings, three-day grace period, Cool tier and no default human approval are illustrative, configurable choices, not confirmed business requirements.
- Option B places AI Search integration in the management app to keep Unzip extraction-only; retaining a separate existing integration is possible if it follows lifecycle restrictions.
- Container sessions are not a substitute for enforceable fencing under lock loss. Validate partition enrollment, job reconciliation, duplicate delivery and stale-worker handling.
- Validate notification channels and receipt semantics, legal holds, mandatory retention/deletion deadlines, archive protection and restoration procedures with the responsible governance teams.
- No deployment, load testing or Mermaid renderer testing has been performed for this proposed architecture. Rendering requires a Mermaid-compatible Markdown viewer.

## 8. Microsoft Documentation

- [Azure Cosmos DB time to live](https://learn.microsoft.com/en-us/azure/cosmos-db/time-to-live)
- [Optimistic concurrency control](https://learn.microsoft.com/en-us/azure/cosmos-db/database-transactions-optimistic-concurrency)
- [Transactional batch](https://learn.microsoft.com/en-us/azure/cosmos-db/transactional-batch)
- [Service Bus sessions](https://learn.microsoft.com/en-us/azure/service-bus-messaging/message-sessions)
- [Service Bus trigger](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-service-bus-trigger)
- [Blob trigger](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-storage-blob-trigger)
- [Timer trigger](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-timer)
- [Cosmos DB change feed with Azure Functions](https://learn.microsoft.com/en-us/azure/cosmos-db/change-feed-functions)
- [Claim Check pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/claim-check)
- [Blob access tiers](https://learn.microsoft.com/en-us/azure/storage/blobs/access-tiers-overview)
- [Blob lifecycle management](https://learn.microsoft.com/en-us/azure/storage/blobs/lifecycle-management-overview)

