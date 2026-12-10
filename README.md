# 📺 TuiCast (Freeview NZ Lite)

**TuiCast** (by **LQUID8**) is a lightweight, zero-dependency Python live TV & radio streaming server, Electronic Program Guide (EPG) aggregator, and Android / Android TV application. Designed for fast, low-overhead playback on phones, browsers, and smart TVs, it combines official New Zealand Freeview IP streams with curated international FAST channels, Australian broadcasts, and live NZ radio.

---

## ✨ Key Features

- **Zero-Dependency Backend (`server.py`):** Built entirely using the Python 3 standard library (`http.server`, `urllib`, `xml.etree`, `socketserver`)—no external `pip` packages required.
- **Built-in DASH & HLS Streaming Proxy:** Resolves CORS restrictions and proxies HTTP/HTTPS manifest and media segment requests seamlessly via `/stream/...`.
- **Smart In-Memory Caching:** Automatically caches channel lineups, logos, and XMLTV EPG data with configurable TTLs to ensure instant channel switching and minimal upstream load.
- **Multi-Source Channel Aggregation:**
  - **New Zealand Freeview IP TV & Radio:** Dynamically fetches active NZ platform IP channels and light-theme channel logos for dark-mode TV interfaces.
  - **Extended NZ & World Streams:** Merges working streams from `i.mjh.nz` alongside **80+ verified global FAST channels** spanning News, Sports, Documentaries, True Crime, Movies, Comedy, Kids, Music, and Food/Lifestyle.
  - **Regional & International Lineups:** Dedicated filtering across **20+ countries/regions**, including New Zealand, Australia (ABC network & Australian FAST channels), India, Cambodia, South Africa, USA, UK, Canada, Japan, South Korea, Singapore, Philippines, Thailand, Vietnam, France, Germany, Italy, Spain, Ireland, Brazil, and the UAE.
  - **Live NZ Radio:** Deduplicated nationwide New Zealand radio stations (assigned to LCNs `501–540`) with an animated audio equalizer overlay.
- **Multi-Source EPG (TV Guide):** Aggregates JSON EPG schedules from Freeview NZ and merges compressed `XMLTV` (`xml.gz`) guides across NZ, Australia, Samsung TV Plus (US/IN/GB), and Pluto TV (US/CA/GB/DE/IT).
- **Android & Android TV Leanback App:** Packaged as `TuiCast.apk` (`nz.freeviewlite`) with Leanback TV launcher support, full D-pad/remote control navigation, native hardware acceleration, and Picture-in-Picture (PiP) mode while browsing the guide.
- **Rich TV-Style UI & Controls:**
  - **Mini-Guide OSD:** Displays Now & Next program info, live progress bar, stream type badge, and auto-hide timeout settings.
  - **Direct LCN Entry:** Type channel numbers (`0–9`) directly on a remote or keyboard to jump to any Logical Channel Number.
  - **Favorites, Reminders & Parental Controls:** Save favorite channels, set program reminders, and lock channels behind a custom 4-digit PIN.

---

## 📡 Channel Lineup Breakdown

| Category / Source | LCN Range | Description |
| :--- | :--- | :--- |
| **NZ Freeview IP Channels** | `1 – 99` | Live New Zealand television and core radio feeds fetched dynamically via the Freeview content API. |
| **Extended NZ & World Streams** | `101 – 116` | Additional working New Zealand & regional streams merged via `i.mjh.nz`. |
| **Curated Global & Country Channels** | `117+` | **81 verified international channels** across Sports (*FIFA+, beIN SPORTS XTRA, CBS Sports HQ, Cricket Gold, FUEL TV, FloRacing, DAZN Combat/Darts*), Documentaries (*BBC Earth, Smithsonian, Curiosity NOW, DocuBay, History Hit, WildEarth*), True Crime (*Forensic Files, FBI Files, Court TV, Dateline 24/7*), Movies/Comedy, and 20 international country hubs. |
| **Australian TV & News** | `301+` | Unblocked Australian broadcasts (*ABC NSW, ABC News, ABC Kids, ABC ME, ABC TV Plus, ABC 90 Seconds, Sky News Now, ausbiz*). |
| **New Zealand Live Radio** | `501 – 540` | Up to 40 deduplicated NZ radio stations with custom audio playback cards. |

*(Total lineup dynamically scales to **~150+ live TV & radio channels** depending on live upstream Freeview API availability.)*

---

## 🛠️ Tech Stack

- **Backend:** Python 3 (Standard Library only, multithreaded `ThreadingHTTPServer`)
- **Frontend:** Vanilla HTML5, CSS3, JavaScript (ES6+), Progressive Web App (`manifest.json`)
- **Media Playback:** `hls.js`, `dash.all.min.js`, and Android `Media3 ExoPlayer` (HLS/DASH)
- **Android Wrapper:** Kotlin / Android SDK (Min SDK 23, Target SDK 35) with Android TV Leanback support

---

## 🚀 Getting Started

### 1. Run the Python Server (Desktop / LAN)

No dependencies are needed. Simply run `server.py` with Python 3:

```bash
python3 server.py
