# Detailed Configuration Reference

Complete reference for every **Web UI / Home Assistant setting**, **ESPHome YAML substitution**, **modular package**, and **Home Assistant template sensor** in the ESP32-S3 World & Space Clock.

> **Looking for plain-English walkthroughs?**
> - [**Parent Guide (`PARENT_GUIDE.md`)**](PARENT_GUIDE.md) — Everyday setup, sleep trainer & wireless updates.
> - [**Calendar & Launchpad Guide (`CALENDAR_GUIDE.md`)**](CALENDAR_GUIDE.md) — iCloud/Google/School `.ics` feeds, Morning Launchpad, School Travel Time & Now/Next Event Countdown.

---

## 1. Runtime Settings Reference (Web UI & Home Assistant)

All Standalone Web UI settings save automatically to flash (debounced every 5s) and persist across reboots and OTA updates. Home Assistant Kids clocks expose the calendar, schedule-offset, focus, and override controls as native ESPHome entities (via `packages/ha_kids_calendar.yaml`).

### Group 1 — Quick Controls & Overrides
| Control | Type / Range | Default | Notes |
| :--- | :--- | :--- | :--- |
| **Occasion & Preview Mode** | Select (18 modes) | `Auto` | Preview any holiday, sleep phase, `Morning Launchpad Preview`, `No-School Holiday Preview`, `Event Countdown Preview`, or `Focus Study Timer Preview`. Auto-reverts to `Auto` after 10 min. |
| **Age & Visual Profile** | `Little Explorer (3-6)` / `Junior Space Kid (7-11)` / `Teen & Study Desk (12+)` | `Junior Space Kid (7-11)` | Kids profiles enable 12h clock, holidays, sleep trainer & `Morning Launchpad Takeover`. Teen profile switches to 24h clock, `Subtle Ticker Only`, disables kiddie holidays/sleep cards, and highlights Focus Pomodoro. |
| **Screen Backlight** | Light (`5–100%`) | Auto (circadian) | Temporary manual brightness override until the next phase transition. |
| **Message of the Day** | Text (max 44 chars) | *(empty)* | Takes top priority in ticker & Launchpad slot 1; auto-clears at midnight. |
| **Tooth Fairy Tonight!** | Switch | `OFF` | Transforms Evening Wind-Down into twinkling tooth card + golden fairy dust; auto-clears at 12:00 PM next day. |
| **Nap Timer Duration** | Slider (`15–180 min`, step `15`) | `60 min` | Duration used by `Start Nap Mode Now`. |
| **Start Nap Mode Now** | Button | — | Enters dim Red Nap Mode with 5 fading countdown stars; returns to normal automatically. |
| **Trigger Wind-Down Now** | Button | — | Starts Amber Wind-Down early for the rest of tonight without editing your schedule. |
| **Cancel Nap or Wind-Down Override** | Button | — | Immediately clears an active Nap or manual Wind-Down override. |
| **Start 25m Focus Study / 5m Break / Stop** | Buttons | — | Live `MM:SS` Pomodoro countdown + 5 glowing progress stars in Band 3 dock. |
| **Shop & Fayre Demo Mode** | Switch | `OFF` | Cycles all visual modes every 10s for demos (always resets `OFF` on reboot). |
| **Sync Weather, ISS & Calendars Now** | Button | — | Triggers an immediate Core 0 background refresh (`Sync Calendars Now` in HA). |

### Group 2 — Child Profile, Location & Units *(Standalone Web UI; YAML substitutions in HA)*
| Control | Type / Range | Default | Notes |
| :--- | :--- | :--- | :--- |
| **Child Name** | Text | `LEO` | Used in greetings, birthdays & `{name}` wording token. |
| **Child Birth Date** | Date | `2019-06-15` | Drives birthday mode, age calculation & 14-day birthday countdown. |
| **Location Pill Label** | Text (max 12 chars) | `LONDON UK` | Shown beside the date in Band 1 (HA clocks can also pull from `zone.home`). |
| **Home Latitude / Longitude** | Number (`-53..75.5`, `-180..180`) | `51.5074`, `-0.1278` | Places home pin on the map and fetches local Open-Meteo weather (HA pulls from `zone.home`). |
| **Timezone** | Select (12 global zones) | `UK (London GMT/BST)` | Runtime POSIX timezone with automatic DST rules (Standalone). |
| **24-Hour Clock / Fahrenheit (°F) / Miles** | Switches | `OFF` | Instant unit & clock-format toggles. |

