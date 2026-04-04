# 🛡️ Safe Routes of West Bengal

**A women's safety navigator for West Bengal — mapping risk zones, police stations, live tracking, and journey alerts across the entire state.**

> Built as a single-file Progressive Web App. No app store. No sign-up. Open in any browser — works offline after first load. Check live demo - https://saferoutesofwestbengal.netlify.app/


## 📸 Screenshots
### Map View: WB district risk zones + Kolkata street zones on a single map
<img width="642" height="813" alt="Map view" src="https://github.com/user-attachments/assets/554327ee-293f-4613-ac0a-848a427abd50" />

### Journey View: Route planning with Safe / Moderate / Higher Risk classification
<img width="657" height="787" alt="journey" src="https://github.com/user-attachments/assets/329b4f09-0c63-4000-8983-e8bdad64ed23" />

### Safety Track & G-map embeed: Bottom sheet overlay with Safe 
<img width="646" height="767" alt="Safe-Unsafe-G-map view" src="https://github.com/user-attachments/assets/09e4b062-338a-43ff-8f07-816ae345dcf5" />

### Nearest Police station: Journey wise nearest police station to call immedietly if required
<img width="646" height="785" alt="Nearest Police stations" src="https://github.com/user-attachments/assets/ec4ca014-9e20-4ca0-8159-76e65ab6db47" />

### Share with friends & family: Need Help buttons on zone entry
<img width="653" height="767" alt="Share" src="https://github.com/user-attachments/assets/6ef662f4-b05d-4d1a-a1c6-4efbf99c5cf4" />

---

## ✨ Features!


### 🗺️ Unified Safety Map
- **Single Leaflet map** spanning all of West Bengal at zoom level 7 — zoom in to see Kolkata street-level zones nested inside district zones
- **27 Kolkata street-level risk zones** with time-aware risk levels (day vs night) — zones change colour automatically based on current time
- **23 West Bengal district risk zones** based on NCRB Crime in India 2022–2023 data, GeoJournal 2023, and ResearchGate 2023 trafficking studies
- **5 toggleable map layers**: High Risk, Medium Risk, Caution, WB Districts, Police Stations
- **Dark map tiles** (CartoDB Dark Matter) in dark mode; **light tiles** (OpenStreetMap) in light mode

