# 🕉️ Astrology VSA — Daily Panchangam, Mantra & Tiruppavai Special Puja
**Sponsored by Swamiverse**

A zero-dependency, offline-ready, mobile-first bilingual (**Telugu & English**) Vaidika Panchangam, Daily Mantra Japa, and Tiruppavai Vratam web application powered by a **NASA JPL DE440 / ELP2000-82B & ISRO Chitrapaksha (Lahiri) Ayanamsa** astronomical ephemeris engine.

---

## ✨ Key Features

1. **Live Earth Coordinates & NASA/ISRO Ephemeris Engine**
   - Supports **W3C High-Accuracy GPS Geolocation**, custom **Latitude / Longitude / IANA Timezone** entry, and sacred city presets (Hyderabad, Tirupati, Srivilliputhur, Vijayawada, New York, Dallas, London, Dubai).
   - Computes true geocentric Sun & Moon longitudes (`ELP2000-82B`), **ISRO Chitrapaksha (Lahiri) Ayanamsa**, root-solved exact ending timestamps for **Tithi**, **Nakshatram**, **Yoga**, and **Karanam**, plus coordinate-derived **Sunrise/Sunset**, **Brahma Muhurtham**, **Abhijit Muhurtham**, **Rahu Kalam**, **Hora**, and **Choghadiya**.
2. **Personalized Vaidika Sankalpam (`వైదిక సంకల్పం`)**
   - Dynamically constructs the traditional cosmic & geographic Desha-Kala Sankalpam (*Shwetavaraha Kalpe, Vaivaswata Manvantare, Kaliyuge Prathama Pade*) tailored to your live Earth coordinates, active Tithi/Nakshatra, **Gotram**, and **Name**.
3. **Janma Nakshatra & 9-Fold Tarabalam (`తారాబలం`) Finder**
   - Calculates real-time Navatara compatibility (*Janma, Sampat, Vipat, Kshema, Pratyak, Sadhaka, Naidhana, Mitra, Parama Mitra*) for your birth star.
4. **Complete Tiruppavai Vratam (`తిరుప్పావై`)**
   - All **31 entries** (*Thaniyan* + *30 Pasurams*) rendered on a traditional **Talapatram** palm-leaf manuscript card with Telugu lyrics, English transliteration, Bhavam meanings, daily Naivedyam offerings, Web Speech recitation (`శ్రవణం`), and a **30-Day Vratham Mandala** tracker.
5. **Day-Specific Morning Puja Vidhanam & Digital Japa Mala**
   - 7-step weekday-adapted Morning Puja checklist with a synthesized Web Audio temple **Ghanta bell** and **Sacred Tanpura Drone**, plus a Digital Japa Mala counter (`11 / 27 / 54 / 108` beads) for daily Nakshatra & Tithi presiding deity mantras.
6. **Daily Brahma Muhurtham Alarm**
   - Location-synced Brahma Muhurtham browser chime with snooze and downloadable recurring **`.ics` Phone Calendar Alarm**.

---

## 🚀 Quick Start & GitHub Pages Deployment

No build tools or `npm install` steps are required.

1. Upload this repository to GitHub.
2. Go to **Settings → Pages** in your GitHub repository.
3. Under **Build and deployment**, select **Deploy from a branch** → `main` → `/ (root)` and click **Save**.
4. Your live app will be available at `https://<your-username>.github.io/<repo-name>/`.

---

## 📂 Repository Structure

```text
astrology-vsa-swamiverse/
├── index.html                  # Complete self-contained V8 web application
├── manifest.json               # PWA Web App Manifest for mobile home-screen install
├── sw.js                       # Offline Service Worker cache
├── README.md                   # Project overview & setup guide
├── LICENSE                     # MIT License
├── .gitignore                  # Standard Git ignore rules
├── .github/
│   └── workflows/
│       └── deploy-pages.yml    # Automated GitHub Pages deployment workflow
└── docs/
    ├── ARCHITECTURE.md         # Ephemeris math & V8 storage schema documentation
    └── PRD.md                  # Product Requirements & Jyotisha specifications
```

---

*Built with devotion under **Astrology VSA** • Sponsored by **Swamiverse**.*
