# Trace protocol activation

Trace ACTIVE: list versions, find target, rule throws, repository and audit remain untouched. Trace DRAFT: list, rule returns target, repository retires sibling and activates target, audit records once.

Mutation lab restores retired-only guard; ACTIVE then reaches repository and test fails at zero activation.

Use [rules](../src/lib/domain/protocolRules.ts), [repository](../src/repositories/protocolRepository.ts), and [runtime test](../tests/runtime-protocol-activation.test.mjs).

Trace prompt: draw the ACTIVE stop and DRAFT success paths separately.

The trace makes the side-effect boundary visible: the ACTIVE path ends at the pure rule; the DRAFT path proceeds through repository and audit. A mutation that moves the guard later should fail the zero-call assertion. Record the audit actor only on the successful branch and compare it with the session user. The lab is especially useful when a future change adds a catch block that hides the rule error. Stop tracing when the rule throws. The stopped path has no repository mutation.

| Scenario | Target after call | Sibling | Audit |
|---|---|---|---|
| Draft success | ACTIVE | Same-code ACTIVE becomes RETIRED | One |
| ACTIVE refusal | Unchanged | Unchanged | None |
| Missing id | No target | Unchanged | None |
| Audit rejects | ACTIVE remains | Retirement remains | One failed attempt |
