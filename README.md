# Personal Work Tracker

Personal income, expense and working-hours tracker. Plain HTML/CSS/JavaScript, no login, no server. Data stays in your browser (localStorage). Not affiliated with Lalamove.

## Files (upload all of them, in the same folder)
| File | Purpose |
|---|---|
| `index.html` | The whole app (design, logic, icons) |
| `manifest.webmanifest` | Home Screen app settings |
| `sw.js` | Offline use after the first visit |
| `apple-touch-icon.png`, `icon-192.png`, `icon-512.png` | App icons |

## Deploy free on GitHub Pages
1. Create a free account at github.com.
2. Tap **+** → **New repository**. Name it e.g. `work-tracker`, choose **Public**, create it.
3. **Add file → Upload files**, select all the files above (unzipped), then **Commit changes**.
4. **Settings → Pages**. Source: **Deploy from a branch**, Branch: **main**, folder **/(root)**, **Save**.
5. Wait a few minutes. Your address is `https://YOUR-USERNAME.github.io/work-tracker/`.

The code is public, but your records are not in it: they stay on your phone.
To update later, upload the new `index.html` to the same repository.

## Run and test on iPhone
1. Open the address in **Safari**. The first visit needs internet.
2. Quick check: enter gross 150, fuel 30, food 10. Net must show **RM110.00** and progress **110%**.
3. Delete the test record (tap the day → Padam) before real use.

To try it on a computer first: run `python3 -m http.server` in this folder and open `http://localhost:8000`.

## Add to Home Screen
1. In Safari, open your address.
2. Tap **Share** → **Add to Home Screen** → **Add**. If you see "Open as Web App", leave it on.
3. **Always use this icon.** The icon and the Safari tab keep **separate data**. If you already entered records in Safari, export a backup there and restore it in the icon app.

## Data and backup
- Data belongs to one browser and one web address. It does **not** sync between devices.
- Clearing website data, deleting the Home Screen app, changing the address (e.g. renaming the repository) or losing the phone loses access to it. Safari may also remove data for sites not visited for a while.
- Weekly: **Tetapan → Eksport sandaran (JSON)** → **Save to Files** (iCloud Drive). The app reminds you after 7 days.
- Restore: **Tetapan → Pulihkan dari sandaran**. It replaces everything, after you confirm.

## Alarms
A website cannot ring when it is closed. In-app reminders and notifications work only while the app is open. Use the iPhone **Clock** app (Alarms → + → time → Repeat → Label → Save), or **Tetapan → Tambah ke Calendar** for daily calendar alerts (if the file does not open in Calendar, use Clock). Adding it twice may create duplicates.

## Save a report as PDF
**Laporan → Cetak / Simpan PDF**. In the print preview, pinch outward on the page, then **Share → Save to Files**. If nothing happens in the Home Screen app, use **Kongsi fail laporan**, open that file in Safari, and print from there.

## How figures are calculated
- Total expenses = fuel + food + other. Net = gross − total expenses (subtracted once).
- Progress = net ÷ target for that day. Changing "today onwards" keeps older days' targets.
- A working day has an income record or a finished session. Average and target rate are per working day.
- A session belongs to the date it **started** (22:00 to 02:00 counts on the first date). Enter night-shift money under the same date.
- Rest days are only the ones you mark. A marked day with work counts as a working day.
- Weeks run Monday to Sunday.

## Test checklist (on your iPhone)
**Income and expenses**
- [ ] 150 / 30 / 10 / 0 gives expenses RM40.00, net RM110.00, 110%
- [ ] Second record on the same day is added to the totals
- [ ] Negative or letter amounts are rejected
- [ ] Expenses larger than gross show a loss
- [ ] Edit and delete update dashboard, history and reports
- [ ] "Today only" target does not change other days

**Clock In/Out**
- [ ] Clock Out is disabled before Clock In; Clock In is disabled during a session
- [ ] Timer is still correct after closing and reopening the app
- [ ] A session from 22:00 to 02:15 shows 4j 15m
- [ ] Times can be corrected; overlapping times are rejected

**Reports, history, rest days**
- [ ] Daily, weekly and monthly totals match your records
- [ ] Arrows move between periods
- [ ] Search and date filter work
- [ ] Rest day appears blue on the calendar and can be edited or removed

**Export and backup**
- [ ] CSV opens in Numbers or Excel with correct totals
- [ ] PDF print preview shows the report on a white page
- [ ] Export backup → Delete All (type PADAM) → Restore returns everything
- [ ] A wrong file is refused and current data is unchanged
- [ ] With Airplane Mode on, the app still opens
