# Feature Specification: [FEATURE NAME]

**Feature Branch**: `[###-feature-name]`

**Created**: [DATE]

**Status**: Draft

**Input**: User description: "$ARGUMENTS"

## Scope and Impact *(mandatory)*

**Affected areas**: [Modules, surfaces, or entry points this change touches]

**User-visible outcome**: [What changes for the user and why it matters]

**Non-goals**: [Explicitly state what is not included]

**Behavioral differences**: [None, or list each difference across surfaces/entry
points with reason, user impact, and how behavior stays semantically equivalent]

## User Scenarios and Testing *(mandatory)*

### User Story 1 - [Brief Title] (Priority: P1)

[Describe one independently valuable user journey in plain language]

**Why this priority**: [Value and priority rationale]

**Independent Test**: [Exact action and observable result]

**Acceptance Scenarios**:

1. **Given** [initial state], **When** [action], **Then** [expected outcome]
2. **Given** [initial state], **When** [action], **Then** [expected outcome]

### User Story 2 - [Brief Title] (Priority: P2)

[Describe the next independently testable journey, or remove this section]

**Why this priority**: [Value and priority rationale]

**Independent Test**: [Exact action and observable result]

**Acceptance Scenarios**:

1. **Given** [initial state], **When** [action], **Then** [expected outcome]

### Edge and Failure States *(mandatory)*

| Condition | Expected domain state | User-visible behavior | Retry/side effect |
| --- | --- | --- | --- |
| Loading | [state] | [behavior] | [behavior] |
| Empty | [state] | [behavior] | [behavior] |
| Invalid input | [state] | [behavior] | [behavior] |
| Permission denied | [state] | [behavior] | [behavior] |
| Network/transport failure | [state] | [behavior] | [behavior] |
| Unauthorized | [state] | [behavior] | [behavior] |
| User cancellation | [state] | [behavior] | [behavior] |

Mark rows Not Applicable with a reason instead of deleting them.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: System MUST [specific capability]
- **FR-002**: System MUST [validation, state, or persistence behavior]
- **FR-003**: System MUST [shared semantic outcome across affected surfaces]

### Non-Functional Requirements

- **NFR-001**: [Accessibility, localization, performance, security, or privacy requirement]
- **NFR-002**: [Idempotency, offline, lifecycle, or compatibility requirement]

### API and Data Contract

- API/event contract changes: [None or link to `contracts/` files]
- IDs, ordering, replay, auth, and migration rules: [Describe or link]
- Local ownership and source of truth: [Server/cache/database/preferences]

### Analytics Contract

- Analytics required: `[yes/no]`
- Events: [Link `contracts/analytics.md`; include name/version/trigger/result/properties]
- Privacy/consent/retention: [Decision; never include user text, credentials, model output, tool data, or file content]

## Key Entities and State Transitions *(include when applicable)*

- **[Entity]**: [Meaning, string IDs, fields and relationships]
- **[State machine]**: [Allowed transitions, terminal states and replay/cancellation behavior]

## Success Criteria *(mandatory)*

- **SC-001**: [Measurable user or system outcome]
- **SC-002**: [Acceptance outcome covering all affected surfaces]
- **SC-003**: [Performance, reliability, accessibility, or error recovery outcome]

## Test Matrix *(mandatory)*

| Case | Test path | Fixture or expected result |
| --- | --- | --- |
| Happy path | [path] | [result] |
| Loading/empty/error | [path] | [result] |
| Auth/network/cancel | [path] | [result] |
| Replay/duplicate/malformed | [path] | [result] |

## Assumptions and Dependencies

- [Assumption about users, existing behavior, or rollout]
- [Dependency on external API, service capability, design source, or system permission]
- [Open question; use `NEEDS CLARIFICATION` until resolved]
