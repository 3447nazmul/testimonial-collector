# testimonial-collector — measurements (2026-11-12)

Re-verified 2026-11-17: BrightLocal Local Consumer Review Survey
2026 re-confirmed as the current edition; the 28%-83% range stands.
Tests 39/39 green.

## Tests

- Suite: `tests/test_testimonial_collector.py`, 39 tests.
- Result: **39/39 OK, 4 consecutive runs**, about 0.58s per run.
- Every expected value is hand-computed from the sample CSVs. Nothing is
  copied from the script's own output.

## Fix round (what the tests caught)

The first full run was 39/39 green, because the expectations were fixed by
hand BEFORE the run, not after: while writing the tests, seven expectations
were caught as wrong by re-computing them from the samples (the script was
right each time):

1. Clinic ASK NOW is 4, not 5: David Okafor's service was 1 day ago, so
   he waits (prime window opens at 2 days).
2. Clinic DO NOT ASK is 1, not 0: Iris Chen opted out.
3. Clinic to-ask is 5, not 6, so the expected-reviews range is 1 to 4,
   not 2 to 5.
4. Clinic ask-now order is Ayesha 100, Carla 96, Bilal 82, Karen 71.
5. Cleaning WAIT is 4, not 2, and TOO LATE is 0, not 2: Chris Evans (31
   days) and Sam Wilson (72 days) wait inside the 90-day stale limit.
6. Trades DONE is 1, not 2, TOO LATE is 0, not 1, WAIT is 2: Diana Ross
   (89 days) waits, and Mark Lane (asked 2 days ago) waits for follow-up.
7. Trades follow-up is Helen Marsh, not Mark Lane.

One real script bug was fixed during the build: an em dash in a
`--tracking` help string was replaced with a comma (humanizer rule: no em
or en dashes in code or output).

## Demo results (hand-verified)

### Dental clinic: `samples/clinic-customers.csv` (12 customers)

- ASK NOW 4, FOLLOW UP 1, WAIT 2, RECOVERY 1, DONE 2, TOO LATE 1,
  DO NOT ASK 1.
- Asking 5 customers. Expected reviews: roughly 1 to 4 (survey-based
  estimate, BrightLocal 2026: 28% always, 83% of asked).
- Ask first: Ayesha Rahman, scale and polish, 2 days ago, score 100.
  Follow up: Emma Wilson. Recovery: Grace Liu (unhappy, no review ask).
- Full plan: `samples/sample_output.md`.

### Cleaning company: `samples/cleaning-customers.csv` (10 customers)

- ASK NOW 4, FOLLOW UP 1, WAIT 4, RECOVERY 1, DONE 0, TOO LATE 0.
- Asking 5 customers. Expected reviews: roughly 1 to 4.
- SMS drafts are shorter than email drafts and contain no newlines
  (asserted by a test).

### Plumbing trade: `samples/trades-customers.csv` (12 customers)

- ASK NOW 6, FOLLOW UP 1, WAIT 2, RECOVERY 1, DONE 1, TOO LATE 0,
  DO NOT ASK 1.
- Asking 7 customers. Expected reviews: roughly 2 to 6.
- Follow up: Helen Marsh. Recovery: Julia Adams.
- Full plan: `samples/sample_output_trades.md`.

## Files (20)

CHANGELOG.md, LICENSE, README.md, SKILL.md, skill.yaml,
config/ask-windows.json, config/fixtures.json,
docs/ask-guide.md, docs/compliance.md, docs/evidence.md,
research-notes.md, review-notes.md, MEASUREMENTS.md,
samples/cleaning-customers.csv, samples/clinic-customers.csv,
samples/trades-customers.csv, samples/sample_output.md,
samples/sample_output_trades.md,
scripts/testimonial_collector.py (553 lines),
tests/test_testimonial_collector.py (416 lines, 39 tests).

## Integrity

- `scripts/testimonial_collector.py` sha256:
  `c3bd01a15719498cf4ec0f5c3f713b033b07c53478df6ef0db30c5d421490b7d`
- Standard library only. No network code: the test suite asserts the script
  source contains no socket, urllib, requests or http.client use.
- The CLI writes nothing to disk unless `--out` or `--tracking` is given
  (asserted by a test that runs it in an empty directory and checks the
  directory is still empty).
- `--tracking` refuses the input file (asserted by a test). The input CSV
  is read-only by design.

## Honest limits (also in the README)

- The skill picks who to ask and drafts the ask. It does not send anything.
- Satisfaction is whatever the business recorded; with no data, everyone
  is treated as unknown.
- The expected-reviews range is a survey-based estimate, never a promise.
- No live CRM, email or SMS connection in v0.1.0.
- The FTC rule and Google policy were verified through 2026 secondary
  guides, not read on the primary pages. The compliance doc says so, and
  the skill is not legal advice.
