# RAG Grip MCP product requirements

| Field | Value |
| --- | --- |
| Document status | Draft — for owner review |
| Owner | Product owner |
| Target release | v1: Windows, single user |
| Last updated | 2026-12-13 |
| Protocol | [Requirements and planning conventions](README.md) |

## Purpose and intended use

RAG Grip MCP makes the user's local files searchable for an LLM client. Each RagGripMcp instance hosts configuration and MCP retrieval, monitors that machine's files, and maintains its own local index. RagEmbed is a separate executable that processes submitted file data through RagData and provides embeddings and reranking through REST APIs. The client uses returned source material to generate the final answer.

The initial user has several Windows computers at home and one GPU machine. RagEmbed runs on the GPU machine; RagGripMcp runs on each computer, including computers without a GPU, and uses its configured RagEmbed endpoint for indexing and search. RagGripMcp and RagEmbed can also run together on the GPU machine using a loopback connection. Each machine's collection remains independent. Single-user scope does not introduce tenants, shared-user accounts, or per-user document permissions.

```mermaid
flowchart LR
    subgraph A[Computer A - no GPU required]
        MA[RagGripMcp and local files]
        IA[Local index A]
        MA <--> IA
    end
    subgraph B[Computer B - no GPU required]
        MB[RagGripMcp and local files]
        IB[Local index B]
        MB <--> IB
    end
    subgraph G[GPU computer]
        E[RagEmbed REST service]
        D[RagData processing and chunking]
        L[Local models]
        E --> D
        E --> L
    end
    MA <-->|File data, embeddings, query and reranking| E
    MB <-->|File data, embeddings, query and reranking| E
    E -.->|Explicitly configured alternative| C[Hosted cloud embedding provider]
```

The diagram summarizes PRD-023/PRD-024; model execution is selected inside RagEmbed and no central collection index is introduced.

## Release scope

### In scope for v1

- Text/source files, text and scanned PDFs, modern Office files, and photographs described by local Florence inference.
- Shared RagEmbed file processing, chunking, embeddings, and reranking; local vector persistence on each RagGripMcp machine.
- Interchangeable RagEmbed embedding clients for local LLama-based inference and explicitly configured hosted cloud models.
- Collection capacity of 1,000,000 files and approximately 200 GB of source data, predominantly images.
- A GPU-equipped RagEmbed host; RagGripMcp machines do not require a GPU. Validation includes a RagEmbed configuration with less RAM/VRAM than the owner's development machine and a separate GPU-free RagGripMcp machine.
- MCP retrieval over HTTP or stdio.
- Server-hosted configuration UI and HTTP/REST API.
- Foreground execution and native Windows service installation/uninstallation.
- Shipped .NET/native application runtime components for both executables; local models are downloaded separately without requiring user-installed Python, Ollama, or an additional model server beyond RagEmbed.
- Monitored-directory and RagEmbed-endpoint configuration, operational statistics, advanced token-based chunk settings, and managed database migration in RagGripMcp; JSON-based provider/model and local-cache configuration in RagEmbed.

### Out of scope for v1

- Linux and macOS deployment.
- CPU-only local inference on the RagEmbed host as a required v1 capability.
- Legacy .doc, .xls, and .ppt files.
- Indexing web/cloud sources directly and federated search across different RagGripMcp indexes.
- Server-generated answers, multi-user tenancy, and per-user document permissions.
- Direct multimodal embeddings: a future direction; v1 embeds Florence photo descriptions.
- OCR as the primary photograph-search strategy; scanned-PDF OCR remains in scope.
- Document macro execution.

Exact format variants, Windows environments, model selections, and evaluation targets remain open below.

## Development hardware and resource context

The owner's development setup is a reference environment, not the minimum supported configuration:

| Item | Reported setup / estimate |
| --- | --- |
| CPU | Intel Core i9; exact generation/model not yet specified |
| System memory | 128 GB RAM |
| GPU | NVIDIA Blackwell with 96 GB VRAM; exact device/driver not yet specified |
| Embedding and reranker models | User-estimated 6–7 GB VRAM; exact models and loading policy not yet selected |
| Target collection | 1,000,000 files; approximately 200 GB of source data, predominantly images |

