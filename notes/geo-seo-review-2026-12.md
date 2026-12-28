# belegendary.org — GEO + SEO review (all sources)

Window: 2026-09-29 to 2026-12-27 (90 days). Discount the back half of December per the
known slow season (pre-Thanksgiving through New Year). Sources: GA4 (traffic acquisition,
events, pages, snapshot), Google Search Console (overview + Queries/Pages export),
Bing/Copilot AI citation stats, Otterly (ChatGPT answer visibility), Semrush (domain + intent),
Microsoft Clarity. This complements notes/traffic-plan.md and notes/seo-page-audit.md and does
not replace them.

---

## One-line verdict

Every source says the same thing, and it is the same thing the traffic plan said: **the
constraint is demand and authority, not capture, content, or site quality.** The site is
well-built and already cited by AI; it is simply invisible to *buyers* in both classic search
and AI answers, and almost no real humans with commercial intent arrive. Nothing here is a
December problem — December just makes a thin number thinner.

---

## 1. Traffic reality — strip the bots first

GA4 shows 2,797 "active users" / 90 days. That number is mostly automated:

- Top "cities": Singapore 899, Ashburn 72, Shanghai 56, Beijing 51, Ho Chi Minh 36,
  Frankfurt, Hong Kong, Kashgar, Urumqi… — classic datacenter/crawler signature.
- By channel (sessions / engagement rate): **Direct 2,640 @ 6%**, Organic Search 143 @ 44%,
  Referral 66 @ 32%, Organic Social 16 @ 25%, **AI Assistant 15 @ 74%**, Email 2.
- The 6%-engagement Direct block is bot traffic. The real humans are the non-Direct,
  high-engagement channels.
- Clarity agrees: 2,704 bot sessions vs 1,199 "real", and even the 1,199 is inflated.

**Real human sessions ≈ 220–250 / 90 days ≈ ~80/month.** That is the honest denominator for
everything below. AI Assistant traffic is tiny but the single highest-quality channel
(74% engagement).

## 2. Conversions — they fire, but GA4 isn't counting them

The Events export resolves the earlier "are there any conversions?" question:

| Event | 90-day count |
|---|---|
| form_start | 9 |
| generate_lead | 8 |
| book_calibration_call | 6 |
| assessment_start / assessment_completed | 2 / 2 |
| download_report | 2 |
| newsletter_signup | 1 |

**Finding: every page/event table shows "Key events = 0".** The events are firing correctly —
they are just not *marked as key events (conversions)* in GA4 admin. So GA4's conversion
reporting, the "Session key event rate", and any channel/landing attribution all read zero.
You are flying blind on the exact thing you care about.

- **Fix (5 min, highest ROI of anything here):** in GA4 Admin → Events, mark `generate_lead`,
  `book_calibration_call`, `assessment_completed` (and optionally `download_report`,
  `newsletter_signup`) as key events. From that point you can see which channel/page produces
  leads and stop guessing.
- Ground truth to hold onto: **~8 leads + 6 call bookings + 2 completed assessments in 90 days**,
  across the slow season. The Break-Point assessment page got 20 views / 16 users → 2 starts →
  2 completes. That thin funnel is a *traffic* shortage reaching the page, not a capture flaw —
  consistent with the lead-capture-plan conclusion.

## 3. Classic search (GSC) — ranked, but on the wrong side of the buyer line

~15 impressions/day, 0–4 clicks/day. Over 90 days almost every click is brand
("belegendary" 6, "be legendary" 4) or incidental.

Two patterns in the query export:

- **Buyer head terms get impressions but rank page 3–5, so zero clicks:**
  "executive team building" 571 impr @ pos 26 · "executive retreat" 540 @ pos 41 ·
  "executive team development" 201 @ pos 29 · "leadership team development" 155 @ pos 30 ·
  "leadership simulation" 212 @ pos 25. Demand is visible to Google; the site just isn't
  competitive for it.
- **Ultra-specific, AI-phrased long-tail ranks pos 1–4 but still gets 0 clicks** (answer-engine /
  zero-click): "executive team assessment and diagnostic tools" 206 impr @ pos 1.8 ·
  "leadership retreat that measures behavior change afterward" 164 @ pos 3.75 ·
  "firms that assess and strengthen existing executive leadership teams" 103 @ pos 4.4 ·
  "where can executives recharge after a demanding quarter?" 96 @ pos 2.2.
  These read like prompts, not searches — the site is well-optimized for how AI phrases
  questions, which is exactly why it gets *cited* (next section) more than it gets *clicked*.

The biggest single impression driver, "leadership" (4,083 impr @ pos 50), is a vanity term —
ignore it.

## 4. AI answers, part A — Bing / Copilot: real, but falling

The site earns genuine AI citations, concentrated in a handful of pages:

- Top cited pages (90d): leadership-team-meeting-agenda **600**, state-of-executive-team-execution
  **371**, leadership-coaching-questions **282**, disagree-and-commit **219**,
  leadership-offsite-agenda **181**, how-to-set-leadership-team-priorities 160,
  how-to-align-a-leadership-team 152.
