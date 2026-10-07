# Auth And Permissions

Auth is mocked but the boundary is real. Session resolution starts in `getSessionFromRequest()` inside [src/lib/auth/session.ts](../../src/lib/auth/session.ts) (lines 18-33). It reads `x-demo-user-id`, loads the caller through `userRepository.findById()` in [src/repositories/userRepository.ts](../../src/repositories/userRepository.ts), and attaches an access scope with `siteIds` plus `canReadAllSites`.

Two details matter for review:

- **The default caller is the most privileged one.** When the header is absent, line 19 substitutes `DEFAULT_DEMO_USER_ID = "user-data-manager"` (line 15). That role has global site access (`GLOBAL_ACCESS_ROLES`, line 16) and the widest permission list. A request with no auth header is therefore fully authorized. The browser client sets the same id on every call (`src/hooks/apiClient.ts:1,8`).
- **`canReadAllSites` comes from the role, not the user record.** `DATA_MANAGER`, `MEDICAL_MONITOR`, and `UNBLINDED_PHARMACIST` read every site regardless of their `siteIds` (line 16, line 30). The seed gives those users both sites anyway (`src/lib/mock-db/seed.ts:33,40,47`), so the distinction is invisible in demo data.

`getServerDemoSession()` (lines 35-49) is a second entry point. It resolves a user by id with no request at all. It is used by the server-rendered home page (`src/app/page.tsx:6`) and by the tests. Code on that path skips `withRouteGuard()`, so no permission check runs there.

Permissions are centralized in `rolePermissions` and enforced by `assertPermission()` in [src/lib/auth/permissions.ts](../../src/lib/auth/permissions.ts). Route handlers do not inspect roles directly; they call `withRouteGuard()` in [src/lib/http/routeContext.ts](../../src/lib/http/routeContext.ts), which resolves the session and invokes `assertPermission()` before the request reaches any service method.

Role capabilities are intentionally explicit:

- `STUDY_COORDINATOR`
  Can: read participants, create screening participants, enroll, complete visits, record deviations.
  Cannot: manage protocol versions, complete study, unblind treatment arms, read audit logs.
  Source: `rolePermissions.STUDY_COORDINATOR` in [src/lib/auth/permissions.ts](../../src/lib/auth/permissions.ts).

- `PRINCIPAL_INVESTIGATOR`
  Can: read participants, enroll, complete visits, complete study, record adverse events and deviations.
  Cannot: manage protocol versions, unblind treatment arms.
  Source: `rolePermissions.PRINCIPAL_INVESTIGATOR` in [src/lib/auth/permissions.ts](../../src/lib/auth/permissions.ts).

- `DATA_MANAGER`
  Can: participant operations, protocol version management, audit-log read.
  Cannot: unblind treatment arms.
  Source: `rolePermissions.DATA_MANAGER` in [src/lib/auth/permissions.ts](../../src/lib/auth/permissions.ts).

- `MEDICAL_MONITOR`
  Can: read participants, record adverse events, unblind treatment arms.
  Cannot: enroll or manage protocol versions.
  Source: `rolePermissions.MEDICAL_MONITOR` in [src/lib/auth/permissions.ts](../../src/lib/auth/permissions.ts).

- `UNBLINDED_PHARMACIST`
  Can: read participants and unblind treatment arms.
  Cannot: enroll, complete visits, or manage protocol versions.
  Source: `rolePermissions.UNBLINDED_PHARMACIST` in [src/lib/auth/permissions.ts](../../src/lib/auth/permissions.ts).

Blinding enforcement happens in `maskTreatmentArm()` in [src/services/participantService.ts](../../src/services/participantService.ts). That function checks `hasPermission(session.user.role, "TREATMENT_ARM_UNBLIND")` before including `actualTreatmentArm` in participant summaries or details. The important design choice is that blinding is enforced in the service output shaping, not just hidden in the UI.

