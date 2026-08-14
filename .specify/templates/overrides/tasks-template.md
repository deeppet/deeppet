---
description: "DeepPet task list template for feature implementation"
---

# Tasks: [FEATURE NAME]

**Input**: Design documents from `/specs/[###-feature-name]/`

**Prerequisites**: `spec.md` and `plan.md`; use `research.md`, `data-model.md`,
`contracts/`, `quickstart.md`, and `checklists/` when present.

## Required Format

```text
[ID] [P?] [Story] Description with exact file path(s)
```

- `[P]` means files are independent and can be worked on in parallel.
- `[Story]` is `[US1]`, `[US2]`, etc.; use `[Foundation]` or `[Polish]` for cross-story work.
- Every task must name exact source, resource, test, or documentation paths.
- Tests are mandatory for behavior changes. Put contract/pure tests before implementation where practical; do not label tests optional.

## Phase 1: Setup and Contract

**Purpose**: Confirm scope, existing code, source of truth and test fixtures.

- [ ] T001 [Foundation] Update `specs/[###-feature]/contracts/` for API/data/analytics as applicable
- [ ] T002 [Foundation] Add or update acceptance fixture and `quickstart.md`
- [ ] T003 [Foundation] Record behavioral differences and affected module docs

## Phase 2: Foundational Tests and Boundaries

**Purpose**: Complete prerequisites that block all user stories.

- [ ] T004 [Foundation] Add decoder/state/idempotency tests in exact test paths
- [ ] T005 [Foundation] Add migration, resource, permission or config prerequisites in exact paths
- [ ] T006 [Foundation] Implement shared semantic model/repository boundary without presentation-to-network coupling

**Checkpoint**: Foundational contract and tests are ready; no user story starts with an untested boundary.

## Phase 3: User Story 1 - [Title] (Priority: P1)

**Goal**: [What value this story delivers]

**Independent Test**: [Exact test command/action and expected result]

### Tests

- [ ] T007 [P] [US1] Add unit/contract test in `tests/[exact path]`
- [ ] T008 [P] [US1] Add integration/UI test in `tests/[exact path]`

### Implementation

- [ ] T009 [US1] Implement state/service changes in `src/[exact path]`
- [ ] T010 [US1] Implement presentation/interaction changes in `src/[exact path]`
- [ ] T011 [US1] Add localized strings, accessibility semantics, analytics and error mapping in exact paths

**Checkpoint**: User Story 1 works independently and is verifiable end to end.

## Phase 4: Additional User Stories

Repeat the same test-first structure for each P2/P3 story. Do not combine stories
when they have different release value or failure recovery.

- [ ] T012 [P] [US2] Tests in `tests/[exact path]`
- [ ] T013 [US2] Implementation, localization, error states and docs in exact paths

## Phase 5: Cross-Cutting Validation and Delivery

- [ ] T014 [Polish] Verify loading/empty/error/permission/offline/cancelled states
- [ ] T015 [Polish] Verify replay, duplicate, malformed, unauthorized and retry behavior
- [ ] T016 [P] [Polish] Run the relevant test/lint/build commands and update affected module docs
- [ ] T017 [Polish] Run `$speckit-analyze`, resolve findings, and run `$speckit-converge` if work remains

## Dependencies and Execution Order

- Setup/contract precedes foundational tests and boundaries.
- Foundational tasks block user stories.
- Within each story: contract/model -> tests -> implementation -> integration -> polish.
- `[P]` is valid only for different files with no data dependency; same-file tasks are sequential.
- A story is not complete until its tests, resources, docs, and current-machine validation are recorded.
