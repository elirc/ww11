# Lifecycle transition concepts

Draft-to-active is a one-way lifecycle transition in this model. Retired and active rows are not editable activation inputs. Allowing active reactivation is semantically redundant and creates audit noise.

The guard does not make concurrent activation atomic; it only defines legal input state before repository mutation.

Exercise: distinguish missing, retired, active, and draft. Answers: missing is not found, retired and active are rejected, draft reaches activation. Links: [rules](../src/lib/domain/protocolRules.ts), [types](../src/types/domain.ts).

Exercise: inspect the exact transition boundary before reading the result. Answer: reject illegal states before repository or audit effects, preserve legal draft behavior, and report mocked limits honestly.

An ACTIVE request could instead have been designed as an idempotent no-op, but this application now chooses explicit rejection to prevent repeated activation history. That is an observable compatibility decision: callers should not assume repeated requests succeed. RETIRED was already rejected; its message now uses the common draft-only wording. The actual repository retires active siblings only when protocolCode matches the target. It leaves other studies and participant pins untouched. These are separate invariants from draft eligibility, so the accepted positive test executes the real repository and inspects all three kinds of state. Audit is a later operation and is not wrapped with activation in a transaction.
