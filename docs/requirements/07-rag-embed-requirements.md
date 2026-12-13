# RagEmbed embedding-service requirements

| Field | Value |
| --- | --- |
| Document status | Draft — for owner review |
| Owner | Product owner |
| Target release | v1: Windows, single user, shared inference service |
| Last updated | 2026-12-13 |
| Protocol | [Requirements and planning conventions](README.md) |
| Product parent | [Product requirements](01-product-requirements.md) |

## Purpose and responsibility

RagEmbed is a separately deployable executable. It processes file data submitted by RagGripMcp installations, uses RagData for extraction, image preparation, and text chunking, generates text/image/query embeddings, reranks supplied search candidates, and reports active embedding-model information through REST APIs. Embedding clients hide local or hosted-cloud model implementations behind the same service contract. Direct multimodal embedding is required; the exact model and compatible local runtime have not been selected.

Multiple RagGripMcp installations can share a RagEmbed endpoint. Each RagGripMcp instance reads its own files and stores returned text chunks or image records and their embeddings in its own local database. RagEmbed receives file data rather than opening a path on the originating machine. RagData prepares photographs for direct image embedding and performs scanned-PDF OCR within RagEmbed.

All RagEmbed configuration resides in its own JSON file. RagGripMcp configures the RagEmbed endpoint and per-collection chunk settings; it does not configure the provider or load the models. A hosted-cloud embedding implementation changes where embedding inference executes, while RagEmbed continues to perform file processing. The [product hardware requirements](01-product-requirements.md#inference-hardware) specify the GPU requirement for local embedding inference and GPU-free operation with hosted inference.

## Scope

### In scope

- A new Windows executable with shipped .NET/native runtime dependencies.
- File extraction, image preparation, and text chunking through RagData, including scanned-PDF OCR for the existing supported formats.
- REST text/file and direct image embeddings, compatible text-query embeddings, reranking, and model information.
- Local and hosted-cloud embedding-client implementations with a shared multimodal contract; exact models and compatible runtimes remain open.
- JSON-based listener, provider/model, local-cache, processing-default, and resource configuration.
- Shared use by several independent RagGripMcp installations and co-location with RagGripMcp on the same machine.

### Out of scope

- Directory crawling, monitoring, client-local index persistence, and federated collection search; these remain with RagGripMcp/RagQueue/RagDal/RagGrip.
- MCP hosting or final-answer generation.
- A separate configuration UI or model-management API in this revision.
- CPU-only local embedding inference as a required v1 capability.
- Multi-user tenancy and per-user document permissions.
- Generating photograph captions as an intermediate step for embedding or retrieval.

## Caller flows and API responsibilities

1. Configure RagEmbed's JSON file, choose local or hosted inference, start RagEmbed, and obtain its model information.
2. A RagGripMcp instance discovers a file, reads it locally, and sends its data, format/source metadata, and per-collection chunk settings to RagEmbed.
3. RagEmbed uses RagData to extract/OCR and chunk document text or prepare photograph image inputs. It embeds text chunks or images directly and returns text where available, modality, source locations, and vectors for local persistence by the caller.
4. For search, RagGrip obtains a compatible text-query embedding from RagEmbed and retrieves text/image candidates from that machine's local index. Text candidates can be submitted for reranking; image-only candidates follow the modality-aware ranking policy still to be defined in EMB-Q002/EMB-Q004.
5. RagGrip maps the reordered candidates back to its own source records and returns citations through its MCP host.

This table summarizes numbered requirements. Route names, HTTP verbs, serialization, and sync/async mechanics belong to the eventual API contract; the operation names below do not establish routes.

| Operation | Input | Output | Requirement |
| --- | --- | --- | --- |
| Process file and embed | File data, format hint/source identity, text chunk size/overlap | Text chunks or image records, modality, source locations, vectors, active embedding metadata | EMB-003 |
| Embed query | Query text and query role | Query vector and active embedding metadata | EMB-004 |
| Rerank | Query text and candidate IDs/text; image-candidate handling pending | Candidate IDs in ranked order with scores | EMB-005 |
| Model information | Information request | Active embedding-model identity, supported input modalities, dimensions, dimension-reduction support | EMB-007 |
| Compatibility/processing metadata | Information/request expectations | Proposed representation identity, text tokenizer budget/defaults, image input limits, processing revision | EMB-008 |

## Requirements

### Executable and configuration

<a id="emb-001"></a>
#### EMB-001 — Run a separate executable using RagData

**Kind:** Constraint  
**Release:** v1  
**Decision:** Agreed  
**Parents:** [PRD-014](01-product-requirements.md#prd-014), [PRD-015](01-product-requirements.md#prd-015), [PRD-020](01-product-requirements.md#prd-020), [PRD-023](01-product-requirements.md#prd-023)

RagEmbed must be a separate executable and use RagData for file processing and chunking.

**Acceptance criteria**

- **EMB-001-AC01:** RagEmbed builds as its own C#/.NET 10 executable project with a corresponding RagEmbedTests project and starts independently of RagGripMcp.
- **EMB-001-AC02:** Submitted supported files use RagData's extraction/OCR/image-preparation/text-chunking implementations; embedding-model execution belongs to RagEmbed's configured clients.
- **EMB-001-AC03:** Local-provider and hosted-provider deployments follow the PRD-009 compatibility matrix, and a RagGripMcp caller needs no RagEmbed/model runtime installed locally.
- **EMB-001-AC04:** With hosted inference selected, RagEmbed processes the supported file corpus through RagData, generates file/query embeddings, and reranks candidates without requiring a GPU.

**Dependencies / open decisions:** Windows compatibility/packaging follows PRD-009/PRD-020. Foreground/service hosting and paths remain in EMB-Q001; model/GPU compatibility remains in EMB-Q003 and PRD-Q004.

<a id="emb-002"></a>
#### EMB-002 — Store all service configuration in JSON

**Kind:** Functional  
**Release:** v1  
**Decision:** Agreed  
**Parents:** [PRD-023](01-product-requirements.md#prd-023), [PRD-024](01-product-requirements.md#prd-024)

RagEmbed must store all of its service configuration in a documented JSON file independent of RagGripMcp's config.json.

**Acceptance criteria**

- **EMB-002-AC01:** Listener settings, embedding/reranking provider and model choices, provider connection settings/credentials, local model/cache locations, RagData processing defaults, and supported resource limits are represented in the JSON configuration.
- **EMB-002-AC02:** Startup loads the configured provider/model and processing settings from the documented JSON location; restart preserves their meaning without a separate configuration store or UI.
- **EMB-002-AC03:** RagGripMcp's endpoint and per-collection chunk settings remain caller configuration/request inputs; changing the RagEmbed provider does not require provider-specific settings in RagGripMcp.

**Dependencies / open decisions:** Exact schema/defaults, first-run behavior, validation, and restart versus reload semantics remain in EMB-Q001. JSON is the service configuration store; downloaded model files and runtime state are separate data.

### Processing and inference APIs

<a id="emb-003"></a>
#### EMB-003 — Process submitted files and return text or image embeddings

**Kind:** Functional  
**Release:** v1  
**Decision:** Agreed  
**Parents:** [PRD-005](01-product-requirements.md#prd-005), [PRD-006](01-product-requirements.md#prd-006), [PRD-007](01-product-requirements.md#prd-007), [PRD-008](01-product-requirements.md#prd-008), [PRD-023](01-product-requirements.md#prd-023)

RagEmbed must expose a REST API that accepts file data, processes it through RagData, and returns text-chunk or direct image embeddings with modality and source metadata needed for the caller's local index.

**Acceptance criteria**

- **EMB-003-AC01:** A file existing only on the caller's machine can be processed from its submitted data without a shared drive or RagEmbed access to the originating file system; a client path is source metadata, not a path to open on the RagEmbed host.
- **EMB-003-AC02:** The agreed text/source, PDF, Office, and photo corpus follows the product processing rules: scanned PDFs use OCR, and photographs are embedded directly from image inputs by the configured multimodal model, without generating intermediate captions.
- **EMB-003-AC03:** Results correlate to the submitted source and contain record identity/order, modality, format-appropriate source locations, vectors, and the embedding model/effective dimensions used. Text records contain extracted chunk text; image records identify the original photograph and do not require generated text.
- **EMB-003-AC04:** Text processing uses supplied valid per-collection token chunk size/overlap, with documented RagEmbed defaults when omitted. Image inputs use the selected model's documented preprocessing and limits independently of text chunk settings. Returned text/image vectors are suitable for compatible text-query embeddings.

**Dependencies / open decisions:** Exact payload/transfer/result schema, supported size limits, image-record granularity, source mapping, and completion semantics remain in EMB-Q002 and DATA; model-specific image preprocessing remains in EMB-Q003. RagEmbed does not discover files or persist the caller's collection/index.

<a id="emb-004"></a>
#### EMB-004 — Generate query embeddings through REST

**Kind:** Functional  
**Release:** v1  
**Decision:** Agreed  
**Parents:** [PRD-001](01-product-requirements.md#prd-001), [PRD-008](01-product-requirements.md#prd-008), [PRD-019](01-product-requirements.md#prd-019), [PRD-023](01-product-requirements.md#prd-023)

RagEmbed must expose text-query embedding through REST using the query role compatible with its indexed text and direct image embeddings.

**Acceptance criteria**

- **EMB-004-AC01:** A text query returns one query vector with the embedding model/effective dimensions used, without file extraction or document chunking.
- **EMB-004-AC02:** Query, text-document, and image operations apply the configured multimodal model's appropriate role/encoder conventions and produce vectors in a shared compatible embedding space; matching dimensions alone do not establish compatibility.
- **EMB-004-AC03:** RagGripMcp can perform its local vector search using the returned query vector without a local inference model.

**Dependencies / open decisions:** Query input limits, text/image encoder pairing, and exact role conventions belong to EMB-Q002/EMB-Q003. Compatibility identifiers are proposed in EMB-008.

<a id="emb-005"></a>
#### EMB-005 — Rerank supplied candidates through REST

**Kind:** Functional  
**Release:** v1  
**Decision:** Agreed  
**Parents:** [PRD-001](01-product-requirements.md#prd-001), [PRD-008](01-product-requirements.md#prd-008), [PRD-023](01-product-requirements.md#prd-023)

RagEmbed must expose a REST API that reranks caller-supplied candidate text against a query using the configured reranking implementation.

**Acceptance criteria**

- **EMB-005-AC01:** A valid query and candidate-ID/text list returns ranked candidate IDs with scores under documented scoring/order semantics.
- **EMB-005-AC02:** Returned IDs map to the submitted candidates so RagGrip can preserve its own local source references and citations; RagEmbed does not retrieve additional files or search a central index.
- **EMB-005-AC03:** Changing only the reranker leaves text/image/query embedding compatibility unchanged and does not require re-embedding the callers' indexes.
- **EMB-005-AC04:** Image-only candidates remain eligible for text-query retrieval without generated captions. Their handling alongside reranked text candidates follows a documented modality-aware ranking/score policy.

**Dependencies / open decisions:** Supported rerankers, candidate/input limits, optional/required reranking, ties, and disabled/unavailable behavior remain in EMB-Q002/EMB-Q003/EMB-Q004. Whether image candidates retain vector ranking or use a supported multimodal reranker, the image-data transfer contract if needed, and mixed-result score/merge semantics remain open; a text-only reranker cannot assume every candidate contains text.

<a id="emb-006"></a>
#### EMB-006 — Hide providers behind interchangeable embedding clients

**Kind:** Constraint  
**Release:** v1  
**Decision:** Agreed  
**Parents:** [PRD-024](01-product-requirements.md#prd-024)

RagEmbed must provide interchangeable embedding-client implementations for local and hosted-cloud models behind one provider-independent multimodal service contract.

**Acceptance criteria**

- **EMB-006-AC01:** At least one supported local client and one supported hosted-cloud client implement the shared text/image/query embedding contract and are selectable through JSON configuration.
- **EMB-006-AC02:** RagEmbed's callers use the same request/result semantics with either client; model loading, provider URLs/credentials, tokenization, image preprocessing, and provider response translation remain inside RagEmbed. An unsupported modality produces an explicit error rather than substituting a caption pipeline.
- **EMB-006-AC03:** Local text/image embeddings and reranking operate without Internet access once local models are cached; hosted-provider calls use only the explicitly configured provider. RagData extraction/OCR/image preparation remains on the RagEmbed host.

**Dependencies / open decisions:** Exact initial multimodal models/providers, compatible local native runtimes, and reranking abstraction remain in EMB-Q003. The local runtime will be selected to support the chosen model. Provider switches can change the embedding space and follow PRD-019 rather than promising cross-model vector compatibility.

### Model information and compatibility

<a id="emb-007"></a>
#### EMB-007 — Report basic embedding-model information

**Kind:** Functional  
**Release:** v1  
**Decision:** Agreed  
**Parents:** [PRD-023](01-product-requirements.md#prd-023), [PRD-024](01-product-requirements.md#prd-024)

RagEmbed must expose a REST API returning the active embedding model, supported input modalities, number of dimensions, and whether that model supports dimension reduction.

**Acceptance criteria**

- **EMB-007-AC01:** A ready service returns an unambiguous active embedding-model identifier, supported text/image input modalities, its default/native vector dimension, and a boolean dimension-reduction capability for the selected implementation.
- **EMB-007-AC02:** Information agrees with actual embedding behavior; if reduced dimensions are configured, the effective output dimension is distinguished from the default/native dimension.
- **EMB-007-AC03:** An unready/unavailable model is reported explicitly rather than presenting cached metadata as proof that requests can be processed.

**Dependencies / open decisions:** Exact field names, availability status, and supported dimension selections remain in EMB-Q002/EMB-Q003. A capability flag does not authorize arbitrary vector truncation.

<a id="emb-008"></a>
#### EMB-008 — Identify compatible representations and processing settings

**Kind:** Operational  
**Release:** v1  
**Decision:** Proposed  
**Parents:** [PRD-019](01-product-requirements.md#prd-019), [PRD-024](01-product-requirements.md#prd-024)

RagEmbed must supply sufficient model/processing metadata and request validation for callers to enforce text/image/query embedding compatibility, token-based text chunk limits, and image input limits across endpoint or configuration changes.

**Acceptance criteria**

- **EMB-008-AC01:** Metadata and embedding responses identify an embedding representation covering model identity/revision, text/image encoder pairing, role/prompt behavior, image preprocessing, effective dimensions, and other vector-affecting configuration; file responses also identify the extraction/OCR/text-chunking/image-preparation configuration/revision used.
- **EMB-008-AC02:** The caller can require an expected embedding representation on processing/query requests; a mismatch is rejected explicitly instead of returning vectors from an unexpected representation. Returned identifiers reflect the execution that actually produced the vectors.
- **EMB-008-AC03:** Text tokenizer/input-budget and chunk-default information, or equivalent remote validation, lets RagGripMcp enforce positive model-bounded chunk size and overlap smaller than chunk size without installing a local tokenizer; invalid text settings are rejected without silent truncation. Image format/size limits and model-specific preprocessing are documented and validated independently of text chunk settings; unsupported image inputs are rejected explicitly.
- **EMB-008-AC04:** If reduced dimensions are supported, only documented supported values are accepted and text/image/query operations use the same effective dimension; unsupported reduction is rejected. Reranker-only changes do not change the embedding representation identifier.

**Dependencies / open decisions:** Exact identity construction, processing invalidation, provider revision guarantees, and dimension-selection contract remain in EMB-Q003/EMB-Q004. This extends the requested basic information API as a proposal to support PRD-019 and MCP-016, not as an already approved wire schema.

### Operations

<a id="emb-009"></a>
#### EMB-009 — Acquire and cache supported local models

**Kind:** Functional  
**Release:** v1  
**Decision:** Draft  
**Parents:** [PRD-008](01-product-requirements.md#prd-008), [PRD-020](01-product-requirements.md#prd-020), [PRD-024](01-product-requirements.md#prd-024)

RagEmbed must acquire and cache supported local multimodal embedding, reranking, and any required OCR models on its own host for subsequent use without repeated downloads.

**Acceptance criteria**

- **EMB-009-AC01:** Supported local models have documented identities/source links, formats/backends, and readiness information; JSON configuration selects their model/cache locations and acquisition behavior.
- **EMB-009-AC02:** Once the required local models are cached, they load and run without fetching them again or contacting a cloud inference service.
- **EMB-009-AC03:** Failed/interrupted acquisition is visible and a partial model is not reported ready.

**Dependencies / open decisions:** Model/cache controls reside in RagEmbed's JSON configuration. Exact models, initiation/retry/integrity, and cache cleanup remain in EMB-Q003. Model storage/memory needs and cache-size tuning can be documented during implementation.

<a id="emb-010"></a>
#### EMB-010 — Bound and separate requests from multiple callers

**Kind:** Operational  
**Release:** v1  
**Decision:** Proposed  
**Parents:** [PRD-022](01-product-requirements.md#prd-022), [PRD-023](01-product-requirements.md#prd-023)

RagEmbed must bound in-flight work from multiple RagGripMcp instances using configured concurrency/batch settings and model/provider limits without mixing their processing results.

**Acceptance criteria**

- **EMB-010-AC01:** Overlapping requests from at least two callers correlate chunks/vectors/rerank results only to their originating request/candidate IDs, even when local source paths or IDs are identical across machines.
- **EMB-010-AC02:** File transfers, temporary processing data, queued/running work, and model batches remain bounded by the configured processing settings and model/provider input limits; overload returns an explicit busy/retryable outcome or follows a documented bounded queue.
- **EMB-010-AC03:** One malformed or failed file request does not stop valid unrelated requests; stopping a RagGripMcp process does not terminate RagEmbed or other callers' work.

**Dependencies / open decisions:** Overload/cancellation behavior remains in EMB-Q004. Scheduling strategy and hardware-dependent concurrency/batch defaults can be selected during planning without a fixed shared-host workload or performance benchmark. Caller separation is request/result correlation within single-user scope, not a new tenancy model.

<a id="emb-011"></a>
#### EMB-011 — Report failures and interruption explicitly

**Kind:** Operational  
**Release:** v1  
**Decision:** Proposed  
**Parents:** [PRD-016](01-product-requirements.md#prd-016), [PRD-019](01-product-requirements.md#prd-019), [PRD-023](01-product-requirements.md#prd-023)

RagEmbed must report actionable request/model/provider failures and interrupted processing without making an incomplete result appear successfully complete.

**Acceptance criteria**

- **EMB-011-AC01:** Invalid/unsupported input, unavailable model/provider, representation mismatch, overload, and internal failure have distinguishable documented API outcomes.
- **EMB-011-AC02:** Timeouts/cancellation/provider retries have finite documented bounds; a failed or interrupted operation cannot be mistaken for a completed file embedding or a valid empty rerank result.
- **EMB-011-AC03:** Restart/shutdown exposes readiness and releases owned model/temporary resources under the documented recovery policy; caller-local indexes remain owned by their RagGripMcp instances.

**Dependencies / open decisions:** Sync/async completion, partial-file behavior, duplicate requests, cancellation, temporary-file cleanup, and reload/restart behavior remain in EMB-Q001/EMB-Q002/EMB-Q004. Local commit/retry/stale-content recovery is owned by GRIP/QUEUE/DAL and MCP-035.

<a id="emb-012"></a>
#### EMB-012 — Make the LAN and hosted-provider boundaries explicit

**Kind:** Operational  
**Release:** v1  
**Decision:** Proposed  
**Parents:** [PRD-018](01-product-requirements.md#prd-018), [PRD-023](01-product-requirements.md#prd-023), [PRD-024](01-product-requirements.md#prd-024)

RagEmbed must support explicitly configured access from RagGripMcp installations on other machines and describe the data sent to RagEmbed and to any selected hosted provider.

**Acceptance criteria**

- **EMB-012-AC01:** Listener binding is configurable in JSON; the proposed default is loopback, and a non-loopback LAN listener requires explicit configuration.
- **EMB-012-AC02:** Setup documents that RagEmbed receives file data, including photographs, and query/candidate inputs, and that a hosted embedding/reranking provider receives the text and/or image inputs needed for its selected inference operation; local-provider inference needs no Internet after model acquisition.
- **EMB-012-AC03:** Ordinary metadata/results/diagnostics do not disclose existing provider credentials or log file/query content unnecessarily.

**Dependencies / open decisions:** The authentication/TLS/trusted-LAN policy for the new service is unresolved in EMB-Q005. RagGripMcp's inbound API-key requirements remain unchanged; this proposal does not silently decide RagEmbed authentication or add connection credentials to RagGripMcp's requested endpoint setting.

## Open decisions

The product owner owns these decisions. Shared contracts are refined with GRIP/DATA/QUEUE/DAL; route names, libraries, and other choices preserving agreed behavior can be selected during planning. Proposed operational policies remain subject to review.

| ID | Decision needed | Affected requirements | Owner | Blocks finalization? | Resolution |
| --- | --- | --- | --- | --- | --- |
| EMB-Q001 | Executable hosting/service policy, JSON location/schema/defaults, invalid-config behavior, first-run setup, and restart/reload semantics | EMB-001, EMB-002, EMB-011 | Product owner | Yes | Separate executable and all-JSON configuration agreed; detailed lifecycle pending; RagGripMcp's service-install obligation does not automatically apply to RagEmbed |
| EMB-Q002 | File transfer and text/image result contract, image-record granularity/source metadata, request/image size limits, sync/async completion, query/rerank inputs and limits, and model-information schema | EMB-003, EMB-004, EMB-005, EMB-007, EMB-011 | Product owner | Yes | REST file/query embedding, reranking, and model information agreed; image results need source references without generated text; exact payloads, image-candidate transfer if needed, and completion behavior pending |
| EMB-Q003 | Exact direct multimodal embedding model, local/cloud clients and compatible native runtimes, text/image encoders and preprocessing, rerankers, tokenizer support, revisions/formats, dimensions/reduction, and acquisition/cache policy | EMB-003, EMB-004, EMB-005, EMB-006, EMB-007, EMB-008, EMB-009 | Product owner | Yes | Direct image embeddings compatible with text queries and local/cloud abstraction agreed; exact model, providers, runtime, preprocessing, and reduction behavior remain undecided; model memory needs and hardware-dependent tuning belong to implementation |
| EMB-Q004 | Representation/processing change detection, bounded retries/overload, cancellation/partial results, rerank optionality, image-only/mixed-candidate ranking and score merging, and caller recovery | EMB-005, EMB-008, EMB-010, EMB-011 | Product owner | Yes | Independent local indexes and no incompatible vector mixing agreed; image retrieval cannot depend on captions; detailed metadata, modality-aware ranking, and recovery/overload policies pending; scheduling and hardware-dependent tuning belong to planning |
| EMB-Q005 | RagEmbed LAN authentication, credential transport if required, TLS/trusted-network policy, and diagnostics/content retention | EMB-012 | Product owner | Yes | Cross-machine connectivity required; explicit binding/content disclosure proposed; access policy remains for review rather than assuming RagGripMcp's inbound keys also authenticate its outbound RagEmbed calls |

## Dependencies and ownership

- [Product requirements](01-product-requirements.md) define shared inference, provider-dependent hardware requirements, file capabilities, Windows/runtime constraints, independent local indexes, content boundaries, and representative retrieval checks.
- [RagGripMcp requirements](02-rag-grip-mcp-requirements.md) define the endpoint setting, read-only service metadata, local configuration/MCP hosting, and caller failure presentation.
- [RagGrip boundary draft](03-rag-grip-requirements.md) assigns orchestration of file processing, query embedding, local candidate retrieval, reranking, and compatibility checks to the client side.
- RagData owns extraction/OCR/image-preparation/text-chunking/source-location implementations; RagEmbed hosts those operations and direct multimodal model execution. Detailed DATA requirements remain unwritten.
- RagQueue owns client-local discovery/retries/progress; RagDal owns client-local persistence/compatibility/recovery. RagEmbed has no central collection database or requirement to mount client directories.

## Document readiness

Review draft model/cache behavior and proposed compatibility, concurrency, failure/recovery, and LAN policies. Resolve blocking questions and complete the remaining component requirements before finalizing requirements under G-REQ.
