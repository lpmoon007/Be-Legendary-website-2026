# The Leadership Failure Experience as a purchasable product

**Spec v1 · 2026-11-24 · James Carter / Be Legendary**

A product specification for turning the Leadership Failure Experience (LFE) from a
page that funnels to a free call into something a convinced CEO can actually **buy** —
this week, from their desk, without a sales conversation.

> Naming is settled: **Leadership Failure Experience** is the brand (LFE / ELFE / Team LFE);
> *leadership failure simulation* stays as the SEO/GEO search term. This spec is about the
> **offer and the transaction**, not the name.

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
- **No price** appears on ELFE or Team LFE. Neither is in the buyable sense a product.
- The `OfferCatalog` JSON-LD carries a price on exactly one thing: the Calibration Call, at **$0**.
  ELFE isn't in the catalog at all.
- There is **no payment rail** anywhere in the codebase — no Stripe, no HubSpot payment link, no checkout.

So the citation → click-through → **purchase** chain breaks at the last link. AI engines send a
warm CEO to a page that can only offer them a meeting. That's why the commercial-intent coverage
is 0% and the leads are 0: we never gave the internet a thing to point at that costs money and
can be bought.

**The fix is not more content. It is a purchasable foothold.** The LFE is it.

---

## 2. The product ladder: land → expand

One cheap, de-risked thing a CEO buys alone, that earns the right to the expensive thing.

| Tier | What it is | Who buys | Delivery | Price (recommended) | Role |
|---|---|---|---|---|---|
| **ELFE** | Solo ~30-min leadership failure simulation for the CEO + live debrief + written report | CEO, alone, no committee | Remote, from their desk | **$2,500–$3,500 flat** | **The foothold. The thing you buy.** |
| **Team LFE** | Live instrumented simulation, up to 8 execs + individual/team reports + FlagScore baseline + 30-day commitments | CEO buys for the team | Remote simulation, **in-person debrief** | **$25k–$35k fixed** | The core experience |
| **Interventions** | Single Discipline Sprint (90-day) or Performance Partnership (12-mo) | Earned by the read | Engagement | $75k–$500k+ | The expand |

The foothold is **ELFE**, and the single most important change in this spec is making ELFE a
real transaction. Everything else is a quality pass on products that already have good pages.

Why ELFE is the wedge:
- **A CEO can approve it alone.** $3k is signature authority, not procurement. No board, no budget cycle.
- **It's the lowest-risk way to feel the work** — on themselves, before risking the team's time. The page already argues this well; it just has nothing to buy at the end.
- **It converts trust into money.** The GEO citations create belief; ELFE is the first priced thing that belief can act on.
- **The written report is the upsell engine.** A CEO who just watched themselves choose comfort over truth, in a document they keep, is pre-sold on running it for the team. ELFE fee credits toward Team LFE closes the loop.

---

## 3. The "experience," by design — remote simulation, human debrief

This is the delivery model that makes the economics and the positioning work at the same time.

**The simulation runs remotely, on each person's own screen.** Cheap to deliver, nothing to travel
to, runs this week. That's the cost lever that lets ELFE be priced as a product instead of a bespoke
engagement.

**The debrief is where the "experience" actually lives** — live and human. For ELFE, a live video
debrief; for Team LFE, **in person**. This is the deliberate split:

- *Simulation* sounds like a game you play alone on a screen. Fine — that's literally the cheap part.
- *Experience* is the visceral, emotional, growth-shaped thing — and that's carried by a person
  sitting across from you (or on screen) walking you through the moment you flinched. You can't get
  that from a report. That's what justifies the price and the word.

