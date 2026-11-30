# Calendar, Morning Launchpad & "Now & Next" Guide

Connect your existing **Apple iCloud**, **Google Calendar**, and/or **School Term Calendar** once — on **both Standalone AND Home Assistant clocks** — and the clock turns your normal family calendar into calm, predictable daily guidance.

- Checked silently every **30 minutes** on Core 0 using a streaming HTTPS parser (`O(1)` memory, up to 6 timed events per calendar per day, `RRULE` weekly/fortnightly/yearly recurrences, `EXDATE` single-week cancellations, and password-masked URLs).
- Ideal for busy school mornings and neurodivergent / autistic children who benefit from visual **Morning Overview** and **"Now & Next"** transition boards.

> **Looking for other guides?**
> - [**Parent Guide (`PARENT_GUIDE.md`)**](PARENT_GUIDE.md) — First-time setup, everyday controls, 4-phase sleep trainer & iPhone OTA updates.
> - [**Detailed Configuration Reference (`CONFIGURATION.md`)**](CONFIGURATION.md) — Every setting, slider, `{token}`, YAML substitution, and Home Assistant template.

![Calendar & Multi-Age Walkthrough](media/video_12_calendar_morning.gif)

---

## 1. Morning Launchpad vs. "Now & Next" Event Countdown

The clock has **two complementary takeover boards** that look intentionally different at a glance:

| Board | Visual Theme | Purpose | When It Appears |
| :--- | :--- | :--- | :--- |
| **Morning Launchpad Takeover** | **Teal** (School Day) / **Warm Amber** (No-School Day) · Two 50/50 cards | Calm whole-morning overview: School countdown + Today's Plan + Whole-Day **Pack & Wear** weather prep + Holiday/Back-to-School badge | Every morning from **Launchpad Start Time** (default `07:00`) until **School Leave + Grace Window** (e.g. `08:30 + 30m = 09:00`), or until **Non-School Day End Time** (default `10:30 AM`) on weekends & school holidays |
| **"Now & Next" Event Countdown** | **Indigo / Violet** (Up Next) → **Soft Amber** (≤10m) → **Warm Coral** (Time to Leave) → **Calm Emerald** (Happening Now) · Wide hero card + two mini-cards | Single-event transition board with stopwatch/car/play icon, countdown bar, iPhone **Travel Time**, venue, compact **Later Today · Then** preview & **Weather Prep** | Automatically **30 min before** (configurable `5–90 min`) any timed event's leave/start time, and **30 min after start** (configurable `0–60 min`, stopping early if a shorter event's `DTEND` ends sooner) |

*Both boards strictly respect your child's circadian schedule — they **never** interrupt Deep Sleep (Red), Morning Quiet Play (Amber), or Evening Wind-Down (Amber).*

---

## 2. Morning Launchpad & School Travel Time

