# OrbitO

Radial habit & goal planner. Four tabs — Day, Week, Month, Year — plus a shared Extras checklist.

## Files
- `index.html` — the app
- `manifest.json`, `sw.js`, `icon.svg` — installable/offline support

## Run it
Open `index.html` in a browser, or for full install/offline support, serve the folder locally:
```
python3 -m http.server 5500
```
then visit `http://localhost:5500`.

## Deploy
Upload all four files together (same folder) to Vercel, GitHub Pages, etc.

## Notes
- Data is saved in the browser's local storage — per browser/device, not synced.
- Use **Backup** / **Restore** to move your data between browsers or devices.
- Day: today + yesterday editable · Week: this week + last week · Month: this month + last month.
