# Request Lifecycle

Request: List participants for the dashboard
1. src/app/api/participants/route.ts — `GET()` receives the request and calls `withRouteGuard()`.
2. src/lib/http/routeContext.ts — `withRouteGuard()` resolves the session with `getSessionFromRequest()` and checks `PARTICIPANT_READ` with `assertPermission()`.
3. src/lib/auth/session.ts — `getSessionFromRequest()` loads the demo user and access scope.
4. src/services/participantService.ts — `listParticipants()` loads participants, protocol versions, and next scheduled visits, then applies blinding output shaping through `maskTreatmentArm()`.
5. src/repositories/participantRepository.ts — `list()` filters participants by the caller’s accessible `siteIds`.
6. src/repositories/protocolRepository.ts — `findAll()` loads protocol versions so pinned-version labels can be rendered.
7. src/repositories/visitRepository.ts — `listByParticipantId()` loads visits per participant to determine the next scheduled visit.
8. Returns `200` with `ParticipantSummary[]`.

Request: Enroll a screening participant onto an active protocol version
1. src/app/api/participants/[participantId]/enroll/route.ts — `POST()` awaits `params` (line 19) and hands a handler to `withRouteGuard()` (line 21). The body is **not** read yet.
2. src/lib/http/routeContext.ts — `withRouteGuard()` resolves the session and checks `PARTICIPANT_ENROLL` (lines 20-24, 28) **before** the handler runs.
3. src/lib/validation/participantSchemas.ts — inside the handler, `enrollParticipantSchema.parse(await readJson(request))` (route line 23) validates protocol version ID, enrollment timestamp, subject ID, and blinding fields. Because the permission check runs first, an unauthorized caller never learns the schema.
4. src/services/participantService.ts — `enrollParticipant()` loads the participant and protocol version, checks duplicate subject IDs, and applies lifecycle rules.
5. src/lib/domain/stateTransitions.ts — `assertParticipantCanEnroll()` rejects any participant not currently in `SCREENING` or any protocol version not in `ACTIVE`.
6. src/repositories/protocolRepository.ts — `findById()` loads the exact version that will be pinned (`participantService.ts:170`). This lookup happens **before** step 5's guard: the actual order in `enrollParticipant()` is participant lookup (164), protocol lookup (170), duplicate-subject check (176-182), then `assertParticipantCanEnroll()` (184).
7. src/repositories/participantRepository.ts — `findById()` scoped the participant lookup at the start. `update()` (186-194) now pins `pinnedProtocolVersionId` and writes subject ID, blinding code, and treatment arm. `update()` itself matches by id only (`participantRepository.ts:66-81`) and relies on the earlier scoped read.
8. src/lib/domain/protocolRules.ts — `buildScheduledVisits()` generates visit dates from `enrolledAt` plus protocol `visitTemplates`.
9. src/repositories/visitRepository.ts — `createMany()` materializes the participant’s visit schedule.
10. src/services/auditService.ts — `record()` appends the enrollment audit entry.
11. src/repositories/auditRepository.ts — `create()` stores the immutable audit log row.
12. Returns `200` with `ParticipantDetail`.

Request: Complete a scheduled visit
1. src/app/api/participants/[participantId]/visits/[visitId]/complete/route.ts — `POST()` parses the completion command.
2. src/lib/http/routeContext.ts — `withRouteGuard()` checks `VISIT_COMPLETE`.
3. src/lib/validation/visitSchemas.ts — `completeVisitSchema.parse()` validates the visit completion timestamp and optional notes.
4. src/services/visitService.ts — `completeVisit()` loads the participant and visit.
5. src/repositories/participantRepository.ts — `findById()` confirms the participant exists inside the caller’s site scope.
6. src/repositories/visitRepository.ts — `findById()` loads the visit anchored to the participant (`visitService.ts:34`).
7. src/lib/domain/stateTransitions.ts — `assertVisitCanBeCompleted()` ensures the participant is `ENROLLED` and the visit is `SCHEDULED` (`visitService.ts:40`). Only after that does `visitRepository.update()` mark the visit complete (42-48).
8. src/services/auditService.ts — `record()` writes the visit completion event.
9. src/repositories/auditRepository.ts — `create()` stores the audit row.
10. Returns `200` with `StudyVisit`.

