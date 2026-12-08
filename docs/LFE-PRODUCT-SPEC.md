# The Leadership Failure Experience as a purchasable product

**Spec v4 · 2026-12-08 · James Carter / Be Legendary**

A product specification for turning the Leadership Failure Experience (LFE) from a page that
funnels every visitor to the same generic free call into a concrete, founder-delivered experience a
CEO can say yes to — launching concierge now, with a real checkout as Stage 2.

> Naming is settled: **Leadership Failure Experience** is the brand (LFE / ELFE / Team LFE);
> *leadership failure simulation* stays as the SEO/GEO search term. This spec is about the
> **offer and the transaction**, not the name.

> **Correction (v4, 2026-12-08).** Earlier versions said the site published no prices and that
> "nothing is purchasable." That was an incomplete read — there is a full public `/pricing/` page
> (echoed across ~7 pages) listing the whole ladder as a deliberate transparency differentiator.
> James's decision: **keep `/pricing/` public.** The v2/v3 "no prices anywhere" line is reversed.
> ELFE is **$3,000** (corrected from a live $7,500), credits **100%** toward Team LFE, founder-
> delivered. The real gap was never "no prices" — it's that the funnel still ends at a call.

---

## 1. The problem this solves

The GEO work proved Be Legendary wins on trust: #1 sentiment, cited as a source, 99%
likelihood-to-buy in the AI brand reports. And it produces **~0 leads**. The two facts
aren't a contradiction — they're the whole diagnosis:

**Every path on the site dead-ends at "book a free call." There is nothing a sold CEO can purchase.**

Ground truth from the current site (not memory — read today):

- `CTA_URL = /book/` → a free 15-minute HubSpot calibration call. Every primary button leads here.
- ELFE's hero button says **"Request your ELFE"** and promises *"no sales call required to start"* —
  but it routes to `/book/`, i.e. a sales call. The promise is already contradicted.
- Prices *are* published — a dedicated `/pricing/` page lists the whole ladder, echoed across ~7
  pages. The ELFE/Team LFE product pages just don't repeat the number. *(Corrects v1, which claimed
  no price appears anywhere.)*
- There is **no payment rail** anywhere in the codebase — no Stripe, no HubSpot payment link, no
  checkout. The prices are readable, not transactable.

So the citation → click-through → **transaction** chain breaks at the last link. A warm CEO can
read the number but can't *do* anything except book a meeting; every path ends at the same free
call. That's why the commercial-intent coverage is 0% and the leads are 0 — not missing prices, a
missing next step.

**The fix is not more content, and not more price transparency — it's a concrete foothold a CEO can
act on.** The LFE is it.

---

## 2. The product ladder: land → expand

One cheap, de-risked thing a CEO buys alone, that earns the right to the expensive thing.

| Tier | What it is | Who buys | Delivery | Price (published on /pricing/) | Role |
|---|---|---|---|---|---|
| **ELFE** | Solo ~30-min leadership failure simulation for the CEO + live debrief + written report | CEO, alone, no committee | **James, live over video** (concierge v1) | **$3,000** (may be comped) | **The foothold** |
| **Team LFE** | Live instrumented simulation, up to 8 execs + individual/team reports + FlagScore baseline + 30-day commitments | CEO buys for the team | Remote sim + **Zoom debrief included** (in-person = premium add-on) | **$28k–$35k** | The core experience |
| **Interventions** | Single Discipline Sprint (90-day) or Performance Partnership (12-mo) | Earned by the read | Engagement | $75k–$500k+ | The expand |

> **Pricing stays public, by decision (2026-12-08).** The `/pricing/` ladder is a deliberate
> transparency differentiator ("most firms won't name a number; here's the whole ladder, in the
> open") and it stays. ELFE is published at **$3,000**, credits **100%** toward Team LFE. *(This
> reverses the short-lived v2/v3 "no published prices" decision.)*

The foothold is **ELFE**, and the single most important change in this spec is making ELFE a
real transaction. Everything else is a quality pass on products that already have good pages.

