# Review activation correctness

Review the exact snapshot and require draft-only status without changing sibling retirement. Require zero side effects for ACTIVE rejection and one audit for draft success.

Do not claim retired behavior was newly implemented; the previous rule already rejected retired. Do not claim mocked repository proves database atomicity.

Rubric: legal states, error contract, side-effect order, sibling scope, and limits. Links: [source](../src/lib/domain/protocolRules.ts), [service](../src/services/protocolService.ts), [snapshot](snapshots/src-lib-domain-protocolRules.ts.before).

Review prompt: separate newly fixed ACTIVE behavior from pre-existing RETIRED behavior.

A reviewer should verify that the guard does not accidentally reject DRAFT, and that the repository still retires only same-code siblings. The snapshot supplies the before behavior for that comparison. The final rubric should score legal status, side effects, sibling scope, and limits separately. Compare the runtime calls with the source before approving any claim about audit behavior. This makes the review concrete rather than stylistic.
The expanded four-case lab uses the real repository: other-code ACTIVE rows remain the same objects, participant pins remain unchanged and the audit records actor u1 with target draft. An audit rejection propagates after state changed. It does not roll activation back; do not teach it as an atomic operation.
