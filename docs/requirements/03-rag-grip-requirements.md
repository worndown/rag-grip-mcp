# RagGrip core-service boundary draft

| Field | Value |
| --- | --- |
| Document status | Draft — component boundaries; detailed requirements not yet written |
| Owner | Product owner |
| Target release | v1: Windows, single user, per-machine index |
| Last updated | 2026-12-13 |
| Protocol | [Requirements and planning conventions](README.md) |

## Purpose and responsibility

RagGrip implements the service hosted by each RagGripMcp installation. It orchestrates machine-local indexing and retrieval through RagQueue/RagDal and calls the configured RagEmbed REST endpoint for file processing, document/query embeddings, reranking, and model information.

RagEmbed owns model execution and uses RagData for file extraction, OCR, local Florence descriptions, chunking, and source-location metadata. RagGrip does not load inference models or require a local GPU. The file-owning machine reads its own file data, and RagEmbed receives that data rather than accessing the machine's directories.

## Boundaries to refine

This map describes the current architecture; detailed GRIP requirements remain to be written.

| Area | RagGrip/client-side role | Owning requirements |
| --- | --- | --- |
| File ingestion | Coordinate local file reads/jobs, submit file data and per-collection chunk settings, and persist returned chunks/vectors/source metadata locally | PRD-013, PRD-023, EMB-003; detailed QUEUE/DAL/GRIP requirements pending |
| Query embedding | Request a query vector from RagEmbed and enforce compatibility with the local index | PRD-019, MCP-018, EMB-004, proposed EMB-008 |
| Candidate retrieval | Search only this installation's local index and apply its query/path/type filters | PRD-001, PRD-004, PRD-023, MCP-024 |
| Reranking | Submit query/candidate text and map returned IDs/scores back to local source records | EMB-005, MCP-025 |
| Compatibility/transitions | Detect remote embedding/processing changes, coordinate reindexing, and reject searches during full reindexing | PRD-019, MCP-018; proposed EMB-008 |
| Readiness/failure | Surface remote-service and local processing/index states; retain last-good local content under the caller recovery policy | PRD-013, PRD-016, MCP-021; proposed MCP-035 |

## Dependencies and remaining work

[Product](01-product-requirements.md), [RagGripMcp](02-rag-grip-mcp-requirements.md), and [RagEmbed](07-rag-embed-requirements.md) requirements define the current topology and service boundary. Detailed GRIP requirements, IDs, acceptance criteria, parent/child mappings, and shared QUEUE/DAL/DATA contracts remain to be written before G-REQ.
