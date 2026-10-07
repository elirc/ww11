# Trace protocol activation

Fill in the right-hand columns before you read the runtime test.

## Table A: service-level traces (what the runtime lab covers)

| Scenario | `findAll` | Rule result | `activate` | Audit | Outcome | Lab case |
|---|---|---|---|---|---|---|
| DRAFT target | yes | returns target | yes; same-code ACTIVE becomes RETIRED | 1 | ACTIVE row returned | 2 (lines 20-24) |
| ACTIVE target | yes | throws `Only draft...` | no | 0 | rejection | 1 (17-19) |
| RETIRED target | yes | throws `Only draft...` | no | 0 | rejection | 1 (17-19) |
| Missing id | yes | throws `...not found.` | no | 0 | rejection | 3 (25-27) |
| DRAFT, audit throws | yes | returns target | yes | 1 attempt, throws | original error; state already changed | 4 (28-30) |

Stop tracing as soon as the rule throws. Nothing after `protocolService.ts:70` runs.

## Table B: state after a DRAFT activation (runtime fixture)

| Row | Before | After | Same object? |
|---|---|---|---|
| `draft` (P v2) | DRAFT | ACTIVE, new `updatedAt` | no (spread copy) |
| `active` (P v1) | ACTIVE | RETIRED, new `updatedAt` | no |
| `retired` (P v0) | RETIRED | RETIRED | yes |
| `other` (OTHER v1) | ACTIVE | ACTIVE | yes |

The "same object" column follows from `protocolRepository.ts:54-76`. Only the target and same-code `ACTIVE` rows are spread into new objects. The fixture rows have no `updatedAt` field before activation; the repository adds one.

## Table C: route-level outcomes (read the code; the lab does not run routes)

| Request | Header `x-demo-user-id` | Body | Status | Why |
|---|---|---|---|---|
| activate `protocol-acme-1-v2` | (none) | `{"activatedAt":"2026-05-01T00:00:00.000Z"}` | 400 | defaults to the data manager (`session.ts:19`); v2 is already ACTIVE in the seed (`seed.ts:101`) |
| activate a newly created DRAFT | `user-data-manager` | valid | 200 | rule passes; v2 retired |
| activate any id | `user-coordinator-site-101` | anything | 403 | no `PROTOCOL_VERSION_MANAGE` (`permissions.ts:15-21`) |
| activate any id | `nobody` | anything | 401 | `Session user was not found.` (`session.ts:22-24`) |
| activate a DRAFT | `user-data-manager` | `{}` | 400 | Zod failure on `activatedAt` before the service runs |

## Mutation lab

Restore the old rule from the snapshot (`status === "RETIRED"` only) and rerun the runtime test. Predict which assertion fails first.

**Check:** Case 1's loop handles `active` first. The service now calls `activate`, the `assert.rejects` at line 18 fails because the promise resolves, and the state equality check never runs. Case 2 still passes. Revert when you are done.

## Exercise

**Goal:** Extend Table A with a "DRAFT of a protocol code that has no ACTIVE version yet" row.
**Check:** The rule returns the target, and `activate` changes only the target, because no same-code `ACTIVE` sibling exists to retire (`protocolRepository.ts:67`). One audit is written. Add it as a fifth runtime case using a fixture row with a new `protocolCode`.
