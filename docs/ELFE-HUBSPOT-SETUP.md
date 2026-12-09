# ELFE meeting type — HubSpot setup

**2026-12-08 · for James**

A dedicated scheduling link for the founder-run ELFE session — long enough for the live simulation
+ debrief, separate from the 15-minute Calibration Call.

> **Status (2026-12-09): LIVE and wired.** The page exists and
> `BOOKING_URL_ELFE` now points to it, so `/book-elfe/` embeds the real ELFE scheduler.
> **ELFE link:** `https://meetings-na2.hubspot.com/jcarterbl/elfe-meeting`
> The steps below are kept as the build record / for editing the page later.

- **Portal:** 20276071 (region na2) · **Organizer:** James Carter
- **Calibration link (15-min):** `https://meetings-na2.hubspot.com/jcarter28`
- **Why this exists:** a live ELFE (the ~30-min simulation + your debrief) can't run in a 15-min slot,
  and it must read as *"James runs your ELFE,"* not a generic discovery call.

---

## 1. Open the Meetings tool
- Main menu → **Library → Meeting scheduling pages** (older accounts: **Sales → Meetings**), or go
  straight to `app.hubspot.com/meetings/20276071`. *(HubSpot relabels these occasionally; if the
  menu differs, search "meetings" in the top search bar.)*
- Click **Create scheduling page**.
- Choose **One-on-one** (you as the only host) — not Group or Round robin.

## 2. Name + URL
- **Internal name:** `ELFE Meeting` · **Event title:** `Executive Leadership Failure Experience`
- **Live link:** `https://meetings-na2.hubspot.com/jcarterbl/elfe-meeting`

## 2a. Event description (paste into the Description field)
Paste this **above** the auto-inserted "Need to make changes? / Reschedule / Cancel" block (leave
that in place):

```
You're booked for your Executive Leadership Failure Experience (ELFE) with James Carter.

This is a live, 60-minute session, run with you over video:

• You'll lead through a ~30-minute leadership failure simulation — real decisions, under real pressure.
• James debriefs you live: where you reached for comfort over truth, and why.
• You'll leave with a written report mapped to the five components of the Flag Model.

To get the most from it: join on a laptop or desktop (not your phone), camera on, somewhere you won't be interrupted for the full hour.

Questions before we start? Reply to this invite or email jcarter@belegendary.org.
```

It mirrors the `/book-elfe/` page so the invite and the page tell the same story.

## 3. Duration
- Set **60 minutes** — the booked session *is* the live simulation + debrief, so it has to hold both.
- Prefer to split? Make it 45 min and handle the written report async afterward. Don't go below ~45.

## 4. Video — required (it's "live over video")
- Set the meeting **location to a connected video tool** (connect **Zoom**, or Google Meet / Teams)
  so every booking auto-creates a video link. The whole ELFE promise is that James runs it live over
  video.

## 5. Availability
- **Hours:** your real ELFE windows — keep them deliberately limited (founder-delivered = scarce).
- **Buffer:** ~15 min before (prep) and ~30 min after (notes / the written report).
- **Minimum notice:** 1 business day. **Rolling range:** ~3–4 weeks out.

## 6. The booking form — trust-first, keep it short
- **Fields:** First name, Last name, Email, Company, Job title. Phone optional.
- **One context question** (custom): *"In a sentence — what's going on with your executive team
  right now?"*
- **Attribution (recommended):** add two hidden fields mapped to contact properties
  `ga_client_id` and `ga_session_id`. The `/book-elfe/` page already appends these to the scheduler
  URL, so with the fields present every ELFE booking is attributable in GA4. *(Create the two
  contact properties first if they don't exist — single-line text.)*
- **Note:** the Meetings scheduler handles its own submission, so the reCAPTCHA-vs-API-submit problem
  that broke the native forms does **not** apply here.

## 7. Confirmation + reminders
- Turn on the **confirmation email** + at least one **reminder** (24h before).
- Optional **pre-session email**, one line: *"A live ~30-minute simulation, then James debriefs you."*
  — sets the "experience" tone.
- Make sure **you get the internal booking notification**.

## 8. (Optional) Deal automation
- Want each ELFE booking tracked as pipeline? A simple workflow — *meeting booked on the ELFE page →
  create a Deal / set a lead-source property.* Skip for v1 if you'd rather keep it light.

## 9. Publish + hand off  ✅ done (2026-12-09)
- Page published; link is `https://meetings-na2.hubspot.com/jcarterbl/elfe-meeting`.
- `BOOKING_URL_ELFE` in `src/lib/site.ts` now points to it; `/book-elfe/` embeds it automatically
  (`?embed=true`) with the GA param pass-through.
- **Still to do on the HubSpot side:** confirm the **video location** is set (step 4) and the
  **`ga_client_id` / `ga_session_id` hidden form fields** exist (step 6) so bookings carry a video
  link and GA4 attribution.
