# Practice protocol states

Every level has a **Goal** and a **Check** you can observe. Write your prediction down before you open chapter 06.

## Level 1: classify the four targets

**Goal:** For `draft`, `active`, `retired`, and `missing` in the runtime fixture, predict the error message, the number of repository mutations, and the audit count.
**Check:** Compare with `tests/runtime-protocol-activation.test.mjs`. Cases 1 and 3 expect `/Only draft/` or `/not found/`, unchanged state, and `audits.length === 0`. Case 2 expects one mutation and one audit.

## Level 2: HTTP status mapping

**Goal:** Predict the HTTP status for each Level 1 rejection when it goes through the real route.
**Check:** All three are **400**. `assertProtocolVersionCanBeActivated` throws plain `Error` (`src/lib/domain/protocolRules.ts:62,66`), and `toAppError` maps any `Error` that is not an `AppError` to 400 (`src/lib/http/errors.ts:16-18`). Write one sentence on why a client cannot distinguish "unknown id" from "illegal state" by status code.

## Level 3: permission boundary

**Goal:** Predict the response for `POST /api/protocol-versions/protocol-acme-1-v2/activate` sent with header `x-demo-user-id: user-pi-site-101`.
**Check:** 403, with `error: "Role PRINCIPAL_INVESTIGATOR cannot perform PROTOCOL_VERSION_MANAGE."` and `details: { role, permission }` (`src/lib/auth/permissions.ts:51-54`). The handler body never runs, so even an invalid JSON body would not matter.

## Level 4: the ignored body

**Goal:** Explain what happens when a data manager sends `{}` as the body, and what happens when they send `{"activatedAt":"2030-01-01T00:00:00.000Z"}`.
**Check:** `{}` fails `activateProtocolVersionSchema` (`src/lib/validation/protocolSchemas.ts:30-32`). A `ZodError` is an `Error`, so the response is 400 with the Zod issue list serialized as the message string. The future date succeeds, and the stored `updatedAt` is the server's current time (`protocolRepository.ts:63`), not 2030. The route discards the parse result (`route.ts:23`).

## Level 5: audit failure

**Goal:** With the audit service throwing, predict the final status of the target and its sibling, and whether any audit row exists.
**Check:** Target ACTIVE, sibling RETIRED, and no stored audit row. Runtime case 4 (lines 28-30) asserts the first two. Then propose a fix that would make activation and audit succeed or fail together in the mock store, for example by computing the new array, writing the audit, and only then assigning `state.protocolVersions`. Say why that is still not a transaction.

## Level 6: blinding leak through enrollment

`STUDY_COORDINATOR` lacks `TREATMENT_ARM_UNBLIND` (`src/lib/auth/permissions.ts:15-21`) but has `PARTICIPANT_ENROLL`. `enrollParticipantSchema` requires `actualTreatmentArm` in the request body (`src/lib/validation/participantSchemas.ts:26`).

**Goal:** Explain why masking in `maskTreatmentArm` (`src/services/participantService.ts:27-34`) does not fully protect blinding.
**Check:** Your answer says the blinded coordinator **supplies** the arm at enrollment, so they know it before any masking happens. It proposes moving arm assignment to an unblinded role or to a server-side randomization step.

## Level 7: study completion dead end

**Goal:** Find a participant state from which `completeStudy` can never succeed.
**Check:** `assertParticipantCanCompleteStudy` requires every visit to be `COMPLETED` (`src/lib/domain/stateTransitions.ts:38-42`). No endpoint sets a visit to `MISSED` or `CANCELLED`, and the guard would reject those too. So any visit that is never completed blocks closeout forever. Name the endpoint you would add (for example "mark visit missed") and the guard change it needs.

## Level 8: write a test for duplicate audit history

**Goal:** Using the snapshot rule, write a case that would have failed before the change.
**Check:** Load the service with the snapshot's rule. The loader cannot load the `.ts.before` file directly by alias, so copy it to a temporary `.ts` path under `src/` for the experiment. Activate `active`, and observe `audits.length === 1` and the target's `updatedAt` changed. With the current rule the same call rejects with zero audits.
