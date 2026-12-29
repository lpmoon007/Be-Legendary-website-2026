# Diagnosis: Bing AI citation decline (belegendary.org)

Date: 2026-12-29. Source data: Bing Webmaster AIPerformanceOverviewStats +
AIPageStatsReport, snapshots 12/9, 12/17, 12/28 (daily series runs 9/17 → 12/26).
Worked from the raw uploaded CSVs, not memory.

## The shape of the decline (confirmed)

Daily Bing AI citations, weekly averages:

| Week of | Citations/day | Cited pages/day |
|---|---|---|
| 09/28 – 11/01 (plateau) | ~65–86 | 9–12 |
| 11/02 | 41 | 4.9 |
| 11/09 | 19 | 2.9 |
| 11/16 | 5.6 | 1.3 |
| 11/23 – 12/26 (floor) | ~5–21 | 1–2.7 |

It is a **two-week cliff (week of Nov 2 → Nov 16)**, not a gradual fade, settling
to a floor around 10% of the October peak. The tell is "cited pages/day": it fell
from ~10 distinct pages to ~1–2. The site went from being cited broadly to being
cited on a handful of pages.

## Cause 1 (confirmed, site-side, permanent, and intentional)

The **Oct 17 retreat migration** (commit 93a8d29, "Migrate retreats off
belegendary.org to legendary-retreats.com") deleted ~39 pages from the domain.
Several were top Bing-cited pages:

- `/leadership-offsite-agenda/` — 410 citations in the trailing window (the #3 page)
- `/how-to-plan-an-executive-offsite/` — 241
- `/leadership-team-offsite-facilitator/` — 38, `/how-to-plan-a-leadership-retreat/` — 12
- the retreat / executive-immersion / sailing / corporate-retreat cluster

These now 301 to legendary-retreats.com (verified in public/.htaccess — a clean
redirect, not a 404). Timing fits: migrated Oct 17, cliff begins ~Nov 2, i.e. a
~2–2.5 week Bing re-crawl/index-refresh lag. As Bing re-crawled and found the pages
301'd off-domain, it dropped them from belegendary.org's citable set.

Note on the reports: they are a **rolling trailing window**, not all-time
(meeting-agenda shows 1123 on 12/9 but 600 on 12/28). So the deleted pages still
show residual counts (offsite-agenda 181, plan-an-offsite 146 on 12/28) only
because the window still includes their pre-Oct-17 live days. Those residuals will
keep decaying toward zero over the next few weeks. This slice of the decline is
permanent and expected — it is the direct result of a deliberate content move, not
a bug.

Magnitude: the deleted offsite/retreat pages were roughly 15–25% of cited volume,
so the migration explains a real step-down but **not** the full ~90% drop.

## Cause 2 (the larger residual — external, Bing-side)

The *surviving* pages (meeting-agenda #1, state-of-execution #2, disagree-and-commit,
coaching-questions) also fell off: the daily floor is ~1–2 cited pages, so even the
pages that are still live and still rank #1–2 in the window are now rarely cited
day to day. That broad, uniform fade across healthy pages is the signature of a
**Bing / Copilot-side change in citation surfacing or volume**, not a site problem.

This is inference, not proof from the files. But it is well supported by the
site-health check: nothing on belegendary.org is suppressing it.

## Site-health check (current — all clean)

- robots.txt: `User-agent: * Allow: /` plus explicit allows for named AI crawlers;
  bingbot is not blocked.
- llms.txt present; sitemap points to www.belegendary.org/sitemap.xml.
- Surviving key pages: present in sitemap, no `noindex`, static HTML (no JS-render
  dependency). meeting-agenda / state-of-execution still the top-cited pages.
- The commits that landed Nov 10–12 (preload headline font; native contact form)
  came *after* the cliff had already started, so they are not the trigger.

Conclusion: the live site is fully crawlable and citable. There is no on-site bug
to fix for the surviving pages.

## What to do

1. **Do not "fix" the site for this.** Nothing is broken. The migrated-page losses
   are the correct result of moving that content; the rest is external.
2. **Verify the citations transferred.** Check legendary-retreats.com's own Bing AI
   stats. If offsite-agenda / plan-an-offsite citations reappear there, the volume
   moved with the content (expected) rather than being lost — that confirms Cause 1.
3. **Expect partial self-recovery.** Bing/Copilot citation volumes swing; the floor
   may lift on its own over January. If surviving-page citations have not recovered
   by end of January, revisit.
4. **The durable lever is unchanged:** authority/links and the on-page strength of
   the surviving pages (the Dec broadening + internal-linking pass both help here).
   Do not chase the Bing number directly.
