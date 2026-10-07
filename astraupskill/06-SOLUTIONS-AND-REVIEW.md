# Review activation correctness

## Solutions

**Level 1.** `draft`: one mutation (array reassigned, target ACTIVE, sibling RETIRED) and one audit. `active` and `retired`: `Only draft protocol versions can be activated.`, zero mutations, zero audits. `missing`: `Protocol version not found.`, zero and zero.

**Level 2.** 400 for all three. A client sees the message string but no machine-readable code. Retry logic would have to parse prose to tell "no such id" from "already active". Throwing `AppError(404)` and `AppError(409)` from the rule would fix it.

**Level 3.** 403. `assertPermission` runs in `requireRouteContext` (`src/lib/http/routeContext.ts:20-24`) before the handler, so the body is never read.

**Level 4.** `{}` gives a 400 whose `error` is the Zod error's message, a JSON string of the issues. `toAppError` uses `error.message` (`errors.ts:17`), and `ZodError.message` is the serialized issue array. The future date is accepted and ignored.

**Level 5.** Final state: target ACTIVE, sibling RETIRED, no audit row stored. The suggested reordering (build the new array, record the audit, then assign) narrows the window. It still is not a transaction: a crash between the audit push and the assignment leaves an audit row for an activation that never landed. The real fix is a database transaction around both writes once Prisma replaces the mock.

**Level 6.** The coordinator types `actualTreatmentArm` into the enrollment request, so masking on read is too late for that role. The response is masked (`enrollParticipant` returns `getParticipantDetail`, `participantService.ts:223`), but the caller already knows the value.

**Level 7.** Any `ENROLLED` participant with a visit that will never be completed. There is no route to set `MISSED` or `CANCELLED` (`VisitStatus`, `src/types/domain.ts:38`). Add `POST .../visits/{visitId}/miss`, and let `assertParticipantCanCompleteStudy` accept `MISSED`/`CANCELLED` for visits whose template has `required: false`. `required` exists on `VisitTemplate` (`domain.ts:48`) but is never read anywhere in `src/`.

**Level 8.** With the old rule, activating `active` succeeds, bumps `updatedAt`, and records one audit. The new rule rejects. That difference is the regression test.

## Review rubric for the activation change

Score each criterion 0-2:

1. **Legal states.** DRAFT is the only accepted input, as an allow-list.
2. **Error contract.** The message is stable and documented. Bonus if the status is distinguishable.
3. **Side-effect order.** The guard runs before `activate` and before the audit.
4. **Sibling scope.** Only same-`protocolCode` `ACTIVE` rows are retired. Other protocols are untouched (same references).
5. **Honest limits.** No claim of atomicity or concurrency safety.

Do not credit the change with "RETIRED is now rejected". The snapshot already rejected it (lines 65-67 of the `.before` file).

## Senior review: findings across the repo

Found by reading this clone. None was reproduced by running the app.

| # | Severity | Location | Finding |
|---|---|---|---|
| 1 | High | `src/services/participantService.ts:153-194`, `src/lib/validation/participantSchemas.ts:26` | Blinded roles (`STUDY_COORDINATOR`, `PRINCIPAL_INVESTIGATOR`) can enroll and must send `actualTreatmentArm`. Read-side masking cannot keep them blind to an arm they entered themselves. |
| 2 | High (demo auth) | `src/lib/auth/session.ts:19` | A missing `x-demo-user-id` header defaults to `user-data-manager`, the most privileged role with global site access. An unauthenticated request gets full read access and protocol management. |
| 3 | Medium | `src/lib/http/errors.ts:16-18` | Every non-`AppError` `Error`, including Zod errors, domain-rule errors, and programming errors such as `TypeError`, becomes a 400 whose message is sent to the client. Domain "not found" errors become 400 instead of 404, and internal messages leak. |
| 4 | Medium | `src/services/protocolService.ts:71-87` | Activation mutates before auditing. An audit failure leaves an unaudited activation (runtime case 4). |
| 5 | Medium | `src/services/participantService.ts:176-209` | Enrollment is a check-then-act sequence: the subject-id uniqueness check (176-182), the participant update (186-194), visit creation (209), and the audit (210-221) are separate awaits. A failure part-way leaves an `ENROLLED` participant with no visits or no audit. Two concurrent enrollments with the same `studySubjectId` can both pass the check. |
| 6 | Medium | `src/lib/domain/stateTransitions.ts:33-42` | Study completion requires every visit `COMPLETED`, and nothing can mark a visit `MISSED`/`CANCELLED`. Participants can get stuck (Level 7). |
| 7 | Low | `src/app/api/protocol-versions/[versionId]/activate/route.ts:23` | The required `activatedAt` body is validated and then ignored. |
| 8 | Low | `src/services/visitService.ts:42-48` | `completedAt` is client-supplied and never compared with `windowStart`/`windowEnd` or with the current time. Out-of-window or future completions are accepted without an automatic deviation. |
| 9 | Low | `src/app/page.tsx:6-7` | The server-rendered home page calls `participantService.listParticipants` with `getServerDemoSession()` directly. It bypasses `withRouteGuard`, so no permission check runs on that path. |
| 10 | Low | `src/app/api/protocol-versions/route.ts:16` | Listing protocol versions is guarded by `PARTICIPANT_READ`. Acceptable, but a reviewer should confirm that every role should see draft protocol summaries. |
| 11 | Info | `src/lib/mock-db/ids.ts:2` | `Math.random().toString(36).slice(2, 10)` ids can collide, and protocol ids embed user input (`protocolRepository.ts:35`). |
| 12 | Info | `src/types/domain.ts:48` | `VisitTemplate.required` is validated (`protocolSchemas.ts:19`) and seeded, but no rule reads it. |

## Test blind spots

- No route-level test, so findings 2, 3, and 7 are invisible to the suite.
- No test for enrollment's happy path, visit materialization dates, or `buildVisitDates` arithmetic (`protocolRules.ts:19-27`).
- No test for `createProtocolVersion`'s duplicate check.
- The runtime fixture's participant uses a non-existent field name, so the pin-preservation assertion is weaker than it reads (chapter 04).
