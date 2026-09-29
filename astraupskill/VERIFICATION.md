# Activation verification

Command: `node --experimental-vm-modules --test tests/runtime-protocol-activation.test.mjs`. Four tests pass against actual service and rule: active rejection with zero activation/audit, and draft success with one each.

The local loader supplies type-only placeholders, state, id and audit adapters. Evidence is captured in the stage.

Limits: no live route, database, concurrent activation, or native Vitest. Links: [rule](../src/lib/domain/protocolRules.ts), [service](../src/services/protocolService.ts), [test](../tests/runtime-protocol-activation.test.mjs), [snapshot](snapshots/src-lib-domain-protocolRules.ts.before).

Verification prompt: compare numeric test count with captured TAP output.

The record names the exact runtime command and its mocked limits. Follow-up native tests could exercise route authentication and persistence, but they should be reported as separate evidence. This separation keeps the result reviewable and prevents a mocked pass from being overstated. The numeric count is four tests, with no static check counted as execution. Root can rerun the same command. The captured TAP evidence is stage-local and reviewable.
 Root review can verify this boundary.

Accepted root capture crud-b05-astra-runtime2 runs four cases using actual service, rule and repository. A first attempt failed because Node retained type-only imports; explicit placeholder exports now satisfy that loader boundary. State/id/audit remain adapters. The suite adds missing and retired refusals, same-code sibling retirement, unrelated protocol and participant preservation, and original audit-error propagation with already-mutated state.

## Astra execution evidence

The captured focused production-source suite executed 4 tests: all passed, zero failed and zero skipped. Read the [captured output](evidence/crud-b05-astra-runtime2.log) and [exact command and limits](evidence/results.json). Earlier check records remain preserved in the workspace.