**Explicitly not an offsite.** Decoupling from "offsite" removes the biggest friction (travel,
calendars, a room, a quarter's planning) and the biggest mis-frame (this is not a retreat activity).
The copy should say, in effect: *run it from your desk this week; we debrief you live.* Team LFE's
current page still says *"runs at your offsite or virtually"* — that line gets inverted: remote by
default, debrief in person.

---

## 4. What makes it purchasable — the transaction (the central change)

Today: `Request your ELFE` → `/book/` → free call. **Target: a real buy.**

1. **Pick a payment rail.** Two options:
   - **HubSpot Payments / payment link** — keeps the money in the same stack as the CRM
     (portal 20276071), so the purchase, the contact, and GA attribution all line up automatically.
     Recommended, because attribution is the thing we've been fighting.
   - **Stripe Checkout / payment link** — lower fees, more flexible, but the purchase→contact
     stitch has to be built.
   - *Recommendation: HubSpot payment link for v1.* Ship the transaction, optimize fees later.

2. **ELFE becomes buy-now.** Price on the page, a **"Buy ELFE — $X"** button → payment →
   automatic scheduling (post-purchase redirect to the HubSpot meeting link for the debrief) →
   simulation access + report. The "no sales call required" promise finally becomes true.

3. **Team LFE becomes orderable, not "contact us."** State a **fixed starting fee** and let the CEO
   either pay a deposit online or place a scoped order. Even just publishing the fixed number is a
   step-change from "book a call to find out."

4. **Schema catches up** (direct GEO win): add `priceSpecification` to the ELFE and Team LFE
   `Offer` nodes, and **add ELFE to the `OfferCatalog`** (it's missing today). Right now the only
   priced thing an AI engine can see from us is a $0 call. Publishing real, purchasable prices in
   structured data is how we start showing up on the commercial-intent prompts we're at 0% on —
   the engines can finally describe us as a provider with a buyable offering, not just a cited source.

5. **Attribution fires on purchase**: `generate_lead` + a `purchase` GA event, HubSpot deal
   auto-created, so for the first time a belegendary.org sale is measurable end to end.

---

## 5. Positioning

- **Promise (one line):** *Find out how you actually lead when it's hard — this week, from your desk. $X.*
- **Frame:** experience, not assessment; evidence, not opinion; a thing you do, not a call you take.
- **The hook that already works** (keep it): *you can't rebuild a discipline you can't see yourself
  losing* — and ELFE is the cheapest way to see it.
- **The ladder is the pitch:** feel it on yourself (ELFE) → see it in your team (Team LFE) → fix the
  fault line it exposes (intervention). Each step earns the next; the first step costs less than a
  flight.

---

## 6. Implementation backlog (what actually changes on the site)

Ordered. Items 1–2 are shippable now; 3–5 depend on James's decisions in §7.

1. **Fix the live bug.** ELFE page, "What actually happens" section, says **"About ninety minutes"** —
   copy-pasted from Team LFE and wrong; ELFE is ~30 min solo. Contradicts every other line on the page. *(No decision needed — this is just wrong.)*
2. **Make the "no sales call" promise honest.** Decide whether ELFE's primary CTA is buy-now
   (needs the rail) or stays a request; until the rail ships, soften the contradiction.
3. **ELFE → buy-now**: price on page, payment button, post-purchase scheduling, `priceSpecification`
   in the Service schema, add to `OfferCatalog`.
4. **Team LFE → fixed fee + orderable**; invert the copy to remote-default / in-person debrief;
   drop the "offsite" framing; add `priceSpecification`.
5. **Payment rail** wired (HubSpot payment link recommended) + purchase attribution events.

---

## 7. Decisions that are yours, James

I've put a recommendation on each — but these set the numbers and the plumbing, so they're your call,
not mine to assume:

- **ELFE price** — rec. $2,500–$3,500 flat.
- **Team LFE price** — rec. $25k–$35k fixed (published, not "contact us").
- **Payment rail** — rec. HubSpot payment link for v1 (attribution > fees).
- **ELFE→Team LFE credit** — currently 50%. Keep at 50%, or go to 100% to make the ladder
  frictionless? Rec. keep 50% for v1, test 100% as a promo.
- **Debrief delivery** — ELFE live video; Team LFE in person required, or in-person optional at a premium?
- **Team LFE buy model** — full fixed fee up front, or deposit-then-scope?

Once you call the price and the rail, items 3–5 above are a straight build — probably one session
to ship ELFE as a true buy-now product.

---

*Changelog: v1 (2026-11-24) — initial spec. Grounded in the live ELFE (`/elfs/`), Team LFE
(`/teams/team-lfs/`), and `OfferCatalog` schema as of the LFS→LFE rename (commit 8ed0a77).*
