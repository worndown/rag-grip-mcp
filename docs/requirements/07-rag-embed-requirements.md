# RagEmbed functional requirements

**Status:** Draft — for owner review\
**Release:** v1, Windows 10/11, shared embedding service\
**Updated:** 2026-12-13\
**Product parent:** [Product requirements](01-product-requirements.md)

## Responsibility

RagEmbed accepts file data from RagGripMcp installations and submits text, images, video, PDFs, and supported documents directly to a multimodal embedding model. RagData prepares model requests, applies text chunk settings, and preserves source locations. Each caller stores the returned records in its own local index.

RagEmbed also embeds text queries, reranks supplied candidates, and reports model information. Its JSON configuration selects local or hosted providers. It neither crawls caller directories nor maintains their collection indexes.

| Operation | Input | Result |
| --- | --- | --- |
| Embed file | File data, source identity/type, optional text chunk settings | Source records, locations, vectors, embedding metadata |
| Embed query | Query text | Compatible query vector and embedding metadata |
| Rerank | Query and candidate IDs/content | Ranked candidate IDs and scores |
| Model information | Information request | Readiness, model, supported modalities/formats, dimensions, reduction support |

## Requirements

### Execution and configuration

<a id="emb-001"></a>
#### EMB-001 — Run independently and use RagData

**Decision:** Agreed\
**Parents:** PRD-009, PRD-023

RagEmbed must run as a separate executable and use RagData for model-input preparation, text chunking, and source mapping.

- **EMB-001-AC01:** RagEmbed starts independently of RagGripMcp.
- **EMB-001-AC02:** It processes submitted data from a caller without opening that caller's file system.
- **EMB-001-AC03:** RagGripMcp uses the REST service without loading the inference models.

<a id="emb-002"></a>
#### EMB-002 — Configure the service through JSON

**Decision:** Agreed\
**Parents:** PRD-023, PRD-024

RagEmbed must store its configuration in a JSON file independent of RagGripMcp's config.json.

- **EMB-002-AC01:** Configuration covers listener, embedding/reranking provider/model, provider connection/credentials, local model/cache locations, and text-processing defaults.
- **EMB-002-AC02:** Startup loads the saved settings.
- **EMB-002-AC03:** Caller endpoint and per-collection chunk settings remain in RagGripMcp.

### Embedding and reranking

<a id="emb-003"></a>
#### EMB-003 — Embed submitted files directly

**Decision:** Agreed\
**Parents:** PRD-005, PRD-006, PRD-007, PRD-008, PRD-023, PRD-025

RagEmbed must accept file data through REST and return embeddings with the source records needed for the caller's local index.

- **EMB-003-AC01:** Text, images, video, text/scanned/mixed PDFs, and supported Office documents use the model's corresponding native input capability.
- **EMB-003-AC02:** Results identify the submitted source, record/order, modality, original source location, vector, and embedding representation/dimensions.
- **EMB-003-AC03:** Text inputs use supplied valid chunk size/overlap, or service defaults when omitted.
- **EMB-003-AC04:** Nontext records preserve source references without requiring generated descriptions.
- **EMB-003-AC05:** Unsupported formats or invalid inputs return explicit errors.

<a id="emb-004"></a>
#### EMB-004 — Embed text queries

**Decision:** Agreed\
**Parents:** PRD-001, PRD-019, PRD-023

RagEmbed must return a text-query vector compatible with its file embeddings through REST.

- **EMB-004-AC01:** A valid query returns one vector and its embedding representation/dimensions.
- **EMB-004-AC02:** The query vector can search the caller's text/image/video/document records in the same embedding space.
- **EMB-004-AC03:** Query processing does not invoke file chunking.

<a id="emb-005"></a>
#### EMB-005 — Rerank supplied candidates

**Decision:** Agreed\
**Parents:** PRD-001, PRD-023

RagEmbed must rerank caller-supplied candidates against a text query through REST.

- **EMB-005-AC01:** A query and candidate-ID/text list returns ranked IDs and scores.
- **EMB-005-AC02:** Returned IDs map to the submitted candidates; RagEmbed does not retrieve additional sources.
- **EMB-005-AC03:** Text-only reranking does not discard nontext candidates or require descriptions for them.
- **EMB-005-AC04:** Changing only the reranker does not invalidate file/query embeddings.

Mixed-modality ranking and optional reranking behavior remain in EMB-Q004.

<a id="emb-006"></a>
#### EMB-006 — Support local and hosted providers

**Decision:** Agreed\
**Parents:** PRD-024

RagEmbed must provide interchangeable local and hosted embedding implementations through one multimodal REST contract.