Why ELFE is the wedge:
- **A CEO can approve it alone.** $3k is signature authority, not procurement. No board, no budget cycle.
- **It's the lowest-risk way to feel the work** — on themselves, before risking the team's time. The page already argues this well; it just has nothing to buy at the end.
- **It converts trust into money.** The GEO citations create belief; ELFE is the first priced thing that belief can act on.
- **The written report is the upsell engine.** A CEO who just watched themselves choose comfort over truth, in a document they keep, is pre-sold on running it for the team. **100% of the ELFE fee credits toward Team LFE** — the test drive is never wasted spend.

---

## 3. The "experience," by design — remote simulation, human debrief

This is the delivery model that makes the economics and the positioning work at the same time.

**The simulation runs remotely, on each person's own screen.** Cheap to deliver, nothing to travel
to, runs this week. That's the cost lever that lets ELFE be priced as a product instead of a bespoke
engagement.

**The debrief is where the "experience" actually lives** — live and human, never a PDF. For ELFE,
**James runs and debriefs it live over video** — a call, not an automated report. For Team LFE, a
**live Zoom debrief is included**, with **in-person as a premium add-on**. This is the deliberate split:

- *Simulation* sounds like a game you play alone on a screen. Fine — that's literally the cheap part.
- *Experience* is the visceral, emotional, growth-shaped thing — and that's carried by a person
  sitting across from you (or on screen) walking you through the moment you flinched. You can't get
  that from a report. That's what justifies the price and the word.

