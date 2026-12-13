# Functional requirements

These documents specify what RagGripMcp and its components do, the inputs they accept, the results they return, and how they respond to changes and failures. Detailed implementation plans follow once the release requirements are agreed.

## Documents

| Document | Responsibility |
| --- | --- |
| [Product](01-product-requirements.md) | Release capabilities and user-visible outcomes |
| [RagGripMcp](02-rag-grip-mcp-requirements.md) | Configuration, MCP access, and executable lifecycle |
| [RagGrip](03-rag-grip-requirements.md) | Indexing and retrieval orchestration; boundary draft |
| RagDal (pending) | Local persistence, search, and database recovery |
| RagQueue (pending) | File discovery, changes, scheduling, and ingestion recovery |
| RagData (pending) | Model-input preparation, text chunking, and source locations |
| [RagEmbed](07-rag-embed-requirements.md) | Direct multimodal embeddings, reranking, model information, and provider configuration |
| [Template](_template.md) | Format for remaining component requirements |
| [Implementation plans](../plans/README.md) | Planning inputs and task format |

The selected multimodal model accepts text, images, video, PDFs, and other supported document formats directly. RagEmbed submits those inputs to the model. RagData prepares requests, chunks text where needed, and preserves source locations.

## Writing requirements

- Give each requirement a stable ID, one clear obligation using **must**, and observable acceptance criteria.
- Keep existing IDs when refining the same behavior. Remove discarded requirements and update their references.
- Link component requirements to their product parents without repeating the product specification.
- Keep decisions marked **Agreed**, **Draft**, or **Proposed**. Editing a draft does not imply owner approval.
- Record only unresolved behavior choices as open questions. Model selection, libraries, wire schemas, algorithms, and tuning belong in implementation plans.
- Edit drafts in place. Do not add change histories, retirement records, coverage registers, or completion journals during requirements drafting.

## From requirements to implementation

### G-REQ — Requirements ready

The owner has agreed the complete release requirement set, blocking behavior questions are resolved, component responsibilities are assigned, and all IDs and links resolve.

### G-PLAN — Implementation plans ready

Each requirement and acceptance criterion maps to concrete implementation tasks with deliverables, dependencies, verification, and exit criteria.

### G-IMPL — Implementation complete

The tasks are delivered and their acceptance checks pass. Record the delivered revision, check results, and supporting evidence.

After finalization, keep requirements, plans, and verification mappings consistent when behavior changes.

