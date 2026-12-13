# RagGripMcp server requirements

| Field | Value |
| --- | --- |
| Document status | Draft — for owner review |
| Owner | Product owner |
| Target release | v1: Windows, single user |
| Last updated | 2026-12-13 |
| Protocol | [Requirements and planning conventions](README.md) |
| Product parent | [Product requirements](01-product-requirements.md) |

## Purpose and responsibility

RagGripMcp is the executable host on each file-owning machine. It exposes RagGrip retrieval through MCP and hosts the configuration HTTP/REST API and browser application. It owns startup, transport/authentication configuration, persisted settings including the RagEmbed endpoint, and process lifecycle. Each installation maintains its own local index and can run without a GPU.

Retrieval algorithms and RagEmbed calls belong to RagGrip. Persistence/compatibility belongs to RagDal; local discovery/ingestion to RagQueue. RagEmbed processes submitted file data using RagData for extraction, OCR, image preparation, text chunking, and source locations, and owns direct multimodal model execution. RagGripMcp receives and stores text/image processing results through its backend libraries rather than loading inference models or duplicating file processing.

## Scope

### In scope

- Foreground and native Windows service execution.
- Strongly typed config.json persistence and detected external edits.
- Configuration API/UI, HTTP endpoint settings, and operational visibility.
- A configurable local or remote RagEmbed endpoint, returned model information/readiness, token chunk settings, and managed local database-location transitions.
- Hosting within the shipped .NET/native runtime distribution defined by PRD-020.
- MCP HTTP/stdio hosting and text-query retrieval of text chunks and directly embedded photographs.
- Loopback defaults, optional local API keys, and required remote API keys.

### Out of scope

- Linux/macOS service integration in v1.
- Direct local/cloud model integrations, model selection/download/cache management, server-generated answers, or multi-user accounts; provider/model configuration belongs to RagEmbed's JSON file.
- Detailed extraction/retrieval/storage algorithms and benchmark thresholds; these are owned by the relevant requirements, with product-level evaluation in PRD-017.

## User and caller flows

1. Start with persisted/default configuration and any documented command-line overrides.
2. Open /config, authenticate if configured, and read editable/effective settings.
3. Configure local directories and the RagEmbed endpoint; edit and save or cancel and inspect validation/application status.
4. Observe RagEmbed/model readiness, scanning/indexing, and any reindex/migration operation. File data is processed by RagEmbed and results are stored locally.
5. Connect an MCP client and submit a text query with optional limit/filters.
6. RagGrip obtains a compatible text-query embedding from RagEmbed, searches the local text/image index, and applies the candidate ranking policy, including RagEmbed reranking where supported; receive ranked text chunks or image references with citations, or an explicit error.
7. Stop/restart the process and recover interrupted work under the owning component's policy.

These flows summarize requirements rather than defining additional obligations.

## Requirements

### Executable and hosting

<a id="mcp-001"></a>
#### MCP-001 — Host the core service through dependency injection

