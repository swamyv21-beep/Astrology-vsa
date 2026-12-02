# Architecture & Astronomical Engine — Astrology VSA (V8)

## 1. Zero-Dependency Single-File Design
`index.html` embeds all CSS tokens, responsive layouts, SVG iconography, Web Audio synthesis, and astronomical calculation logic directly inside a single HTML5 document so it never fails due to external CDN outages.

## 2. Positional Astronomy Engine
- **Solar & Lunar Ephemeris:** Computes Julian Ephemeris Day (`JDE`), Solar equation of center, and `ELP2000-82B` periodic lunar longitude perturbations.
- **Ayanamsa:** Uses the **ISRO Rashtriya Panchang Chitrapaksha (Lahiri)** precession model (`23.853056° + 1.396971° * T`).
- **Transition Root Solver:** Uses 22-iteration binary search across the day's UTC timeline to solve exact ending timestamps for Tithi (`12°` elongation steps), Nakshatra (`13°20'` sidereal Moon steps), Yoga, and Karana.
- **Coordinate Solar Times:** Computes NOAA/NASA local Sunrise, Sunset, Brahma Muhurtham (`Sunrise - 96m` to `Sunrise - 48m`), Abhijit Muhurtham, and weekday octants (Rahu Kalam, Yamagandam, Gulikai).

## 3. V8 `localStorage` Schema
- `tp_v8_prefs`: `{ lang: "both"|"te"|"en", theme: "dawn"|"night", speechRate: number }`
- `tp_v8_location`: `{ id, name, te, lat, lon, tz, desha, deshaEn, source }`
- `tp_v8_profile`: `{ gotram, name, familyScope, janmaNakshatra, customIntention }`
- `tp_v8_progress`: `{ completedDays: number[], selectedDay: number }`
- `tp_v8_mantra`: `{ count, target, streak, lastCompletedDate }`
- `tp_v8_puja`: `{ completedByDate: Record<string, number[]> }`
- `tp_v8_bm_alarm`: `{ enabled, offsetMin, customTime, lastTriggeredDate, snoozeUntil }`