### 📍 Risk Zone Detail Popups
- Each zone tap opens a popup showing: zone name, risk level badge (day/night aware), 4–5 specific crime types reported, a colour-coded safety tip, and day vs night risk comparison
- Single ✕ close button (Leaflet's native button hidden; custom in-popup button used for reliability)
- Popups use NCRB-sourced crime data — not guesswork

### 🚶 Journey Mode
- Enter **From** (type or auto-detect via GPS) and **Destination** (geocoded via Nominatim across all of West Bengal — Siliguri, Durgapur, Barasat, Krishnanagar all resolve)
- **Two-route comparison**: recommended detoured route vs direct route, shown side by side
- Route classification system:
  - ✅ **Safe Route** — 0 risk zones on path
  - 🟡 **Moderate Risk Route** — 1–2 risk zones on path
  - 🟠 **Higher Risk Route** — 3+ risk zones on path
  - 🔴 **Unsafe Route** — 4+ zones, or direct path has 3+ more zones than recommended
  - ⚡ **Fastest** tag shown on whichever route has the lower calculated ETA
- Second route card **only appears when it has strictly more zones than the first** — ensures labels are always logically consistent
- Each route card lists the actual risk zones on that path with the first crime type for each zone
- **Destination pin** drops on the map when geocoding resolves
- **Route lines drawn on map**: green dashed for recommended, red dashed for riskier route
- **Google Maps navigation button** appears on journey start — links to `maps/dir/` with origin, destination, and travel mode (walking for safe route, driving for faster)
- **Auto-alert timer**: countdown visible in the journey banner; if user doesn't check in before ETA, sends a WhatsApp SOS automatically with last known coordinates and nearest police contact
- **Breadcrumb trail**: green dashed polyline traces her path as she walks

### 🆘 Zone Entry Detection
- `watchPosition` continuously monitors location during journey (GPS-first, network fallback)
- On entering any risk zone:
  - Phone **vibrates** — triple pulse for High Risk, double pulse for Medium/Caution
  - During **active journey**: a coloured bottom-sheet overlay appears with zone name, 2 specific crimes, ✅ I'm Safe and 🆘 Need Help buttons, and a 30-second auto-dismiss countdown
  - Outside journey: a toast notification with the safety tip
- Zone checks cover **both Kolkata street zones and WB district zones** simultaneously
- On exiting a zone, overlay dismisses automatically

### ✅ Safe / 🆘 Unsafe Banner
- Persistent banner visible during active journey
- **✅ Safe** — resets the auto-alert countdown
- **🆘 Unsafe** — vibrates phone urgently (300ms pattern), immediately opens WhatsApp with live coordinates, nearest police station name and phone number, and a pre-filled SOS message

### 📡 Live Location Sharing
- **WhatsApp share** — sends Google Maps link of current coordinates + nearest police station
- **SMS share** — same content via native SMS handler
- **Copy link** — copies Google Maps coordinates URL to clipboard
- Location updates on every `watchPosition` tick during journey — shared link always reflects current position
- **Shareable tracking link** for family members — opens the app pre-zoomed to the shared coordinates with a pulsing red marker

### 🚔 Police Stations — 130+ Across All WB
Covering every division and district:

| Division | Districts Covered |
|---|---|
| Kolkata | 31 stations including Lalbazar HQ, Women PS, all major PS |
| Presidency | Howrah (9), Hooghly (8), North 24 PGS (11), South 24 PGS (8) |
| Burdwan | Nadia (6), Murshidabad (6), Birbhum (4), Purba Bardhaman (4), Paschim Bardhaman (5) |
| Jalpaiguri | Darjeeling/Siliguri (7 incl. Women PS), Jalpaiguri (5), Cooch Behar (4), Alipurduar (4), Kalimpong (2) |
| Medinipur | Paschim Medinipur (5), Purba Medinipur (6), Jhargram (3), Bankura (4), Purulia (4) |
| Malda | Malda (4), North Dinajpur (4), South Dinajpur (3) |

Each station entry includes: name, coordinates (plotted on map as blue P marker), phone number (tap to call), WhatsApp number (tap to message).

In the **Police tab**, stations are dynamically sorted:
- By default: nearest to user's current location
- When a route is active: sorted by distance to the selected route, showing stations along the path

### 📤 Share Tab
1. **Share my live location** (top priority): WhatsApp, SMS, Copy Link
2. **Share this app with friends**: WhatsApp, native Share API, Copy Link + QR code

### 🌙 Dark / Light Mode
- One-tap toggle — remembers preference via `localStorage`
- Switches between CartoDB Dark Matter and OpenStreetMap tiles
- All CSS variables update — text, borders, backgrounds, popup styles, badge colours
- Zone circles and police markers re-render with theme-appropriate colours

### 📲 PWA (Progressive Web App)
- "Add to Home Screen" banner on Android (native `beforeinstallprompt`) and iOS (manual instruction sheet)
- App manifest injected dynamically — supports standalone display mode
- Works in offline-capable browsers after first load

### 🌐 In-App Browser Detection
- Detects WhatsApp, Facebook, Instagram, Snapchat, Twitter, LinkedIn, and generic Android WebView
- Shows a full-screen instruction modal explaining how to open in Chrome (Steps 1–3)
- "Open in Chrome" button uses Android `intent://` URL scheme for direct launch
- Falls back to clipboard copy with alert

### 🕐 Time-Aware Risk Levels
- Night mode activates between 20:00 and 06:00
- Kolkata zone risk levels shift (e.g. a "Low Risk" zone during day becomes "Medium" at night)
- Timebar badge updates automatically every 30 seconds
- Zone popups show both day and night risk levels

---

## 🔧 Tech Stack

### Frontend
| Technology | Usage |
|---|---|
| **HTML5** | Single-file app structure |
| **CSS3** | Custom properties (CSS variables) for full dark/light theming, responsive layout |
| **Vanilla JavaScript (ES6+)** | All logic — no framework dependencies |

### Mapping
| Library | Version | Usage |
|---|---|---|
| **Leaflet.js** | 1.9.4 | Interactive map, markers, circles, polylines, popups |
| **OpenStreetMap** | — | Light mode map tiles |
| **CartoDB Basemaps** | — | Dark mode map tiles (`dark_all`) |

### Geocoding
| Service | Usage |
|---|---|
| **Nominatim (OpenStreetMap)** | Forward geocoding for journey origin and destination — queries `West Bengal, India` first, broadens to `India` as fallback. No API key required. Rate-limited to 1 request/second per OSM policy. |

### Location
| API | Usage |
|---|---|
| **Web Geolocation API** | `getCurrentPosition` with GPS-first + network fallback (GPS timeout 12s, network timeout 20s, `maximumAge: 0` for fresh reads) |
| **`watchPosition`** | Continuous real-time tracking during journey (`maximumAge: 0`, `enableHighAccuracy: true`) |

### Other Browser APIs
| API | Usage |
|---|---|
| **Vibration API** | Zone entry alerts — triple pulse (High Risk), double pulse (Medium/Caution), urgent pattern (Unsafe) |
| **Web Share API** | Native share sheet for app link and live location |
| **Clipboard API** | Copy live location link and app URL |
| **`localStorage`** | Persists dark/light theme preference |
| **`sessionStorage`** | Suppresses install banner after dismissal |
| **`navigator.permissions`** | Checks geolocation permission state to skip modal if already granted |

### External Libraries
| Library | Version | CDN | Usage |
|---|---|---|---|
| **Leaflet.js** | 1.9.4 | cdnjs.cloudflare.com | Map rendering |
| **QRCode.js** | 1.0.0 | cdnjs.cloudflare.com | QR code generation for app sharing |

### Data Sources
| Source | Data Used |
|---|---|
| **NCRB Crime in India 2022 & 2023** | District-level crimes against women (CAW) statistics |
| **GeoJournal 2023** (Roy & Chowdhury) | Spatial mapping of CAW intensity across WB districts |
| **PMC / Frontiers 2024** (Pooja et al.) | Women safety research in WB |
| **IJLMH 2023** (Pandit & Halder) | Per-capita crime rates, Darjeeling/Siliguri analysis |
| **ResearchGate 2023** | Trafficking source districts in WB |
| **Local knowledge + public incident reports** | Kolkata street-level zone descriptions |

---

## 📁 Project Structure

```
index.html          ← The entire app (single self-contained file)
README.md           ← This file
```

Everything — HTML, CSS, JavaScript, data, icons — lives in `index.html`. No build step. No dependencies to install. No backend.

---

## 🚀 Deployment

### Netlify (Recommended — Free)

1. Rename `safe_routes_v15.html` → `index.html`
2. Go to [app.netlify.com/drop](https://app.netlify.com/drop)
3. Drag and drop `index.html` onto the page
4. Your app is live at `random-name.netlify.app`

**Custom URL:** Site Settings → General → Site name → change to `saferoutes-wb` → URL becomes `saferoutes-wb.netlify.app`

**To update:** Go to Deploys tab → drag new `index.html` onto the deploy zone. URL stays the same.

### GitHub Pages (Alternative — Free)

1. Create a new GitHub repository
2. Upload `index.html` to the root
3. Go to Settings → Pages → Source: `main` branch → root folder
4. Your app is live at `yourusername.github.io/repo-name`

### Cloudflare Pages (Best Performance in India)

1. Connect GitHub repository to Cloudflare Pages
2. No build command needed — static site
3. Cloudflare has edge nodes in Mumbai and Chennai for low latency

---

## ⚙️ Configuration

All data is embedded in the HTML file. To customise:

### Add a Police Station
In the `const PS = [...]` array, add:
```js
{ n: "Station Name PS", lat: 22.1234, lng: 88.5678, ph: "03456-789012", wp: "03456789012" },
```

### Add a Risk Zone
In the `const ZONES = [...]` array (Kolkata street-level), add:
```js
{
  n: "Area Name",
  lat: 22.5678, lng: 88.3456, r: 600,        // radius in metres
  dayRisk: 'low', nightRisk: 'medium',        // 'safe' | 'low' | 'medium' | 'high'
  crimes: ["Crime type 1", "Crime type 2", "Crime type 3", "Crime type 4"],
  tip: "Safety advice for this area.",
  icon: "⚠️"
},
```

For a WB district zone, add to `const WB_ZONES = [...]`:
```js
{
  n: "District Name",
  lat: 23.5000, lng: 88.2000, r: 30000,      // radius in metres (district scale)
  risk: 'high',                               // static risk level
  crimes: ["Documented crime 1", "Documented crime 2"],
  tip: "District-level safety advice.",
  icon: "⛔"
},
```

---

## 🔒 Privacy

- **No data is collected, stored, or transmitted to any server**
- Location data stays on the device — never sent anywhere except when the user explicitly taps a share button
- No analytics, no cookies, no tracking
- No user accounts or sign-up required
- All geocoding requests go directly to OpenStreetMap's Nominatim servers (no intermediary)

---

## 📱 Browser Compatibility

| Browser | Platform | Status |
|---|---|---|
| Chrome 90+ | Android, Desktop | ✅ Full support |
| Firefox 88+ | Android, Desktop | ✅ Full support |
| Safari 14+ | iOS, macOS | ✅ Full support (Vibration API not available on iOS) |
| Samsung Internet | Android | ✅ Full support |
| WhatsApp Browser | Android/iOS | ⚠️ Location blocked — shows "Open in Chrome" prompt |
| Facebook Browser | Android/iOS | ⚠️ Location blocked — shows "Open in Chrome" prompt |

---

## 🤝 Contributing

Contributions welcome — especially:

- **More accurate risk zone data** with verified sources
- **Additional police station coordinates** for rural blocks
- **Translations** into Bengali (বাংলা) for wider reach
- **Offline tile caching** via Service Worker for areas with poor connectivity

To contribute:
1. Fork this repository
2. Edit `index.html` directly
3. Open a pull request with a description of what changed and why

---

## 📊 Data Accuracy Notice

Risk zone classifications are based on publicly available crime statistics and published research. They represent district-level and area-level patterns — not guarantees of safety or danger in any specific location. Data is updated periodically from NCRB annual reports. Users should exercise their own judgment and contact local police for the most current information.

The emergency helpline numbers and police station contacts are based on publicly available directories. Always verify contacts locally.

---

## 🆘 Emergency Contacts

| Service | Number |
|---|---|
| Police | **100** |
| Women's Helpline (WB) | **181** |
| National Emergency | **112** |
| Ambulance | **108** |

---

## 📄 License

MIT License — free to use, modify, and distribute with attribution.

---

## 🙏 Acknowledgements

- [Leaflet.js](https://leafletjs.com/) — the open-source mapping library that makes this possible
- [OpenStreetMap contributors](https://www.openstreetmap.org/) — for the map data and geocoding
- [CartoDB](https://carto.com/) — for the dark map tiles
- [NCRB](https://ncrb.gov.in/) — for publishing Crime in India reports annually
- Every woman who shared her experience — your safety is why this exists

---

*Safe Routes of West Bengal is a community safety tool. It is not affiliated with the West Bengal Police or any government body.*

