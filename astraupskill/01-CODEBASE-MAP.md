# Map protocol CRUD

## The activation request, step by step

`POST /api/protocol-versions/{versionId}/activate` enters `src/app/api/protocol-versions/[versionId]/activate/route.ts`.

1. Line 19 awaits `params` to get `versionId`.
2. Line 21 calls `withRouteGuard(handler, request, "PROTOCOL_VERSION_MANAGE")`.
3. Inside the guard (`src/lib/http/routeContext.ts:26-41`):
   - `requireRouteContext` (20-24) calls `getSessionFromRequest` (`src/lib/auth/session.ts:18-33`). That function reads `x-demo-user-id`, **defaults to `user-data-manager` when the header is missing** (line 19), looks the user up in the mock store, and attaches `accessScope`.
   - `assertPermission` (`src/lib/auth/permissions.ts:49-59`) throws `AppError(403)` unless the role's list contains `PROTOCOL_VERSION_MANAGE`. Only `DATA_MANAGER` has it (line 38).
4. The handler (route lines 22-25) parses the body with `activateProtocolVersionSchema` (`{ activatedAt: datetime }`, `src/lib/validation/protocolSchemas.ts:30-32`), **discards the result**, and calls `protocolService.activateProtocolVersion(session, versionId)`.
5. On success the guard returns `Response.json(result)` with status 200 (routeContext line 31). On failure it returns `{ error, details }` with the status from `toAppError` (lines 33-39).

## Inside the service: `src/services/protocolService.ts:68-92`

| Line | Call | Side effect? |
|---|---|---|
| 69 | `protocolRepository.findAll()` | no. It returns a sorted **copy** of the array (`protocolRepository.ts:17`) |
| 70 | `assertProtocolVersionCanBeActivated(versions, versionId)` | no. Pure, and it throws on missing or non-DRAFT |
| 71 | `protocolRepository.activate(targetVersion.id)` | **yes**. It replaces `state.protocolVersions` |
| 73-75 | `if (!activated) throw AppError(500)` | no |
| 77-87 | `auditService.record({...PROTOCOL_VERSION_ACTIVATED...})` | **yes**. It appends to `state.auditLogs` |

The rule is the state boundary. The repository is the persistence mutation. A rejected target never reaches either side effect, because the throw at line 70 comes first.

## The repository mutation: `src/repositories/protocolRepository.ts:46-79`

`activate` finds the target (48), returns `null` if it is missing (50-52), then **reassigns** `state.protocolVersions` to a mapped copy (54-76):

- a row with a different `protocolCode` is returned **as the same object** (55-57)
- the target becomes `{ ...version, status: "ACTIVE", updatedAt }` (59-64)
- any other same-code `ACTIVE` row becomes `RETIRED` (67-72)
- everything else is returned unchanged (75)

This is why the runtime test can assert object identity for the `OTHER` protocol row (test line 22): unrelated rows survive as the same references.

## Who owns what

- **Legality** (may this version become active?) belongs to `protocolRules.ts`, a pure function over a list.
- **Sibling retirement** (only one `ACTIVE` per protocol code) belongs to `protocolRepository.activate`. Nothing enforces it in the Prisma schema. `ProtocolVersion` has `@@unique([protocolCode, versionNumber])` (`prisma/schema.prisma:88`) but no constraint on status.
- **History** belongs to `auditService.record`, which stamps `occurredAt` (`auditService.ts:22-25`), and `auditRepository.create`, which pushes with a random id from `nextId` (`src/lib/mock-db/ids.ts:1-3`).
- **Participant pinning** is untouched. Activation never reads or writes `participants`. Pins are set only by `participantService.enrollParticipant` (`src/services/participantService.ts:186-194`).

## Related protocol endpoints

- `GET /api/protocol-versions` (`src/app/api/protocol-versions/route.ts:15-17`) is guarded by `PARTICIPANT_READ`, not a protocol-specific permission. Every role holds `PARTICIPANT_READ`.
- `POST /api/protocol-versions` (19-28) creates a `DRAFT` (`protocolRepository.ts:32-44`) after a duplicate `(protocolCode, versionNumber)` check in the service (`protocolService.ts:39-46`).

## Exercise

**Goal:** Produce the ordered list of state mutations for activating `protocol-acme-1-v2` when it is already `ACTIVE` in the seed (`src/lib/mock-db/seed.ts:97-141`).
**Check:** Your list is empty. The rule throws at `protocolRules.ts:65-67` before line 71 of the service. The HTTP response is status **400** (not 409) with body `{ error: "Only draft protocol versions can be activated.", details: null }`, because `toAppError` maps a plain `Error` to 400 (`errors.ts:16-18`) and the guard sets `details: appError.details ?? null` (`routeContext.ts:36`).
