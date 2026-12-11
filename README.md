# Neonatal Department Leave Tracker – Work Plan (version 22)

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

## What changed in version 22

- Leave Tracker: printing **Who is away** gives each unit its own A4 page: Unit A on one page and Unit B on the next, each with its head of unit, how many of its doctors are away, and only its own doctors' leave. A unit with nobody away still gets its page, saying all its doctors are available. Doctors not in a unit get a third page only if any of them is away.

## What changed in version 21

- Work Plan: a new row goes in its place by position: a consultant with the consultants, an SR with the SRs, and so on. The position fills in from the doctor (from this month's or an earlier work plan) and can be changed before saving. Changing a row's position, or moving it to another station, also puts it in the right place.
- Work Plan: long positions such as CONSULTANT are made slightly smaller when the column is narrow, so the cell line never covers a letter. On a phone the form keeps its width and scrolls sideways.

## What changed in version 20

- The Leave Tracker now lists doctors **by unit** (Unit A, then Unit B, in the unit order): the "away by unit" summary, the Who is away table, the Planner, the Doctors tab and the doctor pickers. **By group** switches back to the old groups (Consultants, Group A–E) at any time.
- Doctors tab: Unit A and Unit B cards show the head of unit, and **Add doctor to Unit A/B** adds a doctor straight into that unit.

## What changed in version 19

- Work plan forms now have a **Head of Unit** signature next to the Head of Department: Unit A page – Dr. Anna Bindu John; Unit B page – Dr. Azza Tolba; LR/OT & PNW/ANW page – both. The unit heads come from the Unit doctors list.
- Leave From / Leave To on a form show only leave in that month (including leave that started the month before). A doctor available the whole month has no dates.
- **Unit doctors**: each name has **Move to Unit A/B** and **Remove** buttons (with undo). In the monthly work plan, a row can be moved to any station of either unit for that month (Station this month).
- Printing checked: every table stays inside the A4 page and text wraps inside its cell.

## What changed in version 18

- Unit A and Unit B doctor lists put in the department's order (Unit A: Anna Bindu John, Ahmed Tarek, Yasmeen Al Naqi …; Unit B: Azza Tolba, Ahmed Al Abad, Ebtesam Khudir …). Parakkal Xavier Cyril and Mona Alasumaie added to Unit A.

## What changed in version 17

- New name: **Neonatal Department Leave Tracker – Work Plan**.
- Two sections, switched at the top: **Leave Tracker** (dates, calendar, Who is away, Planner, All leaves, Doctors, Holidays, Save and transfer) and **Work Plan** (monthly work plan forms and unit doctors). The work plan still takes Leave From / Leave To from the Leave Tracker.
- **Unit doctors** are now fixed lists that stay the same every month (only the stations change on the monthly forms). Unit A starts with Anna Bindu John and Unit B with Azza Tolba, each marked Head of Unit; names only, numbered, both units on one A4 page. Tap a name to move it, make it head of unit or change its place. The Add doctor form also has a Unit field.
- Calendar short names tell similar names apart (for example Mohammed Haf. and Mohamed Ham.).

## What changed in version 16

- New **Work flow** tab for the monthly work flow forms (Unit A, Unit B, LR/OT & PNW/ANW), laid out like the printed forms.
  - November 2026 (from the Excel form) and December 2026 (from the signed paper form) are included as published months.
  - **Start next month** copies the latest month (stations, positions, doctors, notes). Leave dates fill in by themselves from the leaves entered; any row can have its own typed dates instead.
  - Tap a row to change the position, doctor, leave dates or notes; add, move or remove rows and stations; rename stations and page titles.
  - **Publish** keeps the month exactly as it was published, with its leave dates frozen, so past months stay available to view and print. **Unpublish to edit** reopens it.
  - **Unit doctor lists**: one A4 page each for Unit A and Unit B, by position, with each doctor's stations and notes.
  - **Print A4** prints the forms (one A4 page per unit) or the unit lists, whichever is on screen.
  - **Form header** changes the hospital lines and the Head of Department signature.
- Doctor names tidied for printing: Kareem Baiomy, Ahmed Shahin, Mostafa Ibrahim, Anna Bindu John, Parakkal Xavier Cyril, Mona Alasumaie.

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

Upload the new `index.html` over the old one. In `sw.js`, change `VERSION = 'leaves-v22'` to `'leaves-v23'` (and so on), and upload that too, so devices pick up the new version. Data saved on each device is kept.