Under **Calendar Display Style**, kids profiles (`Little Explorer 3–6` and `Junior Space Kid 7–11`) default to **Morning Launchpad Takeover** (while `Teen & Study Desk 12+` defaults to **Subtle Ticker Only**). You can also switch at any time between:
1. **Morning Launchpad Takeover** *(Kids default)*
2. **Prominent Dock Card** *(World Map + ISS visible, bottom-right card shows today's plan & imminent countdowns)*
3. **Subtle Ticker Only** *(World Map + 3-day forecast visible, rotating headlines in top ticker)*

| School Day Morning Launchpad | Half Term No-School Launchpad |
| :---: | :---: |
| ![Morning Launchpad School Day](media/19_calendar_morning_launchpad.png) | ![Morning Launchpad No School Half Term](media/20_calendar_no_school_holiday.png) |

### Key Morning Launchpad Controls
- **Morning Launchpad Start Time** *(default `07:00`)* — When the board can first appear (always waits until Wake-Up if Sleep or Quiet Play is still active!).
- **Leave for School Time** *(default `08:30`)* — Your target leave time (or **school start / bell time** when **Enable School Travel Time** is turned ON).
- **Enable School Travel Time** *(default `OFF`)* + **School Travel Time** *(slider `5–60 min`, default `15 min`)*:
  - When **OFF**: Counts down directly to `Leave for School Time` (`"LEAVE FOR SCHOOL IN 22 MIN"` → `"TIME TO LEAVE FOR SCHOOL!"`).
  - When **ON** (for example, `Leave for School Time = 8:45 AM` and `School Travel Time = 15 min`):
    1. **Before `8:30 AM`**: Counts down to leaving (`"LEAVE IN 22 MIN · SCHOOL 8:45 AM"`), shifting from Teal to Soft Amber in the final 10 minutes.
    2. **Travel window (`8:30–8:44 AM`)**: Switches to a full Warm Coral bar (`"LEAVE NOW · SCHOOL IN 11 MIN"`).
    3. **Late grace window (`8:45–9:15 AM`)**: Shows `"SCHOOL STARTED 5 MIN AGO!"` so late mornings stay clear.
- **Keep Launchpad After School Time** *(slider `0–60 min`, default `30 min`)* — Keeps Launchpad on past school time for busy mornings (e.g., `8:30 + 30m = 9:00 AM`).
- **Non-School Day Launchpad End Time** *(default `10:30 AM`)* — Keeps the calm No-School overview visible longer on relaxed weekends and school holidays, dynamically dropping expired morning events as the morning progresses.
- **Whole-Day "Pack & Wear for Today" Card** — Looks ahead across the full day rather than repeating current weather below it: warns *"Dry Now · Rain Later (75%)! → Pack Warm Raincoat & Umbrella"* or *"Cool AM → Warm PM (↑23°C) → Layers: Jumper Now, T-Shirt Later"*. *(Home Assistant users: see [Configuration Reference — Daily Weather Prep Template](CONFIGURATION.md#home-assistant-weather-prep-template) to enable afternoon rain alerts!)*

---

## 3. Autism-Friendly "Now & Next" Event Countdown Board

Whenever a timed calendar event approaches during daytime, Band 2 transitions into a calm, high-contrast **Now & Next** board (taking precedence over Morning Launchpad if they overlap, and returning cleanly afterwards):

| Event Countdown Takeover (15m iPhone Travel Time) | Event Takeover — Happening Now (Started 8m Ago) |
| :---: | :---: |
| ![Event Countdown Takeover](media/23_event_countdown_takeover.png) | ![Event Happening Now](media/24_event_happening_now.png) |

### How It Works
- **Calendar Source (`Event Countdown Takeover Source`)**: Choose **`Off`**, **`Family Only`** *(default)*, **`School Only`**, or **`Both Calendars`**.
- **Countdown Lead-In (`Event Countdown Before`)**: `5–90 min` slider *(default `30 min`)*. Counts down to **Leave Time** when travel time is present!
- **Post-Start Window (`Event Keep After Start`)**: `0–60 min` slider *(default `30 min`)*. Shows `"STARTED X MIN AGO"` alongside `"52 min left · Finishes at 5 PM"`, and automatically dismisses early if a shorter event's `DTEND` ends sooner.
- **Native iPhone / iCloud Travel Time (`Account for Calendar Travel Time`, default `ON`)**:
  - Reads Apple Calendar's native **`X-APPLE-TRAVEL-DURATION`** automatically from your iCloud `webcal://` feed (no tags needed!).
  - Google Calendar or school events can also use an optional `[travel:15m]` tag in the event title.
- **Back-to-Back Smart Priority**: If Event A is lingering in `"HAPPENING NOW"` while Event B enters its upcoming countdown window, **Event B automatically takes over** so you never miss the next transition.
- **Venue Cleaning**: Multi-line Apple `LOCATION` addresses (`Leisure Centre\nHigh St, Town`) are trimmed cleanly to `@ Leisure Centre`.
- **One-Tap Dismiss**: Press **Dismiss Active Event Board** in Home Assistant or Web Settings to hide *just the current event* (auto-resets for the next event).
- **Preview Before Going Live**: Pick **`Event Countdown Preview`** in **Occasion & Preview Mode** to introduce the layout calmly to your child ahead of time.

---

## 4. Family vs. School Calendar URLs

**Both calendars display events on the screen** and merge automatically (Family wins ties). The key difference is how **School Holidays / No-School Days** are detected:

| Capability | **Family Calendar URL** | **School Term & Holiday Calendar URL** |
| :--- | :---: | :---: |
| Displays normal timed & all-day events (*Swimming, Christmas Dinner Day, School Photos*) | **Yes** (priority) | **Yes** (merged automatically) |
| Triggers `NO SCHOOL`, Lie-In & Late Bedtime **from plain keywords** (*INSET, Half Term, Holiday, School Closed*) | **No** *(prevents adult work trips cancelling school)* | **Yes** (automatic — no tags needed) |
| Triggers `NO SCHOOL`, Lie-In & Late Bedtime **with `[holiday]` or `[no school]` tag** | **Yes** | **Yes** |
| Enables `SCHOOL DAY` badge on normal weekdays | Only during active holidays | **Yes** (every weekday) |
| Auto `"X SLEEPS TO HALF TERM!"` & `"X SLEEPS TO BACK TO SCHOOL"` countdowns | **Yes** (from `[holiday]` / `[no school]`, merged seamlessly with School INSET!) | **Yes** |

> **Tip if your school calendar only publishes INSET days (not council term holidays):** Paste your school's HTTPS `.ics` URL into **School Term & Holiday Calendar URL**, and add the ~6 school holiday blocks for the year to your **Family Calendar** with **`[holiday]`** in the title (e.g. `October Half Term [holiday]`). The clock merges both feeds' 64-day holiday bitmasks — so a Mon–Fri Half Term followed by a Monday `INSET` day counts straight through to Tuesday!

---

## 5. Calendar Priority Modes & Event Tags

### Calendar Priority Modes (`Calendar Priority Mode`)
- **`Smart Auto`** *(Recommended)*: Imminent timed events (within 90 min) take #1 priority; otherwise rotates calmly between Today's Routine, Priority `Countdown:` tags, Tomorrow's heads-up (from 3 PM), and automatic School Holiday countdowns.
- **`Today & Routine First`**: Always leads with today's events & school status; saves countdowns for quiet days.
- **`Countdowns First`**: Keeps upcoming holidays & trips front-and-center alongside imminent timed events.

### Optional Event Tags (Apple & Google Calendar)
| Tag in Event Title | Example | Effect (Tag Is Stripped Cleanly on Screen) |
| :--- | :--- | :--- |
| `Countdown:` or `[countdown]` | `Countdown: Cornwall Holiday` | High-priority sleep countdown up to **90 days ahead** (`"42 SLEEPS TO CORNWALL HOLIDAY!"`) |
| `[holiday]` or `[no school]` | `October Half Term [holiday]` | Marks non-school day on **either** calendar (triggers `NO SCHOOL`, Lie-In, Late Bedtime & Back-to-School countdown) |
| `[travel:Xm]` / `[travel:Xh]` | `Dentist [travel:20m]` | Manual travel duration for Google/School events (Apple iPhone Calendar's built-in Travel Time works without tags!) |
| `[quiet]` or `[hide]` | `Boiler Service [quiet]` | Prevents an adult/background timed event from triggering the full-screen Event Countdown Takeover |

---

## 6. Step-by-Step Calendar Setup

### Apple iPhone / iCloud Calendar
1. Open the **Calendar** app on your iPhone/iPad and tap **Calendars** at the bottom. *(Tip: create a dedicated "Kids" or child calendar so work meetings stay off the clock.)*
2. Tap the **`(i)`** button next to that calendar.
3. Toggle **Public Calendar** ON → tap **Share Link...** → **Copy**.
4. Paste it directly into **Family Calendar URL** (`webcal://...` is converted to HTTPS automatically!).

### Google Calendar
1. Open [calendar.google.com](https://calendar.google.com) in a browser.
2. Click the **3 dots** next to your family calendar → **Settings and sharing**.
3. Scroll to **Integrate calendar** and copy **Secret address in iCal format** (`https://calendar.google.com/.../basic.ics`).
4. Paste into **Family Calendar URL**.

### School Term Dates Calendar
1. Look on your school's website calendar page for **"Subscribe"**, **"iCal"**, or **"Export .ics"** (`https://...` or `webcal://...`).
2. Paste into **School Term & Holiday Calendar URL** *(must be HTTPS; plaintext `http://` is rejected for security — replace `http://` with `https://` if your school site supports HTTPS)*.

### Home Assistant vs. Standalone
- **Standalone Clock**: Open `http://world-clock-XXXXXX.local/` → **5. Family & School Calendar (.ics)** → paste URLs → tap **Sync Weather, ISS & Calendars Now** (check **Calendar Sync Status** in Diagnostics!).
- **Home Assistant Clock (Option A — Recommended)**: Open **Settings → Devices & Services → ESPHome → your clock**, paste URLs directly into **Family Calendar URL** / **School Term & Holiday Calendar URL** (password-masked), and press **Sync Calendars Now**. Check the diagnostic **`Calendar Sync Status`** sensor (`Fam:OK(12ev) | Sch:OK(25ev,HOL)`).
- **Home Assistant Clock (Option B — Native HA `calendar.*` Template Sensors)**: Include `packages/ha_calendar_sensors.yaml` and see the ready-to-copy YAML snippet in [`CONFIGURATION.md`](CONFIGURATION.md#home-assistant-calendar-template-sensors).