Data isolation is site-based rather than tenant-based. Session scope is computed in [src/lib/auth/session.ts](../../src/lib/auth/session.ts), then repository reads are filtered in `participantRepository.list()` and `participantRepository.findById()` inside [src/repositories/participantRepository.ts](../../src/repositories/participantRepository.ts). The repository returns `null` for out-of-scope participants, and `participantService.getParticipantDetail()` in [src/services/participantService.ts](../../src/services/participantService.ts) turns that into `404`, which avoids confirming the existence of cross-site records.

Audit visibility is also permission-based. `participantService.getParticipantDetail()` in [src/services/participantService.ts](../../src/services/participantService.ts) only returns `auditTrail` when `hasPermission(role, "AUDIT_LOG_READ")` is true.

If you wanted to add full multi-tenancy later, the smallest clean change would be:

- Add `tenantId` to tenant-owned models in [prisma/schema.prisma](../../prisma/schema.prisma).
- Extend `Session.accessScope` in [src/types/domain.ts](../../src/types/domain.ts) and [src/lib/auth/session.ts](../../src/lib/auth/session.ts) to include allowed tenant IDs.
- Thread `tenantId` through repositories like [src/repositories/participantRepository.ts](../../src/repositories/participantRepository.ts) the same way `siteId` is used now.
- Split platform permissions from tenant-scoped permissions in [src/lib/auth/permissions.ts](../../src/lib/auth/permissions.ts) so “manage protocol versions globally” and “operate inside tenant X” stay distinct.

## Where the boundaries leak

These come from reading the current code, not from running it.

1. **Blinding is enforced on read but bypassed on write.** `STUDY_COORDINATOR` and `PRINCIPAL_INVESTIGATOR` lack `TREATMENT_ARM_UNBLIND` but hold `PARTICIPANT_ENROLL`. `enrollParticipantSchema` makes `actualTreatmentArm` a required string (`src/lib/validation/participantSchemas.ts:26`). A blinded enroller must therefore type in the arm they are supposed to be blind to. `maskTreatmentArm()` (`participantService.ts:27-34`) only hides it afterwards.
2. **Site scoping is applied to participants, not to their children directly.** `visitRepository`, `eventRepository`, and `auditRepository` filter by `participantId` only (for example `visitRepository.ts:15-17`). Every service reaches them through a scoped `participantRepository.findById()` first, so the current flows are safe. The safety lives in the services, not in those repositories.
3. **Site checks on create are inline.** `createScreeningParticipant()` repeats the scope test by hand (`participantService.ts:125-127`) instead of calling the exported `assertSiteAccess()` (`src/lib/http/routeContext.ts:43-50`), which nothing calls.
4. **Service-level permission checks are inconsistent.** Only `createScreeningParticipant()` calls `assertPermission()` itself (`participantService.ts:115`). Every other service method relies entirely on the route's `withRouteGuard()` permission. Any new caller, such as a server component, a job, or a test, must remember to check permissions.
5. **`requiresUnblinding` has no workflow.** An adverse event can be flagged `requiresUnblinding: true` (`src/lib/validation/eventSchemas.ts:19`). The flag is stored and audited (`safetyEventService.ts:50-53`) but triggers nothing: no notification and no temporary unblinding grant.
6. **Rule errors become 400.** Permission and scope failures are proper `AppError`s (403/404). Domain-rule failures are plain `Error`s and reach the client as 400 (`src/lib/http/errors.ts:16-18`).

## Exercise

**Goal:** Prove that a header-less request can activate protocol versions.
**Check:** Trace `getSessionFromRequest` with `x-demo-user-id` absent. `userId` becomes `user-data-manager` (line 19), the user exists in the seed (`seed.ts:28-34`), `DATA_MANAGER` holds `PROTOCOL_VERSION_MANAGE` (`permissions.ts:38`), and `withRouteGuard` lets the request through. Then name the one-line change that would make a missing header produce 401.
