# RAG Grip MCP functional requirements

**Status:** Draft — for owner review\
**Release:** v1, Windows 10/11, single user\
**Updated:** 2026-12-13

## Product behavior

RagGripMcp makes local files searchable by an MCP client. Each installation monitors its own directories and stores its own persistent index. RagEmbed is a separate service that accepts file data, submits supported inputs directly to a multimodal embedding model, embeds queries, and reranks candidates. The MCP client uses retrieved sources to generate an answer.

Several RagGripMcp installations can share one RagEmbed service, or the two executables can run on the same machine. Their indexes remain independent.

v1 covers text/source files, images, video, PDFs, and modern Office documents. Web/cloud-source crawling, federated indexes, multi-user accounts, server-generated answers, and legacy .doc/.xls/.ppt files are outside v1.

## Requirements

### Retrieval and local collection

<a id="prd-001"></a>
#### PRD-001 — Retrieve source content

**Decision:** Agreed

The product must return ranked matches from the local index in response to an MCP text query.

- **PRD-001-AC01:** Matches include source references, locations, and scores; text excerpts are included when available.
- **PRD-001-AC02:** Image, video, and document matches can be returned as source references without generated description text.
- **PRD-001-AC03:** The response contains retrieved sources; answer generation belongs to the client.

<a id="prd-002"></a>
#### PRD-002 — Default to local access

**Decision:** Agreed

Each installation must serve one user's local collection, with remote access enabled only through explicit configuration.

- **PRD-002-AC01:** Default HTTP listeners accept only loopback connections.
- **PRD-002-AC02:** The user can enable authenticated remote MCP access under PRD-018.

<a id="prd-004"></a>
#### PRD-004 — Persist the local index

**Decision:** Draft

The product must store and search embeddings in a persistent local vector database.

- **PRD-004-AC01:** A normal restart preserves indexed content without re-embedding unchanged files.
- **PRD-004-AC02:** The database resides at the installation's configured data location.

<a id="prd-013"></a>
#### PRD-013 — Maintain the monitored collection

**Decision:** Agreed

The product must update its index when monitored files change and retain last-good content after temporary processing failures.

- **PRD-013-AC01:** New and changed supported files become searchable after successful processing.
- **PRD-013-AC02:** Deleted files and files under removed monitored directories cease to appear after the change is processed.
- **PRD-013-AC03:** A temporary failure retains the last successfully indexed content and marks it stale until successful processing or confirmed deletion.

### Supported inputs

<a id="prd-005"></a>
#### PRD-005 — Index text and source files

**Decision:** Draft

The product must index readable text, including plain text, Markdown, JSON, and source code.

- **PRD-005-AC01:** Queries retrieve relevant content from .txt, .md, .json, and supported source files.
- **PRD-005-AC02:** Results include the original file, a location within it, and the matching text.

<a id="prd-006"></a>
#### PRD-006 — Index PDFs directly

**Decision:** Agreed

The product must submit text, scanned, and mixed-content PDFs directly to the multimodal embedding model through RagEmbed.

- **PRD-006-AC01:** A text query can retrieve relevant content from each PDF type using the submitted PDF input.
- **PRD-006-AC02:** Results identify the original PDF and the matching page or page range.

<a id="prd-007"></a>
#### PRD-007 — Index modern Office documents

**Decision:** Agreed

The product must index Word (.docx), Excel (.xlsx), and PowerPoint (.pptx) documents through RagEmbed's direct document-input processing.

- **PRD-007-AC01:** Queries retrieve relevant Word content, Excel sheet/cell content, and PowerPoint slide content.
- **PRD-007-AC02:** Results identify the file and the document location, sheet/cells, or slide.
- **PRD-007-AC03:** Indexing does not execute macros or require Microsoft Office automation.

<a id="prd-008"></a>
#### PRD-008 — Index images directly

**Decision:** Agreed

The product must embed image inputs directly through RagEmbed's multimodal model for text-query retrieval.

- **PRD-008-AC01:** Image indexing uses the original image data.
- **PRD-008-AC02:** A relevant text query returns the original image reference and a score.
- **PRD-008-AC03:** Image indexing and retrieval do not require generated description text.

<a id="prd-025"></a>
#### PRD-025 — Index video directly

**Decision:** Draft

The product must submit video inputs directly to RagEmbed's multimodal model for text-query retrieval.

- **PRD-025-AC01:** A relevant text query can retrieve an indexed video.
- **PRD-025-AC02:** Results identify the original video and the matching time range.

### Execution and configuration

<a id="prd-009"></a>
#### PRD-009 — Run on Windows 10 and 11

**Decision:** Agreed

RagGripMcp and RagEmbed must run on Windows 10 and Windows 11.

- **PRD-009-AC01:** Configuration, indexing, and retrieval work on both Windows versions.

<a id="prd-010"></a>
#### PRD-010 — Run in the foreground or as a service

**Decision:** Agreed

RagGripMcp must support foreground execution and native Windows service installation/uninstallation.

