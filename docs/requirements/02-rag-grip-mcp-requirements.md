# RagGripMcp functional requirements

**Status:** Draft — for owner review\
**Release:** v1, Windows 10/11, single user\
**Updated:** 2026-12-13\
**Product parent:** [Product requirements](01-product-requirements.md)

## Responsibility

RagGripMcp hosts MCP retrieval, the configuration API/UI, and the executable lifecycle. RagGrip orchestrates its local index and calls RagEmbed. RagEmbed submits supported files directly to the multimodal model; RagData prepares requests, chunks text, and maps source locations.

## Requirements

### Executable and configuration

<a id="mcp-001"></a>
#### MCP-001 — Host the core service

**Decision:** Draft\
**Parents:** PRD-011

RagGripMcp must expose RagGrip's retrieval service through MCP and delegate indexing and retrieval to the backend components.

- **MCP-001-AC01:** An MCP request invokes RagGrip and returns its retrieval result.
- **MCP-001-AC02:** File/model processing is performed through RagEmbed; persistence and ingestion use the local backend components.

<a id="mcp-002"></a>
#### MCP-002 — Run and manage the Windows service

**Decision:** Agreed\
**Parents:** PRD-010

The executable must run in the foreground and install/uninstall itself as a native Windows service.

- **MCP-002-AC01:** A normal user can start/stop the foreground server with writable configuration/data paths.
- **MCP-002-AC02:** Elevated installation/uninstallation creates/removes the intended service and reports failures.
- **MCP-002-AC03:** The installed service starts/stops using its configured identity and paths.

<a id="mcp-003"></a>
#### MCP-003 — Persist configuration

**Decision:** Draft\
**Parents:** PRD-012

The server must persist its settings in config.json at a writable application-data location.

- **MCP-003-AC01:** Supported settings survive save and restart.
- **MCP-003-AC02:** The effective configuration path is reported and writable by the execution identity.

<a id="mcp-004"></a>
#### MCP-004 — Start with usable defaults

**Decision:** Draft\
**Parents:** PRD-012

First launch must initialize valid defaults and make /config usable before indexing begins.

- **MCP-004-AC01:** Starting without config.json creates defaults and opens the loopback configuration endpoint.
- **MCP-004-AC02:** Users can configure directories and RagEmbed while the index is empty or the endpoint is unavailable.

<a id="mcp-005"></a>
#### MCP-005 — Detect external configuration edits

**Decision:** Draft\
**Parents:** PRD-012

The server must detect config.json edits and validate/apply them through the same path used by the configuration API.

- **MCP-005-AC01:** Valid edits update saved/effective settings and application status.
- **MCP-005-AC02:** Invalid edits follow MCP-007.

<a id="mcp-006"></a>
#### MCP-006 — Provide a configuration REST API

**Decision:** Proposed\
**Parents:** PRD-012

The server must provide a REST API for reading settings and submitting changes.

- **MCP-006-AC01:** Reads distinguish saved and effective settings.
- **MCP-006-AC02:** Successful changes are validated, persisted, and return their application effects.
- **MCP-006-AC03:** The UI reads and saves through this API.

<a id="mcp-007"></a>
#### MCP-007 — Reject invalid changes

**Decision:** Proposed\
**Parents:** PRD-012, PRD-016

The server must reject invalid configuration changes while retaining the last valid effective configuration.

- **MCP-007-AC01:** Invalid API changes return field-level errors and preserve valid saved/effective settings.
- **MCP-007-AC02:** Invalid external edits are reported while the last valid settings remain active.
- **MCP-007-AC03:** A corrected change can subsequently be accepted.

<a id="mcp-008"></a>
#### MCP-008 — Report application effects

**Decision:** Proposed\
**Parents:** PRD-012, PRD-019

The server must report whether a saved change is applied, pending, failed, or requires restart, reindexing, or migration.

- **MCP-008-AC01:** Saved settings are not reported as effective before application.
- **MCP-008-AC02:** Disruptive actions expose progress, completion, or failure.
- **MCP-008-AC03:** Each editable setting has a defined application effect.

### Configuration application

<a id="mcp-009"></a>
#### MCP-009 — Provide the configuration layout

**Decision:** Draft\
**Parents:** PRD-012

The /config application must have left navigation, a right settings view, application identity/version at the top, and Save/Cancel at the bottom of navigation.

- **MCP-009-AC01:** Navigation exposes General, Monitoring, Models/Embeddings, and read-only Stats.
- **MCP-009-AC02:** Selecting a section displays its settings and the specified controls remain visible.

