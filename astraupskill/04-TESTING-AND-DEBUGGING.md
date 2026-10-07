# Test lifecycle guards

## The harness

`tests/runtime-protocol-activation.test.mjs` loads the real `src/services/protocolService.ts` through `tests/helpers/load-typescript.mjs`. The loader strips TypeScript types (`stripTypeScriptTypes`, line 38) and evaluates each file as a `vm.SourceTextModule`. Imports resolve through `stubs` first (line 45), then `@/` paths under `aliasRoot`, which defaults to `<root>/src` (lines 8 and 47).

The `fixture()` function (test lines 7-16) supplies four stubs:

| Specifier | Stub | Why |
|---|---|---|
| `@/types/domain` | `{ ProtocolVersion: {}, StudyVisit: {}, VisitTemplate: {}, Session: {} }` | `protocolRules.ts:11` and `protocolService.ts:15` import types **without** `import type`. After type stripping the named imports remain, so the linker needs real exports to bind. These empty objects are placeholders |
| `@/lib/mock-db/store` | `{ getMockDb: () => state }` | lets the test own the state object and inspect it afterwards |
| `@/lib/mock-db/ids` | `{ nextId: () => 'unused' }` | `protocolRepository.create` needs it at import time; activation never calls it |
| `@/services/auditService` | a recorder that pushes to `audits` and optionally throws | counts audit calls and injects failure |

Everything else runs for real: `protocolService.ts`, `protocolRules.ts`, `protocolRepository.ts`, and `src/lib/http/errors.ts`.

## The fixture state

Four versions (test line 8): `draft` (P v2, DRAFT), `active` (P v1, ACTIVE), `retired` (P v0, RETIRED), and `other` (OTHER v1, ACTIVE). There is also one participant, `{ id: 'participant', protocolVersionId: 'active' }`. Note that the field name is `protocolVersionId`, not the real `pinnedProtocolVersionId` (`src/types/domain.ts:75`). Activation never touches participants, so this does not change the outcome. It does mean the "participant pin preserved" assertion (line 22) would pass even if the code did try to rewrite pins under the real field name. The assertion is weaker than it reads.

## The four cases

| # | Lines | Input | Asserts |
|---|---|---|---|
| 1 | 17-19 | `active`, then `retired` (fresh fixture each) | rejects `/Only draft/`; serialized state is byte-identical before and after; zero audits |
| 2 | 20-24 | `draft` | result is ACTIVE with id `draft`; `active` is now RETIRED; `other` is the **same object** (`assert.equal` on references); participant object and field unchanged; exactly one audit, deep-equal to the expected payload with `actorUserId: 'u1'` |
| 3 | 25-27 | `missing` | rejects `/not found/`; state unchanged; zero audits |
| 4 | 28-30 | `draft` with an audit stub that throws | rejects with the **same** error object; target is ACTIVE and sibling RETIRED anyway; one audit attempt recorded |

Case 1 uses `JSON.stringify(state)` equality. That is stronger than counting calls. It would catch a repository that mutated and then threw.

## Debugging playbook

- **Case 1 fails with a state diff:** the guard moved below `protocolRepository.activate`, or the rule no longer throws for that status. Check `protocolService.ts:70-71` ordering and `protocolRules.ts:65`.
- **Case 2 fails on `other` identity:** someone changed `activate` to clone every row (for example `{ ...version }` in the default branch at `protocolRepository.ts:55-57` or 75). That is behaviorally harmless, but it breaks the reference assertion. Decide whether the test or the code is wrong.
- **Case 2 fails on the audit payload:** the service changed `metadataJson` or `participantId: null` (`protocolService.ts:77-87`). Remember that `auditService.record` adds `occurredAt` (`auditService.ts:24`), but this test stubs `auditService` itself, so `occurredAt` never appears in `audits`.
- **`Unstubbed external dependency`:** a new non-`@/` import, such as `zod` or `@prisma/client`, entered the service, rule, or repository. Stub it or keep it out of these files.
- **`SyntaxError: ... does not provide an export named ...`:** a new type-only name was imported without `import type`. Add it to the `@/types/domain` stub, or change the source to `import type`.

## What this harness cannot show

It never calls `withRouteGuard`, so it does not exercise the 400-vs-404 mapping or the `DATA_MANAGER`-only permission. It does not model concurrent requests. It cannot show what a real Prisma `update` would do, because the repository code under test is the mock-store implementation.

## The other test files

`tests/services/*.test.ts` and `tests/validation/participantSchemas.test.ts` use `node:test` and import through the `@/` alias (for example `tests/services/site-scoping.test.ts:3-5`). `package.json:10` runs them with `node --test --experimental-strip-types tests/**/*.test.ts`. Node's type stripping does not read `tsconfig.json` `paths` (`tsconfig.json:17-18` maps `@/*` to `./src/*`), and the script configures no loader or import map. So nothing in the repo resolves `@/lib/...` for those files. Expect `npm test` to fail at module resolution until a resolver is added. This has not been executed for this revision. Run it to confirm.

## Exercise

**Goal:** Strengthen the participant-pin assertion so it would catch a real regression.
**Check:** The fixture participant uses `pinnedProtocolVersionId: 'active'`, and the assertion reads that field after `activate('draft')`. Then temporarily add `state.participants.forEach(p => p.pinnedProtocolVersionId = targetId)` inside `protocolRepository.activate`, confirm the assertion fails, and revert.
