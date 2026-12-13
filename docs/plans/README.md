# Implementation plans

## Current state

No implementation plan is baselined. The project is still defining requirements. Detailed planning begins after the complete release requirement set passes [G-REQ](../requirements/README.md#g-req--requirements-ready).

This file supplies conventions and a task pattern; it is not an implementation plan.

## Layout and identity

Use one plan per component or bounded feature, for example `mcp-implementation-plan.md`. Give plans stable IDs such as `PLAN-MCP-001` and tasks IDs such as `PLAN-MCP-001-T001`. Do not reuse or renumber IDs after recording work against them.

Each plan records:

- Status, owner, target release, and the requirement baseline revisions it implements.
- Covered requirement and acceptance-criterion IDs.
- Architecture/design choices and their rationale.
- Tasks, dependencies, deliverables, risks requiring concrete handling, and recovery/data-transition work.
- Verification methods and task exit criteria.
- Its baseline revision/date/approver and relevant [G-PLAN](../requirements/README.md#g-plan--implementation-plans-ready) checks.

Plans refine requirements; they do not silently change scope or acceptance criteria. Send requirement changes back through the requirements protocol.

## Task pattern

### PLAN-AREA-001-T001 — <Deliverable>

**Requirement coverage:** <linked requirement and acceptance-criterion IDs>  
**Dependencies:** <task/component dependencies>  
**Deliverable:** <bounded, reviewable result>

**Implementation steps**

1. <Concrete action>
2. <Concrete action>

**Verification**

| Acceptance criterion | Method / check | Fixture / environment | Expected outcome |
| --- | --- | --- | --- |
| AREA-001-AC01 | <test, manual scenario, inspection, or benchmark> | <setup> | <observable result> |

**Exit criteria**

- The specified deliverable exists at the reviewed revision.
- Every mapped check has the expected result.
- Any recovery/error-path work assigned to this task is verified.
- Evidence and remaining issues are recorded in the coverage table and journal.

Support tasks may reference relevant constraints/gates rather than falsely claiming functional acceptance coverage.

## Traceability and execution

Map every in-scope acceptance criterion to one or more tasks/checks. Update [requirement coverage](../tracking/requirement-coverage.md) when a plan is baselined and when verification changes. The coverage table remains authoritative for current requirement state.

Record completed task work and results in the [completion journal](../tracking/completion-journal.md). Evidence identifies the tested commit/build or local snapshot, environment, exact check, and result. A task completion record is not a substitute for passing acceptance criteria.

Use meaningful checks appropriate to the change. A test that merely mirrors implementation does not establish the intended behavior.

