# Lead-Capture Plan — Be Legendary

Date: 2026-12-17

Context: AI citations and SEO visibility are up, but real inbound leads are ~0.
Diagnosis (from the Dec 2026 analytics review): the site gets only a few dozen
qualified human sessions a month (the rest is bot/datacenter traffic), the
visibility sits in AI answers that don't get clicked, AND the lead-capture that
does exist is mis-designed so it captures almost nothing. This plan fixes the
third problem. It does not, by itself, fix traffic volume (see "Honest ceiling").

---

## What already exists (do NOT rebuild)

- **Break-Point Self-Assessment** (`/break-point-self-assessment/`, component
  `BreakPointAssessment.astro`): free on-screen result, a downloadable PDF
  report, carry-over into the Cost Calculator, and a Book CTA. Email capture is
  wired to HubSpot (`breakPointFormGuid`).
- **Leadership Scorecard** (`/leadership-scorecard/`): free, on-screen result,
  no email.
- **Cost of Lost Disciplines Calculator** (`/cost-of-lost-disciplines-calculator/`):
  free, no email.
- **Booking**: HubSpot Meetings embed on `/book/`, with GA4 client_id/session_id
  passed for attribution.
- **Contact**: native HubSpot Forms API form (`contactFormGuid`), work email
  required. Captures, but mostly spam.
- **HubSpot forms provisioned** (portal 20276071, na2): breakPoint, newsletter,
  retreatKit, ldolWaitlist, contact.

## The core miss

1. **The value is free; the email buys less than the free thing.** On the
   assessment, the report is "yours to download now," and the email field is
   headlined "Subscribe to field notes" (a newsletter). There's no incremental
   reason to give an email, so ~nobody does.
2. **The tools are islands.** The pages that get the traffic and the AI citations
   (leadership-team-meeting-agenda = 830 citations, offsite-agenda, coaching
   questions, disagree-and-commit) do not funnel into the tools. The tools only
   get the trickle who find them directly.
3. **No capture on the homepage path**, where ~148 real human sessions land and
   bounce.

Keep the "free on-screen result, no email" promise — it's deliberate and it's a
GEO asset. The fix is to add an incremental, genuinely-more-valuable gated offer
on top of the free result, and to route traffic into it.

---

## Plan (priority order)

### P1 — Reframe the email exchange (offer design). Can implement now.
- Change the assessment's email ask from "Subscribe to field notes" to
  something worth more than the already-free result: **email unlocks the full
  benchmarked report sent to you + where your team ranks against the teams
  measured + your specific 30-day first move.** Keep the on-screen result and the
  instant download free. Make the newsletter a checkbox, not the headline.
- Apply the same pattern to the Scorecard and the Calculator (both currently
  no-email): free result on screen, email unlocks the sent/benchmarked version
  or the dollar figure.
- Tag every capture in HubSpot with `source=assessment|scorecard|calculator` and
  the break point, so it lands as a qualified lead, not a subscriber.

### P2 — Route traffic into the tools. Can implement now.
- Add a specific closing CTA into the matching tool on the high-citation /
  high-traffic informational pages: meeting-agenda, offsite-agenda,
  coaching-questions, disagree-and-commit, how-to-hold-accountable.
  (e.g. agenda page → "Which of the five is your team weakest on? Take the
  4-minute Break-Point read.")
- Homepage: one inline, specific capture offer in the main scroll path.

### P3 — Capture the AI-answer audience. Can implement now (+ copy).
- LLMs answer the question with your content and the reader never clicks. Give
  them an on-site-only reason: the AI can't run their team's assessment,
  benchmark or dollar figure. Add one line near the top of the most-cited pages:
  "Run your own team's read in 4 minutes" → the tool.

### P4 — Qualify + measure. Mix (I wire it; you set HubSpot).
- Pass GA4 client_id/session_id on the assessment/scorecard/calculator submits
  (as `/book/` already does) so captures attribute in GA4.
- Add optional company / role / team-size to the report-send step so the record
  is a qualified lead.
- Define the HubSpot lifecycle: tool capture = lead (nurture), booked call = SQL.

### P5 — Stop spam drowning real leads. Small, can implement now.
- Add a honeypot + submit-time trap to the contact form so bot spam stops
  filling HubSpot and the real captures become visible.

---

## Honest ceiling

At ~60 qualified human sessions/month, even a great capture flow yields a
handful of leads/month. This plan stops wasting the traffic you already have and
builds a real, qualified pipeline list plus attribution. It does NOT fix lead
*volume* — that needs demand work: the listicle/referral outreach already in
flight, targeted outbound, and/or a small paid test pointed at the buyer-intent
pages (pricing, best-firms, assessment). Lead-capture and demand-generation are
two different jobs; this fixes capture.

## Split: what I can do vs what needs you

- I can implement: P1 offer reframe, P2 routing/CTAs, P3 hooks, P4 GA ids, P5
  honeypot.
- Needs you / HubSpot: approve changing the assessment's "field notes" ask to a
  "send my report" ask; confirm or create the form fields (company/role/team
  size) and any new form GUID; set the HubSpot workflow that emails the
  benchmarked report and the lifecycle stages.
