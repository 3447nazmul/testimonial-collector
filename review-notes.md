# testimonial-collector — review notes (2026-11-12)

Independent review of the research and the build plan, before building.

## What the research got right

- BrightLocal 2026 numbers verified from the primary page (via the
  BrightLocal result) and four independent secondaries that agree on every
  figure: 78% asked, 83% of those left one, 28% always, 74% recent-only.
  The vendor-survey caveat is in the notes, not buried.
- Lane check was done the right way: GitHub API (repo search plus a
  SKILL.md code search) and an Agensi site search. The closest competitor
  (pm-claude-skills testimonial-request) was read in full, not judged by
  its description line.

## Problems found in the plan — fixed before building

1. **The 65% figure could not be re-verified.** An earlier note said
   follow-through was "65-83%" and to quote the range. The 2026 primary
   page says 83%; no source for 65% was found in this run. FIX: the skill
   uses 83% (scenario) and 28% ("always" when asked, same survey) as the
   range, both traceable to the same primary page. The 65% figure is not
   quoted anywhere.
2. **Review gating is the legal trap, and the first draft walked into it.**
   Scoring customers by satisfaction and asking only the happy ones is
   exactly what Google's policy and the FTC rule prohibit. FIX: the design
   now asks every served customer. Satisfaction changes timing and wording
   only: unhappy customers go to a recovery track (fix it first, then ask
   like everyone else), and the report shows the recovery count separately
   so it cannot hide skipped customers. The compliance doc explains this
   with the rule names and dates.
3. **"Draft the ask" can slide into "draft the review".** Some testimonial
   tools draft the review for the customer to paste, which is fake-review
   territory. FIX: the skill drafts only the request message, never the
   review text. Guiding questions ("what changed for you?") are allowed in
   the ask; a ready-made review is not. A test asserts no draft contains a
   first-person review sentence.
4. **An expected-reviews estimate can become a promise.** "83% of asked
   customers leave a review" reads as a guarantee when it sits next to a
   count. FIX: the report shows the estimate as a range (floor 28% to
   scenario 83%), labels it "survey-based estimate, not a promise", and
   always shows the asked count beside it.
5. **"When to ask" needs a hard stop, not a nudge.** Without one, an old
   customer list turns into awkward cold asks. FIX: hard rules — prime
   window 2-7 days after service, ask until 30 days, follow-up once after
   7 days, never ask after 90 days, never ask the same customer more than
   twice. All four are constants in the script, tested.
6. **A tracking CSV the tool writes must be mergeable.** If the tool
   overwrote the user's CSV, one bad run would lose their data. FIX: the
   tool never overwrites the input. It writes a separate tracking CSV (or
   `--update` writes a new file with the same columns plus tracking
   columns), and the input is read-only.

## Gaps still open (do not ship without closing them)

- Google Trends result pending (browser task 3692442f). Add the outcome to
  research-notes.md when it returns; if Trends shows no data, say so.
- The FTC rule and Google policy were verified via secondary sources, not
  read on ftc.gov / Google's policy pages. The compliance doc must quote
  them as "as summarised in 2026 guides" until the primary pages are read,
  or the primary pages must be read before the push. Do not present
  secondary summaries as primary law.
- The 2024 "68% convert on the first ask, 28% on the second" figures seen
  in secondary sources were not verified at the primary source. They stay
  out of the README.

## Honest limits to state in the README

- The skill picks who to ask and drafts the ask. It does not send anything.
  Sending is the user's job, in their own email or SMS tool.
- Satisfaction is whatever the business recorded. If the business has no
  satisfaction data, every customer is treated as unknown, and the ask
  goes out the same way.
- The expected-reviews range is a survey-based estimate. Real
  follow-through depends on the business, the channel and the ask.
- No live CRM, email or SMS connection in v0.1.0. The user exports a CSV.
- The skill is not legal advice. The compliance doc summarises public
  rules; a business with a specific legal question should ask a lawyer.
