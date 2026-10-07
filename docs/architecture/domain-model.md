# Domain Model

```mermaid
erDiagram
  User ||--o{ AuditLog : writes
  ProtocolVersion ||--o{ Participant : pinned_by
  Participant ||--o{ StudyVisit : schedules
  Participant ||--o{ AdverseEvent : reports
  Participant ||--o{ ProtocolDeviation : records
  Participant ||--o{ AuditLog : references
```

## Entities

- `User`
  Schema/model file: [prisma/schema.prisma](../../prisma/schema.prisma) — `model User`
  Primary service owner: [src/lib/auth/session.ts](../../src/lib/auth/session.ts) — `getSessionFromRequest()`

- `ProtocolVersion`
  Schema/model file: [prisma/schema.prisma](../../prisma/schema.prisma) — `model ProtocolVersion`
  Primary service owner: [src/services/protocolService.ts](../../src/services/protocolService.ts) — `createProtocolVersion()` and `activateProtocolVersion()`

- `Participant`
  Schema/model file: [prisma/schema.prisma](../../prisma/schema.prisma) — `model Participant`
  Primary service owner: [src/services/participantService.ts](../../src/services/participantService.ts) — `createScreeningParticipant()`, `enrollParticipant()`, `getParticipantDetail()`, and `completeStudy()`

- `StudyVisit`
  Schema/model file: [prisma/schema.prisma](../../prisma/schema.prisma) — `model StudyVisit`
  Primary service owner: [src/services/visitService.ts](../../src/services/visitService.ts) — `completeVisit()`

- `AdverseEvent`
  Schema/model file: [prisma/schema.prisma](../../prisma/schema.prisma) — `model AdverseEvent`
  Primary service owner: [src/services/safetyEventService.ts](../../src/services/safetyEventService.ts) — `recordAdverseEvent()`

- `ProtocolDeviation`
  Schema/model file: [prisma/schema.prisma](../../prisma/schema.prisma) — `model ProtocolDeviation`
  Primary service owner: [src/services/safetyEventService.ts](../../src/services/safetyEventService.ts) — `recordDeviation()`

- `AuditLog`
  Schema/model file: [prisma/schema.prisma](../../prisma/schema.prisma) — `model AuditLog`
  Primary service owner: [src/services/auditService.ts](../../src/services/auditService.ts) — `record()`

## Key Relationships

- Participants pin to a single protocol version through `pinnedProtocolVersionId` in [prisma/schema.prisma](../../prisma/schema.prisma). The enrollment workflow that sets it lives in `participantService.enrollParticipant()` in [src/services/participantService.ts](../../src/services/participantService.ts).
- Visit schedules are derived from a protocol version’s `visitTemplates` and the participant’s `enrolledAt` timestamp in `buildScheduledVisits()` in [src/lib/domain/protocolRules.ts](../../src/lib/domain/protocolRules.ts).
- Safety data is participant-owned. `recordAdverseEvent()` and `recordDeviation()` in [src/services/safetyEventService.ts](../../src/services/safetyEventService.ts) both verify the participant first through [src/repositories/participantRepository.ts](../../src/repositories/participantRepository.ts).
- Audit logs are append-only and written through `auditService.record()` in [src/services/auditService.ts](../../src/services/auditService.ts), then queried through `auditRepository.listByParticipantId()` in [src/repositories/auditRepository.ts](../../src/repositories/auditRepository.ts). Protocol-version audit rows carry `participantId: null` (`protocolService.ts:58,82`), so they never appear in any participant's audit trail, and no endpoint lists them.

## Runtime store versus schema

The Prisma schema is a design artifact. At runtime every repository reads and writes `getMockDb()` (`src/lib/mock-db/store.ts:54-56`), a module-level object cloned from `src/lib/mock-db/seed.ts` (lines 44-52). That has consequences a reader should know:

- **Constraints in the schema are not enforced at runtime.** `screeningNumber @unique`, `studySubjectId @unique` (`schema.prisma:93-94`), and `@@unique([participantId, visitCode])` (line 137) exist only as service-level checks: `findByScreeningNumber` (`participantService.ts:117-123`) and `findByStudySubjectId` (176-182). Visit-code uniqueness is not checked at all. Visit ids are built as `${participantId}-${visitCode}` (`protocolRules.ts:39`), so a duplicate visit code in one template would create two visits with the same id.
- **Field drift.** The schema's `ProtocolVersion.visitTemplates` is `Json` (line 79). The TypeScript type is `VisitTemplate[]` (`domain.ts:58`), validated only on create (`protocolSchemas.ts:13-28`). `StudyVisit.protocolCode` stores a composite like `ACME-1-v2` (`protocolRules.ts:41`), not the bare protocol code its name suggests.
- **State resets on restart.** There is no persistence beyond the process.

## State machines as implemented

| Entity | Declared states | Transitions that code performs | Never written by code |
|---|---|---|---|
| Participant | SCREENING, ENROLLED, SCREEN_FAILED, COMPLETED, WITHDRAWN | create → SCREENING (`participantRepository.ts:51`); SCREENING → ENROLLED (`participantService.ts:188`); ENROLLED → COMPLETED (238) | SCREEN_FAILED, WITHDRAWN |
| ProtocolVersion | DRAFT, ACTIVE, RETIRED | create → DRAFT; DRAFT → ACTIVE; same-code ACTIVE → RETIRED (`protocolRepository.ts:36,62,70`) | none |
| StudyVisit | SCHEDULED, COMPLETED, MISSED, CANCELLED | materialized → SCHEDULED (`protocolRules.ts:48`); SCHEDULED → COMPLETED (`visitService.ts:44`) | MISSED, CANCELLED |

Because MISSED and CANCELLED are unreachable, and `assertParticipantCanCompleteStudy` requires every visit `COMPLETED` (`stateTransitions.ts:38-42`), a participant who skips any visit can never reach COMPLETED.

## Worked example from the seed

`participant-001` enrolled on `2026-01-15T09:00Z` under v1 (`seed.ts:154-156`). v1's WEEK4 template has `dayOffset: 28`, `windowBeforeDays: 3`, `windowAfterDays: 5` (`seed.ts:68-75`). `buildVisitDates` adds days in milliseconds (`protocolRules.ts:15-27`), so the target is `2026-02-12T09:00Z` and the window runs `2026-02-09` to `2026-02-17`. Those are exactly the seeded WEEK4 values (`seed.ts:226-228`). v2 is ACTIVE today, but nothing recomputes participant-001's schedule.

## Exercise

**Goal:** Compute participant-003's WEEK6 window from v2's template and confirm it against the seed.
**Check:** Enrollment `2026-03-05T08:30Z` plus 42 days gives target `2026-04-16T08:30Z`. Minus 4 and plus 4 days gives `2026-04-12` to `2026-04-20`, matching `seed.ts:311-313`.