### Group 3 — 4-Phase Sleep Schedule & Brightness
| Control | Type / Range | Default | Notes |
| :--- | :--- | :--- | :--- |
| **Enable Wind-Down / Deep Sleep / Quiet Play** | Switches | `ON` | Each circadian phase can be enabled or disabled independently. |
| **1. Wind-Down / 2. Bedtime / 3. Quiet Play / 4. Wake-Up** | Time (`HH:MM`) | `19:00` / `19:30` / `05:00` / `06:30` | Standalone UI times; configured via YAML substitutions in HA. |
| **Show 5 Sleep Countdown Stars** | Switch | `ON` | 5 gentle fading stars during Wind-Down, Deep Sleep & Naps. |
| **Enable Weekend Lie-In** | Switch | `OFF` | Shifts Quiet Play & Wake-Up later on Sat/Sun mornings. |
| **Include School Holidays in Lie-In** | Switch | `ON` | Extends morning Lie-In & evening Late Bedtime to calendar-detected school holidays / INSET days. |
| **Weekend & Holiday Lie-In Offset** | Slider (`0–90 min`, step `5`) | `60 min` | Morning shift applied whenever **TODAY** is a non-school day. |
| **Enable Non-School Night Late Bedtime** | Switch | `OFF` | Shifts Wind-Down & Bedtime later whenever **TOMORROW** is a non-school day (Fri/Sat/pre-holiday; Sunday night reverts early!). |
| **Non-School Night Late Bedtime Offset** | Slider (`0–90 min`, step `5`) | `30 min` | Evening shift applied on non-school nights. |
| **Day / Wind-Down / Quiet / Sleep Brightness** | Sliders (`5–100%`) | `85%` / `40%` / `20%` / `8%` | Smooth 1.5s automatic transitions at each phase change. |

### Group 4 — Custom Screen Wording (`{tokens}`)
All custom messages expand dynamic placeholders automatically whenever schedule times or lie-in offsets change:
- `{name}` → Child's uppercase name (e.g. `LEO`)
- `{winddown}` → Effective wind-down time (e.g. `7 PM`)
- `{bedtime}` → Effective bedtime (reflects Late Bedtime & Special Nights!)
- `{quiet}` → Effective quiet-play time (reflects Weekend/Holiday Lie-In!)
- `{wakeup}` → Effective morning wake-up time

### Group 5 — Family & School Calendars, Launchpad & Event Countdown
| Control | Type / Range | Default | Notes |
| :--- | :--- | :--- | :--- |
| **Family Calendar URL** | Password text (max 250) | *(empty)* | Apple iCloud (`webcal://...`) or Google HTTPS `.ics` URL (masked in UI). |
| **School Term & Holiday Calendar URL** | Password text (max 250) | *(empty)* | School HTTPS `.ics` / `webcal://` feed; auto-detects holidays & INSET days. |
| **Calendar Priority Mode** | `Smart Auto` / `Today & Routine First` / `Countdowns First` | `Smart Auto` | Resolves multiple concurrent events & countdowns. |
| **Calendar Display Style** | `Subtle Ticker Only` / `Prominent Dock Card` / `Morning Launchpad Takeover` | `Morning Launchpad Takeover` | Kids default is Launchpad; Teen default is Subtle Ticker. |
| **Morning Launchpad Start Time** | Time | `07:00:00` | Earliest time Launchpad can show (waits for Wake-Up if Sleep/Quiet Play is active). |
| **Leave for School Time** | Time | `08:30:00` | Target leave time — or school start/bell time when School Travel Time is ON. |
| **Enable School Travel Time** | Switch | `OFF` | Splits school countdown into Leave countdown → Coral travel window → Post-bell grace. |
| **School Travel Time** | Slider (`5–60 min`, step `5`) | `15 min` | Travel duration subtracted from `Leave for School Time` when enabled. |
| **Keep Launchpad After School Time** | Slider (`0–60 min`, step `5`) | `30 min` | Post-school grace window (e.g. `8:30 + 30m = 9:00 AM`). |
| **Non-School Day Launchpad End Time** | Time | `10:30:00` | Extended morning window on weekends & school holidays. |
| **Event Countdown Takeover Source** | `Off` / `Family Only` / `School Only` / `Both Calendars` | `Family Only` | Which calendar(s) trigger the Indigo/Violet Now & Next Event Countdown board. |
| **Event Countdown Before** | Slider (`5–90 min`, step `5`) | `30 min` | Lead-in window before an event's leave/start time. |
| **Event Keep After Start** | Slider (`0–60 min`, step `5`) | `30 min` | Post-start `"STARTED X MIN AGO"` window (capped early by `DTEND` on short events). |
| **Account for Calendar Travel Time** | Switch | `ON` | Reads iPhone `X-APPLE-TRAVEL-DURATION` and manual `[travel:Xm]` tags. |
| **Dismiss Active Event Board** | Button | — | Hides just the currently active event takeover until the next event. |
| **Custom Countdown Name & Date** | Text (22) + Date | *(empty)* / `2027-08-01` | Built-in sleep countdown without needing a calendar entry. |