<a id="mcp-010"></a>
#### MCP-010 — Edit, save, and cancel

**Decision:** Proposed\
**Parents:** PRD-012

The application must distinguish unsaved edits from saved settings and support Save and Cancel.

- **MCP-010-AC01:** Opening /config loads current settings from the server.
- **MCP-010-AC02:** Cancel restores the last loaded/saved values.
- **MCP-010-AC03:** Save displays validation/application results and preserves edits on failure.

<a id="mcp-011"></a>
#### MCP-011 — Configure HTTP endpoints and MCP transport

**Decision:** Draft\
**Parents:** PRD-002, PRD-011, PRD-012, PRD-018

General must expose configuration-HTTP binding/port/key settings and the MCP transport, with MCP-HTTP binding/port/key settings when HTTP is selected.

- **MCP-011-AC01:** Users can select HTTP or stdio and configure the HTTP endpoints.
- **MCP-011-AC02:** MCP HTTP settings are not required in stdio mode.
- **MCP-011-AC03:** Bindings default to loopback and enforce MCP-028.

<a id="mcp-012"></a>
#### MCP-012 — Manage monitored directories

**Decision:** Draft\
**Parents:** PRD-012, PRD-013

Monitoring must let users add/remove monitored local directories and persist the list.

- **MCP-012-AC01:** Saved changes survive reopening and restart.
- **MCP-012-AC02:** Removal schedules removal of that directory's indexed content.
- **MCP-012-AC03:** Invalid/unreadable paths produce actionable feedback.

<a id="mcp-013"></a>
#### MCP-013 — Configure scanning

**Decision:** Draft\
**Parents:** PRD-012, PRD-013

Monitoring must expose file-change detection settings and the scan/rescan interval.

- **MCP-013-AC01:** Users can view/save the detection policy and cadence.
- **MCP-013-AC02:** Valid changes affect subsequent monitoring; invalid values return validation errors.

<a id="mcp-033"></a>
#### MCP-033 — Enable supported file types

**Decision:** Draft\
**Parents:** PRD-012, PRD-013

Monitoring must expose and persist the supported file types enabled for indexing.

- **MCP-033-AC01:** Users can select from the supported text, image, video, PDF, and document types.
- **MCP-033-AC02:** Saved selections affect subsequent discovery and processing.

### RagEmbed, chunking, and storage

<a id="mcp-034"></a>
#### MCP-034 — Configure the RagEmbed endpoint

**Decision:** Agreed\
**Parents:** PRD-012, PRD-023, PRD-024

The API/UI must expose a persisted RagEmbed base URL for file/query embeddings, reranking, and model information.

- **MCP-034-AC01:** Loopback or remote HTTP/HTTPS URLs round-trip through config.json and survive restart.
- **MCP-034-AC02:** RagGrip uses that endpoint for processing and retrieval calls.
- **MCP-034-AC03:** Read-only information shows the active model, supported input modalities/formats, vector dimensions, and dimension-reduction support.
- **MCP-034-AC04:** An unconfigured/unreachable endpoint has an explicit state and leaves /config usable; invalid URL syntax is rejected.

<a id="mcp-035"></a>
#### MCP-035 — Preserve state after RagEmbed failures

**Decision:** Proposed\
**Parents:** PRD-013, PRD-016, PRD-019, PRD-023

RagGripMcp must report RagEmbed failures while preserving committed local content and rejecting invalid processing results.

- **MCP-035-AC01:** Endpoint failure leaves configuration/database access available and retains last-good content with pending/failed status.
- **MCP-035-AC02:** Missing query embeddings or required reranking return an explicit error.
- **MCP-035-AC03:** Incompatible vectors or invalid source mappings are not committed or searched.

<a id="mcp-016"></a>
#### MCP-016 — Configure text chunks

**Decision:** Agreed\
**Parents:** PRD-012, PRD-019

Models/Embeddings must expose text chunk size and overlap in the active model's tokenizer units, validated by RagEmbed.

- **MCP-016-AC01:** Chunk size is positive and within the model's text input limit; overlap is nonnegative and smaller than chunk size.
- **MCP-016-AC02:** Saved values accompany text-processing requests; model defaults are shown.
- **MCP-016-AC03:** Changes require reindexing under MCP-018.

<a id="mcp-017"></a>
#### MCP-017 — Configure database location

**Decision:** Draft\
**Parents:** PRD-004, PRD-012, PRD-019

Models/Embeddings must expose and persist the local database directory.

