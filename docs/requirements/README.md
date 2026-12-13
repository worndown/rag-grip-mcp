# Requirements and planning conventions

## Purpose and current state

Requirements define what RAG Grip MCP must do. Implementation plans will define how to build it; verification evidence will establish whether it was delivered.

The product, server, and RagEmbed documents are working drafts for owner review. The core-service document records component boundaries but has no detailed requirements; DAL, QUEUE, and DATA requirement documents have not been written.

The current architecture supports several RagGripMcp installations with independent machine-local indexes using one separately deployed RagEmbed executable for file processing, text chunking, direct multimodal embeddings, and reranking. Photographs are embedded from image inputs for compatible text-query retrieval without intermediate captions; the exact multimodal model/runtime remains open. RagEmbed uses RagData and owns JSON-based local/cloud model configuration; RagGripMcp configures its endpoint. Local embedding inference requires a GPU with at least 16 GB VRAM; hosted inference requires no GPU. See PRD-008/PRD-009/PRD-023/PRD-024, MCP-034, and the EMB requirements.

## Working on drafts

Keep documents focused on current thinking. Edit requirements in place, remove discarded requirements and acceptance criteria, and remove resolved questions after incorporating their answers into the requirements. Update every affected reference in the same edit.

Keep an existing ID when the same requirement is refined. New items receive unique IDs; gaps in numbering are acceptable. Every requirement, acceptance-criterion, parent, and question reference must resolve to a current definition. Remove references to deleted items or point them to the appropriate current requirement.

Do not add retirement records, replacement histories, draft change logs, implementation-status registers, coverage rows, or completion-journal entries while requirements are being developed. Delivery tracking begins only after the owner finalizes the release requirements.

## Document map

| Document | Prefix | Responsibility |
| --- | --- | --- |
| [Product](01-product-requirements.md) | PRD | User goals, release scope, capabilities, constraints, and success criteria |
| [Server](02-rag-grip-mcp-requirements.md) | MCP | Executable, hosting, configuration API/UI, transports, and lifecycle |
| [Core service](03-rag-grip-requirements.md) | GRIP | Per-machine retrieval/index orchestration and RagEmbed calls; boundary draft, detailed requirements pending |
| `04-rag-dal-requirements.md` (planned) | DAL | Persistence, queries, compatibility, and database recovery |
| `05-rag-queue-requirements.md` (planned) | QUEUE | Discovery, scheduling, changes, and ingestion |
| `06-rag-data-requirements.md` (planned) | DATA | Extraction, OCR, image preparation, text chunking, and source locations used by RagEmbed |
| [Embedding service](07-rag-embed-requirements.md) | EMB | Separate executable, RagData processing, REST text/image/query embeddings, reranking/model information, JSON configuration, and local/cloud clients |
| [Requirement template](_template.md) | — | Pattern for future documents |
| [Plan conventions](../plans/README.md) | PLAN | Planning and task exit criteria |

Product requirements define outcomes and deliberate architecture constraints. Component requirements refine them through parent links. Do not duplicate normative statements across documents.

## Requirement format

Every application obligation, including operational behavior and technology constraints, receives an ID such as `MCP-034`. IDs are independent of ordering and headings.

Each requirement includes:

- A title and one independently verifiable obligation using **must**.
- Kind: functional, operational, quality, or constraint.
- Target release and decision state.
- Parent requirement IDs when applicable.
- Observable acceptance criteria with IDs such as `MCP-034-AC01`.
- Dependencies, open-question references, and rationale when useful.

Use explicit lowercase ID anchors and keep requirement/acceptance IDs consistent across titles, criteria, parent links, and other references.

Narrative, diagrams, and questions do not introduce hidden obligations. Anything needed to determine completion belongs in a requirement, acceptance criterion, or named gate.

### Decision states

| State | Meaning |
| --- | --- |
| Draft | Current requirement awaiting owner review |
| Agreed | Explicitly agreed in the requirements discussion |
| Proposed | Recommended behavior awaiting agreement |
| Deferred | Explicitly outside the current release |