**Explicitly not an offsite.** Decoupling from "offsite" removes the biggest friction (travel,
calendars, a room, a quarter's planning) and the biggest mis-frame (this is not a retreat activity).
The copy should say, in effect: *run it from your desk this week; we debrief you live.* Team LFE's
current page still says *"runs at your offsite or virtually"* — that line gets inverted: remote by
default, **live Zoom debrief included, in-person available as a premium add-on**.

---

## 4. What makes it move — the next step (the central change)

Today: `Request your ELFE` → `/book/` → generic free call. Nothing delivered, nothing bought.

**Decision (2026-12-08): no payment rail yet.** Be Legendary isn't set up to deliver ELFE
automatically, so we don't take money for something we can't fulfill on demand. ELFE launches as a
**founder-delivered, concierge experience** — a deliberate, trust-first stage, not a compromise.

1. **ELFE v1 = book a live session with James.** The CTA doesn't request a product or open a
   checkout — it books **your ELFE session with James**: a live, founder-run simulation and debrief
   over video. The booked meeting *is* the delivery, not a gate in front of it. It **may be comped**
   at James's discretion — founder-delivered and possibly free is the strongest trust play we have,
   and squarely consistent with the trust-first philosophy.

   > **The one risk to manage.** This routes ELFE back to "book a meeting" — which is what converted
   > nobody before. The thing that makes it different is the *framing*: the booking must read as
   > **"James personally runs your ELFE"** — a concrete, high-value, founder-delivered experience —
   > **not** a generic "calibration call" or "discovery call." Same button destination, a completely
   > different promise. If it reads like another free call, it will perform like one.

2. **$3,000 is the published price** (on `/pricing/`), and **100% credits toward Team LFE** if the
   CEO proceeds. The `/elfs/` page leads with the experience and routes to "book with James"; a
   comped session simply waives the published fee.

3. **Team LFE — scoped privately, quote not call.** No fee on the page. A request returns a scoped
   proposal with a price, fast. Remote simulation + Zoom debrief included; in-person debrief is a
   premium add-on.

4. **Schema — purchasable, not priced** (the GEO hedge): **add ELFE to the `OfferCatalog`** (missing
   today) and mark ELFE and Team LFE as buyable offerings **without a hard price**. Keeps the
   "provider you can actually buy from" signal (the commercial-intent coverage we're at 0% on); we
   knowingly skip the "what does it cost" prompts.

5. **Attribution**: the booking fires `generate_lead` and creates/updates the HubSpot contact, so an
   ELFE request is measurable even while it's founder-delivered.

**Stage 2 (deferred, not dropped):** once ELFE can be delivered on demand, add a real checkout at
the published $3,000 so a CEO can buy without waiting for a call. The concierge launch is how we get
there now, without overpromising delivery.

---

## 5. Positioning

- **Promise (one line):** *Find out how you actually lead when it's hard — this week, from your desk.*
- **Frame:** experience, not assessment; evidence, not opinion; a thing you do, not a call you take.
- **The hook that already works** (keep it): *you can't rebuild a discipline you can't see yourself
  losing* — and ELFE is the cheapest way to see it.
- **The ladder is the pitch:** feel it on yourself (ELFE) → see it in your team (Team LFE) → fix the
  fault line it exposes (intervention). Each step earns the next; the first step is the lowest-risk
  thing a CEO can say yes to.

---

## 6. Implementation backlog (what actually changes on the site)

1. **Fix the live bug.** ✅ Done (commit 4f1a90c) — ELFE now reads ~30 minutes, not ninety.
2. **Reframe the ELFE CTA to "Book your ELFE with James."** Replace "Request your ELFE" and the
   generic `/book/` call destination with a booking framed as the founder-delivered experience; make
   the surrounding copy say James runs it live over video. Remove the now-false "no sales call
   required" line — the session with James *is* the experience, not a sales call, so say that.
3. **Add ELFE to the `OfferCatalog`** as a buyable Service (no hard price).
4. **Team LFE copy**: invert "offsite or virtually" → remote by default, live Zoom debrief included,
   in-person as a premium add-on.
5. **Attribution**: the booking fires `generate_lead` + HubSpot contact.
6. **Stage 2 (later):** payment at the $3,000 anchor once fulfillment is automated.

---

## 7. Decisions — settled 2026-12-08

- **Pricing stays public.** The `/pricing/` transparency ladder is kept. *(Reverses the v2/v3 "no
  prices" line.)*
- **ELFE price:** **$3,000**, published (corrected from a live $7,500). May be comped at James's discretion.
- **Payment rail:** **none for now.** ELFE is founder-delivered; the CTA books a live session with
  James, not a checkout. *(Stage 2: add a real checkout at $3,000 once delivery is automated.)*
- **ELFE → Team LFE credit:** **100%** (other ladder steps unchanged; the blanket "every paid step
  credits 50%" copy was softened to "credits toward the next" so it stops contradicting ELFE's 100%).
- **Debrief delivery:** **ELFE** — James, live over video (a call). **Team LFE** — live Zoom debrief
  included, **in-person = premium add-on.**

Shipped: `/elfs/` + `/teams/team-lfs/` reframe, new `/book-elfe/`, OfferCatalog add, and the
site-wide $3,000 / 100% reconciliation. Remaining: James creates a dedicated longer ELFE meeting
type in HubSpot and swaps `BOOKING_URL_ELFE`; Stage-2 checkout later.

---

*Changelog:*
*v1 (2026-11-24) — initial spec, grounded in the live ELFE (`/elfs/`), Team LFE (`/teams/team-lfs/`),
and `OfferCatalog` schema as of the LFS→LFE rename (commit 8ed0a77).*
*v2 (2026-12-08) — pricing decision: no published prices anywhere; purchasable with price revealed
privately (ELFE via a private checkout link, Team LFE via a private scoped quote). Schema marks
offerings buyable but not priced. Revised §2, §4, §5, §6, §7.*
*v3 (2026-12-08) — delivery decisions locked: ELFE $3,000 private anchor, NO payment rail
(founder-delivered live over video, may be comped), "book a session with James" CTA, 100% credit to
Team LFE; Team LFE Zoom debrief included with in-person as a premium add-on. ELFE reframed from
automated checkout to concierge v1, with the paid path deferred to Stage 2. Revised header, §2–§7.*
*v4 (2026-12-08) — correction + build. Found the pre-existing public /pricing/ ladder the earlier
versions missed; the v2/v3 "no published prices" decision is reversed — pricing stays public. ELFE
corrected to $3,000 (from a live $7,500), 100% credit, reconciled site-wide; blanket "credits 50%"
softened to "credits toward the next". Shipped the concierge ELFE build (/elfs/, /teams/team-lfs/,
/book-elfe/, OfferCatalog). Corrected §1, §2, §4, §7.*
