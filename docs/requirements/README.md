# Requirements and delivery protocol

## Purpose and current state

Requirements define what RAG Grip MCP must do. Implementation plans will define how to build it; verification evidence will establish whether it was delivered.

The product and server documents are working drafts. An agreed decision does not establish a document baseline. The core-service document is a placeholder, and the other component requirement documents have not been written. No implementation or verification is claimed.

## Document map

| Document | Prefix | Responsibility |
| --- | --- | --- |
| [Product](01-product-requirements.md) | PRD | User goals, release scope, capabilities, constraints, and success criteria |
| [Server](02-rag-grip-mcp-requirements.md) | MCP | Executable, hosting, configuration API/UI, transports, and lifecycle |
| [Core service](03-rag-grip-requirements.md) | GRIP | Retrieval orchestration; currently a placeholder |
| `04-rag-dal-requirements.md` (planned) | DAL | Persistence, queries, compatibility, and database recovery |
| `05-rag-queue-requirements.md` (planned) | QUEUE | Discovery, scheduling, changes, and ingestion |
| `06-rag-data-requirements.md` (planned) | DATA | Extraction, OCR, photo descriptions, chunking, and source locations |
| [Requirement template](_template.md) | — | Pattern for future documents |
| [Plan conventions](../plans/README.md) | PLAN | Planning and task exit criteria |
| [Requirement coverage](../tracking/requirement-coverage.md) | — | Current plan, verification, evidence, and implementation state |
| [Completion journal](../tracking/completion-journal.md) | JOURNAL | Append-only work and verification history |

Product requirements define outcomes and deliberate architecture constraints. Component requirements refine them through parent links. Do not duplicate normative statements across documents.

## Requirement format

Every application obligation, including operational behavior and technology constraints, receives a permanent ID such as `MCP-014`. IDs are independent of ordering, headings, and release.

Each requirement includes:

- A title and one independently verifiable obligation using **must**.
- Kind: functional, operational, quality, or constraint.
- Target release and decision state.
- Parent requirement IDs when applicable.
- Observable acceptance criteria with permanent IDs such as `MCP-014-AC01`.
- Dependencies, open-question references, and rationale when useful.

Use explicit lowercase ID anchors. Preserve requirement and acceptance IDs when changing titles or order. Never reuse IDs. When splitting or superseding a requirement, assign new IDs and retain a retirement record with replacement links.

Narrative, diagrams, and questions do not introduce hidden obligations. Anything needed to determine completion belongs in a requirement, acceptance criterion, or named gate.

### Decision states

| State | Meaning |
| --- | --- |
| Carried forward | Preserved from the author's original draft; needs baseline review |
| Agreed | Explicitly agreed in the requirements discussion |
| Proposed | Recommended behavior awaiting agreement |
| Deferred | Explicitly outside the current release |
| Retired | Inactive; ID and replacement history remain |

Decision state is authoritative in the requirement document. Implementation state is authoritative only in the coverage table.

### Document states

- **Draft:** being written or discussed.
- **In review:** a complete candidate is being reviewed by the owner.
- **Baselined:** the owner has agreed the document, blocking questions are resolved, and the baseline revision is recorded.

A baseline records the reviewed Git commit/tag, date, and approver. Never invent approval or a revision. A document may be baselined individually; the project requirements gate requires the complete release set.

## Open decisions

Give questions permanent IDs such as `MCP-Q001`. Record the decision needed, affected requirements, owner, whether it blocks the baseline, and resolution. The product owner is the default decision owner.

Resolve every blocking product/behavior question or explicitly defer the affected capability before baseline. Implementation choices that preserve agreed behavior can be resolved in plans; do not make routine algorithm, route-name, or library choices require product approval. Broad question rows may contain both contract decisions and later technical details: only unresolved release behavior blocks baseline. A proposal in this repository is not automatically an agreed requirement.

## Traceability and completion

Maintain this chain:

`requirement → acceptance criterion → plan task → verification check → evidence`

The coverage table has one row for every active requirement. Every acceptance criterion needs a mapped verification method and result. Tests, integration checks, manual scenarios, document inspection, and benchmarks are valid when they establish the actual outcome.

One check can cover several criteria. Parent requirements may use child evidence only when their criteria are explicitly mapped to the relevant child criteria. Child success alone does not establish all parent outcomes.

| Implementation state | Meaning |
| --- | --- |
| Unplanned | No baselined task covers the requirement |
| Planned | Baselined tasks/checks cover every acceptance criterion |
| In progress | Implementation or verification has started |
| Implemented | Relevant code/tasks exist; verification remains incomplete |
| Verified | Every acceptance criterion has passing, reviewable evidence |
| Blocked | A recorded issue prevents progress; retain the prior state in its note |
| Deferred | An agreed scope decision excludes it from the release |

A commit, completed task, or journal entry alone does not establish Verified.

The journal records dates, affected IDs, tasks, changes, checks/results, evidence revisions/locations, and remaining work. Append corrections as new entries. Git retains document history; the journal explains the effect on delivery.

## Project gates

### G-REQ — Requirements ready

- All release requirement documents exist and have agreed baselines.
- Every in-scope obligation has an ID, release, and observable acceptance criteria.
- Blocking questions are resolved; exclusions, dependencies, and component ownership are explicit.
- The evaluation corpus/environment and measurable quality/performance/resource targets are agreed.
- The coverage table accounts for every active requirement.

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

## Baseline changes

Record the reason and affected IDs. Update requirements, impacted plans, coverage, and journal together. Material scope/acceptance changes require the owner's agreement to a revised baseline.

Keep historical evidence and identify evidence invalidated by the change. Return affected requirements to the appropriate incomplete state until new criteria are verified. Editorial changes that preserve meaning do not require unrelated reimplementation or retesting.

## Next steps

1. Resolve open product/server decisions and review carried-forward/proposed requirements.
2. Write GRIP, DAL, QUEUE, and DATA requirements using the template.
3. Baseline the release requirement set and pass G-REQ.
4. Write/baseline detailed plans and pass G-PLAN.
5. Implement and verify against the plans and G-IMPL.

