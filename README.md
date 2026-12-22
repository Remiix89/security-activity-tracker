Security Rounds Log
An installable web app (PWA) for security officers on iPhone and Android. Log patrol rounds, checkpoint inspections, indoor rounds with alarm recording, gate relief, and escorts with timestamped notes. Works offline, keeps data on the device, and prints reports to PDF or exports CSV.
No backend, no accounts, no build step. It is plain HTML, CSS, and JavaScript served as static files.
Features
Officer profile: Each officer enters their own name and ID on first launch. They appear in the header, on printed reports, and in CSV exports. The EDIT button changes them.
Patrol rounds: Start and stop timed rounds for Buildings 100–108, with a live clock (24-hour), elapsed timer, and timestamped notes.
Checkpoint inspections: Record doors, windows, parking areas, suspicious activity, and maintenance/safety results for each round.
Indoor rounds (YZ): Choose Response One or Two and Patrol One or Two, with start/stop times and notes. The ALARM button records a timestamped event tagged with the selected response.
Gate relief: Start and stop times for the North, South, East, and West gates.
Escorts: Start and stop times with timestamped notes.
History: Every entry is saved automatically. Unfinished rounds, reliefs, and escorts are restored after a page refresh.
Reporting: Preview and print or save the full log as a PDF, or export everything to CSV.
Offline: A service worker caches the app so it works without signal after the first load.
Files
File	Purpose
`index.html`	The entire app (markup, styles, and logic)
`manifest.webmanifest`	PWA metadata for installing the app
`sw.js`	Service worker for offline use
`icon-192.png`, `icon-512.png`, `icon-maskable-512.png`	Android and general app icons
`apple-touch-icon.png`	iPhone Home Screen icon
Deploy with GitHub Pages
Create a GitHub repository and upload all files from this folder to the repository root.
Go to Settings → Pages.
Under Build and deployment, choose Deploy from a branch, select `main` and `/ (root)`, then save.
After a minute or two the app is live at `https://<username>.github.io/<repo-name>/`.
The app must be served over HTTPS to be installable. GitHub Pages provides this automatically. Opening `index.html` directly from a phone's file storage will not install it.
Install on a phone
iPhone (Safari): open the URL, tap Share → Add to Home Screen.
Android (Chrome): open the URL, tap the menu, then Install app (or Add to Home screen).
Always launch it from the Home Screen icon. On iPhone, the Home Screen app keeps its own storage, separate from Safari.
Data and privacy
All data is stored in the browser's `localStorage` on each officer's own device. Nothing is sent to a server.
There is no company-wide view. Each phone holds only that officer's log.
Deleting the app or clearing browser data erases the log. Export CSV regularly for backups.
One install holds one officer's log. Avoid sharing a phone between officers.
The site is publicly reachable at its URL. It contains no secrets, but anyone with the link can open the app.
CSV export
The export starts with the officer's name and ID, then lists patrol rounds with checkpoint results and notes. Indoor rounds, gate relief, and escorts follow as labeled blocks. The file downloads as `security-rounds-log-<ID>.csv`.
Updating the app
Edit `index.html` and push the change. To make sure installed phones refresh their cached copy, increase the version in `sw.js`:
```js
const CACHE = 'rounds-log-v3'; // change to v4, v5, ...
```
Customizing
Buildings: change the array length in `buildings=Array.from({length:9},...)` in `index.html`.
Checkpoint items: edit the `CHECKS` array.
Gates: edit the `GATES` array.
Colors: edit the CSS variables at the top of the stylesheet (`--red`, `--red2`, and so on).
Browser support
Current versions of Safari on iOS and Chrome on Android. Desktop Chrome, Edge, Firefox, and Safari also work.
