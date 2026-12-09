# 🛡️ Disaster Management Control Room

A real-time, bilingual (English / தமிழ்) disaster management dashboard built as a single HTML file. It helps a control room monitor incidents, warn citizens, manage shelters and resources, and coordinate volunteers, with an SOS button that shares the citizen's live location.

**Live demo:** https://thirusudalai17.github.io/Ideathon/

---

## ✨ Features

### Emergency response
- 🆘 **SOS button** with GPS live location. The nearest free volunteer is auto-assigned, and the control room gets a red banner, siren and notification.
- 📡 **Live location tracking**: the SOS pin moves on the map as the person moves (can be stopped anytime).
- ✉️ **Essential needs request**: medical, water, food, rescue or shelter. The nearest matching volunteer is messaged with the location, plus ready SMS and WhatsApp links.
- 📢 **Emergency broadcast**: send an official warning to all zones or one zone, using ready templates or a custom message.
- ⛈️ **Automatic weather alerts** (Open-Meteo API): heavy rain, strong wind, thunderstorm and extreme heat trigger a banner, siren and browser notification.
- 🌐 **Cross-device alerts**: SOS, live location and broadcasts reach other open dashboards through a free ntfy.sh relay.

### Control room
- 📊 Dashboard with live counters (incidents, critical cases, people affected, free beds, volunteers, low stock)
- 🗺️ Live risk map (Leaflet + OpenStreetMap) with severity colours, people-affected sizing, SOS pins and shelters
- 🧠 **Smart risk analysis**: per-zone risk score with a suggested action (evacuate, deploy, monitor) and water stock duration estimate
- 🚨 Incident reporting with priority score (severity, people affected, vulnerable people), search, filters, resolve and delete
- 🏠 Relief shelters with check-in / check-out, occupancy and full warnings
- 📦 Resource inventory with dispatch, restock and low-stock warnings
- 🤝 Volunteer registration and management, with skill-based auto-match
- ✅ "I'm safe" check-in list
- 🛡️ Safety guide (before / during / after) for flood, cyclone, earthquake, fire, landslide and tsunami
- ☎️ One-tap emergency contacts (1070, 1077, 108, 101, 100, 181, 112)
- ⬇️ CSV incident report download

### Experience
- ▶ **Judge demo** button: runs a scripted storm alert, SOS, volunteer assignment and shelter check-in
- 🌍 Full Tamil / English toggle
- 🌙 Dark and light themes, animated background, responsive for phone and desktop
- 💾 Auto-save with LocalStorage

---

## 🧰 Tech stack

| Layer | Used |
|---|---|
| Frontend | HTML, CSS, vanilla JavaScript (single file) |
| Map | Leaflet 1.9.4 + OpenStreetMap tiles |
| Weather | Open-Meteo API (no API key) |
| Real-time relay | ntfy.sh (Server-Sent Events) + BroadcastChannel for same-browser tabs |
| Storage | Browser LocalStorage |
| Location | Browser Geolocation API |

---

## 🚀 Run locally

1. Download `index.html`.
2. Open it in Chrome or any modern browser.

No build step or installation needed. Internet is required for the map, weather and cross-device alerts.

## 🌐 Deploy on GitHub Pages

1. Put `index.html` in the **root** of the repository (exact file name `index.html`).
2. Go to **Settings → Pages**, choose branch `main` and folder `/ (root)`.
3. Wait 1-2 minutes and open `https://<username>.github.io/<repo>/`.

> Live GPS works only on **https** pages, which GitHub Pages provides. Allow **Location** for the site in your browser.

---

## 🧪 How to try it

1. Open the **Overview** tab and tap **▶ Judge demo** to see the full flow.
2. Tap the floating **SOS** button, allow location, then press **Send SOS now**.
3. Open the site on a second phone or laptop. The SOS appears there too (header shows `● LIVE · online`).
4. Tap **தமிழ்** to switch the language.
5. Try **Emergency broadcast** and **Simulate storm**.

---

## ⚠️ Limitations

- There is **no backend or database**. Data is stored per browser, and cross-device sync uses a public relay topic, which is suitable for demos only.
- SMS and WhatsApp open a pre-filled message that the user must send, because browsers cannot auto-send them.
- The risk analysis is **rule-based**, not a machine learning model.
- There is no login or authentication yet.
- Map tiles, weather and cross-device alerts need an internet connection.

## 🔮 Future scope

- Firebase / Supabase backend with authentication and roles (citizen, volunteer, officer)
- Real SMS and push alerts (Twilio / FCM)
- Machine-learning flood and cyclone prediction
- Offline-first PWA with service worker
- Evacuation route planning and missing-persons tracking
- Integration with official IMD and NDMA alert feeds

---

## 📁 Project structure

```
Ideathon/
├── index.html   # entire application (HTML + CSS + JS)
└── README.md
```

## 👤 Author

**thirusudalai17**, built for an ideathon / hackathon.

## 📄 License

Open for learning and hackathon use. Add a license of your choice (for example MIT) before reuse.
