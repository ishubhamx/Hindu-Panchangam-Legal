<div align="center">

# Panchangam JS & Hindu Calendar

**Offline-first Hindu Calendar & Vedic Astrology library (`@ishubhamx/panchangam-js`) for JavaScript, TypeScript, Node.js, Browsers & React Native.**

Compute **Panchang 2026 / 2027**, **Muhurat**, **Festivals**, **Janam Kundli (birth chart calculator)**, **Vimshottari Dasha**, and **Kundli Milan (horoscope matching)** offline — validated against Swiss Ephemeris and Drik Panchang.

[![npm version](https://img.shields.io/npm/v/@ishubhamx/panchangam-js?color=cb3837&logo=npm)](https://www.npmjs.com/package/@ishubhamx/panchangam-js)
[![npm downloads](https://img.shields.io/npm/dm/@ishubhamx/panchangam-js?color=blue)](https://www.npmjs.com/package/@ishubhamx/panchangam-js)
[![License: MIT](https://img.shields.io/badge/Core%20Library-MIT-yellow.svg)](https://www.npmjs.com/package/@ishubhamx/panchangam-js)
[![Google Play](https://img.shields.io/badge/Google%20Play-Hindu%20Calendar%202027-34A853?logo=googleplay&logoColor=white)](https://play.google.com/store/apps/details?id=com.ishubhamx.hinducalendar)

[npm Package](https://www.npmjs.com/package/@ishubhamx/panchangam-js) · [Android App](https://play.google.com/store/apps/details?id=com.ishubhamx.hinducalendar) · [Live Web Demo](https://hindu-panchang-c1a81.web.app) · [Privacy Policy](./privacy-policy.md) · [Terms of Service](./terms-of-service.md) · [Third-Party Licenses](./licenses.md)

</div>

---

## 📱 Mobile Experience

**[Hindu Calendar 2027 - Panchang](https://play.google.com/store/apps/details?id=com.ishubhamx.hinducalendar)** brings offline Panchang, festivals, Muhurat finder, Janam Kundli, and Kundli Milan to Android in **English and Hindi**.

<p align="center">
  <img src="https://play-lh.googleusercontent.com/pF1njXjSLpTY0B_7f7Wt1phbprWJintqV9nEBbvSZkrZGVqRc_P8WRhfSocaG5HroEsmA8rGYShpgPLka7RE=w1052-h592-rw" width="23%" alt="Daily Panchang" />
  <img src="https://play-lh.googleusercontent.com/wmxkZxDAvVg1WYAE4FSInVqlKUFdA56EYcVi68tmkPQ-M6AYJEqhZNZAlpMGlt3YnjzIvshFHcIUB8IyG-6Tkw=w1052-h592-rw" width="23%" alt="Shubh Muhurat" />
  <img src="https://play-lh.googleusercontent.com/8zGxFT_ju6EgEfoizZD89bAi1fWWiXaLNUFibyr6xLNXeeXYwrFliXjlPusNZWxLk_1Py6BGIGNr2Orj7uo5JQ=w1052-h592-rw" width="23%" alt="Janam Kundli" />
  <img src="https://play-lh.googleusercontent.com/12xXMhknrUGp3C83I14u_l-vfwB09Z_YdRYMOXoUyI17zO_50OpPL9i1hiQyFvBpqaIlp20kLoLMtfllIOjvig=w1052-h592-rw" width="23%" alt="Kundli Milan" />
</p>

<p align="center">
  <em>Daily Panchang · Shubh Muhurat · Janam Kundli · Kundli Milan</em>
</p>

---

## 📦 Products & Architecture

This repository hosts the public-facing documentation, store assets, and legal policies for the **Hindu Panchangam** ecosystem:

| Product | Description | Availability | License |
|---|---|---|---|
| [`@ishubhamx/panchangam-js`](https://www.npmjs.com/package/@ishubhamx/panchangam-js) | Core TypeScript/JavaScript engine (Node.js, Browsers, React Native) | Free on npm | MIT |
| **Jyotish** | English & Hindi natural-language readings for charts, forecasts & matches | Optional paid add-on | Commercial |
| **Panchangam C++** | High-performance native C/C++ engine & mobile bridges (JNI / FFI) | Optional native library | Commercial |
| **[Hindu Calendar 2027](https://play.google.com/store/apps/details?id=com.ishubhamx.hinducalendar)** | Offline-first Android application (`com.ishubhamx.hinducalendar`) | Google Play | App Terms |
| **[Web Demo](https://hindu-panchang-c1a81.web.app)** | Interactive React web application | Live online | — |

> For commercial licensing inquiries (**Jyotish**, **Panchangam C++**, or both), [contact the maintainer](https://github.com/ishubhamx).

### Dual Engine Architecture

- **TypeScript Engine (`@ishubhamx/panchangam-js`)** — Isomorphic, zero Node built-ins, single runtime dependency (`astronomy-engine`). Ideal for web apps, Node.js APIs, serverless functions, and React Native.
- **Native C/C++ Engine (`panchangam-cpp`)** — Built for embedded systems, high-throughput backends, and native mobile bridges with IEEE 754 floating-point parity against the TypeScript engine.

---

## ✨ Features

### Core Panchangam
- **Tithi** — Lunar day (1–30) with exact start/end times and transitions
- **Nakshatra** — Lunar mansion (0–26) with Pada and transitions
- **Yoga** — Solar-lunar combination (0–26) with transitions
- **Karana** — Half-tithi periods with transitions
- **Vara** — Day of the week anchored to local sunrise
- **Sunrise, Sunset, Moonrise & Moonset** — Location-accurate rise/set timings worldwide

### Muhurta & Daily Timings
- **Abhijit Muhurta** — Auspicious midday window
- **Brahma Muhurta** — Pre-dawn spiritual window
- **Choghadiya & Gowri Panchangam** — Day and night intervals with ratings
- **Hora** — Planetary hours for the day and night
- **Rahu Kaal, Yamaganda & Gulika Kalam** — Daily inauspicious periods
- **Dur Muhurta, Amrit Kalam & Varjyam** — Fine-grained timing windows
- **Muhurta Search** — Candidate date search for Vivah, Griha Pravesh, vehicle/property purchase, child ceremonies, business opening, and travel

### Vedic Astrology (Kundli & Matching)
- **Planetary Positions** — All 9 Grahas with exact longitude, Rashi, Nakshatra, Pada, and lordship
- **Janam Kundli** — Lagna, **Lahiri ayanamsa**, whole-sign / equal / Placidus houses, Sripathi, special lagnas, Mandi/Gulika, and **16 Varga charts (D1–D60)**
- **Strength & Points** — Detailed **Shadbala** (with simplified option) and **Ashtakavarga**
- **24 Dasha Systems** — **Vimshottari Dasha** (5 levels), Yogini, Ashtottari, Kalachakra, Chara (Rao/BPHS), Narayana, 8 conditional dashas, and 10 sign dashas
- **Kundli Matching (Ashtakoota / Gun Milan / Horoscope Matching)** — All 8 Kootas, Drik default scoring (`scoring: 'project'` option for legacy weights), and **Mangal Dosha**, Nadi Dosha & Bhakoot Dosha analysis
- **Daily Personalization** — Tarabalam, Chandrashtama, and Disha Shoola

### Calendar, Festivals & Eclipses
- **Masa, Paksha, Ritu, Ayana & Vikram Samvat** — Complete traditional **Hindu Calendar** context (including regional solar months)
- **Traditions** — Smarta (default), Vaishnava, and ISKCON (GCal rules) Ekadashi with Mahadvadashi & Parana
- **80+ Festivals** — Auto-detected Diwali, Holi, Navratri, Ekadashi, Janmashtami, Rama Navami, Sankranti, Shraddha/Pitru Paksha, and more
- **Special Yogas** — Amrit Siddhi, Sarvartha Siddhi, Guru Pushya, and Ravi Pushya
- **Surya & Chandra Grahan** — Contact times, magnitude, obscuration, **Sutak Kaal**, and **Punya Kala** (visibility-aware and tithi-gated)

---

## 🎯 Accuracy & Validation

- **Cross-checked against Swiss Ephemeris & PyJHora** — Planetary longitudes, sunrise/sunset, Tithi, Nakshatra, Yoga, Karana, and birth charts verified across Indian and global cities
- **Live Reference Verification** — Spot-checked against Drik Panchang, AstroSage, and Prokerala across major regional cities and 5-year festival calendars
- **Automated Test Suite** — 51 Jest test suites (`1,515+` tests) covering Panchang, Kundli, Matching, Dashas, Festivals, Eclipses, and timezone edge cases
- **C++ Parity** — Native engine rebuilt with `-ffp-contract=off` for cross-platform IEEE 754 consistency
- **Server-TZ Agnostic** — Never reads host/server `TZ` or `Date.prototype.getTimezoneOffset()`; output is identical on every machine
- **Lightweight & Offline** — Single runtime dependency (`astronomy-engine`), zero API calls, ~5 ms per calculation

---

## 🚀 Quick Start

### Install

```bash
npm install @ishubhamx/panchangam-js
```

Requires **Node.js ≥ 18**, any modern browser, or React Native.

### Daily Panchang (ESM / TypeScript)

```typescript
import { Observer, getPanchangam, tithiNames, nakshatraNames, yogaNames } from '@ishubhamx/panchangam-js';

const delhi = new Observer(28.6139, 77.209, 216); // latitude, longitude, elevation (m)
const timeZone = 'Asia/Kolkata';

const p = getPanchangam(new Date('2026-03-15T12:00:00+05:30'), delhi, { timeZone });

console.log(`Tithi: ${tithiNames[p.tithi]}`);
console.log(`Nakshatra: ${nakshatraNames[p.nakshatra]}`);
console.log(`Yoga: ${yogaNames[p.yoga]}`);
console.log(`Paksha: ${p.paksha}, Masa: ${p.masa.name}`);
console.log(`Sunrise: ${p.sunrise?.toLocaleTimeString('en-IN', { timeZone })}`);
```

### CommonJS (Node.js)

```javascript
const { Observer, getPanchangam, tithiNames } = require('@ishubhamx/panchangam-js');

const mumbai = new Observer(19.076, 72.8777, 10);
const p = getPanchangam(new Date(), mumbai, { timezoneOffset: 330 });

console.log(tithiNames[p.tithi]);
```

### Kundli & Ashtakoota Matching

```typescript
import { Observer, getKundli, matchKundli } from '@ishubhamx/panchangam-js';

const groom = getKundli(
  new Date('1990-05-15T12:00:00+05:30'),
  new Observer(28.6139, 77.209, 216),
  { timeZone: 'Asia/Kolkata' }
);

const bride = getKundli(
  new Date('1992-08-21T12:00:00-04:00'),
  new Observer(40.7128, -74.006, 10),
  { timeZone: 'America/New_York' }
);

// Keep groom first — some Koota scores depend on order
const match = matchKundli(groom, bride);
console.log(match.ashtakoot.totalScore, match.ashtakoot.kootas, match.dosha);
```

### Timezone Handling (v4)

Pass **exactly one** of:

- `timeZone` *(recommended)* — IANA timezone name such as `'Asia/Kolkata'`, `'Europe/London'`, or `'America/New_York'`; automatically handles Daylight Saving Time.
- `timezoneOffset` — fixed offset in minutes east of UTC (e.g. `330` for IST, `-300` for EST, `-240` for EDT).

| Location | `timeZone` | Fixed `timezoneOffset` |
|---|---|---|
| India | `Asia/Kolkata` | `330` |
| Nepal | `Asia/Kathmandu` | `345` |
| Sri Lanka | `Asia/Colombo` | `330` |
| UK (winter / summer) | `Europe/London` | `0` / `60` |
| US East (winter / summer) | `America/New_York` | `-300` / `-240` |
| US West (winter / summer) | `America/Los_Angeles` | `-480` / `-420` |
| Singapore | `Asia/Singapore` | `480` |
| Australia (Sydney) | `Australia/Sydney` | `600` / `660` |

### React Native / Node.js Notes

- **Node.js & Browsers:** Works out of the box with zero native modules.
- **React Native / Expo:** Pure JavaScript with no native bindings; on older Android Hermes builds without full `Intl` support, pass `timezoneOffset` explicitly.
- **Locales:** Built-in names for English, Hindi, Tamil, Telugu, Bengali, and Marathi, plus custom locale support.

---

## 📄 Legal Documents & Public Assets

This public repository serves the official legal policies and static assets for **Hindu Calendar 2027 - Panchang** (`com.ishubhamx.hinducalendar`):

| Document | Markdown | HTML |
|---|---|---|
| **Privacy Policy** | [privacy-policy.md](./privacy-policy.md) | [privacy-policy.html](./privacy-policy.html) |
| **Terms of Service** | [terms-of-service.md](./terms-of-service.md) | [terms-of-service.html](./terms-of-service.html) |
| **Third-Party Licenses** | [licenses.md](./licenses.md) | [licenses.html](./licenses.html) |
| **Landing Page** | — | [index.html](./index.html) |
| **Screenshot Archive** | — | [`images/`](./images/) |

---

## ⚖️ License & Disclaimer

- **`@ishubhamx/panchangam-js`** is released under the **MIT License** — free for personal and commercial use.
- **`Jyotish`**, **`panchangam-cpp`**, and the native platform bridges require separate written commercial licenses.
- **Disclaimer:** All astronomical and astrological calculations are provided **"AS IS"** for informational, cultural, and personal use. Regional traditions, ayanamsa conventions, and local observance rules may vary. See the [Terms of Service](./terms-of-service.md) for full details.

---

<div align="center">
  Built & maintained by <a href="https://github.com/ishubhamx"><strong>ishubhamx</strong></a>
</div>
