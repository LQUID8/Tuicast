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

## 📺 How to Install TuiCast on Your TV (Android TV / Google TV)

You can easily install **TuiCast** on any Android TV, Google TV, Nvidia Shield, Xiaomi Mi Box, or Fire TV device using a USB flash drive.

### Prerequisites
- A **USB flash drive** (formatted as `FAT32` or `exFAT`)
- A computer or phone to copy the file onto the USB drive
- The **`TuiCast.apk`** file (from the [Releases](../../releases) page)
- A basic file manager app on your TV (e.g., **File Commander**, **X-plore File Manager**, or **FX File Explorer** from the Google Play Store)

---

### Step 1: Copy `TuiCast.apk` to a USB Drive
1. Download **`TuiCast.apk`** onto your computer.
2. Plug your USB flash drive into your computer.
3. Copy **`TuiCast.apk`** directly onto the main (root) folder of the USB drive so it is easy to find.
4. Safely eject the USB drive from your computer.

---

### Step 2: Allow Unknown App Installations on Your TV
Before installing an APK from a USB drive, you need to give your TV's file manager permission to install apps:

1. Plug the USB drive into an available **USB port** on the back or side of your TV (or streaming box).
2. On your TV home screen, go to **Settings** (gear icon ⚙️).
3. Navigate to **Apps** → **Security & Restrictions** (on some TVs, this is under **Device Preferences** → **Security & Restrictions** or **Privacy**).
4. Select **Unknown Sources** (or **Install Unknown Apps**).
5. Find your **File Manager app** (e.g., *X-plore* or *File Commander*) and toggle it **ON**.

> *Note: If you don't have a file manager installed yet, open the Google Play Store on your TV and install a free one like **X-plore File Manager** or **File Commander** first.*

---

### Step 3: Install `TuiCast.apk` from the USB Drive
1. Open your **File Manager app** on the TV.
2. Select your **USB Drive** from the storage list on the left/main screen.
3. Locate and click on **`TuiCast.apk`**.
4. When prompted with *"Do you want to install this application?"*, select **Install**.
5. Once installation finishes, select **Open** (or **Done** to safely unplug your USB drive first).

---

### Step 4: Launching TuiCast
- **TuiCast** includes native **Android TV Leanback** support, meaning its banner icon will appear directly in your TV's **Apps** row/drawer.
- On first launch, allow network access if prompted, and use your TV remote's **D-Pad**, **Channel Up/Down**, or **Number Pad (`0–9`)** to browse and watch!

---

### 💡 Alternative: No USB Port on Your TV? (Wireless Transfer)
If you are using a streaming stick without a USB port (such as a Chromecast with Google TV):
1. Install the **Send Files to TV** app on both your **Android phone** and your **TV** (available on the Google Play Store).
2. Make sure both devices are connected to the **same Wi-Fi network**.
3. Open the app on your TV and select **Receive**.
4. Open the app on your phone, select **Send**, and choose **`TuiCast.apk`**.
5. Once received on the TV, open the file and click **Install** (ensure *Install Unknown Apps* is enabled for *Send Files to TV* in your TV settings).
