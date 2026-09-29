# Protocol activation course

This course follows activateProtocolVersion and the pure assertProtocolVersionCanBeActivated rule. The existing code rejected retired versions but accepted an already ACTIVE version, allowing a redundant mutation and audit. The fix makes DRAFT the only activatable state.

The actual service runtime covers active rejection with zero repository activation and audit, then draft success with one each.

Links: [rules](../src/lib/domain/protocolRules.ts), [service](../src/services/protocolService.ts), [test](../tests/runtime-protocol-activation.test.mjs), [snapshot](snapshots/src-lib-domain-protocolRules.ts.before). Limits include substituted state and audit persistence.

Orientation prompt: compare draft and active rows before reading the runtime result.

The course preserves the existing sibling-retirement design and focuses only on legal input state. A reader should leave knowing that a status guard belongs before repository mutation and audit, while concurrency remains separate work. Exercises should be solved by reading the actual rule and service rather than inventing a second state machine. The evidence links make that comparison concrete. The handoff captures the command, source files, original snapshot, and explicit runtime limitation for root review.