Decision state records the current level of agreement in the requirement document.

### Document states

- **Draft:** being written or discussed.
- **In review:** a complete candidate is being reviewed by the owner.
- **Finalized:** the owner has agreed the document and blocking questions are resolved.

A release baseline can be recorded when the requirements are finalized. The project requirements gate needs the complete release set; agreement on an individual requirement does not finalize the document.

## Open decisions

Give unresolved questions IDs such as `MCP-Q001`. Record the decision needed, affected requirements, owner, whether it blocks finalization, and the remaining uncertainty. The product owner is the default decision owner.

Resolve every blocking product/behavior question or explicitly defer the affected capability before finalization. Implementation choices that preserve agreed behavior can be resolved in plans; routine algorithm, route-name, or library choices do not require product approval. In mixed question rows, only unresolved release behavior blocks finalization. A proposal is not automatically an agreed requirement.

Capacity estimates, benchmark dataset sizes, and hardware-dependent performance/resource tuning do not block finalization. Numeric targets become release requirements only when the owner explicitly adopts them. Verification should establish the required behavior on representative supported configurations without introducing additional scale or performance obligations.

## Delivery tracking after finalization

Once the owner finalizes the release requirement set, establish this chain:

`requirement → acceptance criterion → plan task → verification check → evidence`

A requirement-coverage register will map current requirements and acceptance criteria to plan tasks, verification checks, results, and evidence. A completion journal will record delivery work and remaining issues. Neither is maintained during drafting.

Tests, integration checks, manual scenarios, document inspection, and benchmarks are valid when they establish the actual outcome. One check can cover several criteria. Parent requirements may use child evidence only when their criteria are explicitly mapped to the relevant child criteria.

Verification evidence identifies the delivered revision/environment, check, outcome, and supporting artifact. A commit or completed task alone does not establish that an acceptance criterion passed.

## Project gates

### G-REQ — Requirements ready

- All release requirement documents exist and are finalized by the owner.
- Every in-scope obligation has an ID, release, and observable acceptance criteria.
- Blocking questions are resolved; exclusions, dependencies, and component ownership are explicit.
- Acceptance criteria identify the representative scenarios and supported environments needed to verify required behavior.
- Every ID/link reference resolves to a current requirement, criterion, or unresolved question.

### G-PLAN — Implementation plans ready

- G-REQ has passed for the release.
- Baselined plans cover every requirement and acceptance criterion.
- Tasks have bounded deliverables, dependencies, verification methods, and exit criteria.
- Recovery, index/data transitions, platform validation, and operational documentation are planned.
- No in-scope criterion remains unmapped.

### G-IMPL — Implementation and verification complete

- Every task meets its exit criteria or is accounted for by an agreed scope/plan change.
- Every in-scope requirement is Verified against the delivered revision/environment.
- Required integration, recovery, compatibility, quality/performance, and resource checks pass.
- No unresolved blocker prevents a required outcome.
- Setup/user/operational documentation is complete.
- Coverage and journal records reflect the delivered revision.

For each task, record its planned check results and evidence before closing it. Broaden testing only when a change, failure, or unresolved concern justifies it.

## Changes after finalization

After requirements are finalized and delivery tracking has started, coordinate requirement changes with affected plans, verification mappings, and evidence. Material scope/acceptance changes need the owner's agreement to the updated release requirements.

Reverify changed acceptance criteria when needed. Editorial changes that preserve meaning do not require unrelated reimplementation or retesting.

## Next steps

1. Review the shared-inference product/server/RagEmbed drafts and resolve open decisions, including proposed compatibility, outage, concurrency, and LAN policies.
2. Write detailed GRIP, DAL, QUEUE, and DATA requirements using the template and the revised component boundaries.
3. Finalize the release requirement set, pass G-REQ, and then establish delivery tracking.
4. Write/baseline detailed plans and pass G-PLAN.
5. Implement and verify against the plans and G-IMPL.