- **MCP-017-AC01:** Configured and effective locations are visible.
- **MCP-017-AC02:** Unsuitable destinations return validation errors.
- **MCP-017-AC03:** Changing a populated database's location invokes MCP-019.

<a id="mcp-018"></a>
#### MCP-018 — Reindex after embedding or chunk changes

**Decision:** Agreed\
**Parents:** PRD-019, PRD-023

Embedding representation or text chunk changes must require reindexing; reranker-only changes must preserve the existing embeddings.

- **MCP-018-AC01:** Model, vector-affecting settings, or dimension changes require reindexing, including changes discovered after switching endpoints.
- **MCP-018-AC02:** Chunk size/overlap changes require reindexing.
- **MCP-018-AC03:** Search never combines incompatible query/index vectors.
- **MCP-018-AC04:** Full reindexing rejects retrieval with an explicit reindexing state until the replacement index is ready.

<a id="mcp-019"></a>
#### MCP-019 — Migrate the database

**Decision:** Agreed\
**Parents:** PRD-004, PRD-019

A database-directory change must validate the destination, pause writes, migrate the index, and preserve recovery on failure.

- **MCP-019-AC01:** Invalid destinations are rejected before switching locations.
- **MCP-019-AC02:** The destination is verified before reporting the new location as effective.
- **MCP-019-AC03:** Failure/interruption retains a recoverable database and reports the effective location.
- **MCP-019-AC04:** Successful migration preserves search without re-embedding unchanged files.

### Statistics and status

<a id="mcp-020"></a>
#### MCP-020 — Display database statistics

**Decision:** Draft\
**Parents:** PRD-004, PRD-012

Stats must show database size, embedding count, vector-index size, and indexed-file counts by MIME type or extension.

- **MCP-020-AC01:** Values describe the effective database and identify their units.
- **MCP-020-AC02:** Stats are read-only.

<a id="mcp-021"></a>
#### MCP-021 — Display processing status

**Decision:** Proposed\
**Parents:** PRD-013, PRD-016

The UI must show RagEmbed/model readiness, local index readiness, queued/processing/failed files, stale content, last successful scan, and transition progress.

- **MCP-021-AC01:** Empty-ready, processing, unavailable, failed, and transition states are distinguishable.
- **MCP-021-AC02:** File failures identify the file/reason and any retained stale content.
- **MCP-021-AC03:** Scans, reindexing, and migration show progress and their final outcome.

### MCP retrieval

<a id="mcp-022"></a>
#### MCP-022 — Expose HTTP and stdio retrieval

**Decision:** Draft\
**Parents:** PRD-001, PRD-011

The executable must expose retrieval through the selected MCP transport.

- **MCP-022-AC01:** Clients can discover/invoke retrieval over configured HTTP.
- **MCP-022-AC02:** Clients can launch/connect and invoke retrieval through stdio.
- **MCP-022-AC03:** Configuration HTTP hosting remains available while the server runs.

<a id="mcp-023"></a>
#### MCP-023 — Apply startup overrides

**Decision:** Proposed\
**Parents:** PRD-011, PRD-012

Command-line transport/binding options must override persisted settings for the current process without rewriting config.json.

- **MCP-023-AC01:** Overrides determine the effective values.
- **MCP-023-AC02:** The UI reports overridden settings and their source.

<a id="mcp-024"></a>
#### MCP-024 — Accept a text retrieval request

**Decision:** Agreed\
**Parents:** PRD-001

The MCP tool must accept a text query, optional result limit, and optional path/file-type filters.

- **MCP-024-AC01:** Omitted optional fields use defined defaults.
- **MCP-024-AC02:** A valid supplied limit bounds the result count; invalid values are rejected.
- **MCP-024-AC03:** Filters restrict returned source matches.

<a id="mcp-025"></a>
#### MCP-025 — Return ranked matches and citations

**Decision:** Agreed\
**Parents:** PRD-001, PRD-005, PRD-006, PRD-007, PRD-008, PRD-013, PRD-025

The MCP tool must return ranked matches with modality, original-file reference, source location, score, and stale status.

- **MCP-025-AC01:** Text matches include excerpts; nontext matches can return source references without generated descriptions.
- **MCP-025-AC02:** Locations identify text positions, PDF pages, Office document/sheet/cell/slide locations, original images, or video time ranges.
- **MCP-025-AC03:** Retained last-good results are marked stale.
- **MCP-025-AC04:** The response contains retrieval results rather than a generated answer.

<a id="mcp-026"></a>
#### MCP-026 — Distinguish no matches from failure

