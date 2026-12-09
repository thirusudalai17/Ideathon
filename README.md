# Disaster Management Control Room

A single-page web dashboard to track disasters, relief shelters, resources and volunteers in one place. Built with plain HTML, CSS and JavaScript. No frameworks, no installs, no backend.

## Features

- **Dashboard**: live stats, risk map by zone, incidents-by-type chart, activity log
- **Incident management**: report, search, filter by severity, resolve, delete
- **Alerts**: red banner and beep for critical incidents, emergency broadcast button
- **Relief shelters**: occupancy bars, check-in and check-out, "full soon" warning
- **Resource inventory**: dispatch and restock, low-stock alerts
- **Volunteers**: registration with phone validation, zone assignment
- **Safety guide**: tips for Flood, Cyclone, Earthquake, Fire, Landslide, Tsunami
- **Emergency contacts**: one-tap call for 1070, 1077, 108, 101, 100, 181, 112
- **CSV report**: download all incidents
- **Offline and responsive**: works on mobile, supports dark mode
- **Auto-save**: data is stored in the browser (localStorage)

## Tech Stack

- HTML5
- CSS3 (CSS variables, grid, flexbox)
- Vanilla JavaScript
- Inline SVG for the map and chart

## Project Structure

```
disaster-management/
├── index.html
└── README.md
```

## How to Run

**Locally**

1. Download or clone this repo.
2. Double-click `index.html`.

**On GitHub Pages (no 404)**

1. Keep the file name exactly `index.html` in the repo root.
2. Go to **Settings → Pages**.
3. Under **Source**, choose the `main` branch and the `/ (root)` folder, then click **Save**.
4. Open `https://<your-username>.github.io/<repo-name>/` after a minute.

## Sample Data

The app opens with demo data so you can try every feature:

| Stat | Value |
|---|---|
| Open incidents | 3 |
| Critical | 1 |
| People affected | 2,150 |
| Shelter beds free | 840 |
| Volunteers | 3 |
| Low stock items | 1 (Drinking water) |

To reset to the demo data, clear the site data in your browser or run this in the console:

```js
localStorage.removeItem("dm_v1"); location.reload();
```

## How to Use

1. **Report an incident** in the Incidents tab (type, zone, severity, people affected).
2. Watch the **map and stats** update on the Dashboard.
3. **Check people into shelters** and **dispatch resources** as the situation changes.
4. **Assign volunteers** to affected zones.
5. Click **Send emergency broadcast** to alert all zones.
6. **Download the CSV** for reports.

## Customization

- Add or rename zones in the `ZONES` object in `index.html`.
- Edit safety tips in `TIPS` and contact numbers in `CONTACTS`.
- Change demo data in the `seed()` function.

## Limitations

- Data is saved only in your own browser, not shared between devices.
- The broadcast and alerts are simulated. No real SMS or notifications are sent.
- The map is a simplified zone view, not a real GIS map.

## Future Improvements

- Login for admin and volunteers
- Real map (Leaflet or Google Maps)
- SMS and push notifications
- Backend database for multi-user sync
- Tamil language toggle

## License

MIT License. Free to use and modify.
