# Neonatal Department Leaves Tracker (version 15)

Pick any dates and the app shows how many doctors are away, who they are, and how many are away on each day. It covers November 2026 to December 2027 and starts with the 54 doctors and 23 leaves from the Excel planner.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole app, including the starting data |
| `sw.js` | Makes the app work offline |
| `manifest.webmanifest` | Lets you add it to the iPad or Mac home screen / Dock |
| `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`, `apple-touch-icon.png` | App icons (NICU monitor) |

## Put it on GitHub Pages

1. On github.com, create a new repository, for example `neonatal-leaves` (Public).
2. Click **Add file → Upload files**, drag in all the files (this README too), then **Commit changes**.
3. Go to **Settings → Pages**. Under *Build and deployment*, choose **Deploy from a branch**, branch **main**, folder **/ (root)**, then **Save**.
4. After a minute the app is live at `https://YOUR-USERNAME.github.io/neonatal-leaves/`.

On the iPad, open that link in Safari, tap **Share → Add to Home Screen**. On the Mac in Safari, use **File → Add to Dock**.

## Where the data is kept

Changes are saved in the browser on each device. Nothing is sent anywhere, so the Mac and the iPad each keep their own copy.

- Open the **Save and transfer** tab to save a backup file, send it to another device, load it there, or copy and paste the data between the Mac and iPad.
- Make a backup now and then. Clearing Safari's website data deletes what is saved.

## How days away are counted

Working days are Sunday to Thursday. A doctor counts as away from the day after their last working day before the leave, until the day before they are back at work:

- Leave ends on Thursday → back on Sunday, so Friday and Saturday count as away.
- Leave starts on Sunday → last working day is Thursday, so the Friday and Saturday before count as away.
- If a public holiday sits next to the leave, it counts as away too, and the doctor returns on the first official working day.

The **Holidays** tab lists Kuwait public holidays for the period. The Islamic ones are expected dates. Edit them when the Civil Service Commission announces the official days, and the counts update.

## Groups

| Group | Doctors |
|---|---|
| Group A | old A and old B together |
| Group B | old C + Omar Fathi |
| Group C | old D + Wafaa El Sayed, Mohamed Maatouk |
| Group D | old E + Ahmed Shahin, Mostafa Ibrahim, Ibrahim Abdallah |
| Group E | the rest of old F + old G |

Data already saved on a device is regrouped this way the first time the new version opens.

## What changed in version 15

- In every table, all headings (including Days and Notes) and all cells sit in the middle; only doctor and holiday names stay left-aligned.

## What changed in version 14

- **Print** (in "Who is away") prints one clean A4 portrait page: title, dates, how many are away, the print date and the table with lines. The calendar and buttons are left out.

## What changed in version 13

- "Who is away" now has exactly the same columns and look as "All leaves": Start (official, actual), Return (official, actual), Days, Notes.

## What changed in version 12

- Table text sits in the middle of each cell; dates and days are centred.

## What changed in version 11

- Tables (Who is away, All leaves, Holidays) have lines around every cell and a dark header row, like the Excel sheet.

## What changed in version 10

- **Official** dates are exactly the dates entered for each leave (start and return).
- **Actual start** = the last working day before the leave (leave starting Sunday → Thursday).
- **Actual return** = the first working day after the official return (Thursday → Sunday; later if a public holiday is in between).
- Dates in colour have a weekend or public holiday in between.

## What changed in version 9

- **Who is away** is a plain table: Doctor, Leave starts (official), Return (official), Days, Return (actual), Notes.
- **All leaves** has no group column and shows Leave starts (official / actual), Return to work (official / actual), Days and Notes. Dates in colour are where actual and official differ.
  - Official = the dates written on the leave; official return = the day after the last day of leave.
  - Actual start = the first day away, counting a weekend or public holiday just before the leave.
  - Actual return = the first working day back.
- The list of names under the calendar is gone (the names are already in the day boxes and the table).
- The Planner no longer shows light green boxes for weekends next to a leave.

## What changed in version 8

- New app icon: a NICU bedside monitor with a heartbeat line, a date and a row of days with leave days in green.

## What changed in version 7

- New **Save and transfer** tab:
  - **Save backup file**: one file with all doctors, groups, leaves and holidays.
  - **Send backup**: opens the share menu (AirDrop to the iPad or Mac, WhatsApp, email).
  - **Load a backup**: on the other device, choose the file; it replaces the data there, with undo.
  - **Copy all data / Paste data**: copy on one device, paste on the other (works across Mac and iPad with the same Apple ID).
  - **For Excel**: download all leaves as CSV, or copy them to paste into Excel.
  - Shows when the last backup was made and warns when there are changes since.

## What changed in version 6

- Name colours in the calendar: green = on leave, orange = away only because a weekend or holiday is joined to the leave.
- Smaller day boxes; the number in each box is how many doctors are away.

## What changed in version 5

- Day boxes show short names (first name and first letter of the second name, for example "Mohammed H.") in a smaller font. If two doctors in the same box would look the same, more letters are added. Tap a day for full names.

## What changed in version 4

- Each day in the calendar lists the names of the doctors away. A grey name means the doctor is away only because a weekend or holiday is joined to the leave.
- New light colours: weekends (Friday and Saturday) light purple, public holidays light yellow with the holiday name, leave in light green.
- **Remove doctor** button at the top, and a Remove link next to every doctor in the Doctors tab. You can undo straight after.
- Mahmoud Salah removed.

## Updating the app later

Upload the new `index.html` over the old one. In `sw.js`, change `VERSION = 'leaves-v15'` to `'leaves-v16'` (and so on), and upload that too, so devices pick up the new version. Data saved on each device is kept.
