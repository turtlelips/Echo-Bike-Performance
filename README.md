# Echo Bike Live — no-Xcode prototype (v0.3)

A self-contained HTML web app for Rogue Echo Bike V3 FTMS using Web Bluetooth.

## Confirmed hardware

- Echo Bike advertising as `ECHO_BIKE_024826`.
- BLE Fitness Machine Service: `0x1826`.
- Indoor Bike Data characteristic: `0x2AD2` (notifications).
- User captured packets using nRF Connect:
  - `DE0B 1D09 0000 4E00 0000 5101 0054 0000 0003 0000 0000 7F41 00`: 84 W, 39 RPM, 127 BPM, 337 m, 23.33 km/h, 3 kcal, 65s.
  - `DE0B 9C08 0000 4A00 0000 1403 004B 0000 0007 0000 0000 7E88 00`: 75 W, 37 RPM, 126 BPM, 788 m, 22.04 km/h, 7 kcal, 136s.

## Use on iPhone without a Mac

1. Install Bluefy (Web BLE Browser) from the iOS App Store.
2. Publish `index.html` to HTTPS hosting, such as free GitHub Pages (instructions below).
3. Open **the HTTPS address inside Bluefy**, not Safari or ChatGPT.
4. Exit nRF Connect and disconnect from the Echo Bike in other apps.
5. Wake the Echo Bike console, enable its Bluetooth connection mode, select **Connect bike**, then select `ECHO_BIKE_024826`.
6. Verify the watts/cadence/heart-rate change while pedaling.
7. Start recording. Optionally run 10 × 20s work / 100s rest. After the session, stop recording and export CSV.

### GitHub Pages from iPhone

1. Sign in at github.com and create a **public** repository (e.g. `echo-bike-live`).
2. Inside the repository, choose **Add file** > **Upload files** (GitHub's mobile browser may need desktop-site view). Select this **index.html** file from your Files app. Commit it to `main`.
3. Open repository **Settings** > **Pages** > **Build and deployment** > **Deploy from a branch** > `main` / `/(root)` > **Save**.
4. Once GitHub Pages publishes, your address has the form `https://YOURUSERNAME.github.io/echo-bike-live/`.
5. Open that address in **Bluefy**.

GitHub Pages hosts only the app's HTML/JS. Workout data is processed in the browser and not uploaded to GitHub.

## Features

- Independent FTMS characteristic subscription (`startNotifications`).
- Live watts, cadence, heart rate forwarded by the bike, distance, speed, kcal and elapsed time.
- Last 90s charts; packet arrival rate and hex packet diagnostics.
- Record all arriving packets with millisecond timestamps; export raw samples CSV. Use the separate **Export splits CSV** button for interval summaries.
- Configurable interval program (default 10 rounds, 20s sprint, 100s recovery); interval CSV contains avg/peak watts, average RPM, end BPM and number of packets.
- LocalStorage crash recovery of recorded packets (best effort; export CSV as reliable backup).
- Demo mode, which simulates a bike stream and supports recording/export.

## Limitations

- No real on-bike test yet; validated FTMS parser against two actual captured packets.
- Safari iOS does not support the Web Bluetooth API natively. Use Bluefy over HTTPS.
- Bluetooth communication may be interrupted when iOS locks the display or backgrounds Bluefy; keep the page in the foreground with screen awake while recording.
- If Bluetooth drops, the recording stops so it does not continue to log old/stale values.
- Averages are arithmetic averages of **received samples**, not time-weighted averages. Packet gaps can bias interval results; packet_count helps flag inadequate data.
- Calories reported by the bike are the console's estimate, not directly measured metabolic energy.
- Only works with the bike's FTMS-forwarded heart rate. This version does not yet connect to a separate BLE chest strap.
- On some versions of iOS Bluefy's CSV download behavior can vary; use Bluefy's Download Manager and Files app.
- Interval timers use local wall time and assume the browser is active. If iOS backgrounds the app, intervals can be skipped or sparsely sampled.

## Security and privacy

This app includes no external scripts, network requests, analytics, or server-side storage. A public GitHub Pages URL exposes the app source, **not** your workout data. CSV exports are local downloads. Browser localStorage snapshots stay on-device unless you choose to share them.
