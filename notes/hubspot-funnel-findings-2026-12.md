# HubSpot funnel findings (2026-12-29)

Investigation triggered by the GA4 "key events" question. Worked from the live
HubSpot portal (account 20276071), not memory. One shared portal houses all
Repario brands (belegendary.org, buildingteams.com, legendary-retreats.com); the
Brands/business-unit add-on is not enabled, so brand isolation here is done by the
contact's landing URL (hs_analytics_first_url / last_url on belegendary.org).

## Headline

**belegendary.org: ~66 leads, 100% stuck at "Lead", 0 deals, $0 closed.**
**buildingteams.com: 11 closed-won, including ~$49K from chatgpt.com AI referrals.**

The AI/GEO channel demonstrably closes revenue for the company — but for
buildingteams, not (yet) belegendary.

## belegendary.org, isolated

- Contacts whose first/last page was on belegendary.org: **66 at "Lead", 1 Other,
  0 at MQL / SQL / Opportunity / Customer.**
- Deals originating from those contacts: **0** (none at any stage — qualified,
  closed, or lost).
- So belegendary.org has produced zero qualified pipeline and zero closed revenue
  that is traceable in the CRM.

### Profile of the 66

- **Source:** Direct Traffic 53 (79%), Organic Search 7, Referrals 4, Offline 2,
  Organic Social 1. **Zero AI_REFERRALS.** belegendary's AI citations are not
  converting into tracked leads — the leads that arrive are overwhelmingly direct.
- **Forms / intent:** historically dominated by *legacy* offerings that predate the
  executive-team-development repositioning — FCPO (fractional chief people officer),
  "People Ops for Founders," talent optimization, Shakubuku applications, generic
  "experience contact." 31 are "Unassigned" (no form captured).
- **Recency:** spread across 2023–2026 (~1.5/mo average). But **13 leads since Oct
  2026, all via the /contact/ "Be Legendary Contact Form" (talk to us, no call
  required)** — a steady ~2/week in Nov–Dec on the *current* positioning. All 13
  are still "Lead" with no deal.

The practical read: this is not a rich backlog of warm executive-team-development
buyers. Most of the 66 are old, off-positioning, or form-less. The one live signal
is the recent ~2/week contact-form stream, which is either genuine inbound sitting
unworked or contact-form spam — worth a direct look.

## buildingteams.com contrast (same portal)

11 closed-won deals. Recent/notable by `hs_analytics_source`:
- Event Producers — $37,000 — AI referral (chatgpt.com)
- Cologix — $7,000 — AI referral (chatgpt.com)
- New England Conservatory — $5,000 — AI referral (chatgpt.com)
- Sciens / Microsoft / Event Collective — buildingteams.com/locations/* (direct)

So ~$49K of closed-won traces to chatgpt.com AI referrals — hard proof the AI
channel converts to revenue, in the buildingteams brand.

## GA4 "key events" resolution (the original question)

- The key events are already configured in GA4 (5 of 6 starred). Nothing to toggle.
  My earlier "none are marked / 5-minute fix" was an over-read of a report that
  showed 0 *occurrences*, not 0 *configured*.
- `assessment_completed` is wired correctly (fires client-side on BreakPointAssessment
  and LeadershipScorecard). "No stream data" = low volume, not a bug.
- `qualify_lead` and `close_convert_lead` do not exist in the site code by design;
  they are meant to arrive server-side from HubSpot via the Measurement Protocol
  (the front end captures GA client_id on lead forms for this). They are empty on
  the belegendary property because **belegendary.org has produced no qualified or
  closed deals** — there is genuinely nothing downstream to send. Correct, not a bug.
- Net: no GA4 fix is warranted. Don't chase these events on the belegendary property.

## What this means / recommendations

1. **belegendary.org's constraint is confirmed and sharpened.** It is not lead
   capture (66 leads exist) and not instrumentation. It is (a) top-of-funnel buying
   demand and (b) lead → opportunity conversion. Leads enter and never progress.
2. **AI citations are not yet converting to tracked belegendary leads** (0 AI
   referrals among the 66; traffic is direct). Visibility exists; captured demand
   does not. This is the same authority/demand gap the GEO review identified.
3. **Check the 13 recent /contact/ leads directly.** If any are genuine inbound,
   they are unworked pipeline sitting idle; if spam, the contact form may need a
   honeypot/filter. Either way it is a quick, concrete action.
4. **The company-wide proof point stands:** AI/GEO closes real revenue
   (buildingteams, ~$49K). The belegendary task is to earn the same buying-intent
   visibility and convert it — which is the authority/links lever (Rec #4), not a
   tracking or capture fix.