RagEmbed is intended to work with less RAM/VRAM than this development machine and always runs on a GPU-equipped host, including when a hosted cloud embedding client is selected. Local inference may require a compatible NVIDIA GPU; CPU-only local inference is not a release requirement. RagGripMcp indexing and retrieval on other machines require no GPU or locally loaded inference models. The exact lower-hardware configurations, total memory budgets, evaluation corpus, network conditions, and latency/freshness targets remain open in PRD-Q004/PRD-Q006.

The source-data volume is a collection-capacity estimate; index size and model-cache size must be measured separately.

The 6–7 GB estimate is for the planned embedding/reranker models, not a measured total application budget or minimum GPU specification. Florence, OCR, batching, runtime working memory, and model residency/scheduling still need to be accounted for in the agreed evaluation environment.

## Main user flows

1. Configure RagEmbed's JSON file on the GPU machine, choose local or hosted inference, and start RagEmbed.
2. Start RagGripMcp on each computer, open /config, and configure local directories and the RagEmbed endpoint.
3. RagGripMcp sends file data to RagEmbed and stores returned chunks, source locations, and embeddings in its own local index.
4. Observe processing and address file, endpoint, or model failures.
5. Connect an MCP client to the desired machine; RagGrip uses RagEmbed for the query embedding and reranking, and searches that machine's index.
6. Retrieve ranked excerpts/citations and let the client generate an answer.
7. Change configuration and inspect application, reindex, restart, or migration effects.

Requirements define the obligations; these flows introduce no additional completion criteria.

## Requirements

### Retrieval and access

<a id="prd-001"></a>
#### PRD-001 — Retrieve grounded source content

**Kind:** Functional  
**Release:** v1  
**Decision:** Agreed

The product must provide retrieval of indexed local-file content to an MCP client so that the client's LLM can use the results to answer the user's question.

**Acceptance criteria**

- **PRD-001-AC01:** A text query returns ranked source chunks with file/location citations and scores, as refined by MCP-024 and MCP-025.
- **PRD-001-AC02:** The server returns retrieval results rather than generating a final natural-language answer.

<a id="prd-002"></a>
#### PRD-002 — Single-user access with local defaults

**Kind:** Functional  
**Release:** v1  
**Decision:** Agreed

Each RagGripMcp instance must serve one user's machine-local collection, with local MCP access enabled by default and remote MCP access available only through explicit configuration.

**Acceptance criteria**

- **PRD-002-AC01:** A fresh RagGripMcp configuration accepts local clients and does not expose a listener on a non-loopback address.
- **PRD-002-AC02:** Remote MCP access can be enabled explicitly without changing the single-user ownership model.

**Dependencies / open decisions:** Remote authentication and the content-sharing boundary are defined in PRD-018 and MCP-028.

<a id="prd-004"></a>
#### PRD-004 — Persist a local vector index

**Kind:** Functional  
**Release:** v1  
**Decision:** Draft

The product must store and search embeddings in a persistent local vector database.

**Acceptance criteria**

- **PRD-004-AC01:** Indexed content remains searchable after a normal server restart without re-embedding unchanged source files.
- **PRD-004-AC02:** Each RagGripMcp database resides at that instance's configured local data location and does not require an external database service or an index hosted by RagEmbed.

### Supported content

<a id="prd-005"></a>
#### PRD-005 — Index text and source files

**Kind:** Functional  
**Release:** v1  
**Decision:** Draft

The product must extract and index readable text files, including plain text, Markdown, JSON, and source code.

**Acceptance criteria**

- **PRD-005-AC01:** The agreed text-format/encoding corpus is extracted and searchable, including .txt, .md, .json, and representative source files.
- **PRD-005-AC02:** Returned results identify the source file and a location within the extracted content.

