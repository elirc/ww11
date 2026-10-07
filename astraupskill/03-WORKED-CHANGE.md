# Worked activation change

## Before

From [snapshots/src-lib-domain-protocolRules.ts.before](snapshots/src-lib-domain-protocolRules.ts.before), lines 58-73:

```ts
if (!targetVersion) {
  throw new Error("Protocol version not found.");
}

if (targetVersion.status === "RETIRED") {
  throw new Error("Retired protocol versions cannot be re-activated.");
}
return targetVersion;
```

An `ACTIVE` target fell through. The service then called `protocolRepository.activate` on it. Because the repository maps the target to `status: "ACTIVE"` with a fresh `updatedAt` and leaves the other rows alone (there is no other same-code `ACTIVE` sibling to retire), the visible effects were:

1. the active row's `updatedAt` changed
2. a second `PROTOCOL_VERSION_ACTIVATED` audit row appeared for the same version

Neither effect corrupts data, but both are false history. The audit trail claims an activation that changed nothing.

## After

`src/lib/domain/protocolRules.ts:65-67`:

```ts
if (targetVersion.status !== "DRAFT") {
  throw new Error("Only draft protocol versions can be activated.");
}
```

The rest of the function is unchanged, including the "not found" branch (61-63) and the SENIOR NOTE comment (69-71). You can reproduce the comparison with:

```text
git diff --no-index astraupskill/snapshots/src-lib-domain-protocolRules.ts.before src/lib/domain/protocolRules.ts
```

## Why `!== "DRAFT"` and not `=== "ACTIVE" || === "RETIRED"`

An allow-list (`!== "DRAFT"`) fails closed. If a future status such as `SUSPENDED` were added to `ProtocolVersionStatus` (`src/types/domain.ts:37`), the rule would reject it until someone made a deliberate decision. A deny-list would silently let the new state through. The same reasoning shows up in the participant rules in `src/lib/domain/stateTransitions.ts`, where each guard compares against the single allowed state (`!== "SCREENING"` at line 14, `!== "ENROLLED"` at 24 and 34).

## Observable contract changes

| Caller sends | Before | After |
|---|---|---|
| DRAFT id | 200, target ACTIVE, sibling RETIRED, 1 audit | same |
| ACTIVE id | 200, `updatedAt` bumped, duplicate audit | 400 `Only draft protocol versions can be activated.` |
| RETIRED id | 400 `Retired protocol versions cannot be re-activated.` | 400 `Only draft protocol versions can be activated.` (message changed) |
| unknown id | 400 `Protocol version not found.` | same |

Two notes. The RETIRED behavior is **not** new: only the message text changed. Any client or test matching the old message would break. And every rejection is 400, because these are plain `Error`s mapped by `toAppError` (`src/lib/http/errors.ts:16-18`).

## What the change deliberately leaves alone

- `protocolRepository.activate` still reassigns the whole array and retires same-code `ACTIVE` siblings (`src/repositories/protocolRepository.ts:54-76`).
- The audit write still happens after the mutation, with no rollback (`protocolService.ts:71-87`).
- The route still requires and then ignores an `activatedAt` body (`route.ts:23`). The stored `updatedAt` comes from `new Date()` in the repository (lines 63 and 71), not from the client.
- `effectiveDate` is never compared with the activation time. A version whose `effectiveDate` is in the future can be activated today.

## Exercise

**Goal:** Change the rule so that the not-found case throws an `AppError` with status 404, and the illegal-state case throws one with status 409.
**Check:** (1) `protocolRules.ts` now imports `AppError` from `@/lib/http/errors`. (2) The runtime test's regexes `/not found/` and `/Only draft/` still match, because you kept the messages. (3) `withRouteGuard` would now return 404 and 409, because `toAppError` passes `AppError` instances through unchanged (`errors.ts:12-14`). (4) Note that the test harness would need `@/lib/http/errors` to resolve. The loader resolves `@/` against `src/` by default (`tests/helpers/load-typescript.mjs:8`), so no stub is required.