Request: Reject a coordinator trying to activate a protocol version
1. src/app/api/protocol-versions/[versionId]/activate/route.ts — `POST()` enters the route and delegates to `withRouteGuard()`.
2. src/lib/http/routeContext.ts — `withRouteGuard()` calls `getSessionFromRequest()` and then `assertPermission(session, "PROTOCOL_VERSION_MANAGE")`.
3. src/lib/auth/permissions.ts — `assertPermission()` throws `AppError(403)` because the `STUDY_COORDINATOR` role does not include `PROTOCOL_VERSION_MANAGE`.
4. src/lib/http/routeContext.ts — `withRouteGuard()` catches the error and serializes the rejection payload.
5. Returns `403` with `{ error, details }`.

Request: Reject cross-site participant detail access
1. src/app/api/participants/[participantId]/route.ts — `GET()` enters the participant detail handler.
2. src/lib/http/routeContext.ts — `withRouteGuard()` resolves the session and checks `PARTICIPANT_READ`.
3. src/services/participantService.ts — `getParticipantDetail()` calls `participantRepository.findById(session, participantId)`.
4. src/repositories/participantRepository.ts — `findById()` returns `null` because the participant’s `siteId` is not included in the coordinator’s access scope.
5. src/services/participantService.ts — `getParticipantDetail()` throws `AppError(404, "Participant not found.")`.
6. src/lib/http/routeContext.ts — `withRouteGuard()` converts the error to JSON.
7. Returns `404` with `{ error, details }`. `details` is `null` here, because this `AppError` was created without details (`participantService.ts:77`) and the guard substitutes `null` (`routeContext.ts:36`).

Request: Activate a draft protocol version
1. src/app/api/protocol-versions/[versionId]/activate/route.ts — `POST()` awaits `versionId` and calls `withRouteGuard(..., "PROTOCOL_VERSION_MANAGE")`.
2. src/lib/http/routeContext.ts — session and permission. Only `DATA_MANAGER` holds this permission (`permissions.ts:38`).
3. src/lib/validation/protocolSchemas.ts — `activateProtocolVersionSchema.parse()` requires `{ activatedAt }`. The route discards the parsed value (route line 23).
4. src/services/protocolService.ts — `activateProtocolVersion()` lists versions (69) and calls `assertProtocolVersionCanBeActivated()` in `src/lib/domain/protocolRules.ts` (58-73), which throws unless the target is `DRAFT`.
5. src/repositories/protocolRepository.ts — `activate()` (46-79) sets the target `ACTIVE` and same-code `ACTIVE` siblings `RETIRED`.
6. src/services/auditService.ts — `record()` appends `PROTOCOL_VERSION_ACTIVATED`. If this throws, the activation from step 5 stays applied.
7. Returns `200` with the activated `ProtocolVersion`.

## How errors become status codes

Every route goes through one catch block (`src/lib/http/routeContext.ts:32-40`), which calls `toAppError()` (`src/lib/http/errors.ts:11-21`):

| Thrown | Status | Example source |
|---|---|---|
| `AppError(401)` | 401 | unknown `x-demo-user-id` (`session.ts:22-24`) |
| `AppError(403)` | 403 | `assertPermission` (`permissions.ts:51`), `createScreeningParticipant` site check (`participantService.ts:125-127`) |
| `AppError(404)` | 404 | participant or visit not found in services |
| `AppError(409)` | 409 | duplicate screening number, subject id, or protocol version number |
| plain `Error` from domain rules | **400** | `stateTransitions.ts` guards, `protocolRules.ts` guards, including "Protocol version not found." |
| `ZodError` | **400** | any schema `.parse()`; the message is Zod's JSON-serialized issue list |
| `SyntaxError` from `request.json()` | 400 | malformed body (`readJson`, `routeContext.ts:16-18`) |
| any other thrown `Error` (e.g. `TypeError`) | 400 | the internal message is returned to the client |
| a non-`Error` throw | 500 | `toAppError` fallback |

Two consequences for reviewers. Domain-rule rejections and genuine client mistakes share status 400, so a client cannot tell "this participant isn't SCREENING" from "your JSON is malformed" without parsing prose. And a programming error surfaces as a 400 carrying its internal message, not as a 500.

## Exercise

**Goal:** Predict the status for `POST /api/participants/participant-002/visits/x/complete` as the default user with a valid body.
**Check:** `participant-002` exists and is in scope for the data manager. `visitRepository.findById("participant-002", "x")` returns `null`, so `visitService.ts:36-38` throws `AppError(404, "Visit not found.")` and the response is 404. If you instead pick a real visit of `participant-002`, there is none: it is still `SCREENING` and has no visits in the seed.