**Dependencies / open decisions:** The exact encoding, size, and source-language acceptance corpus is pending in PRD-Q002.

<a id="prd-006"></a>
#### PRD-006 — Index text and scanned PDFs

**Kind:** Functional  
**Release:** v1  
**Decision:** Agreed

The product must index text PDFs and scanned PDFs, using OCR on the RagEmbed host when a page requires text extraction from an image.

**Acceptance criteria**

- **PRD-006-AC01:** Queries retrieve text from representative text PDFs and from the agreed scanned-PDF OCR corpus.
- **PRD-006-AC02:** PDF results include a file reference and page location.

**Dependencies / open decisions:** OCR languages, mixed-page handling, quality targets, and protected-file behavior are pending in PRD-Q002.

<a id="prd-007"></a>
#### PRD-007 — Index modern Office files

**Kind:** Functional  
**Release:** v1  
**Decision:** Agreed

The product must index modern Word (.docx), Excel (.xlsx), and PowerPoint (.pptx) files without executing document macros.

**Acceptance criteria**

- **PRD-007-AC01:** Representative .docx text, .xlsx sheet/cell content, and .pptx slide text are searchable.
- **PRD-007-AC02:** Citations identify the file and the agreed document, sheet/cell, or slide location.
- **PRD-007-AC03:** Processing does not execute macros or require Microsoft Office automation.

**Dependencies / open decisions:** Detailed extraction rules for formulas, notes, tables, and protected files belong to DATA; see PRD-Q002.

<a id="prd-008"></a>
#### PRD-008 — Index descriptions of photographs

**Kind:** Functional  
**Release:** v1  
**Decision:** Agreed

The product must use a Florence model local to the RagEmbed host to describe photographs and embed the generated descriptions for text-query retrieval.

**Acceptance criteria**

- **PRD-008-AC01:** A supported photograph submitted from a RagGripMcp machine is processed by RagEmbed through RagData using the configured local Florence model, and its description enters the text-embedding pipeline.
- **PRD-008-AC02:** A relevant text query can return the photograph's generated description with a reference to the original image.
- **PRD-008-AC03:** The v1 photograph retrieval path does not require direct multimodal embeddings.

**Dependencies / open decisions:** Florence variant, description task/prompt, supported image formats, and description-quality checks are pending in PRD-Q003. OCR is not the v1 photograph-search strategy.

### Platform and packaging

<a id="prd-009"></a>
#### PRD-009 — Support Windows in v1

**Kind:** Constraint  
**Release:** v1  
**Decision:** Agreed

The first release must support Windows; Linux and macOS support is deferred to later releases.

**Acceptance criteria**

- **PRD-009-AC01:** Installation and execution of both executables, local inference on RagEmbed, and indexing/retrieval from RagGripMcp pass on the applicable environments in the agreed v1 Windows compatibility matrix.
- **PRD-009-AC02:** The v1 release does not claim Linux or macOS support.
- **PRD-009-AC03:** The compatibility matrix includes at least one RagEmbed host with less than 128 GB RAM and less than 96 GB VRAM, using a compatible NVIDIA GPU, plus a separate GPU-free RagGripMcp machine; the exact minimums are agreed before finalization.

**Dependencies / open decisions:** The GPU requirement belongs to RagEmbed, not to every RagGripMcp installation. Windows versions/architectures, exact RAM/VRAM minimums for each role, and compatible device/driver support remain in PRD-Q004.

<a id="prd-010"></a>
#### PRD-010 — Support foreground and native service execution

**Kind:** Operational  
**Release:** v1  
**Decision:** Agreed

The RagGripMcp Windows executable must run from the command line and support installing/uninstalling itself as a native Windows service; ordinary execution must not require administrator privileges, while service installation/uninstallation may require elevation.

**Acceptance criteria**

- **PRD-010-AC01:** A normal user can run and configure the foreground executable with writable configuration/data locations.
- **PRD-010-AC02:** The executable can install and uninstall its Windows service with the necessary elevation.
- **PRD-010-AC03:** The installed service starts, stops, and hosts the configured server using the agreed service identity and configuration/data paths.