- **PRD-010-AC01:** A normal user can run and configure the foreground executable using writable paths.
- **PRD-010-AC02:** Service installation/uninstallation uses elevation when required.
- **PRD-010-AC03:** The installed service starts and stops with its configured identity and paths.

<a id="prd-011"></a>
#### PRD-011 — Expose MCP through HTTP or stdio

**Decision:** Draft

The server must expose retrieval over HTTP or stdio, selected through startup options or persisted configuration.

- **PRD-011-AC01:** An MCP client can invoke retrieval through either configured transport.
- **PRD-011-AC02:** The server reports the active transport.

<a id="prd-012"></a>
#### PRD-012 — Provide browser configuration and a REST API

**Decision:** Draft

The server must host a /config application and REST API for configuring and observing the installation.

- **PRD-012-AC01:** Users can configure endpoints, monitored directories/types, text chunk settings, and database location.
- **PRD-012-AC02:** Saved settings survive restart and are distinguished from settings awaiting application.
- **PRD-012-AC03:** The application shows index, processing, and RagEmbed status.

### Failures and transitions

<a id="prd-016"></a>
#### PRD-016 — Report readiness and processing failures

**Decision:** Proposed

The product must expose indexing and model readiness and report processing failures independently for each file.

- **PRD-016-AC01:** An unreadable or malformed file produces a visible failure while unrelated valid files can still be indexed.
- **PRD-016-AC02:** Users can distinguish ready, processing, model-loading, and failed/unavailable states.

<a id="prd-018"></a>
#### PRD-018 — Configure remote access and provider use explicitly

**Decision:** Agreed

The product must require API keys for remotely exposed RagGripMcp HTTP endpoints and explain where configured remote operations send content.

- **PRD-018-AC01:** A remote HTTP binding without an API key is rejected.
- **PRD-018-AC02:** Setup identifies retrieved content sent to MCP clients and file/query/candidate data sent to RagEmbed.
- **PRD-018-AC03:** Hosted inference is selected explicitly in RagEmbed; setup identifies content sent to that provider.

<a id="prd-019"></a>
#### PRD-019 — Reindex and migrate recoverably

**Decision:** Agreed

The product must prevent incompatible embedding searches and preserve a recoverable index during reindexing or database migration.

- **PRD-019-AC01:** Changes to the embedding model, vector-affecting settings, dimensions, or text chunking require reindexing.
- **PRD-019-AC02:** Search returns an explicit reindexing state until a full replacement index is ready.
- **PRD-019-AC03:** Failed or interrupted transitions preserve the last-good index and report a recoverable state.
- **PRD-019-AC04:** Database-location changes validate the destination, pause writes, and migrate existing content without re-embedding unchanged files.

<a id="prd-022"></a>
#### PRD-022 — Resume ingestion after restart

**Decision:** Proposed

The product must preserve ingestion progress so interrupted work can resume after restart.

- **PRD-022-AC01:** Successfully committed unchanged files remain completed.
- **PRD-022-AC02:** Interrupted files are identified as unfinished and can be processed again.

### Shared embedding service

<a id="prd-023"></a>
#### PRD-023 — Share RagEmbed across independent indexes

**Decision:** Agreed

Multiple RagGripMcp installations must be able to use one separately deployed RagEmbed service while retaining independent local collections.

- **PRD-023-AC01:** Two installations submit their own file data to the same endpoint and store the returned records locally.
- **PRD-023-AC02:** Each installation searches only its own index and returns citations to its own source files.
- **PRD-023-AC03:** RagEmbed receives file data without mounting or opening the clients' directories.
- **PRD-023-AC04:** RagGripMcp and RagEmbed also work as separate processes on one machine through loopback.

<a id="prd-024"></a>
#### PRD-024 — Select local or hosted inference

**Decision:** Agreed

RagEmbed must support interchangeable local and hosted embedding providers selected through its JSON configuration.

- **PRD-024-AC01:** Both provider implementations expose the same file/query embedding contract to RagGripMcp.
- **PRD-024-AC02:** Provider/model configuration and credentials belong to RagEmbed.
- **PRD-024-AC03:** Cached local models support inference without Internet access.

## Component responsibilities

| Component | Responsibility |
| --- | --- |
| [RagGripMcp](02-rag-grip-mcp-requirements.md) | Executable lifecycle, MCP, configuration API/UI |
| [RagGrip](03-rag-grip-requirements.md) | Local indexing/retrieval orchestration and RagEmbed calls |
| RagDal | Local persistence, queries, compatibility, recovery |
| RagQueue | Local file discovery, changes, scheduling, progress |
| RagData | Model-input preparation, text chunking, source locations |
| [RagEmbed](07-rag-embed-requirements.md) | Direct multimodal model calls, query embeddings, reranking, model information, provider configuration |

## Open behavior decisions

| ID | Decision | Affected requirements |
| --- | --- | --- |
| PRD-Q002 | Required text encodings and Office coverage beyond main content, such as formula results, notes, and embedded tables | PRD-005, PRD-007 |

Detailed GRIP, DAL, QUEUE, and DATA requirements remain to be written before the complete release set is finalized.

