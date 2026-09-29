# Practice protocol states

Predict calls for DRAFT, ACTIVE, RETIRED, and missing IDs. State error, activation count, and audit count. Then ask whether allowing repeated ACTIVE activation is useful or merely duplicate history.

Write your predictions before reading the separate solutions chapter.

Add a concurrency follow-up separately; this patch is a state precondition, not a lock. Links: [rules](../src/lib/domain/protocolRules.ts), [repository](../src/repositories/protocolRepository.ts), [test](../tests/runtime-protocol-activation.test.mjs).

Practice prompt: predict repository and audit counts for each status.

A complete answer distinguishes an already active version from a retired version, even though both now reject. It also explains why a draft activation should audit only after repository success. Include side-effect counts in every answer; otherwise a test can pass while mutating first. A strong learner distinguishes a legal transition from an idempotent no-op policy, then chooses the documented rule. Include the target identifier in each predicted call trace.
Score two points each for status classification, same-code retirement, unrelated-state preservation, audit payload and failure limitations. Inject audit failure after activation and predict whether the target is still ACTIVE. Explain which evidence would be needed to claim atomicity.
