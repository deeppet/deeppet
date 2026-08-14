# Implementation Plan: [FEATURE]

**Branch**: `[###-feature-name]` | **Date**: [DATE] | **Spec**: [link]

**Input**: Feature specification from `/specs/[###-feature-name]/spec.md`

## Summary

[Primary requirement, chosen approach, and why it fits the current architecture]

## Technical Context

**Language/runtime**: [Language, version, framework]

**Affected paths**: [Source, test, resource, and config paths]

**External contracts**: [API endpoints, envelope, event sequence, auth, ID and replay rules, or N/A]

**Storage**: [Database/files/preferences/secure storage or N/A]

**Testing**: [Test framework, fixtures and mocks]

**Performance/lifecycle constraints**: [latency, memory, cancellation, background behavior, or N/A]

**Security/privacy/localization constraints**: [tokens, permissions, strings, analytics, data handling]

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

- [ ] I. Spec-first traceability and independent acceptance cases
- [ ] II. Consistent product semantics and documented behavioral differences
- [ ] III. Layer boundaries, state ownership, and component reuse
- [ ] IV. API contract, string IDs, ordering, replay and auth handling
- [ ] V. Analytics event contract and privacy-safe observability, or explicit N/A
- [ ] VI. Loading/empty/error/permission/offline/cancelled state mapping
- [ ] VII. Test plan and current-machine validation commands
- [ ] VIII. Security, localization, accessibility and permission behavior

**Gate result**: [PASS, or list each justified exception in Complexity Tracking]

## Research and Decisions

| Question | Decision | Rationale | Alternatives/rejected reason |
| --- | --- | --- | --- |
| [Question] | [Decision] | [Reason] | [Alternative] |

## Project Structure

### Feature Documentation

```text
specs/[###-feature]/
├── spec.md
├── plan.md
├── research.md
├── data-model.md
├── quickstart.md
├── contracts/
└── tasks.md
```

### Source and Test Paths

```text
[List the exact files and directories affected, e.g.:]
src/[module]/...
tests/[module]/...
```

Replace this example with the exact files and directories affected. Do not include
unused layers or generated files.

**Structure decision**: [Selected paths, dependency direction and why]

## Design

**Shared behavior**: [State machine, copy intent, contract and acceptance cases]

**Module changes**: [Per-module implementation notes, dependency direction]

**Allowed differences and follow-up**: [Reason, impact, test coverage, convergence plan]

## API, Analytics and Error Design

- API/event contract files: [links under `contracts/`]
- Error state matrix: [loading, empty, validation, permission, transport, business, unauthorized, cancellation, storage]
- Retry/idempotency: [duplicate request, replay, pagination, upload, optimistic state]
- Analytics: [events, schema versions, allowed properties, consent/retention, or N/A]
- Security/privacy: [storage, redaction, permissions, no-secret verification]

## Implementation Phases and Validation

1. **Foundation**: [contracts, models, migrations, shared helpers or test fixtures]
2. **P1 user story**: [tests first, implementation, independent checkpoint]
3. **Additional stories**: [ordered dependencies and checkpoints]
4. **Cross-cutting**: [localization, accessibility, analytics, docs, performance]
5. **Validation**: [exact commands and environment conditions]

Each phase must leave the project buildable, and each user story must
have a visible acceptance result before the next priority begins.

## Complexity Tracking

> Fill only when a Constitution gate is not PASS.

| Violation | Why needed | Simpler alternative rejected because | Follow-up |
| --- | --- | --- | --- |
| [None or violation] | [Reason] | [Reason] | [Owner/date] |