**Kind:** Constraint  
**Release:** v1  
**Decision:** Draft  
**Parents:** [PRD-011](01-product-requirements.md#prd-011), [PRD-014](01-product-requirements.md#prd-014), [PRD-015](01-product-requirements.md#prd-015)

RagGripMcp must host RagGrip through dependency injection using Microsoft.Extensions.* and ModelContextProtocol libraries, while delegating retrieval and ingestion behavior to the owning backend components.

**Acceptance criteria**

- **MCP-001-AC01:** The executable resolves the core service through dependency injection and exposes it through ModelContextProtocol.
- **MCP-001-AC02:** The server project does not duplicate parsing/chunking/model execution owned by RagEmbed/RagData or vector persistence/ingestion owned by the local backend libraries.

<a id="mcp-002"></a>
#### MCP-002 — Run and manage the Windows service

**Kind:** Operational  
**Release:** v1  
**Decision:** Agreed  
**Parents:** [PRD-010](01-product-requirements.md#prd-010)

The executable must support unelevated foreground execution and self-install/self-uninstall operations for a native Windows service with elevation when required.

**Acceptance criteria**

- **MCP-002-AC01:** A normal user can start and stop the foreground server and use writable configuration/data directories.
- **MCP-002-AC02:** Elevated install/uninstall operations create/remove the intended service and report failures clearly.
- **MCP-002-AC03:** The installed service starts and stops using its documented identity and configured paths.

**Dependencies / open decisions:** Service identity, startup policy, command syntax, and service-mode transport are pending in MCP-Q001/MCP-Q008.

### Configuration lifecycle

<a id="mcp-003"></a>
#### MCP-003 — Persist strongly typed configuration

**Kind:** Functional  
**Release:** v1  
**Decision:** Draft  
**Parents:** [PRD-010](01-product-requirements.md#prd-010), [PRD-012](01-product-requirements.md#prd-012)

The server must represent configuration as a strongly typed runtime model and persist it as config.json in a documented writable application-data location for the execution identity.

**Acceptance criteria**

- **MCP-003-AC01:** All supported persisted settings round-trip through the typed model without losing their meaning.
- **MCP-003-AC02:** A normal foreground user can read/write the default configuration without elevation.
- **MCP-003-AC03:** Restart loads the persisted settings from the documented effective configuration path.

**Dependencies / open decisions:** Exact path/overrides and the installed-service identity are pending in MCP-Q001/MCP-Q002.

<a id="mcp-004"></a>
#### MCP-004 — Start with usable first-run defaults

**Kind:** Functional  
**Release:** v1  
**Decision:** Draft  
**Parents:** [PRD-012](01-product-requirements.md#prd-012)

A clean first launch must create valid default configuration and make the configuration application usable before any directories are indexed.

**Acceptance criteria**

- **MCP-004-AC01:** Starting without config.json initializes valid defaults and opens the locally bound configuration endpoint.
- **MCP-004-AC02:** The UI can configure directories and the RagEmbed endpoint while the index is empty or RagEmbed/models are not yet ready.
- **MCP-004-AC03:** Startup does not assume a pre-existing index or administrator-writable data directory.

**Dependencies / open decisions:** Default ports, transport, scan cadence, and the initial RagEmbed endpoint/unconfigured state are pending in MCP-Q002. Model defaults/download policy belong to RagEmbed.

<a id="mcp-005"></a>
#### MCP-005 — Detect external configuration edits

**Kind:** Functional  
**Release:** v1  
**Decision:** Draft  
**Parents:** [PRD-012](01-product-requirements.md#prd-012)

The server must monitor config.json and process detected external changes through the configuration validation/application path.

**Acceptance criteria**

- **MCP-005-AC01:** A valid external edit is detected and processed without requiring an undocumented manual refresh.
- **MCP-005-AC02:** The reported effective settings and apply status reflect the processed change.
- **MCP-005-AC03:** An invalid edit follows MCP-007 rather than applying a partially valid configuration.

**Dependencies / open decisions:** Detection debounce, concurrent-edit handling, and per-setting application effects are pending in MCP-Q003.

<a id="mcp-006"></a>
#### MCP-006 — Provide a configuration API

**Kind:** Functional  
**Release:** v1  
**Decision:** Proposed  
**Parents:** [PRD-012](01-product-requirements.md#prd-012)

The server must provide an HTTP/REST configuration API through which the browser application reads settings and submits changes; the C# server owns validation and persistence.

**Acceptance criteria**

- **MCP-006-AC01:** The API returns the current editable configuration and enough information to distinguish saved and effective settings.
- **MCP-006-AC02:** A successful save persists validated settings to config.json and reports application effects.
- **MCP-006-AC03:** The browser application does not read or write the server's config.json directly.

**Dependencies / open decisions:** API routes, schema, update/concurrency semantics, and secret-field representation are pending in MCP-Q003.

<a id="mcp-007"></a>
#### MCP-007 — Reject invalid configuration safely

**Kind:** Operational  
**Release:** v1  
**Decision:** Proposed  
**Parents:** [PRD-012](01-product-requirements.md#prd-012), [PRD-016](01-product-requirements.md#prd-016)

The server must reject invalid configuration changes without replacing its last valid effective configuration.

**Acceptance criteria**

- **MCP-007-AC01:** Invalid API changes return actionable field-level errors and do not replace the saved/effective valid settings.
- **MCP-007-AC02:** An invalid external file edit is reported, and the last valid effective settings remain active.
- **MCP-007-AC03:** A subsequent corrected change can be accepted without requiring repair of an unrelated setting.

**Dependencies / open decisions:** Durable/atomic API saves and startup behavior for an invalid existing file belong to MCP-Q003.

<a id="mcp-008"></a>
#### MCP-008 — Report configuration application effects

**Kind:** Functional  
**Release:** v1  
**Decision:** Proposed  
**Parents:** [PRD-012](01-product-requirements.md#prd-012), [PRD-019](01-product-requirements.md#prd-019)

The server must report whether a configuration change has applied, is pending, failed, or requires restart, reindexing, or managed migration.

**Acceptance criteria**

- **MCP-008-AC01:** A save does not claim an unapplied setting is already effective.
- **MCP-008-AC02:** Settings with disruptive effects identify the action and expose progress/completion/failure.
- **MCP-008-AC03:** The per-setting effect table defines transport/port/authentication, monitoring, RagEmbed endpoint, remotely reported embedding-model/dimension changes, chunking, and storage-location changes.

**Dependencies / open decisions:** The effect table, user initiation/confirmation, and rollback/availability behavior are pending in MCP-Q004/MCP-Q006.

### Configuration UI

<a id="mcp-009"></a>
#### MCP-009 — Provide the configuration application layout

**Kind:** Functional  
**Release:** v1  
**Decision:** Draft  
**Parents:** [PRD-012](01-product-requirements.md#prd-012)

The /config application must provide a left navigation panel and a right settings view, with application logo/name/version at the top and Save/Cancel controls at the bottom of the navigation panel.

**Acceptance criteria**

- **MCP-009-AC01:** Navigation exposes General, Monitoring, Models/Embeddings, and read-only Stats sections.
- **MCP-009-AC02:** Selecting a section displays its corresponding settings in the right view.
- **MCP-009-AC03:** Application identity/version and Save/Cancel controls are visible in the specified locations.

<a id="mcp-010"></a>
#### MCP-010 — Support editing, saving, and cancelling

**Kind:** Functional  
**Release:** v1  
**Decision:** Proposed  
**Parents:** [PRD-012](01-product-requirements.md#prd-012)

The application must keep unsaved edits distinct from saved settings, save through the configuration API, and allow cancellation of unsaved edits.

**Acceptance criteria**

- **MCP-010-AC01:** Opening the application populates settings from the server.
- **MCP-010-AC02:** Cancel discards unsaved edits and restores the last loaded/saved values.
- **MCP-010-AC03:** Save shows validation errors or the resulting saved/effective status without silently losing edits on failure.

**Dependencies / open decisions:** Conflict handling and navigation with unsaved edits are pending in MCP-Q003.

<a id="mcp-011"></a>
#### MCP-011 — Expose general endpoint settings

**Kind:** Functional  
**Release:** v1  
**Decision:** Draft  
**Parents:** [PRD-002](01-product-requirements.md#prd-002), [PRD-011](01-product-requirements.md#prd-011), [PRD-012](01-product-requirements.md#prd-012), [PRD-018](01-product-requirements.md#prd-018)

The General section must expose configuration-HTTP binding/port/API-key settings and the selected MCP transport, with MCP-HTTP binding/port/API-key settings available when HTTP is selected.

**Acceptance criteria**

- **MCP-011-AC01:** The user can select HTTP or stdio for MCP and configure the configuration HTTP endpoint.
- **MCP-011-AC02:** MCP HTTP port/key controls are available in HTTP mode and are not required for stdio mode.
- **MCP-011-AC03:** Both HTTP bindings default to loopback and remote bindings satisfy MCP-028.

**Dependencies / open decisions:** Defaults, shared versus separate listeners, collisions, and service-mode restrictions are pending in MCP-Q002/MCP-Q008.

<a id="mcp-012"></a>
#### MCP-012 — Manage monitored directories

**Kind:** Functional  
**Release:** v1  
**Decision:** Draft  
**Parents:** [PRD-012](01-product-requirements.md#prd-012), [PRD-013](01-product-requirements.md#prd-013)

The Monitoring section must let the user add and remove monitored local directories and persist the resulting list.

**Acceptance criteria**

- **MCP-012-AC01:** Saved additions/removals remain visible after reopening the application and restarting the server.
- **MCP-012-AC02:** Removing a directory triggers removal of its indexed content under PRD-013.
- **MCP-012-AC03:** Invalid/unreadable paths produce actionable feedback rather than an unexplained failed save or scan.

**Dependencies / open decisions:** Exclusions, recursion, symlinks/reparse points, supported network-mounted paths, and path validation belong to QUEUE; see MCP-Q005.

<a id="mcp-013"></a>
#### MCP-013 — Configure change detection and scanning

**Kind:** Functional  
**Release:** v1  
**Decision:** Draft  
**Parents:** [PRD-012](01-product-requirements.md#prd-012), [PRD-013](01-product-requirements.md#prd-013)

The Monitoring section must expose the agreed file-change detection settings and scan/rescan interval.

**Acceptance criteria**

- **MCP-013-AC01:** The user can view/save the scan cadence and the selected detection policy.
- **MCP-013-AC02:** Saved settings affect subsequent monitoring under the documented application policy.
- **MCP-013-AC03:** Invalid interval/policy values are rejected with useful feedback.

**Dependencies / open decisions:** Timestamp/size/hash strategy, filesystem notifications, interval bounds/defaults, and retry/full-rescan behavior are pending in MCP-Q005 and QUEUE. The archive bit is not assumed to be portable or sufficient.

<a id="mcp-033"></a>
#### MCP-033 — Configure enabled supported file types

**Kind:** Functional  
**Release:** v1  
**Decision:** Draft  
**Parents:** [PRD-012](01-product-requirements.md#prd-012), [PRD-013](01-product-requirements.md#prd-013)

The configuration application must expose and persist the enabled supported file types used by monitored-directory processing.

**Acceptance criteria**

- **MCP-033-AC01:** The user can view/select the supported file types enabled for indexing.
- **MCP-033-AC02:** Saved selections persist and affect subsequent discovery/processing under the documented lifecycle policy.

**Dependencies / open decisions:** Exact format lists belong to DATA. Behavior for already-indexed content when a type is disabled is pending in MCP-Q005.

### RagEmbed connection, chunking, and storage

<a id="mcp-034"></a>
#### MCP-034 — Configure and use the RagEmbed endpoint

**Kind:** Functional  
**Release:** v1  
**Decision:** Agreed  
**Parents:** [PRD-012](01-product-requirements.md#prd-012), [PRD-023](01-product-requirements.md#prd-023), [PRD-024](01-product-requirements.md#prd-024)

The configuration API/UI must expose and persist a RagEmbed base endpoint used for file processing/embedding, query embedding, reranking, and model-information calls through RagGrip.

**Acceptance criteria**

- **MCP-034-AC01:** The user can save a loopback or remote RagEmbed HTTP/HTTPS base URL; it round-trips through config.json and remains visible after restart.
- **MCP-034-AC02:** Indexing, query embedding, and reranking use the configured endpoint without loading inference models or requiring a GPU on the RagGripMcp machine.
- **MCP-034-AC03:** The UI displays RagEmbed's active embedding model, text/image input support, number of dimensions, and dimension-reduction support as read-only service information, with an explicit unavailable state when it cannot be obtained.
- **MCP-034-AC04:** The configuration UI remains usable when the endpoint is unconfigured/unreachable; invalid URL syntax produces actionable validation feedback.

**Dependencies / open decisions:** The endpoint is the additional connection setting requested by the owner. Provider/model choices and their credentials remain in RagEmbed's JSON file. Endpoint defaults, remote authentication, discovery/refresh, and apply timing remain in MCP-Q002/MCP-Q007/EMB-Q005; this draft introduces no separate model-management UI.

<a id="mcp-035"></a>
#### MCP-035 — Preserve local state when RagEmbed is unavailable

**Kind:** Operational  
**Release:** v1  
**Decision:** Proposed  
**Parents:** [PRD-013](01-product-requirements.md#prd-013), [PRD-016](01-product-requirements.md#prd-016), [PRD-019](01-product-requirements.md#prd-019), [PRD-023](01-product-requirements.md#prd-023)

RagGripMcp must surface RagEmbed failures without discarding committed local content or accepting incompatible processing results.

**Acceptance criteria**

- **MCP-035-AC01:** An unavailable RagEmbed endpoint leaves the configuration UI/local database available and reports affected ingestion as pending/failed with retained last-good content under PRD-013.
- **MCP-035-AC02:** A search that cannot obtain a compatible query embedding or required reranking returns an explicit service-unavailable/processing error, rather than successful empty results; requests obey documented finite timeouts/cancellation behavior.
- **MCP-035-AC03:** A response with an incompatible model/representation, wrong vector dimension, or invalid chunk/source mapping is not committed or searched as valid; recovery follows the owning GRIP/QUEUE/DAL policy.

**Dependencies / open decisions:** Bounded retries, recovery after reconnection, concurrent responses/model changes, and optional reranking behavior require MCP-Q006/MCP-Q007 and EMB-Q004. The outage policy is a proposal for owner review.

<a id="mcp-016"></a>
#### MCP-016 — Expose advanced token-based chunk settings

**Kind:** Functional  
**Release:** v1  
**Decision:** Agreed  
**Parents:** [PRD-012](01-product-requirements.md#prd-012), [PRD-019](01-product-requirements.md#prd-019)

The application must expose advanced text chunk-size and overlap settings measured in the active RagEmbed embedding tokenizer's tokens, with safe defaults and limits validated against that model; RagEmbed performs text chunking.

**Acceptance criteria**

- **MCP-016-AC01:** The UI identifies the text-token unit and model-specific default; chunk size is positive and does not exceed the model's effective text input budget. Saved per-collection settings accompany file-processing requests to RagEmbed and apply to text chunks, not direct photograph embeddings.
- **MCP-016-AC02:** Overlap is nonnegative and strictly smaller than chunk size; invalid combinations are rejected.
- **MCP-016-AC03:** Changing chunking settings reports that the indexed collection requires reindexing under MCP-018.

**Dependencies / open decisions:** Default size/overlap and exact context-budget rules require the RagEmbed/DATA contract; EMB-008 proposes the remote validation/metadata support. RagGripMcp does not need a local tokenizer. Embedding dimension is not a chunk-size limit.

<a id="mcp-017"></a>
#### MCP-017 — Configure the database directory

**Kind:** Functional  
**Release:** v1  
**Decision:** Draft  
**Parents:** [PRD-004](01-product-requirements.md#prd-004), [PRD-012](01-product-requirements.md#prd-012), [PRD-019](01-product-requirements.md#prd-019)

The application must expose and persist the directory used for local vector database data.

**Acceptance criteria**

- **MCP-017-AC01:** The configured and effective database locations are visible.
- **MCP-017-AC02:** A destination unsuitable for the execution identity or storage backend produces actionable validation feedback.
- **MCP-017-AC03:** Changing a populated database's location invokes managed migration under MCP-019 rather than silently opening an empty index.

<a id="mcp-018"></a>
#### MCP-018 — Apply index-affecting model and chunk changes

**Kind:** Operational  
**Release:** v1  
**Decision:** Agreed  
**Parents:** [PRD-008](01-product-requirements.md#prd-008), [PRD-019](01-product-requirements.md#prd-019), [PRD-023](01-product-requirements.md#prd-023)

Changing the RagEmbed embedding representation or per-collection chunking settings must require reindexing, while changing only the reranker must not require re-embedding the indexed collection.

**Acceptance criteria**

- **MCP-018-AC01:** An embedding-model, text/image encoder pairing, vector-affecting image preprocessing, or effective-dimension change requires reindexing even when old/new model dimensions match; changes reported by the existing RagEmbed endpoint and changes discovered after switching endpoints are both covered.
- **MCP-018-AC02:** Chunk size/overlap changes require reindexing; a reranker-only change leaves the persisted embedding representation usable.
- **MCP-018-AC03:** Queries do not combine the new query-embedding space with incompatible old text or image vectors.
- **MCP-018-AC04:** From the start of full reindexing until the new index is ready, retrieval requests are rejected with an explicit reindexing status and do not return results from the previous index; successful completion restores retrieval.

**Dependencies / open decisions:** Search rejection during full reindexing is agreed. EMB-008 proposes a representation identifier for remote compatibility checks. Readiness/cutover correctness, endpoint changes with an unchanged representation, cancellation/failure recovery, and detailed image-preprocessing/OCR invalidation remain in MCP-Q006/MCP-Q007. Reindexing does not mean unconditional deletion of the entire database.

<a id="mcp-019"></a>
#### MCP-019 — Migrate the database safely

**Kind:** Operational  
**Release:** v1  
**Decision:** Agreed  
**Parents:** [PRD-004](01-product-requirements.md#prd-004), [PRD-019](01-product-requirements.md#prd-019)

A database-directory change must perform managed migration by validating the destination, pausing writes, safely moving the existing index, and retaining recovery on failure.

**Acceptance criteria**

- **MCP-019-AC01:** An invalid destination is rejected before the effective data location is switched.
- **MCP-019-AC02:** Writes are paused during migration, and the destination index is verified before a successful effective-location switch is reported.
- **MCP-019-AC03:** Failure/interruption preserves a recoverable last-good database and an unambiguous effective-location state.
- **MCP-019-AC04:** After successful migration, indexed content remains searchable without re-embedding unchanged files.

**Dependencies / open decisions:** Query availability, cross-volume operation, restart recovery, disk-space checks, and cleanup policy are refined by DAL and MCP-Q006.

### Statistics and diagnostics

<a id="mcp-020"></a>
#### MCP-020 — Display database statistics

**Kind:** Functional  
**Release:** v1  
**Decision:** Draft  
**Parents:** [PRD-004](01-product-requirements.md#prd-004), [PRD-012](01-product-requirements.md#prd-012)

The read-only Stats section must display database size, embedding count, vector-index size, and indexed-file counts by MIME type or extension.

**Acceptance criteria**

- **MCP-020-AC01:** Reported sizes/counts correspond to the effective database and have documented units/definitions.
- **MCP-020-AC02:** Indexed-file counts are grouped by the supported MIME-type or extension classification.
- **MCP-020-AC03:** Viewing stats does not modify configuration or indexed content.

**Dependencies / open decisions:** Backend-specific definitions/availability, refresh cadence, and whether charts add value are pending in MCP-Q010.

<a id="mcp-021"></a>
#### MCP-021 — Display processing and readiness status

**Kind:** Operational  
**Release:** v1  
**Decision:** Proposed  
**Parents:** [PRD-013](01-product-requirements.md#prd-013), [PRD-016](01-product-requirements.md#prd-016)

The configuration application must expose RagEmbed connectivity/model readiness, local index readiness, queued/processing/failed files, stale content, last successful scan, and reindex/migration progress.

**Acceptance criteria**

- **MCP-021-AC01:** A user can distinguish an empty ready collection from model-not-ready, processing, failed, or transition states.
- **MCP-021-AC02:** Temporary file failures identify the affected file/reason and visibly indicate retained stale content.
- **MCP-021-AC03:** Progress and last-successful-scan information distinguish ongoing work from a completed or failed operation.

**Dependencies / open decisions:** Counters, retention, retry actions, and update cadence require GRIP/QUEUE and MCP-Q010.

### MCP transport and retrieval

<a id="mcp-022"></a>
#### MCP-022 — Expose the selected MCP transport

**Kind:** Functional  
**Release:** v1  
**Decision:** Draft  
**Parents:** [PRD-001](01-product-requirements.md#prd-001), [PRD-011](01-product-requirements.md#prd-011)

The executable must expose the retrieval service over the selected MCP HTTP or stdio transport using the supported protocol/library combination.

**Acceptance criteria**

- **MCP-022-AC01:** A compatible client discovers and invokes retrieval over configured HTTP.
- **MCP-022-AC02:** A compatible client can launch/connect through stdio and invoke retrieval.
- **MCP-022-AC03:** HTTP configuration hosting remains available according to the documented startup/lifetime policy.

**Dependencies / open decisions:** MCP protocol/version, HTTP transport mode, service restrictions, and configuration-host lifetime in stdio mode are pending in MCP-Q008.

<a id="mcp-023"></a>
#### MCP-023 — Resolve startup configuration predictably

**Kind:** Operational  
**Release:** v1  
**Decision:** Proposed  
**Parents:** [PRD-011](01-product-requirements.md#prd-011), [PRD-012](01-product-requirements.md#prd-012)

Command-line transport/binding options must override persisted settings for the current process without silently rewriting config.json, and the server must report the effective values and their source.

**Acceptance criteria**

- **MCP-023-AC01:** A conflicting command-line override deterministically selects the documented effective transport/binding.
- **MCP-023-AC02:** The persisted setting is unchanged by a process-only override.
- **MCP-023-AC03:** The application identifies overridden settings and does not claim an ignored saved change is effective.

**Dependencies / open decisions:** Option names, defaults, and override handling are pending in MCP-Q002/MCP-Q008.

<a id="mcp-024"></a>
#### MCP-024 — Accept a text retrieval request

**Kind:** Functional  
**Release:** v1  
**Decision:** Agreed  
**Parents:** [PRD-001](01-product-requirements.md#prd-001)

The MCP retrieval tool must accept a text query, an optional result limit, and optional path/file-type filters.

**Acceptance criteria**

- **MCP-024-AC01:** A valid query without optional parameters uses documented defaults.
- **MCP-024-AC02:** A supplied limit bounds the number of results; invalid/over-limit values follow the documented validation policy.
- **MCP-024-AC03:** Path/file-type filters constrain returned source matches under documented normalization/matching rules.

**Dependencies / open decisions:** Tool name, JSON schema, default/maximum limit, and filter syntax are pending in MCP-Q009.

<a id="mcp-025"></a>
#### MCP-025 — Return ranked text or image matches and citations

**Kind:** Functional  
**Release:** v1  
**Decision:** Agreed  
**Parents:** [PRD-001](01-product-requirements.md#prd-001), [PRD-005](01-product-requirements.md#prd-005), [PRD-006](01-product-requirements.md#prd-006), [PRD-007](01-product-requirements.md#prd-007), [PRD-008](01-product-requirements.md#prd-008), [PRD-013](01-product-requirements.md#prd-013)

The MCP retrieval tool must return ranked text chunks or image matches with modality, original-file references, format-appropriate location citations, scores, and stale-content information when applicable.

**Acceptance criteria**

- **MCP-025-AC01:** Results contain modality, source-file reference, citation location, and score with documented ranking/score semantics; text results include retrieved text, while image-only results do not require text.
- **MCP-025-AC02:** PDF/Office/text/photo results use their original source locations; a photo result identifies the original image retrieved through its direct embedding without requiring a generated description.
- **MCP-025-AC03:** Results from last-good retained content identify that they are stale and distinguish indexed metadata from current source state.
- **MCP-025-AC04:** The response contains retrieval results, not a server-generated answer.

**Dependencies / open decisions:** Exact text/image result schema, image-reference representation, source-path exposure, timestamp fields, and mixed-result ranking/score semantics are pending in MCP-Q009 and DATA/GRIP. Image-candidate reranking or retention of vector ranking remains open in EMB-Q002/EMB-Q004; the contract cannot assume all candidates contain text.

<a id="mcp-026"></a>
#### MCP-026 — Distinguish no matches from failure

**Kind:** Operational  
**Release:** v1  
**Decision:** Proposed  
**Parents:** [PRD-001](01-product-requirements.md#prd-001), [PRD-016](01-product-requirements.md#prd-016)

The retrieval endpoint must distinguish valid searches with no matches from invalid requests, unavailable models/indexes, and internal processing failures.

**Acceptance criteria**

- **MCP-026-AC01:** A valid ready-index search with no matches returns a successful empty result.
- **MCP-026-AC02:** An invalid query/filter/limit reports an actionable protocol-compatible error.
- **MCP-026-AC03:** An unavailable RagEmbed service/model/index or failed operation is not presented as an authoritative zero-match search; a full reindex returns an explicit reindexing status until the new index is ready.

**Dependencies / open decisions:** Error schema, timeouts, cancellation, and transition states are pending in MCP-Q006/MCP-Q009.

### Access and process lifecycle

<a id="mcp-027"></a>
#### MCP-027 — Support HTTP endpoint API keys

**Kind:** Functional  
**Release:** v1  
**Decision:** Draft  
**Parents:** [PRD-002](01-product-requirements.md#prd-002), [PRD-012](01-product-requirements.md#prd-012), [PRD-018](01-product-requirements.md#prd-018)

The configuration HTTP endpoint and MCP HTTP endpoint must support configurable API-key authentication, optional for loopback access and required when remotely exposed.

**Acceptance criteria**

- **MCP-027-AC01:** An endpoint with authentication enabled rejects a request without a valid key and accepts an otherwise valid authorized request.
- **MCP-027-AC02:** Configuration and MCP HTTP authentication settings are independently configurable.
- **MCP-027-AC03:** Stdio MCP does not require an HTTP API key.

**Dependencies / open decisions:** Key format/transport, rotation, UI login, and browser request protections are pending in MCP-Q011.

<a id="mcp-028"></a>
#### MCP-028 — Require explicit authenticated remote access

**Kind:** Operational  
**Release:** v1  
**Decision:** Agreed  
**Parents:** [PRD-002](01-product-requirements.md#prd-002), [PRD-018](01-product-requirements.md#prd-018)

Both HTTP endpoints must bind to loopback by default, and any non-loopback binding must be explicitly enabled and require API-key authentication.

**Acceptance criteria**

- **MCP-028-AC01:** Default startup exposes neither HTTP endpoint remotely.
- **MCP-028-AC02:** Configuration rejects a remotely exposed endpoint without an API key.
- **MCP-028-AC03:** Remote-access setup explains that MCP results transmit retrieved excerpts/citations to that client.

**Dependencies / open decisions:** Trusted-network scope, TLS/reverse-proxy policy, and whether remote configuration needs a separate opt-in are pending in MCP-Q011.

<a id="mcp-029"></a>
#### MCP-029 — Handle API-key fields without unintended disclosure

**Kind:** Operational  
**Release:** v1  
**Decision:** Proposed  
**Parents:** [PRD-012](01-product-requirements.md#prd-012), [PRD-018](01-product-requirements.md#prd-018)

The configuration API/UI and diagnostics must avoid returning or logging existing plaintext API keys, while providing explicit set/replace/remove semantics.

**Acceptance criteria**

- **MCP-029-AC01:** Ordinary configuration reads and stats/logs do not reveal existing API-key values.
- **MCP-029-AC02:** The UI can set/replace a key and distinguish an unchanged masked field from an explicit removal.
- **MCP-029-AC03:** Removing a key cannot leave its endpoint remotely exposed without authentication.

**Dependencies / open decisions:** Persistence protection, browser session/key storage, request logging, and update semantics are pending in MCP-Q003/MCP-Q011.

<a id="mcp-030"></a>
#### MCP-030 — Keep stdio protocol output clean

**Kind:** Operational  
**Release:** v1  
**Decision:** Proposed  
**Parents:** [PRD-011](01-product-requirements.md#prd-011), [PRD-016](01-product-requirements.md#prd-016)

In stdio mode, stdout must contain only MCP protocol traffic; diagnostics and web-host output must use stderr or another configured diagnostic sink.

**Acceptance criteria**

- **MCP-030-AC01:** Startup, RagEmbed request/readiness diagnostics, and web-host logs do not corrupt the MCP stdout stream.
- **MCP-030-AC02:** A stdio client can exchange protocol messages while background operations generate diagnostics.
- **MCP-030-AC03:** Diagnostic output remains available without printing API keys.

**Dependencies / open decisions:** Logging sinks/levels/retention belong in the server plan and operational documentation.

<a id="mcp-031"></a>
#### MCP-031 — Stop without leaving ambiguous work

**Kind:** Operational  
**Release:** v1  
**Decision:** Proposed  
**Parents:** [PRD-010](01-product-requirements.md#prd-010), [PRD-016](01-product-requirements.md#prd-016), [PRD-019](01-product-requirements.md#prd-019)

Foreground cancellation and service stop must shut down hosted components so that interrupted processing or migration can be identified and recovered on restart.

**Acceptance criteria**

- **MCP-031-AC01:** A normal stop closes local endpoints, releases local database/client resources, and cancels outstanding RagEmbed calls under the documented policy without stopping the shared RagEmbed process.
- **MCP-031-AC02:** An interrupted file job or index/storage transition is not falsely recorded as complete.
- **MCP-031-AC03:** Restart follows documented recovery rather than silently using an indeterminate index/location.

**Dependencies / open decisions:** Stop timeout and durable job/transition recovery require GRIP/QUEUE/DAL and MCP-Q006.

### Frontend constraint

<a id="mcp-032"></a>
#### MCP-032 — Bundle a React and TypeScript configuration UI

**Kind:** Constraint  
**Release:** v1  
**Decision:** Proposed  
**Parents:** [PRD-012](01-product-requirements.md#prd-012), [PRD-015](01-product-requirements.md#prd-015)

The configuration application must use React with TypeScript and ship as bundled static assets hosted by RagGripMcp.

**Acceptance criteria**

- **MCP-032-AC01:** Production assets are bundled under the server's WebAssets boundary.
- **MCP-032-AC02:** Using the installed application requires no Node.js development server or external CDN.
- **MCP-032-AC03:** The UI communicates with the C# configuration API rather than the configuration file.

**Dependencies / open decisions:** The proposed React/TypeScript stack and bundling need review under MCP-Q012.

## Configuration application sections

This map summarizes the numbered requirements; it is not a second specification.

| Section | Settings or information | Requirements |
| --- | --- | --- |
| General | Configuration HTTP binding/port/key; MCP transport and HTTP binding/port/key | MCP-011, MCP-027, MCP-028 |
| Monitoring | Monitored directories, enabled file types, change detection, and scan/rescan cadence | MCP-012, MCP-013, MCP-033 |
| Models / Embeddings | RagEmbed endpoint; read-only active model/text-image support/dimensions/dimension-reduction support; advanced per-collection text chunk size/overlap; local database directory | MCP-034, MCP-016 through MCP-019 |
| Stats | Database/index/file counts plus proposed operational progress/readiness | MCP-020, MCP-021 |

## Technical rationale and pending details

- Text chunk size is measured with the RagEmbed embedding model's tokenizer and constrained by text input context, not embedding-vector dimension; RagEmbed performs text chunking and validates the requested settings. Photograph preprocessing and image input limits belong to the selected model's RagEmbed contract.
- Different embedding models produce incompatible representations even when their dimensions match; changing the model requires reindexing.
- Full reindexing rejects searches with an explicit reindexing status until the replacement index is ready.
- Text reranking and image-candidate ranking need a documented policy for mixed results; image retrieval cannot depend on caption generation. A reranker-only change does not require re-embedding.
- Multimodal model/encoder and vector-affecting image-preprocessing changes require compatible reindexing. DATA/GRIP still need to define detailed processing invalidation.
- Managed migration has validation, paused writes, safe movement, and recovery. Copy/move mechanics, durability, and cleanup belong in DAL requirements/plans.
- Normal Windows execution is unelevated. Native service install/uninstall may be elevated, and its identity/data paths need an explicit policy.
- RagEmbed owns local/cloud provider selection, model files/cache, OCR, image preparation, and direct multimodal embedding; RagGripMcp owns the local index and configures the service endpoint. Enabled remote MCP clients receive selected text excerpts or image references with citations.
- Indexing sends file data, including photographs, to RagEmbed; search sends query/candidate inputs, with image transfer for multimodal reranking still to be defined. Hosted inference, when selected in RagEmbed, can send text/image inputs across the explicit cloud-provider content boundary described by PRD-018.

## Open decisions

The product owner owns the product/behavior decisions. Component requirements may resolve shared contracts; implementation plans may choose algorithms, route names, and libraries that preserve those contracts. In mixed question rows, only unresolved release behavior blocks finalization.

| ID | Decision needed | Affected requirements | Blocks finalization? | Resolution |
| --- | --- | --- | --- | --- |
| MCP-Q001 | Windows service identity/startup policy, writable paths, and install/uninstall command behavior | MCP-002, MCP-003 | Yes | Native service elevation exception agreed; remaining policy pending; RagEmbed's own hosting policy belongs to EMB-Q001 |
| MCP-Q002 | Default ports/transport/scan cadence/RagEmbed endpoint, config/data locations and path overrides, first-run unconfigured state | MCP-003, MCP-004, MCP-011, MCP-023, MCP-034 | Yes | Loopback inbound defaults agreed; concrete defaults pending; model selections/downloads move to RagEmbed |
| MCP-Q003 | Configuration REST schema/routes, save atomicity/concurrency, invalid-file startup behavior, key fields, and unsaved-edit conflicts | MCP-005, MCP-006, MCP-007, MCP-010, MCP-029 | Yes | API-mediated saves and safe validation proposed |
| MCP-Q004 | Per-setting hot-apply/restart/reindex/migration effects and how the user initiates disruptive actions | MCP-005, MCP-008, MCP-011, MCP-034 | Yes | Embedding/chunk reindex and managed migration agreed; RagEmbed endpoint/remote configuration effects added to the pending table |
| MCP-Q005 | Change detection, interval bounds, recursion/exclusions/link handling, retries, server-data/cache exclusions, directory semantics, and disabled-type cleanup | MCP-012, MCP-013, MCP-033 | Yes | Changed/deleted/unmonitored/stale lifecycle agreed; remaining discovery/lifecycle details belong to QUEUE |
| MCP-Q006 | Migration query availability, reindex readiness/cancellation/recovery, remote text/image representation changes, and image-preprocessing/OCR invalidation | MCP-008, MCP-018, MCP-019, MCP-026, MCP-031, MCP-035 | Yes | Full-reindex searches rejected with explicit status until new index ready; reranker-only changes avoid re-embedding; detailed invalidation, compatible-endpoint changes, and outage recovery still pending |
| MCP-Q007 | RagEmbed connection/metadata refresh, remote text chunk and image-input validation, representation compatibility, and request/retry limits | MCP-016, MCP-018, MCP-034, MCP-035 | Yes | Multimodal model/runtime/GPU/budget/acquisition choices belong to RagEmbed; endpoint and model metadata agreed; detailed client contract pending |
| MCP-Q008 | MCP version/HTTP mode, CLI precedence, separate/shared HTTP listeners, stdio lifetime, and service transport restrictions | MCP-002, MCP-011, MCP-022, MCP-023, MCP-030 | Yes | HTTP/stdio startup selection agreed; detailed compatibility/lifetime pending |
| MCP-Q009 | Tool name/schema, query/limit/filter validation, text/image result and image-reference schema, mixed-result ranking, citation/score/stale fields, errors/timeouts/cancellation | MCP-024, MCP-025, MCP-026 | Yes | Text query + optional limit/path/type filters; ranked text/image matches with citations/scores agreed; image-only candidate handling and score merging pending in GRIP/EMB-Q004 |
| MCP-Q010 | Statistic definitions/refresh, operational counters, failure retention/retry actions, and optional charts | MCP-020, MCP-021 | Yes | Database statistics defined in MCP-020; operational statistics proposed in MCP-021 |
| MCP-Q011 | API-key transport/rotation/UI flow, browser protections, TLS/reverse-proxy/trusted-network scope, and remote config opt-in | MCP-027, MCP-028, MCP-029 | Yes | Loopback default and required remote keys agreed; remaining access policy pending |
| MCP-Q012 | Frontend stack and production asset packaging | MCP-032 | Yes | React/TypeScript bundled assets proposed |

## Dependencies and ownership

- [Product requirements](01-product-requirements.md) define scope, per-component Windows/GPU support, bundled runtimes, shared inference/local-cloud providers, file capabilities, the million-file capacity target, and product evaluation.
- [Core-service requirements](03-rag-grip-requirements.md) record the revised boundary; detailed orchestration, RagEmbed calls, search/reranking, and readiness requirements remain to be written.
- [RagEmbed requirements](07-rag-embed-requirements.md) define the separately deployed GPU-host REST service, JSON configuration, provider abstraction, and file/query/reranking/model-information contracts.
- Planned DAL/QUEUE/DATA documents must cover machine-local persistence/recovery and monitored-file lifecycle, plus RagData extraction/chunking/citation contracts used by RagEmbed.
- The configuration schema/effect table must reflect these owning contracts. Do not finalize host behavior independently of them.

## Document readiness

Resolve blocking questions and review draft/proposed requirements before finalizing the full release requirement set under G-REQ.