**Dependencies / open decisions:** Service identity, startup policy, and interactive model setup are pending in MCP-Q001.

<a id="prd-011"></a>
#### PRD-011 — Expose MCP over HTTP or stdio

**Kind:** Functional  
**Release:** v1  
**Decision:** Draft

The server must expose the retrieval service through an MCP endpoint using either HTTP or stdio, selected at startup through command-line options or persisted configuration.

**Acceptance criteria**

- **PRD-011-AC01:** A compatible MCP client can invoke retrieval over either supported transport in its configured startup mode.
- **PRD-011-AC02:** The active transport and its startup configuration can be determined without interpreting undocumented defaults.

**Dependencies / open decisions:** Protocol compatibility, defaults, and command-line precedence are pending in MCP-Q008.

### Configuration and operation

<a id="prd-012"></a>
#### PRD-012 — Host browser-based configuration

**Kind:** Functional  
**Release:** v1  
**Decision:** Draft

The server must host a web configuration application and an HTTP/REST API for configuring and observing the service.

**Acceptance criteria**

- **PRD-012-AC01:** The /config browser application presents the configuration sections defined in the server requirements.
- **PRD-012-AC02:** Saved configuration persists across restart and the server reports whether the requested settings are effective.

**Dependencies / open decisions:** API-mediated saving and apply-effect behavior are proposed in MCP-006 through MCP-008.

<a id="prd-013"></a>
#### PRD-013 — Maintain the monitored collection

**Kind:** Functional  
**Release:** v1  
**Decision:** Agreed

The product must update changed files, remove deleted files and files under removed monitored directories from search, and preserve the last good content as visibly stale when a temporary read or processing failure occurs.

**Acceptance criteria**

- **PRD-013-AC01:** New and changed supported files become searchable after successful processing within the agreed freshness target.
- **PRD-013-AC02:** Deleted files and files under a removed monitored directory cease to appear in search after the corresponding change is processed.
- **PRD-013-AC03:** A temporary read/processing failure preserves the file's last successfully indexed content and visibly marks it stale until successful processing or a confirmed deletion.

**Dependencies / open decisions:** Freshness targets and detailed discovery/retry behavior belong to QUEUE.

### Architecture constraints

<a id="prd-014"></a>
#### PRD-014 — Use C# and .NET 10

**Kind:** Constraint  
**Release:** v1  
**Decision:** Draft

Both executables and the backend libraries must be implemented in C# using the .NET 10 SDK.

**Acceptance criteria**

- **PRD-014-AC01:** Backend projects target .NET 10 and build using the documented .NET 10 SDK.
- **PRD-014-AC02:** Supported Windows deployments run with the documented runtime/native dependencies.

<a id="prd-015"></a>
#### PRD-015 — Preserve the component and test boundaries

**Kind:** Constraint  
**Release:** v1  
**Decision:** Draft

The solution must use the component and corresponding test-project structure shown below, with each library owning its stated responsibility.

**Acceptance criteria**

- **PRD-015-AC01:** The solution contains the named source and corresponding test projects in the specified directories.
- **PRD-015-AC02:** Component plans identify ownership of retrieval, persistence, ingestion, file processing/chunking, model execution, and the RagEmbed client/server contract without leaving shared behavior unassigned.

<a id="prd-020"></a>
#### PRD-020 — Ship the required application runtimes

**Kind:** Constraint  
**Release:** v1  
**Decision:** Agreed

The Windows distributions for RagGripMcp and RagEmbed must ship their required .NET and native application runtime components so users can run the supported local-provider workflow without separately installing Python, Ollama, or an additional model server beyond RagEmbed; model files may be downloaded separately.

**Acceptance criteria**

