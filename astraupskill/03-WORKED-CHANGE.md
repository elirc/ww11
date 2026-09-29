# Worked activation change

Before, the rule checked only `status === RETIRED`; ACTIVE passed through. After, it checks `status !== DRAFT` and throws `Only draft protocol versions can be activated.`

The service still lists versions, activates the draft, and audits the resulting version. The runtime test records zero calls for active rejection and one each for draft success.

Compare [snapshot](snapshots/src-lib-domain-protocolRules.ts.before), [source](../src/lib/domain/protocolRules.ts), and [test](../tests/runtime-protocol-activation.test.mjs).

Diff prompt: explain why changing retired-only to draft-only is a state policy correction.

The error text is intentionally explicit for callers and tests. The draft path still returns the activated row after repository work and audit. No participant pins are rewritten because the pinned version is an existing domain rule. This is a bounded lifecycle correction, not a redesign of version ownership or participant scheduling. The exact error and preserved draft path are part of the observable service contract.

The accepted success case checks actual repository state, including retirement of the previous same-code active version.