### Group 6 — Occasions, Visuals & Diagnostics
- **Night-Side City Lights**, **Live ISS Space Station Tracker**, **Seasonal Holidays**, **Keep Santa Flying During Xmas Eve Wind-Down**, **Special Nights Bedtime Delay** (`0–120 min` on Xmas Eve, NYE & Bonfire Night).
- **Diagnostics**: `Calendar Sync Status` (`Fam:OK(12ev) | Sch:OK(25ev,HOL)` — never logs URLs/tokens!), `Firmware Version`, `IP Address`, `Wi-Fi Signal`, `Uptime`, and `Restart Clock`.

---

## 2. Modular Packages & ESPHome YAML Architecture

Every device YAML composes a clean subset of packages from [`packages/`](../packages/):

| Package | Required By | Purpose |
| :--- | :--- | :--- |
| `packages/hardware_jc8048w550n.yaml` | All real ESP32-S3 clocks | Guition 5" 800×480 RGB LCD, 19.5kHz PWM backlight, 8MB Octal PSRAM, 16MB Flash, Safe Mode |
| `packages/fonts.yaml` | All clocks | Fira Code v6.2.0 (ASCII + Latin-1 accents) + Material Design Icons v7.4.47 |
| `packages/ui_shell.yaml` | All clocks | Band 1 header, Band 2 map (`buffer_size: 50%` in PSRAM), Morning Launchpad & Event Countdown overlays, top-layer boot/OTA splash |
| `packages/dock_weather.yaml` | Standalone & HA Kids clocks | Band 3 live weather + 3-day forecast / 4-phase sleep / holiday / focus dock |
| `packages/dock_energy_ha.yaml` | Adult Office Energy clocks | Band 3 4-tile Home Assistant Solar / Load / Battery / Grid & Tariff strip |
| `packages/ha_weather_sensors.yaml` | HA Kids clocks | Binds HA weather, high/low & 3-day forecast (`TODAY,<cond>,<precip_pct>|...`) |
| `packages/clock_core.yaml` | All clocks | Shared globals, lock-free atomic OTA UI, map renderer, 10fps sprite engine, Launchpad & Event Takeover UI scripts |
| `packages/backend_standalone.yaml` | Standalone clocks | Core 0 HTTPS NetWorker (Open-Meteo + ISS + `.ics`), Google NTP, Captive Portal, Web UI v3 with `esp_random()` password |
| `packages/backend_homeassistant.yaml` | All HA clocks | Lean encrypted HA API, password-protected ESPHome OTA, HA time/ISS & 4-phase schedule |
| `packages/ha_kids_calendar.yaml` | HA Kids clocks only | Core 0 `.ics` NetWorker + all Kids/Teen/Launchpad/Event Takeover HA entities *(omitted on Office Energy clocks!)* |
| `packages/ha_calendar_sensors.yaml` | Optional (HA) | Alternative native HA `calendar.*` template sensor bindings |

### Deploying Directly from GitHub (ESPHome Device Builder)
Start from [`examples/leo-clock-ha.yaml`](../examples/leo-clock-ha.yaml) or [`examples/office-clock-energy-ha.yaml`](../examples/office-clock-energy-ha.yaml) and point `external_components:` and `packages:` straight at GitHub:

```yaml
external_components:
  - source:
      type: git
      url: https://github.com/iamacarpet/esp32-world-clock
      ref: master
      path: components
    components: [world_clock]
    refresh: 1d

packages:
  world_clock:
    url: https://github.com/iamacarpet/esp32-world-clock
    ref: master
    refresh: 1d
    files:
      - packages/hardware_jc8048w550n.yaml
      - packages/fonts.yaml
      - packages/ui_shell.yaml
      - packages/dock_weather.yaml          # Or packages/dock_energy_ha.yaml for Office Desk
      - packages/ha_weather_sensors.yaml    # Pair with dock_weather.yaml on HA clocks
      - packages/clock_core.yaml
      - packages/backend_homeassistant.yaml # Or packages/backend_standalone.yaml
      - packages/ha_kids_calendar.yaml      # Kids/Teen HA clocks only
```

*(Ensure your ESPHome `secrets.yaml` defines `wifi_ssid`, `wifi_password`, `ap_password`, `ota_password`, and `api_key` or `web_auth_user`/`web_auth_pass` — see [`secrets.yaml.example`](../secrets.yaml.example).)*

---

## 3. Home Assistant Helper Templates

### Home Assistant Weather Prep Template
To unlock whole-day rain/snow alerts (`"Dry Now · Rain Later (80%)!"`) on Home Assistant clocks alongside your 3-day forecast, prepend `TODAY,<condition>,<precip_probability>|` to your `wx_3day_entity` template sensor (`sensor.clock_3day_forecast`):

```yaml
template:
  - trigger:
      - platform: time_pattern
        minutes: "/30"
      - platform: homeassistant
        event: start
    action:
      - action: weather.get_forecasts
        target:
          entity_id: weather.forecast_home
        data:
          type: daily
        response_variable: daily
    sensor:
      - name: "Clock 3-Day Forecast"
        state: >-
          {% set f = daily['weather.forecast_home'].forecast %}
          {% set t0 = f[0] %}
          {% set today_seg = 'TODAY,' ~ t0.condition ~ ',' ~ (t0.precipitation_probability | default(0) | int) %}
          {% set ns = namespace(parts=[today_seg]) %}
          {% for d in f[1:4] %}
            {% set day = as_datetime(d.datetime).strftime('%a') | upper %}
            {% set ns.parts = ns.parts + [day ~ ',' ~ d.condition ~ ',' ~ (d.temperature | round(0) | int) ~ ',' ~ (d.templow | round(0) | int)] %}
          {% endfor %}
          {{ ns.parts | join('|') }}
      - name: "Weather Forecast High"
        unit_of_measurement: "°C"
        state: "{{ daily['weather.forecast_home'].forecast[0].temperature | round(1) }}"
      - name: "Weather Forecast Low"
        unit_of_measurement: "°C"
        state: "{{ daily['weather.forecast_home'].forecast[0].templow | round(1) }}"
```

### Home Assistant Calendar Template Sensors
*(Only needed if you use `packages/ha_calendar_sensors.yaml` instead of pasting `.ics` URLs directly into `ha_kids_calendar.yaml`.)*

```yaml
template:
  - trigger:
      - platform: time_pattern
        minutes: "/15"
      - platform: homeassistant
        event: start
    action:
      - action: calendar.get_events
        target:
          entity_id:
            - calendar.family
            - calendar.school
        data:
          duration:
            hours: 48
        response_variable: cal
    sensor:
      - name: "Clock Calendar Today"
        state: >-
          {% set today = now().strftime('%Y-%m-%d') %}
          {% set evs = cal['calendar.family'].events | selectattr('start', 'search', '^' ~ today) | list %}
          {{ evs[0].summary if evs else 'none' }}
      - name: "Clock Calendar Tomorrow"
        state: >-
          {% set tmrw = (now() + timedelta(days=1)).strftime('%Y-%m-%d') %}
          {% set evs = cal['calendar.family'].events | selectattr('start', 'search', '^' ~ tmrw) | list %}
          {{ evs[0].summary if evs else 'none' }}
      - name: "Clock School Note"
        state: >-
          {% set today = now().strftime('%Y-%m-%d') %}
          {% set evs = cal['calendar.school'].events | selectattr('start', 'search', '^' ~ today) | list %}
          {{ evs[0].summary if evs else 'none' }}
    binary_sensor:
      - name: "Clock School Holiday"
        state: >-
          {% set today = now().strftime('%Y-%m-%d') %}
          {% set evs = cal['calendar.school'].events | selectattr('start', 'search', '^' ~ today) | map(attribute='summary') | join(' ') | lower %}
          {{ 'holiday' in evs or 'half term' in evs or 'inset' in evs or 'closed' in evs or 'no school' in evs }}
```