- **PRD-020-AC01:** On a clean supported Windows environment with documented OS/device-driver prerequisites, the installed product runs with its shipped .NET/native application components.
- **PRD-020-AC02:** Configuration, embedding, reranking, Florence photo descriptions, and OCR do not require a user-installed Python environment, Ollama, or an additional model server; RagGripMcp machines use RagEmbed without local inference dependencies.
- **PRD-020-AC03:** Required local models can be acquired and cached on the RagEmbed host and then used without Internet access; remote RagGripMcp machines still require connectivity to RagEmbed, and a selected hosted provider requires its network connection.

**Dependencies / open decisions:** Exact native backends, compatible GPU/drivers, minimum hardware, and distribution packaging are selected/documented under PRD-Q004 and EMB-Q003.

### Quality and recovery

<a id="prd-016"></a>
#### PRD-016 — Expose processing failures and readiness

**Kind:** Operational  
**Release:** v1  
**Decision:** Proposed

The product must expose indexing/model readiness and actionable processing failures without making one failed file prevent unrelated files from being processed.

**Acceptance criteria**

- **PRD-016-AC01:** A deliberately unreadable or malformed file produces a visible failure while a valid unrelated file can still be indexed.
- **PRD-016-AC02:** The user can distinguish a ready index from model acquisition, indexing, and failed/unavailable states.

**Dependencies / open decisions:** Error categories and observability details require GRIP, QUEUE, DATA, and MCP-021.

<a id="prd-017"></a>
#### PRD-017 — Meet agreed retrieval and resource targets

**Kind:** Quality  
**Release:** v1  
**Decision:** Proposed

The product must meet agreed retrieval-quality, latency, ingestion-freshness, and resource targets on a versioned representative corpus and documented Windows environment.

**Acceptance criteria**

- **PRD-017-AC01:** A reproducible evaluation defines source fixtures, queries, relevant expected results, environment, and measurement procedure.
- **PRD-017-AC02:** Recorded measurements meet the agreed quality, latency, freshness, and resource thresholds.

**Dependencies / open decisions:** PRD-Q006 blocks finalization: the 1,000,000-file/~200 GB workload is agreed, but numeric quality/latency/freshness/resource thresholds and the lower-hardware benchmark environment are not. This requirement cannot be verified until they are defined.

<a id="prd-018"></a>
#### PRD-018 — Make the remote content boundary explicit

**Kind:** Operational  
**Release:** v1  
**Decision:** Agreed

The product must keep RagGripMcp's configuration and MCP HTTP endpoints on loopback by default, require an API key for each remotely exposed RagGripMcp endpoint, and disclose the distinct content-sharing boundaries for remote MCP access, RagEmbed processing, and hosted inference.

**Acceptance criteria**

- **PRD-018-AC01:** Default RagGripMcp configuration does not permit remote retrieval.
- **PRD-018-AC02:** Enabling a remote HTTP endpoint requires an API key, and remote-access setup explains that retrieved content/citations are sent to remote MCP clients.
- **PRD-018-AC03:** Setup explains that file data and search query/candidate text are sent to the configured RagEmbed host; hosted inference is a separate explicit provider choice in RagEmbed and can send inference inputs to that provider. Enabling remote MCP access alone does not select a hosted provider.

**Dependencies / open decisions:** RagEmbed access policy remains open in EMB-Q005. Downstream behavior of a client's LLM is outside this server's control.

<a id="prd-019"></a>
#### PRD-019 — Preserve index compatibility and recover transitions

**Kind:** Operational  
**Release:** v1  
**Decision:** Agreed

The product must prevent searches from mixing incompatible embedding representations and provide recoverable behavior for reindexing and database-location transitions.

**Acceptance criteria**

- **PRD-019-AC01:** Changing embedding model, effective vector dimensions, or chunking semantics never mixes incompatible vectors, even when dimensions match. This applies to RagEmbed configuration changes and switching endpoints; full reindexing rejects searches with an explicit reindexing status until the new index is ready.
- **PRD-019-AC02:** An interrupted or failed transition has an observable recoverable state and does not silently discard the last usable index.
- **PRD-019-AC03:** Changing the database location validates the destination, pauses writes, safely migrates the existing index, and retains recovery if migration fails.

