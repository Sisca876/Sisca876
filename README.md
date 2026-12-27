# Ali — technical writer, proof inside the writing

I write English technical articles and tutorials for developer audiences
across front-end/server contracts, observability, databases, and backend
APIs — code I build and test myself. Every sample below is public, ships
runnable code and automated tests with committed output, runs green in CI,
and states its own limits honestly.

## Writing samples

1. **Double-Clicked, Refreshed, Offline: Web Forms That Can't Submit Twice** —
   front-end state machine + mock-server contract tests; a lost response
   cannot double-charge, naive client negative control included.
   https://github.com/Sisca876/double-submit-proof
2. **Trace Background Job Retries in Node.js with OpenTelemetry** (~1,500
   words) — attempt/outcome attributes, child spans, exception recording,
   tested worker. https://github.com/Sisca876/signoz-otel-job-retries
3. **Making SQL Server Stored Procedures Safe to Retry** — naive
   check-then-insert bug reproduced with two sessions, idempotent fix
   asserted against real SQL Server 2022 in CI, 10-way race = one order.
   https://github.com/Sisca876/sql-idempotency-proof
4. **Idempotency Keys: How to Make a POST Endpoint Safe to Retry** (~3,200
   words) — replay, 422 mismatch, 409 in-flight, expiry, lease fencing,
   crash-after-charge recovery. https://github.com/Sisca876/idempotency-keys-sample
5. **Cursor Pagination Without the Duplicates** — keyset pages stable under
   concurrent inserts, timestamp-tie walk test, OFFSET negative control.
   https://github.com/Sisca876/cursor-pagination-proof

Samples run 1,500–3,200 words; I write to the brief's length. Availability:
20 hours/month, remote. Contact: dukunndali@gmail.com
