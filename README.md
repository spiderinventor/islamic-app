<p align="center">
  <img src="assets/noor-banner.png" alt="Noor — Modern Islamic Companion" width="100%" />
</p>

<p align="center">
  <img src="assets/noor-icon.png" alt="Noor App Icon" width="96" />
</p>

<h1 align="center">Noor — Modern Islamic Companion</h1>

<p align="center">
  A serene, modern, fluidly animated Android Islamic companion built with <strong>Kotlin & Jetpack Compose</strong>.
</p>

<p align="center">
  <a href="https://github.com/spiderinventor/islamic-app/releases/latest">
    <img src="https://img.shields.io/badge/Download-Latest%20APK-0A6652?style=for-the-badge&logo=android&logoColor=white" alt="Download Latest APK" />
  </a>
  <img src="https://img.shields.io/badge/Platform-Android-121816?style=for-the-badge" alt="Android" />
  <img src="https://img.shields.io/badge/UI-Jetpack%20Compose-F0C969?style=for-the-badge" alt="Jetpack Compose" />
</p>

---

## Features

- **Liquid Glass Navigation Bar**
  - Floating frosted capsule with live backdrop blur and adjustable blur intensity.
  - Smooth sliding pill/circle indicator with **no distracting tap ripple**.
  - Hold & slide triggers a **water-droplet expansion** with luminous glass rims and calm, low-bounce spring physics.
  - Touch-to-shrink interaction activates **only on the main Home page** and cancels immediately on swipe.
- **Seamless Edge-to-Edge Design**
  - Transparent status & navigation bars with zero divider lines — headers and gradients flow naturally behind the system bars.
  - Light, Dark (Obsidian Emerald), and System theme modes with full **English & Arabic (RTL)** support.
- **Holy Quran & Mushaf Reader**
  - Complete 114 Surahs with search and Meccan/Medinan filters.
  - Traditional page-by-page Mushaf layout, including matching opening-page compositions for **Surah Al-Fatihah** and **Surah Al-Baqarah** (each displaying its own verbatim text).
  - Adjustable font size, visual styles, and optional page-turn sound.
- **Prayer Times & Daily Tracker**
  - Next-prayer hero card with live countdown and 5-prayer completion tracking.
  - Automatic GPS or city selection, multiple calculation methods, and Asr madhab preferences.
- **Daily Azkar & Islamic Tools**
  - Interactive morning/evening/general Azkar cards with animated progress bars and haptic feedback.
  - **Qibla Compass** with shortest-path smooth angle tracking (zero 0°/360° spin glitches).
  - **Tasbih Counter** with animated circular progress ring, rolling digits, and preset dhikr.
  - Duas, Hijri Calendar, Zakat Calculator, Hadith, 99 Names of Allah, and Nearby Mosques.
- **Fluid Animations Everywhere**
  - Calibrated spring entrances, tactile press scaling, smooth `slide + scale + fade` screen transitions, and animated state changes throughout the app.

---

## Download & Build

- **Prebuilt APK:** Grab the latest `app-debug.apk` from the [**Releases**](https://github.com/spiderinventor/islamic-app/releases/latest) page.
- **CI/CD:** Every push to `main` automatically runs [`.github/workflows/build.yml`](.github/workflows/build.yml), unzips the latest project archive, builds the debug APK, and publishes a new GitHub Release.