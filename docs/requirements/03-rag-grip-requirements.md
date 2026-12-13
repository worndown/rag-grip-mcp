# RagGrip core-service boundary draft

**Status:** Draft — detailed requirements pending\
**Release:** v1, Windows, single user\
**Updated:** 2026-12-13

RagGrip orchestrates indexing and retrieval for one RagGripMcp installation. It calls the configured RagEmbed endpoint and uses RagQueue and RagDal to maintain that installation's local index.

| Operation | RagGrip responsibility | Existing requirements |
| --- | --- | --- |
| Index files | Submit local file data and text chunk settings to RagEmbed; store returned records, vectors, and source locations locally | PRD-013, PRD-023, EMB-003 |
| Embed queries | Obtain a query vector compatible with the local index | PRD-019, EMB-004 |
| Retrieve candidates | Search the local index with the requested path/type filters and result limit | PRD-001, PRD-004, MCP-024 |
| Rank results | Map reranked candidate IDs to local records and preserve image/video/document matches | EMB-005, MCP-025 |
| Reindex | Detect embedding/chunk-setting changes and reject search during full reindexing | PRD-019, MCP-018 |
| Report state | Expose readiness and failures; preserve last-good content after temporary failures | PRD-013, PRD-016, MCP-035 |

RagEmbed submits text, images, video, PDFs, and supported documents directly to its multimodal model. RagData owns request preparation, text chunking, and source mapping.

Detailed GRIP requirements and the shared DAL/QUEUE/DATA contracts remain to be written. This boundary map does not finalize them.
