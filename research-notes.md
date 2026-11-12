# testimonial-collector — research notes (2026-11-12)

## What it is

A Claude skill + Python CLI (stdlib only, offline) that turns a customer
list into a review-asking system: who to ask, when, what to say, and who has
already been asked. It drafts one short, personal ask per customer, tracks
asks and follow-ups so nobody is asked twice, and keeps the business inside
the rules that govern review requests.

## The research (verified live 2026-11-12)

### BrightLocal Local Consumer Review Survey 2026 (primary page read via search)

- Panel: 1,002 US adults, SurveyMonkey representative panel, published
  February 11, 2026. BrightLocal sells review-management software, so this
  is a vendor survey and the numbers are self-reported. The direction is
  dependable; the exact percentages are not a promise.
- 78% of consumers were asked to leave a review in the past 12 months.
- 83% of those who were asked went on to leave one.
- 28% say they will "always" write a review if asked, up from 16% in 2025.
- 74% only care about reviews from the last 3 months. 69% wrote a review
  in the past year; 94% are open to doing so.
- 89% expect businesses to respond to reviews; 80% are more likely to use
  a business that responds to all of them.
- 47% will not use a business with fewer than 20 reviews.
- The skill quotes 83% only as a clearly labelled scenario and uses 28%
  ("always" when asked) as the conservative floor. Both come from the same
  survey. An earlier note mentioned a 65% figure; it could not be
  re-verified against the 2026 primary page, so it is not used.

### The rules that govern asking (verified via secondary sources, 2026)

- **FTC Consumer Reviews and Testimonials Rule**, effective October 21,
  2024 (US): prohibits fake reviews, review suppression, and incentives
  conditioned on a review expressing a particular sentiment.
- **Google Maps review policy**: businesses must not discourage or
  prohibit negative reviews, must not selectively ask only happy customers
  (review gating), must not pressure customers to review while on the
  premises, must not offer incentives for reviews, and must not ask
  customers to include specific content or keywords.
- Consequence for this skill: it must ask every served customer, never
  gate by happiness, never offer an incentive, never ask for a star rating,
  and never draft the review itself. The skill's no-gating design is in
  `docs/compliance.md`.

## Lane check (GitHub API + Agensi site search, 2026-11-12)

### GitHub — query "testimonial collector", total 46

Every hit is a web app, plugin or platform for collecting and displaying
testimonials, not a skill or CLI that picks who to ask and tracks it:

- **Prtyksh04/testimonials (5 stars)** — Next.js + Prisma app: create a
  testimonial space, collect and display submissions. A Testimonial.to
  clone, not an ask system.
- **sahilkharwar/testimonial_collector (0 stars)** — MERN platform for
  collecting and managing testimonials.
- **srexta/testimonial-collector (0 stars)** — WordPress plugin: collect
  testimony from the frontend.
- Others (velihantpts, Uvashree5, arpanp001, MahadBasit, etc.) are the same
  shape: a form plus a display wall.

### GitHub — code search "testimonial in:path SKILL.md", total 268

- **mohitagw15856/pm-claude-skills `skills/testimonial-request/SKILL.md`**
  — the closest thing. A prompt-only skill: the right moment and channel,
  an effortless ask message, guiding questions that yield specific
  results-based testimonials, written vs video, permission and usage
  basics. It is a drafting guide for one client at a time. It has no
  customer list, no scoring, no tracking, no follow-up schedule, no CLI,
  no tests, and no compliance handling.

### Agensi — site search "testimonial review request skill"

- No dedicated testimonial-collector skill for local businesses. Adjacent:
  **Case Study and Testimonial Builder** ($5) — turns raw client wins into
  case study packs and testimonial variants after the fact (B2B, no asking,
  no tracking); **Marketplace Review Request** (FREE) — policy-compliant
  templates for Amazon, Shopee and Lazada sellers only; **Fitness Coach
  Desk Persona** ($39) — a testimonial capturer as 1 of 4 sub-skills for
  fitness coaches; **Feedback Form and Survey Builder** ($8.99) —
  printable feedback forms and review request cards.

## Verdict: BUILDABLE with a sharpened angle

The lane has collection apps and drafting guides, but no local-business
ask system. This skill is different because it is a system, not a
template:

1. **Who, when, what, tracked.** A customer CSV becomes tiers (ASK NOW,
   FOLLOW UP, WAIT, RECOVERY, DONE, TOO LATE), one drafted ask per
   customer, and an updated tracking CSV so the next run never re-asks.
2. **No gating, by design.** Satisfaction changes when and how the ask
   goes out, never whether a customer gets asked. Unhappy customers go to
   a recovery track first (make it right, then ask like everyone else),
   and the report shows that count separately so it cannot be used to
   silently skip them.
3. **Compliance baked in.** No incentives, no star-rating asks, no drafted
   reviews, no on-premises pressure. The compliance doc cites the FTC rule
   and Google's policy with dates.
4. **Freshness-aware.** 74% of consumers only care about reviews from the
   last 3 months, so the skill prioritises recent service and stops asking
   after 90 days.
5. **Expected reviews as a range, labelled.** Floor 28% ("always" when
   asked) to scenario 83% (asked, then left one), both from BrightLocal
   2026, always labelled as a survey-based estimate, never a promise.

## Google Trends

- Browser Trends check completed 2026-11-12 12:49 Dhaka (task 3692442f,
  read from the live Trends page): "ask for reviews" vs "testimonial",
  past 12 months, worldwide, weekly points Nov 9 2025 - Nov 8 2026.
- "testimonial": average 57 on the 0-100 scale, about 3.5 times "ask for
  reviews" (16), and higher in every week shown. Peak 100 in the week of
  May 3, 2026 (98 Jun 14, 96 May 10). Lowest 24 in the week of Nov 8,
  2026. Falling in recent months (63-100 in May-June, 24-37 in Oct-Nov).
- "ask for reviews": average 16. Peak 43 in the week of Mar 29, 2026.
  Lowest 5 in the week of Nov 1, 2026. Falling since June, flat at 6-10
  from late July onward.
- Related queries (Rising view): "testimonial" shows relevant risers
  (customer testimonial +130%, testimonial page +60%, client testimonial
  +60%, testimonial definition +50%). "ask for reviews" is mostly noise
  (walmart near me, javascript libraries) except "google business
  profile" (+400%).
- Use: the searched word is "testimonial", which supports the skill and
  repo name. Both terms are falling recently, so Trends is not the demand
  case. The demand case rests on the BrightLocal research and the visible
  lane.
