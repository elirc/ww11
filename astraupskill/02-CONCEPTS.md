# Lifecycle transition concepts

## 1. A lifecycle is a set of legal edges, not a set of states

`ProtocolVersionStatus` has three values: `DRAFT | ACTIVE | RETIRED` (`src/types/domain.ts:37`, mirrored in `prisma/schema.prisma:34-38`). The legal edges in this codebase are:

- `(none) -> DRAFT` via `protocolRepository.create` (`src/repositories/protocolRepository.ts:36`)
- `DRAFT -> ACTIVE` via `activate` on the target (59-64)
- `ACTIVE -> RETIRED` via `activate` on a same-code sibling (67-72)

There is no path back from `RETIRED` and no "deactivate" endpoint. Before the change, the rule also allowed `ACTIVE -> ACTIVE`. That is not a real transition: it rewrote `updatedAt` and appended a second activation audit row.

## 2. Guard before effect

The rule `assertProtocolVersionCanBeActivated` (`src/lib/domain/protocolRules.ts:58-73`) is pure. It receives a list and an id and either returns the target or throws. The service calls it at line 70, **before** the repository mutation at line 71 and the audit at 77. That ordering is the whole point. If a future edit moved the guard after `activate`, a rejected request would already have mutated state.

## 3. Rejection versus idempotent no-op

An `ACTIVE` target could have been designed as an idempotent success (return 200 with the current row and write no audit). This codebase chose explicit rejection. It is an observable contract decision: a client that retries an activation after a timeout will get an error on the second attempt, even though the first one succeeded. Document that for API consumers.

## 4. What this guard does not protect

- **Concurrency.** The mock store is a single in-process object (`src/lib/mock-db/store.ts:44-52`), and every repository method is `async`. Two requests can both run `findAll()` and both see the same `DRAFT` before either calls `activate`. In practice each `activate` call is synchronous once it starts (lines 47-78 contain no `await`), so in this mock the second call would simply re-activate. Against a real database, the same read-then-write would need a conditional update such as `WHERE status = 'DRAFT'` or a transaction.
- **Atomicity with audit.** The repository mutates first. If `auditService.record` throws, the activation stays applied and there is no audit row. Runtime case 4 (`tests/runtime-protocol-activation.test.mjs:28-30`) asserts exactly this. The store comment (lines 68-69) acknowledges that a real service "would scope this behind transactions".
- **Error semantics.** The rule throws plain `Error`s. `toAppError` (`src/lib/http/errors.ts:11-21`) turns any non-`AppError` `Error` into status **400**, so "not found" also becomes 400, not 404.

## 5. Append-only versions and pinned participants

The design decision documented in `src/app/page.tsx:41-42` and in the service comment (`protocolService.ts:89-90`) is that activating a new version does not touch participants. Each participant keeps `pinnedProtocolVersionId`, and their visits were already materialized at enrollment (`participantService.ts:200-209`). In the seed, `participant-001` stays pinned to `protocol-acme-1-v1` (`seed.ts:156`) even though v1 is `RETIRED` and v2 is `ACTIVE`.

## Self-check

**Goal:** Classify four targets: missing id, `RETIRED`, `ACTIVE`, `DRAFT`.
**Check:** Missing id throws `Protocol version not found.` (rule line 62). `RETIRED` and `ACTIVE` both throw `Only draft protocol versions can be activated.` (line 66). `DRAFT` returns the target. Then confirm the first three against runtime cases 1 and 3 (`tests/runtime-protocol-activation.test.mjs:17-19` and `25-27`), and the fourth against case 2 (lines 20-24).
