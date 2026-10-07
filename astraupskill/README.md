# Protocol activation course

WW11 is a clinical-trial participant tracker ("clinical-trial-tracker", `package.json:2`) built with Next.js 15. All runtime persistence goes through an **in-memory mock store** (`src/lib/mock-db/store.ts`). `prisma/schema.prisma` describes the intended relational model, but nothing in `src/` imports `@prisma/client`. This course follows one bounded change to protocol-version activation, then uses it to review the rest of the codebase.

## The change in one paragraph

`protocolService.activateProtocolVersion` (`src/services/protocolService.ts:68-92`) lists all versions, asks the pure rule `assertProtocolVersionCanBeActivated` to approve the target, calls `protocolRepository.activate`, and records an audit event. Before the change, the rule rejected only `RETIRED` targets ([snapshot](snapshots/src-lib-domain-protocolRules.ts.before), lines 65-67). An already-`ACTIVE` version passed, so the repository "activated" it again and the service wrote a duplicate `PROTOCOL_VERSION_ACTIVATED` audit row. The current rule (`src/lib/domain/protocolRules.ts:65-67`) accepts only `DRAFT` and throws `Only draft protocol versions can be activated.` for everything else.

## Where to start

1. [The rule](../src/lib/domain/protocolRules.ts): `assertProtocolVersionCanBeActivated`, lines 58-73.
2. [The service](../src/services/protocolService.ts): `activateProtocolVersion`, lines 68-92.
3. [The repository](../src/repositories/protocolRepository.ts): `activate`, lines 46-79. This is the function that retires same-code siblings.
4. [The route](../src/app/api/protocol-versions/[versionId]/activate/route.ts): guarded by `PROTOCOL_VERSION_MANAGE` at line 27.
5. [The runtime test](../tests/runtime-protocol-activation.test.mjs): four `node:test` cases.
6. [The snapshot](snapshots/src-lib-domain-protocolRules.ts.before): the exact pre-change rule file.

## Layer map

| Layer | File | Owns |
|---|---|---|
| Route | `src/app/api/protocol-versions/[versionId]/activate/route.ts` | wraps the handler in `withRouteGuard`, parses `{ activatedAt }` |
| Guard | `src/lib/http/routeContext.ts:26-41` | session, permission, JSON response, error-to-status mapping |
| Service | `src/services/protocolService.ts:68-92` | orchestration order: list, rule, repository, audit |
| Pure rule | `src/lib/domain/protocolRules.ts:58-73` | which states may be activated |
| Repository | `src/repositories/protocolRepository.ts:46-79` | the status mutation across sibling versions |
| Audit | `src/services/auditService.ts:13-27` then `src/repositories/auditRepository.ts:22-30` | appends an event with `occurredAt` |

## Chapters

- 01 maps the files and the order of side effects.
- 02 covers lifecycle-transition concepts and what this guard does not protect.
- 03 walks the diff.
- 04 explains the loader-based test harness and how to debug it.
- 05 has graded exercises, each with a **Goal** and an observable **Check**.
- 06 has solutions and a senior-review findings list for the whole repo.
- 07 is a trace lab.
- VERIFICATION.md separates recorded, read, and never-executed evidence.

## Running the lab

```text
node --experimental-vm-modules --test tests/runtime-protocol-activation.test.mjs
```

The loader (`tests/helpers/load-typescript.mjs:6`) needs a Node release that exports `stripTypeScriptTypes` from `node:module`. The lab never starts Next.js and never touches a database. It replaces the mock store, the id generator, the audit service, and the domain-type module with explicit stubs (test lines 10-14).

## What you should know first

- How a Next.js App Router route receives `params` as a Promise (`route.ts:17-19`).
- That this app's "database" is a module-level object (`store.ts:44-52`). A server restart resets it, and so does `resetMockDb()`.
- That `withRouteGuard` maps any plain `Error` to HTTP **400** (`src/lib/http/errors.ts:16-18`). Domain-rule failures like "Only draft..." reach the client as 400, not 409 or 404. Chapter 06 discusses this.