**Decision:** Proposed\
**Parents:** PRD-001, PRD-016

Retrieval must distinguish a successful search with no matches from invalid requests and unavailable/failed services.

- **MCP-026-AC01:** A valid search with no matches returns a successful empty result.
- **MCP-026-AC02:** Invalid inputs and processing/service/index failures return protocol-compatible errors.
- **MCP-026-AC03:** Full reindexing returns an explicit reindexing state.

### Access and shutdown

<a id="mcp-027"></a>
#### MCP-027 — Authenticate HTTP endpoints

**Decision:** Draft\
**Parents:** PRD-002, PRD-012, PRD-018

Configuration and MCP HTTP endpoints must support independent API keys, optional on loopback and required remotely.

- **MCP-027-AC01:** Protected endpoints reject missing/invalid keys and accept valid authorized requests.
- **MCP-027-AC02:** Stdio does not require an HTTP key.

<a id="mcp-028"></a>
#### MCP-028 — Require explicit remote access

**Decision:** Agreed\
**Parents:** PRD-002, PRD-018

Both HTTP endpoints must default to loopback and require explicit configuration and API-key authentication for non-loopback bindings.

- **MCP-028-AC01:** Default startup exposes neither endpoint remotely.
- **MCP-028-AC02:** Remote bindings without a key are rejected.
- **MCP-028-AC03:** Setup explains that remote clients receive retrieved content and citations.

<a id="mcp-029"></a>
#### MCP-029 — Manage API keys without exposing stored values

**Decision:** Proposed\
**Parents:** PRD-012, PRD-018

The UI/API must support setting, replacing, and removing keys without exposing existing plaintext values.

- **MCP-029-AC01:** Ordinary configuration reads, stats, and logs do not return existing keys.
- **MCP-029-AC02:** An unchanged masked value is distinguished from explicit removal.
- **MCP-029-AC03:** Key removal cannot leave a remote endpoint unauthenticated.

<a id="mcp-030"></a>
#### MCP-030 — Keep stdio output valid

**Decision:** Proposed\
**Parents:** PRD-011

In stdio mode, stdout must contain only MCP protocol traffic.

- **MCP-030-AC01:** Startup, web hosting, and background diagnostics do not corrupt MCP exchanges.
- **MCP-030-AC02:** Diagnostics remain available through stderr or another configured destination.

<a id="mcp-031"></a>
#### MCP-031 — Stop and recover interrupted work

**Decision:** Proposed\
**Parents:** PRD-010, PRD-016, PRD-019

Foreground cancellation and service stop must close local endpoints and leave interrupted work identifiable for restart recovery.

- **MCP-031-AC01:** Shutdown releases local resources and cancels outstanding calls without stopping shared RagEmbed.
- **MCP-031-AC02:** Interrupted jobs/transitions are not marked complete.
- **MCP-031-AC03:** Restart recovers from the recorded job/index/location state.

<a id="mcp-032"></a>
#### MCP-032 — Serve the installed configuration application

**Decision:** Proposed\
**Parents:** PRD-012

RagGripMcp must serve the configuration application's bundled assets.

- **MCP-032-AC01:** The installed application opens /config without a development server or external CDN.
- **MCP-032-AC02:** The application communicates with the configuration API.

## Open behavior decisions

| ID | Decision | Affected requirements |
| --- | --- | --- |
| MCP-Q001 | Windows service identity and automatic/manual startup policy | MCP-002, MCP-003 |
| MCP-Q003 | Startup with invalid saved configuration; concurrent saves/external edits; navigation with unsaved edits | MCP-005, MCP-006, MCP-007, MCP-010 |
| MCP-Q004 | Which changes apply immediately or require restart, and how users initiate disruptive actions | MCP-008, MCP-011, MCP-034 |
| MCP-Q005 | Directory recursion/exclusions/link handling, disabled-type cleanup, and scan/retry behavior; refine in QUEUE | MCP-012, MCP-013, MCP-033 |
| MCP-Q006 | Search availability during database migration and cancellation/restart behavior for transitions | MCP-018, MCP-019, MCP-031 |
| MCP-Q008 | Stdio process lifetime and whether Windows service mode permits stdio | MCP-002, MCP-022, MCP-030 |
| MCP-Q009 | Ranking mixed text/image/video/document candidates and whether reranking is required for each modality; refine with GRIP/RagEmbed | MCP-025, MCP-026, MCP-035 |

The detailed GRIP, DAL, QUEUE, and DATA requirements will define the backend contracts used here.
