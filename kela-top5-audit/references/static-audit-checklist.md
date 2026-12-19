# Static audit checklist (read-only)

Use only for the selected business flow. Skip categories that do not apply; do not turn this into a checklist dump for the user.

## 1. Scope and assumptions

- What is the entry point (HTTP route, job consumer, callback, CLI, scheduled task, UI action)?
- What inputs come from untrusted users, stale DB rows, external callbacks, or async payloads?
- What is the expected invariant / state machine? Where is it defined (docs, enum, schema, product rule)?
- What happens on retry, duplicate submission, out-of-order callback, partial failure, timeout?

## 2. Authorization and validation

- Is authentication enforced at every entry path, including internal/admin/callback endpoints?
- Is authorization checked on the resource (tenant/owner), not just “logged in”?
- Are mass-assignment, IDOR, tenant leakage, soft-delete leaks possible?
- Is input validated at the boundary? Are type/range/enum/length assumptions guaranteed upstream?
- Are file uploads / URLs / redirects / template rendering / shell/SQL/NoSQL construction safe?
- Do secrets, tokens, or PII get logged or returned?

## 3. Logic and state

- Off-by-one, wrong operator, inverted condition, wrong field, copy-paste branch.
- State transitions that skip validation or allow impossible transitions (e.g., paid → pending, completed → running).
- Missing idempotency on retries/webhooks; duplicate job creation; double-spend/double-credit.
- Read-modify-write races, check-then-act races, missing optimistic/pessimistic locks, lost updates.
- Aggregates/counters/status updated in separate transactions without compensation.
- Time zones, clock skew, expiry boundaries, pagination/cursor bugs.
- Null/empty/zero/default handling, numeric overflow/precision (money), string encoding.

## 4. Persistence and consistency

- Transaction boundaries: partial writes, external call inside transaction, rollback not covering side effects.
- Uniqueness/idempotency enforced in code only where DB constraint is needed (or vice versa).
- Cascades/deletes, orphan rows, soft delete filters missing in one query.
- ORM lazy loading / N+1 only if it causes real failure, not style.
- Migration/schema mismatch with code assumptions; nullable columns treated as non-null.
- Cache invalidation, stale reads, cache-aside race, key collision/tenant prefix missing.

## 5. Async, external services, and resilience

- Fire-and-forget tasks losing failures; retry without idempotency; poison messages; DLQ missing.
- Callback signature verification, replay protection, timestamp checks, event ordering.
- Timeout/retry/backoff missing on external calls; partial success not handled; error swallowed.
- Queue/task payload assumptions vs producer version; in-flight tasks across deploys.
- Rate limits/quota/cost loops; background job blocking main request path.
- Resource leaks (locks, connections, temp files) on error paths.

## 6. Boundaries and integration

- Provider/API contract mismatch: field rename, enum change, nullability, pagination, error shapes.
- Unit mismatch (ms vs s, cents vs yuan, bytes vs KB), encoding, locale.
- Frontend/backend contract mismatch: missing field, wrong status handling, validation duplicated inconsistently.
- Config/env differences (dev vs prod), feature flags, default values.
- Concurrency limits and backpressure.

## 7. Verification discipline

For each candidate, fill silently:

- Trigger: concrete input/state/sequence.
- Evidence chain: entry `file:line` → guard `file:line` → defect `file:line` (≤5 spots).
- Expected vs actual.
- Refutation attempts: checked callers? constraints? config? tests? framework behavior?
- Verdict: `static-confirmed` / `needs-business-confirm` / `unverified`.
- Severity P0–P3 and confidence.

Drop the candidate if the trigger is impossible or evidence is incomplete. Never run the code to settle it; read more or mark unverified.
