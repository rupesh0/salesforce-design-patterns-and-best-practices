# Apex Enterprise Patterns

**Category:** `01-apex-architecture`  
**Core Concepts:** Service Layer, Domain Layer, Selector Layer, Unit of Work, Application Factory, Transaction & Locking Discipline  
**Target Scale:** Multi-module enterprise orgs, managed packages, Large Data Volume (LDV) environments, and high-concurrency teams

---

## 1. The Problem Being Solved: Anatomy of Failure in Unlayered Apex

In small Salesforce orgs, coupling business logic to triggers, `@AuraEnabled` controllers, and ad-hoc helper classes appears fast—until the codebase meets enterprise reality: **200-record trigger chunks, concurrent users editing shared parent records, multi-object transactions, strict FLS/CRUD enforcement, and multiple entry points (LWC, Batch, Queueable, REST, Platform Events).**

### What Actually Breaks in Production (200-Record Trace)

Consider a typical unlayered enterprise workflow when a user bulk-inserts 200 child records (`Child__c`) tied to shared parent (`Parent__c`) and grandchild (`Detail__c`) records via a UI grid or Data Loader:

1. **Entry Point (`ChildTrigger`):** Fires `after insert` with 200 records and delegates to an uncoordinated trigger helper class.
2. **Helper A (Parent Rollup):** Queries `Parent__c` (SOQL #1), iterates over parent IDs, queries child records inside a nested helper (SOQL #2..#N), and executes `update` on parents (DML #1).
3. **Cascade Trigger (`ParentTrigger`):** Updating `Parent__c` fires `ParentTrigger`, which invokes another helper that queries `Detail__c`, updates `Detail__c` (DML #2), triggers `DetailTrigger`, re-queries `Parent__c`, and updates `Parent__c` again (DML #3)—**re-entering `ParentTrigger` recursively**.
4. **Duplicate ID Crash:** A second independent helper on the same trigger updates a different field on overlapping `Parent__c` records and adds them to a separate `List<SObject>` or builds an un-deduplicated update list -> **`System.ListException: Duplicate id in list`**.
5. **Lock Contention (`UNABLE_TO_LOCK_ROW`):** Meanwhile, a concurrent user or batch job locks `Parent__c` first and then updates `Child__c`, while the first transaction locked `Child__c` first and then tried to lock `Parent__c`. Lock acquisition order is inverted -> **deadlock / row lock timeout after 10 seconds**.
6. **Ghost Side Effects:** A validation failure on record #187 rolls back database changes via `Savepoint`—but an earlier *Publish Immediately* Platform Event or uncoordinated asynchronous notification already escaped the transaction boundary.

### Governor Limit Budget Preservation

Salesforce enforces strict per-transaction governor limits. Enterprise layering exists primarily to keep multi-object, bulkified transactions predictably inside these bounds:

| Governor Limit | Sync Limit | Async Limit | How Naive Apex Exhausts It | How Enterprise Patterns Protect It |
| :--- | :---: | :---: | :--- | :--- |
| **SOQL Queries** | 100 | 200 | Helpers independently query the same parent/child objects | **Selector Layer** fetches required graph once upfront per transaction |
| **SOQL Rows** | 50,000 | 50,000 | Unbounded queries without selective filters or limits | **Selector** enforces selective `Set<Id>` filters, projections, and limits |
| **DML Statements** | 150 | 150 | Each helper executes its own `insert` / `update` / `delete` | **Unit of Work** batches all DML into 1 statement per `SObjectType` per operation |
| **DML Rows** | 10,000 | 10,000 | Cascading redundant trigger updates on untouched records | **Domain Dirty Checking** registers updates only when relevant field values actually change |
| **CPU Time** | 10,000 ms | 60,000 ms | Repeated loops, JSON serialization, trigger recursion cascades | **Service + Domain** computes once in memory; UoW commits once |
| **Heap Size** | 6 MB | 12 MB | Selectors blindly loading 60+ fields & subqueries on 10k rows | **Scoped Field Projections** + **CQRS Read DTOs** keep payloads minimal |

---

## 2. Architectural Topology & Dependency Rules

Enterprise Apex architecture organizes code into a **Strict Directed Acyclic Graph (DAG)** of layers. Every layer has one clear responsibility and strict rules on what it may call.

```mermaid
flowchart TD
    subgraph EntryPoints["Entry Points (Thin Adapters Only)"]
        LWC["LWC @AuraEnabled Controller<br/>(with sharing, DTO mapping, AuraHandledException)"]
        TRG["Apex Trigger<br/>(One per SObject -> Domain Dispatch)"]
        BAT["Batch / Queueable Apex<br/>(Scope chunking & UoW per chunk)"]
        API["@RestResource / Callable<br/>(Auth, HTTP/Action routing)"]
    end

    subgraph Factory["Application Factory / DI Container"]
        APP["Application Registry<br/>(Custom Metadata Bindings + Test Mock Overrides)"]
    end

    subgraph Core["Enterprise Pattern Layers"]
        SVC["Service Layer<br/>(Business Workflow, Transaction Boundary,<br/>Sync/Async Threshold, Cross-Object Coordination)"]
        DOM["Domain Layer<br/>(Single-SObject State Machine, Invariants,<br/>Field Defaults, Dirty Detection, Trigger Lifecycle)"]
        SEL["Selector Layer<br/>(Centralized SOQL, Projection Profiles,<br/>Deterministic Locking, Security Mode)"]
        UOW["Unit of Work<br/>(Dependency-Ordered DML, Field-Level Dirty Merge,<br/>Savepoint Rollback, Post-Commit Event Deferral)"]
    end

    DB[("Salesforce Database & Event Bus")]

    LWC --> SVC
    BAT --> SVC
    API --> SVC
    TRG --> DOM

    SVC <--> APP
    SVC --> SEL
    SVC --> DOM
    SVC --> UOW

    SEL --> DB
    UOW --> DB
```

### Layer Dependency Matrix (Strict Rules)

| Caller \ Target | Entry Point | Service | Domain | Selector | Unit of Work | Direct SOQL / DML |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Entry Point (LWC/REST/Batch)** | No | **Yes** | Via Trigger only | Read-only DTOs* | No | **No** |
| **Service Layer** | No | Avoid circularity | **Yes** | **Yes** | **Yes** | **No** |
| **Domain Layer** | No | Rare (async/events) | Same object helpers | Avoid (pass data in) | **Yes (passed in)** | **No** |
| **Selector Layer** | No | No | No | Base / shared fragments | No | **SOQL only** |
| **Unit of Work** | No | No | No | No | No | **DML / Savepoint only** |

*\*For read-only high-density LWC grids rendering thousands of rows, controllers may call a dedicated read-only Query/Read-Model Service or Selector returning lightweight DTOs rather than hydrating full Domain models.*

### End-to-End Transaction Sequence

```mermaid
sequenceDiagram
    autonumber
    participant Caller as LWC / REST / Batch
    participant Svc as Service Implementation
    participant Sel as Parent Selector
    participant Dom as Parent Domain
    participant UoW as Unit of Work
    participant DB as Salesforce DB / EventBus

    Caller->>Svc: executeOperation(requests, options)
    Svc->>Sel: selectWithLock(parentIds)
    Note over Sel,DB: ORDER BY Id ASC FOR UPDATE<br/>prevents lock-inversion deadlocks
    Sel->>DB: SOQL WITH USER_MODE
    DB-->>Sel: Locked Parent & Aggregate Data
    Sel-->>Svc: Map<Id, SObject>

    Svc->>Dom: newInstance(parents)
    Svc->>Dom: validateBusinessInvariants()
    Dom-->>Svc: Validated (or returns/throws Domain errors)

    loop Each Request in Bulk
        Svc->>UoW: registerNew(childRecord, ParentLookup, parentRecord)
    end
    Svc->>Dom: applyParentRollupChanges(deltas, uow)
    Dom->>UoW: registerDirty(parentRecord, dirtyFields)
    Note over UoW: Merges dirty fields by Id into Map<Id, SObject><br/>Prevents Duplicate ID ListException

    Svc->>UoW: registerPublishAfterSuccess(domainEvent)
    Svc->>UoW: commitWork()
    UoW->>DB: Database.setSavepoint()
    UoW->>DB: Insert (Parent -> Child), Update (Id-Sorted), Delete (Child -> Parent)
    alt All DML & IDoWork Succeeds
        UoW->>DB: EventBus.publish(afterSuccessEvents)
        UoW-->>Svc: Commit Complete
        Svc-->>Caller: Structured Result (Success)
    else Any DML or IDoWork Fails
        UoW->>DB: Database.rollback(sp)
        UoW->>DB: EventBus.publish(afterFailureAuditEvents)
        UoW-->>Svc: Rethrows Exception
        Svc-->>Caller: Translated Exception / Failure Outcome
    end
```

---

## 3. Deep-Dive Layer Blueprint (Architectural Specification)

Each layer in Apex Enterprise Patterns solves a distinct set of failure modes. Below is the detailed engineering specification of what each layer must guarantee at enterprise scale.

### 3.1 Industrial-Strength Unit of Work

A naive Unit of Work simply maintains lists of records and runs `insert`/`update`/`delete`. In production enterprise transactions, an industrial-strength Unit of Work must enforce five guarantees:

1. **Deterministic Topological Commit Order:**  
   - **Inserts** execute in strict **parent-to-child** dependency order (`sObjectTypes` list order), resolving pending parent-child lookup IDs dynamically immediately after each parent `Database.insert` returns generated Salesforce IDs.
   - **Updates** execute after inserts in deterministic **`Id`-sorted order**.
   - **Deletes** execute in **reverse dependency order** (children before parents), also sorted by `Id`.
2. **Field-Level Dirty Record Merging (Eliminating Duplicate ID Crashes):**  
   If Domain Policy A modifies `Field_A__c` on a record and Domain Policy B modifies `Field_B__c` on the **same** record ID during one transaction, staging two separate entries in a `List<SObject>` throws `System.ListException: Duplicate id in list`.  
   An enterprise Unit of Work indexes dirty records in `Map<Schema.SObjectType, Map<Id, SObject>>`, creates a clean `sObjType.newSObject(record.Id)` shell, and merges **only explicitly designated dirty fields** (`registerDirty(record, dirtyFields)`). This also prevents read-only formula fields or stale in-memory values from overwriting concurrent database columns or failing FLS checks.
3. **Deterministic `Id` Ordering to Reduce Deadlocks:**  
   Before executing `Database.update` or `Database.delete`, sorting staged IDs ascending (`Id ASC`) ensures concurrent transactions touching overlapping records acquire row locks in identical order.
4. **Rollback-Safe `Savepoint` + Segregated Event Queues:**  
   - Wraps the entire commit cycle inside one `Database.setSavepoint()` / `Database.rollback(sp)`.
   - Defers non-DML callbacks (`IDoWork`) until after DML succeeds.
   - Segregates **Success Events** (*Publish After Commit*, emitted only after all DML and `IDoWork` succeed) from **Failure Audit Events** (*Publish Immediately*, emitted inside the `catch` block *after* `Database.rollback(sp)` so audit telemetry survives transaction rollback without emitting ghost business events).
5. **Explicit Security Context (`System.AccessLevel`):**  
   Defaults to `AccessLevel.USER_MODE` for user-driven mutations while permitting explicit `AccessLevel.SYSTEM_MODE` instantiation for package-maintained internal rollups or system audit records.

---

### 3.2 Selector Layer

The most common Selector anti-pattern is placing 50+ fields into a single mandatory `getSObjectFieldList()`—forcing every transaction to pull wide long-text areas, formula fields, and unused lookups into the 6 MB sync heap limit.

An enterprise Selector enforces five design standards:

1. **Scoped Field Projection Profiles:** Separate minimal summary projections (e.g., 3–5 fields for rollups or existence checks) from detail projections (for full domain workflows) so high-volume callers never waste heap or query latency.
2. **Explicit Runtime `QueryOptions`:** Encapsulate `AccessLevel` (`USER_MODE` vs. `SYSTEM_MODE`), `forUpdate` locking flags, row limits, and sort order in an options object rather than duplicating 10 variations of the same method signature.
3. **Deterministic Lock Order (`ORDER BY Id ASC FOR UPDATE`):** Whenever `forUpdate` is enabled, enforce ascending `Id` ordering so concurrent processes lock records in a consistent sequence.
4. **Injection-Safe Dynamic Binding (`Database.queryWithBinds`):** Always bind dynamic predicates via named bind maps rather than string concatenation.
5. **LDV Survival Rules (No Unbounded Subqueries or `OFFSET`):**
   - When a parent record can hold **>200 child records**, avoid nested parent-child subqueries (`(SELECT ... FROM Children__r)`) which bloat heap and risk internal chunking exceptions; replace them with an indexed child query (`WHERE Parent__c IN :parentIds`) or an `AggregateResult` (`GROUP BY Parent__c`) summary query.
   - For paginated UI lists exceeding 2,000 rows, use **Keyset Cursor Pagination** (`WHERE Id > :cursorId ORDER BY Id ASC LIMIT :pageSize + 1`) instead of SOQL `OFFSET`, which hard-fails at 2,000 rows.
   - Support optional `Schema.FieldSet` extensions so managed-package subscribers can include custom fields without modifying package code.

---

### 3.3 Domain Layer

An enterprise Domain layer acts as the single authority over one `SObjectType` across both **Trigger execution** and **Service orchestration**, enforcing five patterns:

1. **Changed-Field Filtering (`oldMap` Diffing):** Trigger `onBeforeUpdate` / `onAfterUpdate` handlers must inspect `oldMap` and execute downstream calculations **only** on the subset of records where watched fields actually changed—preventing cascading updates on unrelated edits.
2. **Re-Entrant Depth-Counted Trigger Bypass (`pushBypass` / `popBypass`):**  
   When a Service validates invariants and updates parent rollups inside its own Unit of Work, allowing child triggers to redundantly re-query and re-update the same parent wastes SOQL/DML and risks recursion. A depth-counted bypass (incremented before `commitWork()` and decremented in `finally`) suppresses redundant trigger work safely even across nested Service calls—without accidentally clearing an outer caller's bypass.
3. **Dual Error Semantics (Record-Level vs. Transaction-Level):**
   - **Trigger contexts** use `record.addError(...)` so bulk Data Loader / API calls with `allOrNone = false` isolate failing rows rather than crashing an entire 200-record chunk.
   - **Service orchestration contexts** return structured per-record error maps (supporting partial-success `allOrNone = false` mode) or throw `DomainException` (supporting atomic `allOrNone = true` rollback).
4. **State Machine Transition Guards:** Encode allowed status transitions (`Map<String, Set<String>>`) explicitly inside the Domain so invalid lifecycle jumps are blocked uniformly regardless of whether edits originate from LWC, Flow, Data Loader, or REST.
5. **Decomposing "God Domain" Classes via Pure Domain Policies:** When an object accumulates dozens of complex rules (e.g., financial immutability locks, tier calculations, compliance checks), extract pure, stateless **Domain Policy** classes invoked by the Domain facade—keeping code modular and testable in sub-millisecond unit tests without SOQL or DML.

---

### 3.4 Service Layer

The Service layer defines **business capabilities and transaction boundaries**, never low-level field defaults or SOQL details:

1. **Caller-Agnostic Contracts (Request, Options, Outcome DTOs):**  
   Accept explicit request collections, execution options (`allOrNone`, `asyncThreshold`, `systemModeRollup`), and return structured outcome DTOs containing correlation IDs, generated record IDs, and per-item diagnostics. Never reference `@AuraEnabled` exceptions (`AuraHandledException`), `RestContext`, or `Trigger` state inside a Service.
2. **Sync-to-Async Threshold Routing:**  
   Inspect payload size against a configurable `asyncThreshold` (when not already in `Batchable` / `Queueable` / `@future` context). Small interactive payloads execute synchronously for immediate UI feedback; oversized bulk payloads automatically hand off to a chunked `Queueable` worker.
3. **Top-Down Lock Acquisition:**  
   Lock parent records **before** querying or mutating child records inside the Service orchestration flow so lock order stays uniform across all features.
4. **Intentional Security Elevation Boundaries:**  
   Keep user-facing queries and primary record writes in `USER_MODE`, while selectively delegating system-maintained aggregate rollups or audit logs to `SYSTEM_MODE` only when end users legitimately lack edit permissions on derived summary fields.

---

### 3.5 Application Factory & Dependency Injection Registry

The **Application Factory** decouples callers from concrete implementations behind interfaces (`ServiceFactory`, `SelectorFactory`, `UnitOfWorkFactory`):

- **Runtime Overrides:** Supports Custom Metadata (`__mdt`) bindings (`Type.forName(namespace, className)`) so modular packages or subscriber orgs can swap implementations without modifying core code.
- **Test Isolation:** Provides `@TestVisible setMock(...)` registries so unit tests inject `System.StubProvider` (`Test.createStub`) Selectors, Services, and Spy Unit of Work implementations with zero database DML.

---

## 4. Thin Entry Points: Responsibility Split Across Channels

Every Salesforce entry point acts strictly as a **thin protocol adapter** delegating business execution to the Service or Domain layer:

| Entry Point | Protocol Responsibilities (Owns) | Delegated Responsibilities (Never Implements) |
| :--- | :--- | :--- |
| **LWC `@AuraEnabled` Controller** | Enforce `with sharing`, validate null/shape inputs, call Service (writes) or Read-Model DTO Selector (reads), catch exceptions -> `AuraHandledException` | Multi-object DML, `Savepoint`, SOQL joins, business math |
| **Apex Trigger (One-Per-Object)** | Route trigger context (`before/after`, `insert/update/delete`) directly to Domain `triggerHandler` | Business loops, direct SOQL/DML, recursion flags scattered in triggers |
| **Batch / Queueable Apex** | Query chunk scope (`QueryLocator`), map chunk into Service Request DTOs, accumulate `Database.Stateful` metrics, attach `System.Finalizer` | Duplicating validation/rollup logic separate from interactive Service flows |
| **REST / `Callable` Gateway** | Parse HTTP/action payload, validate API version/contract, invoke Service, map outcome to HTTP status (`200`, `202`, `207`, `400`) or `Map<String, Object>` | Direct table queries, bypassing Domain invariants |

---

## 5. Enterprise Testing Strategy

### 5.1 Fast Isolated Unit Tests (`System.StubProvider` + Spy UoW)
By mocking Selectors via `Test.createStub(ISelector.class, stubProvider)` and injecting an in-memory **Spy Unit of Work** (which captures registered `new`, `dirty`, `deleted`, and `event` records and simulates generated IDs on `commitWork()`), Service and Domain branches can run in **~20–50 ms** with zero database setup—making it practical to exhaustively test partial-success isolation, threshold routing, dirty-field merging, and edge-case calculations.

### 5.2 The Testing Blind Spot: Why Mocks Alone Are Dangerous
Isolated mocked unit tests **never invoke the Salesforce persistence or query engine**. They will **not** catch:
- Misspelled SOQL field/relationship names or invalid `GROUP BY` syntax in Selectors
- FLS or object permission denials triggered by `WITH USER_MODE` / `AccessLevel.USER_MODE`
- Validation Rules, Lookup Filters, Roll-Up Summary constraints, or Trigger order interactions
- Actual `UNABLE_TO_LOCK_ROW` or `MIXED_DML_OPERATION` platform errors

**Enterprise Rule:** Pair fast mocked unit tests (covering ~90% of branching and policy permutations) with **at least 1–2 end-to-end Database Integration Tests per Service** running as a realistic restricted user persona (`System.runAs(restrictedUser)`).

---

## 6. Enterprise Scaling, LDV, Concurrency & Managed Package Deep Dive

### 6.1 Preventing `UNABLE_TO_LOCK_ROW` Deadlocks Under High Concurrency
When hundreds of concurrent users and background jobs mutate shared parent-child hierarchies simultaneously:
- **Lock Inversion Hazard:** Transaction A locks a child record then updates its parent. Transaction B locks the parent first then updates children. Both wait up to 10 seconds before failing with `UNABLE_TO_LOCK_ROW`.
- **Architectural Fix:**
  1. Always query and lock parent records (`ORDER BY Id ASC FOR UPDATE`) **before** mutating or locking child records.
  2. Inside the Unit of Work, sort all dirty and deleted IDs ascending before `Database.update` / `Database.delete` so overlapping batch transactions acquire locks in identical deterministic order.

### 6.2 Parent Data Skew & Asynchronous Rollup Offloading
When a single parent record accumulates **10,000+ child records**:
- Synchronous child-to-parent rollup updates serialize every concurrent user modifying any child under that parent onto the same parent row lock!
- **Architectural Escape Hatch:** In high-skew orgs, do **not** update parent rollup summaries synchronously inside every child transaction. Instead, stage a lightweight async rollup request or *Publish After Commit* Platform Event inside `UnitOfWork.registerPublishAfterSuccess(...)` and coalesce parent recalculations asynchronously via a debounced `Queueable` or scheduled aggregator.

### 6.3 The CQRS Read-Model Escape Hatch (Dense UI Performance)
Interactive enterprise UIs rendering thousands of rows or grid cells should **never** hydrate Domain classes or load full `SObject` graphs through heavy Selectors:
- **Write Side (Commands):** Uses full Service -> Domain -> Selector -> Unit of Work for strict transactional integrity.
- **Read Side (Queries):** Uses dedicated, `cacheable=true` Read-Model queries projecting minimal fields into compact, flat DTOs (with Keyset Cursor pagination for >2,000 rows).

### 6.4 Managed Package Engineering Considerations
When building AppExchange / OEM managed packages or multi-package enterprise platforms:
1. **Minimize `global` Surface Area:** Expose stable Service Facades, Request/Outcome DTOs, or `System.Callable` gateways as `global`—never expose internal `Domain`, `Selector`, or `UnitOfWork` base classes as `global`, because `global` signatures cannot be refactored or removed in future package upgrades.
2. **Namespace-Safe Dynamic Instantiation:** When reading Custom Metadata overrides (`__mdt`), resolve `Type.forName(namespace, className)` safely and verify non-null + interface conformance so missing optional packages or subscriber misconfigurations fail with clear diagnostics.
3. **FLS Resilience (`USER_MODE` vs. `SYSTEM_MODE`):** Subscriber admins routinely customize permission sets and field-level security. Explicitly separate **user-initiated data queries and writes** (`USER_MODE`) from **package-maintained internal rollups/audit metadata** (`SYSTEM_MODE`), and document that privilege boundary clearly.

---

## 7. Pattern Variant Selection & Refactoring Playbook

### Choosing the Right Level of Architecture

| Architecture Variant | Best For | Avoid When |
| :--- | :--- | :--- |
| **Full Enterprise Layers (`fflib` or Custom UoW + DI)** | Managed packages, multi-team enterprise orgs, multi-object transactional workflows | Small single-org utilities, prototypes, simple 1-object CRUD |
| **Pragmatic Service + Selector (Direct Savepoint DML)** | Mid-size customer orgs wanting clean SoC without UoW/Domain ceremony | Heavy multi-object parent-child graph creation needing deferred relationship resolution |
| **CQRS Read/Write Hybrid** | Enterprise apps with dense LWC grids + complex transactional writes | Simple record pages using standard Lightning Data Service (LDS) |
| **Flow + Invocable Service Layer** | Declarative-first orgs where admins own orchestration and Apex handles bulk math/callouts | High-volume LDV triggers or complex recursive transaction control |

### Six Production Anti-Patterns & Exact Fixes

| Anti-Pattern | Failure Mode in Production | Exact Architectural Fix |
| :--- | :--- | :--- |
| **1. "Anemic Domain / 2,000-Line Fat Service"** | Business rules scatter across multiple services; validations drift between triggers and services. | Move invariant checks, defaults, and state transitions into Domain methods & Policies, leaving Service strictly for orchestration. |
| **2. "Mega-Selector Querying 60 Fields Everywhere"** | Heap exhaustion (`6 MB` sync limit) and slow query plans on 5,000+ row queries. | Split Selectors into explicit projection profiles (Summary vs. Detail) and use `AggregateResult` for rollups. |
| **3. "Trigger Calling Service Which Re-Fires Trigger"** | Recursive loops, doubled SOQL/DML counts, and `MAXIMUM_TRIGGER_DEPTH_EXCEEDED`. | Services invoke Domain logic directly and wrap `uow.commitWork()` in depth-counted `pushBypass` / `popBypass` for redundant child-to-parent triggers. |
| **4. "Multiple Dirty Lists in Unit of Work"** | `System.ListException: Duplicate id in list` when two domains modify different fields on the same record. | Store dirty records in `Map<Id, SObject>` keyed by `Id` and merge explicit `List<Schema.SObjectField>` dirty fields. |
| **5. "Calling `EventBus.publish` Before Rollback Check"** | *Publish Immediately* events leak out to external systems for transactions that later rolled back. | Queue events in Unit of Work (`registerPublishAfterSuccess` / `registerPublishAfterFailure`) and publish only after commit or rollback completes. |
| **6. "100% Mocked Tests, Zero DB Integration Tests"** | Passes unit suite while production crashes on SOQL typos, FLS (`USER_MODE`), or Validation Rules. | Keep fast mocked unit tests for logic branches, plus dedicated `System.runAs` DB integration tests per Service contract. |
