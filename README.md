<div align="center">

<img src="docs/banner.png" alt="Prism Home Banner" width="420" />

# Prism Home

**An obsidian Liquid Glass launcher for Android TV & Google TV — built for fast 10-foot navigation, multi-profile isolation, and optional Nuvio Prism integration.**

[![Latest Release](https://img.shields.io/github/v/release/RowbineTech/Prism_Home?style=for-the-badge&color=5B8DEF&label=Release)](https://github.com/RowbineTech/Prism_Home/releases/latest)
[![Platform](https://img.shields.io/badge/Platform-Android%20TV%20%7C%20Google%20TV-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://github.com/RowbineTech/Prism_Home/releases/latest)
[![License](https://img.shields.io/badge/License-GPLv3-blue.svg?style=for-the-badge)](LICENSE)
[![Companion](https://img.shields.io/badge/Companion-Nuvio%20Prism-8A63D2?style=for-the-badge)](https://github.com/RowbineTech/Nuvio_Prism)

[Highlights](#highlights) · [Installation](#installation--first-run-setup) · [Prism Ecosystem](#prism-ecosystem) · [Credits & License](#credits--license)

</div>

---

## Highlights

- **Obsidian Liquid Glass UI:** Full-bleed TMDB Hero showcase, smoked Apple TV-style app dock, unified Top Bar (`Profile`, `Recommendations`, `Movies`, `TV Shows`, `Seasonal`, `My List`, `Search`, `Voice`), and `24dp` frosted glass modals.
- **Unified Per-Profile Watchlist (`My List`):** Save movies and series per profile directly from Title Details, with automatic **2-way Beacon sync** when **Nuvio Prism (`prism.5+`)** is installed.
- **Continue Watching & Streaming Hubs:** Combines Android TV Watch Next channels with Nuvio Continue Watching (with Android TV app banner eyebrows), plus curated **Netflix**, **Prime Video**, **Disney+**, **Apple TV+**, **Paramount+**, **HBO Max**, **Hulu**, **Quick Watch (`<90m`)**, and **Kids UK Top 10** rails.
- **Rich Title & Person Details:** Compact obsidian modal with white rounded TMDB **Studio/Network logo pills**, inline **Franchise** jumps, 4-portrait **Top Cast** (tappable for actor/director filmographies), and **More Like This** recommendations.
- **Multi-Profile & Strict Kids Mode:** Cold-boot Profile Picker (`Who's watching?`) and Left Profile Drawer with per-profile docks, watchlists, accent tinting, seasonal avatar hats, and strict kid-safe content filtering.
- **Control Center, Quick Switch & Self-Updater:** Quick-access Sleep, Wi-Fi, Audio, Sleep Timer, **Quick Switch** (Recent Apps & renameable HDMI inputs), System Health diagnostics, JSON Settings Export/Import, and in-app **Check for updates** via GitHub Releases.

---

## Installation & First-Run Setup

1. Download **`Prism-Home.apk`** from the [**latest GitHub Release**](https://github.com/RowbineTech/Prism_Home/releases/latest) and sideload it onto your Android TV / Google TV device.
2. Launch **Prism Home** and complete the optional first-run setup:
   - **TMDB API Key *(optional)*:** Add your free TMDB key in **Settings → Accounts & Apps** for live Hero artwork, cast, trailers, and collections.
   - **Fast Home Return *(optional)*:** Enable **Fast Home return** (Accessibility Service) and **Continue Watching access** (Notification Listener) in **Settings → System & Backup** for instant Home-key return and Now Playing controls.
   - **Nuvio Prism *(optional)*:** Install [**Nuvio Prism**](https://github.com/RowbineTech/Nuvio_Prism) (`prism.5+`) for profile, collection, Continue Watching, and 2-way `My List` sync.

> [!TIP]
> **Stay updated from your couch:** After installing, go to **Settings → System & Backup → Check for updates** to download and install future Prism Home releases directly on your TV without needing a PC or ADB.

---

## Prism Ecosystem

Prism Home works great standalone as a clean Android TV launcher, and unlocks deeper sync when paired with [**Nuvio Prism**](https://github.com/RowbineTech/Nuvio_Prism) via the local Beacon ContentProvider bridge:

| Capability | Prism Home (Standalone) | Prism Home + Nuvio Prism |
| :--- | :---: | :---: |
| Liquid Glass Home, Dock, Search & Quick Switch | ✅ | ✅ |
| TMDB Hero, Cast, Studio Pills & Mood Shelves | ✅ | ✅ |
| Local Profiles & Strict Kids Mode | ✅ | ✅ Synced profiles & avatars |
| Continue Watching | Android TV Watch Next | Watch Next + Nuvio CW |
| Watchlist (`My List`) | Local per profile | 2-way synced with Nuvio Library |
| Custom Collections | TMDB & Streaming Hubs | + Nuvio Collection Folders |

---

## Credits & License

- **Package ID:** `com.rowbinetech.prismhome`
- **Upstream:** Forked from [GlassOS+](https://github.com/Snowflake-27/glassos-plus) (originally [GlassOS by AbhishekKaisar](https://github.com/AbhishekKaisar/glassos-tv)).
- **License:** [GNU GPL v3](LICENSE)