- **EMB-006-AC01:** Both implementations are selectable through JSON.
- **EMB-006-AC02:** Provider selection does not change RagGripMcp's integration or require provider credentials there.
- **EMB-006-AC03:** Local inference works without Internet once models are cached.
- **EMB-006-AC04:** An unsupported input modality returns an explicit error.

### Model information and validation

<a id="emb-007"></a>
#### EMB-007 — Report model information

**Decision:** Agreed\
**Parents:** PRD-023, PRD-024

RagEmbed must expose active embedding-model information through REST.

- **EMB-007-AC01:** Information identifies readiness, model, supported input modalities/formats, native/effective vector dimensions, and dimension-reduction support.
- **EMB-007-AC02:** Reported capabilities agree with actual requests and vectors.
- **EMB-007-AC03:** Unavailable models are reported explicitly.

<a id="emb-008"></a>
#### EMB-008 — Validate compatibility and text settings

**Decision:** Proposed\
**Parents:** PRD-019

RagEmbed must identify the embedding representation used and validate caller compatibility expectations and text chunk settings.

- **EMB-008-AC01:** Model information and responses identify vector-affecting model/settings changes.
- **EMB-008-AC02:** Requests requiring a different representation are rejected.
- **EMB-008-AC03:** Chunk size is positive and within the model's text limit; overlap is nonnegative and smaller than chunk size.
- **EMB-008-AC04:** Unsupported dimension-reduction requests are rejected; supported reductions use consistent file/query dimensions.

### Models, requests, and failures

<a id="emb-009"></a>
#### EMB-009 — Acquire and reuse local models

**Decision:** Draft\
**Parents:** PRD-024

RagEmbed must acquire supported local embedding/reranking models into its configured cache and reuse them.

- **EMB-009-AC01:** Configured models can be acquired on the RagEmbed host.
- **EMB-009-AC02:** Cached models load without repeated downloads.
- **EMB-009-AC03:** Failed/interrupted downloads are reported and partial models are not marked ready.

<a id="emb-010"></a>
#### EMB-010 — Keep callers' requests separate

**Decision:** Proposed\
**Parents:** PRD-023

RagEmbed must support overlapping requests from multiple RagGripMcp installations without mixing their results.

- **EMB-010-AC01:** Requests from two callers return only their own source/candidate IDs, including when local paths or IDs coincide.
- **EMB-010-AC02:** A request the service cannot accept returns an explicit busy/retryable outcome.
- **EMB-010-AC03:** One failed request or stopped caller does not stop unrelated requests or RagEmbed.

<a id="emb-011"></a>
#### EMB-011 — Report failed or interrupted operations

**Decision:** Proposed\
**Parents:** PRD-016, PRD-019, PRD-023

RagEmbed must distinguish successful completion from invalid input, unavailable model/provider, compatibility mismatch, busy state, and internal failure.

- **EMB-011-AC01:** These outcomes are distinguishable through the API.
- **EMB-011-AC02:** Failed, timed-out, or cancelled requests do not report incomplete results as complete.
- **EMB-011-AC03:** Readiness reflects startup/shutdown and model availability.

<a id="emb-012"></a>
#### EMB-012 — Configure cross-machine access

**Decision:** Proposed\
**Parents:** PRD-018, PRD-023, PRD-024

RagEmbed must support explicitly configured access from other machines and identify content sent to the selected hosted provider.

- **EMB-012-AC01:** JSON listener settings support loopback and explicit non-loopback binding.
- **EMB-012-AC02:** Setup identifies file/query/candidate data received by RagEmbed and inputs sent to a configured hosted provider.
- **EMB-012-AC03:** Ordinary API responses and diagnostics do not expose provider credentials.

## Open behavior decisions

| ID | Decision | Affected requirements |
| --- | --- | --- |
| EMB-Q001 | Foreground/service hosting, first-run and invalid-configuration behavior, and restart versus reload | EMB-001, EMB-002, EMB-011 |
| EMB-Q002 | Synchronous versus asynchronous completion, partial-file results, and cancellation | EMB-003, EMB-011 |
| EMB-Q003 | Model-download initiation/retry/cache removal and whether callers can select reduced dimensions | EMB-007, EMB-008, EMB-009 |
| EMB-Q004 | Required/optional reranking and ranking mixed text/image/video/document candidates | EMB-005 |
| EMB-Q005 | Authentication for cross-machine RagEmbed access | EMB-012 |

RagData's detailed requirements will define source mapping and text chunk behavior. GRIP/QUEUE/DAL will define caller retries, commits, and index recovery.