**Dependencies / open decisions:** Reindex triggers, search rejection during full reindexing, and managed migration are agreed. Migration query availability and transition cancellation/recovery remain open in MCP-Q006.

<a id="prd-021"></a>
#### PRD-021 — Support the target collection capacity

**Kind:** Quality  
**Release:** v1  
**Decision:** Agreed

The product must support indexing and searching a collection of 1,000,000 supported files with approximately 200 GB of source data, predominantly images.

**Acceptance criteria**

- **PRD-021-AC01:** A versioned capacity fixture represents 1,000,000 valid supported files, approximately 200 GB of source data, and the agreed predominantly-image mix; eligible files can be indexed without an undocumented collection-size cap.
- **PRD-021-AC02:** At the target scale, file/index counts and retrieval results correctly reflect the successfully indexed fixture and its source references.
- **PRD-021-AC03:** Capacity validation runs on the agreed smaller-hardware RagEmbed host with a GPU-free RagGripMcp machine and records per-component index/model-cache disk use, observed RAM/VRAM use, and network conditions.

**Dependencies / open decisions:** Exact fixture composition and lower-hardware configuration remain in PRD-Q004/PRD-Q006. Initial-ingestion duration, search latency, update freshness, and resource ceilings remain separate open success targets.

<a id="prd-022"></a>
#### PRD-022 — Bound and resume large-collection ingestion

**Kind:** Operational  
**Release:** v1  
**Decision:** Proposed

The product must process large collections within documented working-memory budgets and preserve ingestion progress so a restart can resume work without repeating successfully committed unchanged files solely because the process restarted.

**Acceptance criteria**

- **PRD-022-AC01:** After interrupting and restarting ingestion, committed unchanged files retain their completed state and remaining work can resume under the documented recovery policy.
- **PRD-022-AC02:** Discovery, processing, and model execution honor documented RAM/VRAM and concurrency/batch budgets during the capacity test without memory use growing unbounded with total file count.

**Dependencies / open decisions:** This recommendation follows from the agreed million-file workload. The owner must review it; QUEUE/GRIP/DAL define recovery and backpressure contracts, and PRD-Q006 defines measurable budgets.

### Shared inference across machines

<a id="prd-023"></a>
#### PRD-023 — Share one GPU host across independent local indexes

**Kind:** Functional  
**Release:** v1  
**Decision:** Agreed

The product must support multiple RagGripMcp installations using one separately deployed RagEmbed executable on a GPU-equipped machine for file processing, chunking, embedding generation, and reranking, while each installation retains its own local collection and index.

**Acceptance criteria**

- **PRD-023-AC01:** At least two RagGripMcp machines, including a machine without a GPU, index their own local files through the same RagEmbed endpoint without requiring inference models on the file-owning machines.
- **PRD-023-AC02:** Each machine's MCP endpoint uses RagEmbed for query embedding and reranking and returns results only from its own local index, with citations identifying its original files.
- **PRD-023-AC03:** File processing works without RagEmbed mounting or directly accessing the clients' file systems; file data is submitted by the owning machine and the returned chunks/embeddings are persisted there.
- **PRD-023-AC04:** RagEmbed and RagGripMcp can run as separate processes on the GPU machine using a loopback endpoint; RagEmbed remains on a GPU-equipped host even when it uses a hosted provider.

**Dependencies / open decisions:** Refined by MCP-034 and the [RagEmbed requirements](07-rag-embed-requirements.md). The processing placement includes RagData extraction, OCR, and Florence descriptions so GPU-free clients can index all supported content. Detailed transfer limits, concurrent-client handling, and recovery policies remain draft contracts.

<a id="prd-024"></a>
#### PRD-024 — Abstract local and hosted embedding providers

**Kind:** Constraint  
**Release:** v1  
**Decision:** Agreed

RagEmbed must abstract embedding-model execution behind interchangeable embedding-client implementations for local LLama-based and hosted-cloud models, selected through its JSON configuration without provider-specific integration in RagGripMcp.

**Acceptance criteria**

