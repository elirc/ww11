# Testing Rationale

`tests/services/permission-enforcement.test.ts` checks `assertPermission()` in `src/lib/auth/permissions.ts`. This is worth a test because role drift tends to happen quietly during feature work, and once a coordinator can manage protocol versions you no longer have a trustworthy separation between site operations and study governance. A fuller production suite would also hit `src/app/api/protocol-versions/route.ts` end-to-end and verify the HTTP response is `403`.

`tests/validation/participantSchemas.test.ts` checks `enrollParticipantSchema.parse()` in `src/lib/validation/participantSchemas.ts`. This matters because enrollment is the moment where schedule generation and protocol pinning begin; a bad timestamp or malformed subject ID can create a participant record that looks valid but drives incorrect visit dates. A fuller production suite would include happy-path parsing, duplicate subject ID conflicts through `src/services/participantService.ts`, and contract tests around real API payloads.

`tests/services/participant-transitions.test.ts` checks `participantService.completeStudy()` in `src/services/participantService.ts`. This catches a high-cost production bug class: parent status transitions that ignore incomplete child records. A fuller production suite would add visit permutations, withdrawal flows, and transaction-failure tests to ensure audit logging and participant updates stay consistent together.

`tests/services/site-scoping.test.ts` checks `participantService.getParticipantDetail()` together with `participantRepository.findById()` in `src/repositories/participantRepository.ts`. This matters because site scoping is the project’s main data-isolation boundary in the non-multi-tenant design; if it fails, the system leaks subject data across operational teams. A fuller production suite would run the same scenario through every repository-backed read route, plus role combinations for monitors, pharmacists, and data managers.

## How these four files are run, and a caveat

All four use `node:test` and `node:assert/strict`, not Vitest or Jest. `package.json:10` runs them with `node --test --experimental-strip-types tests/**/*.test.ts`. They import application code through the `@/` alias (for example `tests/services/site-scoping.test.ts:3-5`). That alias is defined only in `tsconfig.json` `paths` (lines 17-18). Node's built-in type stripping does not read `tsconfig.json`, and the script registers no loader, so nothing in the repo makes `@/lib/...` resolvable for these files. Until someone runs `npm test` and records the result, treat these four tests as written but unverified.

Two of them call `resetMockDb()` in `beforeEach` (`participant-transitions.test.ts:7-9`, `site-scoping.test.ts:7-9`). That matters, because the store is a module-level singleton (`src/lib/mock-db/store.ts:44-52`) and any write in one test would otherwise leak into the next. `permission-enforcement.test.ts` and `participantSchemas.test.ts` never write, so they skip it safely.

## `tests/runtime-protocol-activation.test.mjs`

This file comes from the `astraupskill/` course and uses a different mechanism. `tests/helpers/load-typescript.mjs` reads the real `.ts` source, strips types with `node:module`'s `stripTypeScriptTypes`, and evaluates it in a `node:vm` context. `@/` imports resolve to `src/`, and every external or stateful dependency must be stubbed explicitly. Its four cases (lines 17-30) cover:

- refusing `ACTIVE` and `RETIRED` targets with byte-identical state and zero audits
- activating a `DRAFT`: the same-code sibling retires, an unrelated protocol row stays the same object, and the audit payload is exact
- refusing a missing id with state unchanged
- an audit failure after activation: the error propagates, and the activation stays applied (no rollback)

It is worth having because it executes the real rule, service, **and** repository together, and checks state rather than just call counts. Its blind spot: the fixture participant uses `protocolVersionId` rather than the real `pinnedProtocolVersionId` field (test line 8), so "participant pins unchanged" is asserted on a field the code never reads.

## Highest-value missing tests

1. `getSessionFromRequest()` with no header. It currently authorizes as the data manager (`src/lib/auth/session.ts:19`).
2. The enrollment happy path. Assert that visit dates match `buildVisitDates()` and that one `PARTICIPANT_ENROLLED` audit row exists.
3. The route-level status for a domain-rule failure. It is currently 400 via `toAppError` (`src/lib/http/errors.ts:16-18`). A test makes that contract explicit before anyone changes it.
4. Duplicate `studySubjectId` across two participants (`participantService.ts:176-182`).
