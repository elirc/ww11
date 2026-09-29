# Test lifecycle guards

Run `node --experimental-vm-modules --test tests/runtime-protocol-activation.test.mjs`. The actual protocol service and rules are loaded; the repository also runs from production source; state and audit are explicit adapters.

Debug by checking version list, rule result, repository activation count, then audit count. An active rejection with a repository call means the guard is late.

Links: [test](../tests/runtime-protocol-activation.test.mjs), [loader](../tests/helpers/load-typescript.mjs), [service](../src/services/protocolService.ts). No live database or HTTP claim.

Debug prompt: inspect the first side-effect counter after a failed ACTIVE call.

The fixture exports placeholder type contracts so Node can link stripped TypeScript. That loader detail is documented as tooling, while assertions focus on production calls and error sequencing. The test intentionally counts calls, because a thrown error alone cannot show that state remained unchanged. A native follow-up can add route authentication and persistence, but this focused harness remains useful for branch order. Keep the fixture statuses visible while stepping through the rule.

The audit-failure case confirms existing state remains changed after the original error propagates.
