# Activation verification

This page separates what the original Astra run **recorded**, what this documentation pass **read** in the clone, and what has **never been executed**.

## 1. Recorded by the original Astra run (not re-run for this revision)

[evidence/results.json](evidence/results.json) records:

- command `node --experimental-vm-modules --test tests/runtime-protocol-activation.test.mjs`
- `exitCode: 0`, `passed: true`, `executedTests: 4`, elapsed 10.88 s, started `2026-09-22T03:06:39Z`
- `cwd` was a staging directory on the author's machine (`...\stage\1d0b328c6621`), not this clone

The JSON names a log, `crud-b05-astra-runtime2.log`, but **that log is not committed**. Only `results.json` is tracked under `astraupskill/evidence/`. An earlier version of this page linked to it; that link does not resolve in this clone.

The earlier notes also recorded that a first attempt failed because "Node retained type-only imports". The fix was the placeholder exports for `@/types/domain` in the test fixture (test line 11). That matches the source. `protocolRules.ts:11` and `protocolService.ts:15` use plain `import { ... }` for types.

The recorded limits, still valid:

1. The four cases execute the real service, rule, and repository, with mock state, id, audit, and type-only adapters.
2. No route auth, native application, concurrent activation, or durable audit was executed. Audit failure leaves the activation applied, and there is no rollback.

## 2. Confirmed by reading this clone

- `src/lib/domain/protocolRules.ts:65-67` rejects every status other than `DRAFT`. The snapshot's lines 65-67 rejected only `RETIRED`.
- `src/services/protocolService.ts:70` (rule) precedes `:71` (repository) and `:77` (audit).
- `tests/runtime-protocol-activation.test.mjs` contains four `test(...)` calls, at lines 17, 20, 25, and 28.
- No file under `src/` imports `@prisma/client`. All persistence is the mock store.
- `package.json:10` runs `node --test --experimental-strip-types tests/**/*.test.ts`, and the four `.test.ts` files import via `@/`, which no configured resolver maps (chapter 04).

## 3. Never executed, as far as this repo records

- `npm test` (the four `.test.ts` files). Whether they resolve `@/` imports at all is unverified.
- `next build`, `next lint`, `tsc`.
- Any HTTP request against the running app. Every status code in chapters 05-07 comes from reading `withRouteGuard` and `toAppError`.
- Concurrent activations or enrollments.
- Any Prisma migration. There is no `prisma/migrations/` directory, and the schema is a design artifact only.

## Closing the gaps

1. Re-run the runtime lab and commit its output next to `results.json`.
2. Run `npm test`. If `@/` resolution fails, add a loader or switch those tests to the `load-typescript.mjs` harness.
3. Add route tests for the 400/401/403 rows in chapter 07 Table C.
4. Add a fifth runtime case for activating a DRAFT whose protocol code has no active version.