- **But the daily trend is a clear decline:** ~80–148 citations/day in late Sep–Oct →
  mostly single digits to ~25/day in December, with many zero days. Some of this is seasonal,
  but the slope starts in early November, before the holidays. Worth watching into January; if
  it doesn't recover, something changed (content freshness, crawl, or Bing's sourcing).
- Note the shape: the pages AI cites are the **informational** guides, not the commercial
  service pages. AI is using Be Legendary as a *reference*, not recommending it as a *vendor*.

## 5. AI answers, part B — ChatGPT (Otterly): effectively absent for buyers

Otterly tracks 21 commercial prompts (e.g. "executive team coaching firms", "executive team
alignment consultants", "executive team assessment and diagnostic tools", "how to build a high
performing executive team"). Share-of-voice leaderboard:

| Brand | Share of voice |
|---|---|
| Center for Creative Leadership | 18% |
| Korn Ferry | 17% |
| McKinsey | 12% |
| FranklinCovey | 6.1% |
| Heidrick & Struggles | 5.9% |
| DDI | 5.7% |
| Blanchard | 5.3% |
| Spencer Stuart | 4.9% |
| The Table Group | 4.7% |
| Vistage | 4.3% |
| … | … |
| **Be Legendary** | **2.5% (14th of 17)** |

- When Be Legendary *is* named, it lands at avg position 1.54 — i.e. the content is strong once
  surfaced. The problem is it's almost never surfaced: Otterly's own recommendation flags
  **"0 brand mentions detected"** for the ChatGPT brand-mention check on the buying prompts.
- These are the exact bottom-of-funnel questions a buyer asks an AI before shortlisting a firm,
  and Be Legendary is not in the answer. The incumbents (CCL, Korn Ferry, McKinsey) win because
  **third-party sources cite them** — roundups, comparison pages, directories.

## 6. Why both channels fail the same way — authority

Classic search ranks it page 3–5 for buyer terms; ChatGPT leaves it out of vendor answers.
Same root cause: **near-zero third-party authority.** Semrush: domain rank ~7M, ~192 keywords,
~19 organic visits/mo, 0 top-3 commercial positions, no meaningful backlink profile. The content
is good enough to be *quoted*; it isn't *trusted* enough to be *recommended*.

Otterly handed us a concrete target list — pages AI already cites for our prompts that name
competitors but not Be Legendary:

- Comparison / roundup pages (highest leverage): `torch.io/compare/*` (cited 1–3×, names Table
  Group, Korn Ferry, CCL), `reverbico.com/blog/top-leadership-team-coaching-firms`,
  `atlaspeople.io/compare/best-leadership-assessment-tools-for-executive-teams`,
  `integralhs.com/leadership-team-assessment`, `coreelevation.com/best-executive-coaching-firms`.
- Consultant/authority pages: `nevinsconsulting.com/board-alignment`,
  `relationship-impact.com/.../how-to-measure-the-effectiveness-of-your-leadership-team`,
  `umbrex.com/.../leadership-alignment`.
- `ddi.com/blog/effective-executive-teams` — cited 9× in 7 days across three of our prompts;
  the single most-cited competitor source.

This is Track A from the traffic plan, now with named URLs instead of a category.

## 7. Site quality notes (minor, not the bottleneck)

- Clarity: 1.27 pages/session, 30% avg scroll, 48s active time — shallow, consistent with
  low-intent + bot-heavy traffic.
- Clarity performance score 60; **LCP 5.9s, INP 576ms** — both poor. Likely inflated by bot/low-end
  sampling, but worth a real-device check on the homepage and executive-team-building page; a 5.9s
  LCP would hurt both ranking and the few real visitors.
- 404 page took 639 views / 643 users in GA4 — second-most-viewed "page". Worth pulling the 404
  landing paths to see if a real internal/external link is broken (old WordPress URLs are all over
  the Pages export: /sitemap-pt-*, /wp-json/*, /product/773/, etc.).

---

## Recommendations, ranked by leverage (season discounted)

1. **Mark key events in GA4** (James, 5 min). Until this is done, no conversion decision is
   measurable. Nothing else on this list can be judged without it.
2. **Authority / citations — the actual lever.** Get Be Legendary into the AI-trusted roundup and
   comparison pages in §6. This is manual outreach (James sends), same motion as the
   listicle-pitches round. I can draft the target list + pitch angles for each URL (no em dashes,
   your voice) whenever you want — say the word.
3. **Diagnose the Bing AI citation decline.** It was the one AI channel working. Check whether the
   top-cited pages changed, got slower, or dropped from Bing's index in early November.
4. **"Leadership team" buyer demand still has no home page** (from seo-page-audit.md). Broaden vs
   build-new remains your open call; it only pays off once authority (#2) exists to rank it.
5. **Fix the 404 bleed + check real-device LCP.** Housekeeping, low effort.

Not recommended yet: paid ads (Track C) — don't pay for clicks to pages that can't yet convert
measurably (see #1) and have no authority moat (see #2).
