# Parent Guide — Everyday Setup & Use

A quick, plain-English guide to setting up and using your World & Space Clock — **no apps, no accounts, and no technical tools required**.

> **Dedicated Guides:**
> - [**Calendar, Launchpad & "Now & Next" Guide (`CALENDAR_GUIDE.md`)**](CALENDAR_GUIDE.md) — Connecting Apple iCloud, Google & School calendars, Morning Launchpad, School Travel Time & the Event Countdown board.
> - [**Detailed Configuration Reference (`CONFIGURATION.md`)**](CONFIGURATION.md) — Every setting, slider, `{token}`, YAML substitution & Home Assistant template.
> - [**Printable 1-Page Quick-Start Card (`QUICK_START_CARD.md`)**](QUICK_START_CARD.md) — Ready to print for a gift box.

---

## 1. Opening Your Clock's Settings

Every clock prints its own unique web address, QR code, and login password right on its boot screen:
1. Plug in the USB-C cable (or unplug and replug it to view the boot screen again).
2. On first setup, scan the **Wi-Fi QR Code** with your phone camera (or join hotspot `world-clock-XXXXXX`, password `ClockSetup123`) to connect the clock to your home Wi-Fi.
3. Once connected, scan the **Settings QR Code** (or visit `http://world-clock-XXXXXX.local/`) and sign in with:
   - **Username**: `parent`
   - **Password**: the **unique 8-character random password** shown on your clock's boot screen *(generated securely on first boot and preserved across updates!)*.

> **Multiple clocks in one home?** Each clock gets its own `world-clock-XXXXXX.local` address and unique random password so sibling clocks never clash.
>
> **Sleep-Safe Red Boot Screen:** Even during a 2 AM power blink, the boot screen uses dim **night-vision red-on-black** (zero blue/white light) and drops straight back into dim Red Sleep Mode.

---

## 2. Everyday Quick Controls

- **Age & Visual Profile (Ages 3–16+)**: One-tap preset tailored to your child's age:
  - **Little Explorer (3–6)**: 12-hour clock, full 4-phase sleep trainer, 5 countdown stars, **Morning Launchpad Takeover**, and all seasonal holidays.
  - **Junior Space Kid (7–11)**: 12-hour clock, live World Map & ISS tracker, **Morning Launchpad Takeover**, holidays & sleep trainer.
  - **Teen & Study Desk (12+)**: Clean 24-hour desk clock, subtle ticker, World Map, ISS & **Focus Pomodoro Study Timer** (automatically hides kiddie holidays & sleep cards!):
    ![Teen & Study Desk Focus Pomodoro](media/22_teen_focus_pomodoro.png)
- **Message of the Day**: Type a quick one-off reminder (`"PE kit today!"` or `"Grandma picking up!"`) — displays at the top of the screen and auto-clears at midnight.
- **Tooth Fairy Tonight!**: One-tap toggle when a tooth falls out! Turns Evening Wind-Down into a twinkling tooth card (`"SHHH... TOOTH FAIRY TONIGHT!"`) with floating golden fairy dust, then automatically resets at noon the next day.
- **Nap Timer & Early Wind-Down**: Put the clock straight into soft Red Nap Mode (15–180 min) with fading stars, or trigger Amber Wind-Down early on tired evenings — without changing your regular schedule.
- **Focus Pomodoro Study Timer**: Start a **25m Focus Study** or **5m Break** countdown with 5 glowing teal stars for homework or revision.
- **Occasion & Preview Mode**: Preview any holiday, sleep phase, **Morning Launchpad**, or **Event Countdown** board calmly in advance (automatically reverts to `Auto` after 10 minutes).

---

## 3. 4-Phase Circadian Sleep Trainer

Every phase can be turned **ON or OFF** independently, with its own time and brightness slider:
1. **Evening Wind-Down (Amber)** — *"Get ready for bed!"* (sunset + crescent icon; optionally keeps Santa flying on Christmas Eve!)
2. **Deep Sleep (Red)** — Night-vision dim red with tonight's **real lunar phase** moon
3. **Morning Quiet Play (Amber)** — Rising-sun icon (*"OK to play quietly in your room"*)
4. **Morning Wake-Up (Daytime)** — Full bright World Map, Weather, ISS Tracker & Calendar Launchpad

### Smart Sleep Helpers
- **5 Sleep Countdown Stars**: Gently fade out one by one during Wind-Down, Sleep, and Naps so younger children can see how long is left without reading digital numbers.
- **Weekend & School-Holiday Lie-In (Morning)**: Automatically shifts Quiet Play and Wake-Up later (+5 to +90 min) whenever **TODAY** is Saturday, Sunday, or a school holiday / INSET day.
- **Symmetric Non-School Night Late Bedtime (Evening)**: Automatically shifts Wind-Down and Bedtime later whenever **TOMORROW** is a non-school day (Friday, Saturday, or the night before Half Term / INSET) — while **Sunday nights automatically return to the early school-night bedtime**!

---

## 4. Calendars, Launchpad & "Now & Next" Event Countdown

Link your **Apple iCloud**, **Google**, and/or **School Term** calendars once and the clock handles school days, holidays, INSET days, whole-day **Pack & Wear** weather tips, **School Travel Time**, and automatic **Now & Next** event countdowns (with native iPhone Travel Time!).

👉 **See the full step-by-step walkthrough in [`docs/CALENDAR_GUIDE.md`](CALENDAR_GUIDE.md).**

---

## 5. Wireless Firmware Updates (No Computer Needed!)

1. Download the latest **`world-clock-standalone-vX.Y.Z-ota.bin`** from the GitHub Releases page onto your phone or laptop.
2. Open your clock's Web Settings (`http://world-clock-XXXXXX.local/`).
3. Scroll to **OTA Update**, tap **Choose File**, select the `-ota.bin` file, and tap **Update**.
4. Keep power connected for ~30 seconds — your Wi-Fi, child's profile, calendars, and sleep schedule are all preserved automatically!
