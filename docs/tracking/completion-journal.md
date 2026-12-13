# Completion journal

This is an append-only record of work, verification, and remaining issues. Current requirement status lives in [requirement coverage](requirement-coverage.md); process rules live in the [requirements protocol](../requirements/README.md).

Use the project's America/Los_Angeles date/time. Append corrections instead of rewriting historical completion claims. Do not include credentials or document contents unnecessarily.

## Entry pattern

### JOURNAL-<number> — <Date> — <Work item>

- **Scope:** requirement/acceptance IDs, plan/tasks, or documentation-only work.
- **Change:** concrete result and reason.
- **Verification:** checks run, results, and environment.
- **Evidence:** tested revision/snapshot and artifact/log links.
- **Remaining:** blockers, incomplete criteria, or follow-up work.
- **Status effect:** exact coverage changes; distinguish documentation work from implementation.

## Entries

### JOURNAL-001 — 2026-12-12 — Establish requirements and tracking structure

- **Scope:** documentation structure; PRD-001 through PRD-019 and MCP-001 through MCP-032 were assigned IDs and criteria. No application criterion is claimed complete.
- **Change:** restructured product/server drafts; added protocol/template, plan conventions, coverage register, and journal. Preserved component names and recorded original versus agreed versus proposed intent.
- **Agreed direction:** single user; local defaults with authenticated opt-in remote HTTP; local inference; modern Office and text/scanned PDFs; Florence photo descriptions followed by text embeddings; Windows first; ordinary execution unelevated, native service install/uninstall may be elevated; text-query retrieval with optional limit/path/type filters and ranked cited chunks; advanced token chunk settings; embedding/chunk changes require reindexing; reranker-only changes do not; managed database migration; temporary file failures retain visibly stale last-good content.
- **Verification:** documentation checks pending; append the validation result separately.
- **Evidence:** local working-tree documents; no commit or baseline recorded.
- **Remaining:** resolve blocking product/server decisions, review proposed/carried-forward requirements, and write GRIP/DAL/QUEUE/DATA requirements before G-REQ.
- **Status effect:** 51 written requirements and 141 acceptance criteria registered; every application requirement remains Unplanned, with no checks mapped or passed.


### JOURNAL-002 — 2026-12-12 — Review and validate the documentation scaffold

- **Scope:** documentation checks; MCP-033 restored configurable enabled file types from the original product draft; PRD-002's note now reflects the agreed remote boundary.
- **Change:** registered the additional requirement/criteria, added PRD-Q009 for deployment/runtime footprint, and clarified that routine implementation choices do not automatically require product approval.
- **Verification:** all 8 Markdown documents passed local file-link/anchor checks, table/fence checks, unique requirement/acceptance IDs, required metadata, known parent/requirement/question references, and exact coverage/criterion-count checks. Final register: 52 requirements, 143 acceptance criteria, 52 rows; 21 question IDs are defined, including resolved questions.
- **Evidence:** documentation validation output in this authoring session against the local working tree; no Git baseline or application build exists.
- **Remaining:** reindex search availability, runtime footprint, workload/evaluation targets, and the other recorded baseline questions remain under discussion.
- **Status effect:** documentation scaffold validated; all 52 application requirements remain Unplanned with no acceptance verification claimed.


### JOURNAL-003 — 2026-12-12 — Record reindex, runtime, and collection-scale decisions

- **Scope:** PRD-009, PRD-017, PRD-019 through PRD-022, MCP-018, and MCP-026; documentation and coverage updates only.
- **Agreed decisions:** full reindexing rejects searches with an explicit reindexing status until the new index is ready; the product ships required .NET/native application runtimes without user-installed Python, Ollama, or a separate model server; v1 may require a compatible NVIDIA GPU and is validated below the owner's development RAM/VRAM; target collection is 1,000,000 files and approximately 200 GB of source data, predominantly images.
- **Context:** development setup is Intel Core i9, 128 GB RAM, NVIDIA Blackwell with 96 GB VRAM. The user estimates 6–7 GB VRAM for planned embedding/reranker models; this is not a measured total application budget or minimum specification.
- **Change:** added agreed PRD-020 runtime distribution and PRD-021 capacity requirements; added PRD-022 bounded/resumable ingestion as a proposal; refined reindex acceptance criteria; updated question resolutions and coverage counts.
- **Verification:** all 8 Markdown documents passed local links/anchors, table/fence structure, unique IDs, required metadata, known requirement/parent/question references, and exact requirement/criterion-count coverage checks. Current register: 55 requirements, 153 acceptance criteria, 55 rows.
- **Evidence:** documentation validation output in this authoring session against the local working tree; no application build or baseline is claimed.
- **Remaining:** exact smaller-hardware matrix, full model memory budgets, capacity-fixture details, quality/time/resource thresholds, PRD-022 review, migration availability/recovery, and other recorded baseline questions.
- **Status effect:** documentation updated and checked; all application requirements remain Unplanned and no application acceptance criterion is verified.