- **PRD-024-AC01:** A supported local LLama-based embedding client and a supported hosted-cloud embedding client implement the same RagEmbed-facing contract and are selected through JSON configuration.
- **PRD-024-AC02:** RagGripMcp uses the same RagEmbed REST contract with either implementation; provider URLs, credentials, and model-loading details belong to RagEmbed.
- **PRD-024-AC03:** With local models cached, the local-provider workflow needs no Internet access; a remote file-owning machine still needs connectivity to RagEmbed. Hosted inference is explicitly configured and its content-sharing boundary is disclosed under PRD-018.

**Dependencies / open decisions:** Exact supported providers/models, reranking implementations, and dimension-reduction behavior are refined in EMB-Q003. Hosted embedding selection does not move OCR or Florence processing out of RagEmbed.

## Component boundaries and solution structure

This structure defines the component boundaries under PRD-015, including a separately deployable inference host. Detailed dependencies belong in component requirements/plans.

```text
/src
    /RagGripMcp
        /WebAssets
    /RagEmbed
    /RagGrip
    /RagDal
    /RagQueue
    /RagData
/tests
    /RagGripMcpTests
    /RagEmbedTests
    /RagGripTests
    /RagDalTests
    /RagQueueTests
    /RagDataTests
```

| Component | Responsibility | Requirements |
| --- | --- | --- |
| RagGripMcp | Per-machine executable, MCP/configuration hosting, UI, RagEmbed endpoint setting, and lifecycle | [Server](02-rag-grip-mcp-requirements.md) |
| RagEmbed | GPU-host executable; REST file/query embeddings and reranking, model information, provider abstraction, JSON configuration; uses RagData | [Embedding service](07-rag-embed-requirements.md) |
| RagGrip | Per-machine retrieval/service orchestration and calls to RagEmbed | [Core service](03-rag-grip-requirements.md), boundary draft |
| RagDal | Persistence abstraction, queries, and index compatibility | Planned DAL document |
| RagQueue | Machine-local discovery, scheduling, and ingestion lifecycle | Planned QUEUE document |
| RagData | File extraction, OCR, Florence descriptions, chunking, and source metadata invoked by RagEmbed | Planned DATA document |

Shared outcomes have a product parent and owned component requirements. PRD-019, for example, spans orchestration, persistence, and ingestion; component documents must assign each part.

## Open decisions

The product owner owns all questions. A blocking question must be resolved or its affected capability explicitly deferred before finalization.

| ID | Decision needed | Affected requirements | Blocks finalization? | Resolution |
| --- | --- | --- | --- | --- |
| PRD-Q002 | Exact text encodings/limits, PDF/Office extraction/citation corpus, OCR languages, and protected/malformed-file policy | PRD-005, PRD-006, PRD-007 | Yes | Modern Office and text/scanned PDFs agreed; detailed corpus pending |
| PRD-Q003 | Florence variant/task, image formats, representative photos, and description-quality checks | PRD-008 | Yes | Florence descriptions/text embeddings agreed; exact model/formats/evaluation pending |
| PRD-Q004 | Windows versions/architectures, per-component lower-hardware baselines, and compatible NVIDIA GPU/drivers | PRD-009, PRD-014, PRD-020, PRD-021, PRD-023 | Yes | RagEmbed runs on the GPU host; RagGripMcp supports GPU-free machines; lower RAM/VRAM validation for RagEmbed agreed; exact matrix/minimums pending |
| PRD-Q006 | Evaluation/capacity fixture, quality/latency/freshness/ingestion-duration/resource targets, concurrent-client/network conditions, and measurement procedure | PRD-017, PRD-021, PRD-022, PRD-023 | Yes | 1,000,000 files/~200 GB per collection, predominantly images, agreed; development setup and 6–7 GB model estimate recorded; fixture details, per-component budgets, shared-host workload, network conditions, and time/quality thresholds pending |

## Document readiness

Resolve blocking questions, review draft/proposed requirements, and complete the release component requirement set before finalizing requirements under G-REQ.

