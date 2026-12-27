# Ali — technical writer, proof inside the writing

I write English technical articles and tutorials for developer audiences
across front-end/server contracts, observability, databases, and backend
APIs — code I build and test myself. Every sample below is public, ships
runnable code and automated tests with committed output, runs green in CI,
and states its own limits honestly.

## Featured samples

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

## More samples

4. **Verifying Webhook Signatures with HMAC** — client-brief trial piece:
   brief (keyword, meta, structure, 1,500–1,900 words) → 1,661-word article
   → editor-notes revision log → tested code (tamper, replay window, key
   rotation, raw-body pitfall; 11/11 tests).
   https://github.com/Sisca876/webhook-hmac-brief-trial
5. **Cursor Pagination Without the Duplicates** (~1,500 words) — keyset
   pages stable under concurrent inserts and cursor-row deletion,
   timestamp-tie walk, filter-scope-bound cursors, OFFSET and
   direction-mismatch negative controls; 10/10 tests.
   https://github.com/Sisca876/cursor-pagination-proof
6. **Idempotency Keys: How to Make a POST Endpoint Safe to Retry** (~3,200
   words) — replay, 422 mismatch, 409 in-flight, expiry, lease fencing,
   crash-after-charge recovery. https://github.com/Sisca876/idempotency-keys-sample
7. **Syncing Clerk Users to Your Backend Without Replay Holes** —
   self-initiated sample: svix-verified webhook receiver, svix-id dedupe,
   raw-body/replay/rotation traps as negative tests; 10/10, CI green.
   https://github.com/Sisca876/clerk-webhook-receiver
8. **Usage Metering That Can't Double-Charge (Postgres/Neon-ready)** —
   self-initiated sample: composite-key exactly-once billing events,
   naive check-then-insert shown duplicating; 10/10 on real Postgres
   via PGlite, CI green. https://github.com/Sisca876/neon-usage-metering

## Reviewer index — what each sample proves, and what it does not

| Sample | Proves | Does not prove |
|---|---|---|
| Double-submit | Lost response cannot double-charge; 409/422/400 contract | Production payment integration |
| OpenTelemetry retries | Span/attribute/exception contract in tested worker | Live collector/dashboard behaviour |
| SQL Server retry | Fix asserted on real SQL Server 2022, 10-way race = 1 order | Production load / all isolation levels |
| Webhook HMAC brief trial | Brief→article→revision workflow; 11/11 signature tests | A real client's brief or editor |
| Cursor pagination | Exact-once walk under ties/inserts/deletes; scope-bound cursors | Database latency (in-memory model) |
| Idempotency keys | Full-length article, every claim tested incl. negative controls | Distributed/multi-process deployment |
| Clerk webhook receiver | svix verify + dedupe + replay traps, 10/10 | Live Clerk instance / client work |
| Neon usage metering | Exactly-once events on real Postgres (PGlite), 10/10 | Live Neon deployment / production load |

CI for every sample: append `/actions` to any repo link above — latest
runs are green, with committed `TEST-OUTPUT.txt` in each repo.

Article samples run ~1,500–3,200 words; I write to the brief's length.
Availability: 20 hours/month, remote. Contact: dukunndali@gmail.com
