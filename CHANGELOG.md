# Reliability App — Changelog

**Repository:** GitHub → GitHub Pages (lcy2reliability-dev.github.io/reliability-app)
**Platform:** Single-page HTML app with Firebase Realtime Database
**Site:** LCY2, Tilbury
**Maintained by:** Tittus Streuti (strtt)
**Note:** From v1.04 onward, changes are made via Aki, working from a copy in `Reliability App - AKI/`. The Quick-built file is kept untouched as a fallback. Every app change is logged here in parallel — version bumps reflect feature changes; bug fixes are noted under the version they were fixed in without a version bump unless bundled with a feature change.


## v1.30 — 2026-10-22

**Status:** Built and verified in the working copy (clean bun build, LF-only, tested on a phone-sized screen with a stand-in database). Includes everything in v1.29, so upload this one file. No migration: messages use two new Firebase nodes, `messages` and `messageLog`, and announcements one more, `announcements`; nothing existing is changed.
**Update 2026-10-23:** admin **Announcements** added to this same build. The version number stays 1.30 (see the Announcements section below).
**Update 2026-10-28:** the small **trend line** on job cards and route search results is now tappable and opens a full chart with temperatures and dates (see the Trend pop-up section below). The version number stays 1.30.
**Update 2026-10-29:** a **design refresh** for the whole app, in the style of Apple's website. Same colours and the same Amazon RME logo (see the Design refresh section below). The version number stays 1.30.
**Update 2026-11-02:** **search by model**. Type an equipment model (for example 2325) in the search box to get every position with that model, listed last after routes, positions and parts (see the Search by model section below). The version number stays 1.30.
**Update 2026-11-04:** **Ambient tick and blank readings**, **no duplicate jobs**, the **search suggestions close** when you tap elsewhere, and **photo zoom** follows your fingers (see the Ambient, blanks and duplicate jobs section below). The version number stays 1.30.
**Update 2026-11-04 (later):** a **full code audit**: fixes for offline readings, editing and removing jobs, PM batches, admin renames that could overwrite another record, part lookup by APN, and sign-in, plus unused code removed (see the Full code audit fixes section below). The version number stays 1.30.
**Update 2026-11-09:** admins can **reset a CBM alert** from Open Alerts: disregard a bad reading, start a new baseline (the next 3 readings set the median), or acknowledge a genuine reading. Every reset is logged, shown on the route and can be undone (see the Reset a CBM alert section below). The version number stays 1.30.
**Update 2026-11-16:** **sign-in fixes**. Messages, the Forgot PIN box and the spinner now show on the sign-in screen (they were hidden behind it), and a removed user can come back with Set up your login using the same email and PIN (see the Sign-in fixes section below). The version number stays 1.30.
**Update 2026-11-19:** **audit fixes, batch 1**: messages, dialogs and the spinner now show on top of every screen; the chat button and sync pill show on detail pages; messages stay up long enough to read and never cover a button; a double tap cannot save twice; Edit Reading and Reset alert keep what was typed; photos are shrunk before the size is checked; sign-in no longer stalls on a bad signal; offline saves are honest; and a save that worked no longer reports "Error" (see the Audit fixes, batch 1 section below). The version number stays 1.30.
**Update 2026-11-19:** **audit fixes, batches 2 to 4**: the phone Back button closes what is on top, one thing at a time, and only leaves the app from Home; delete wording says items go to Recently Deleted for 7 days; Restore puts a part back in its Repair Kits; removing a shared job says who else loses it; admins cannot lock the team out; role changes and removal reach the phone straight away; techs who have not confirmed their email see why and get a Resend link; Forgot PIN is honest when there is no signal; plus phone layout, tour, job drag, done-job and Bin Location fixes (see the Audit fixes, batches 2 to 4 section below). The version number stays 1.30.
**Update 2026-11-23:** **small tidy-up**: the app logo (top left, takes you Home) is easier to tap, and two help lines now match how the app works (see the Small tidy-up section below). The version number stays 1.30.
**Update 2026-11-23 (later):** a **phone cache** for positions, parts and routes, so they download only when something has changed; **Last replaced on the part page**; and **Jobs refresh** when you come back to the app or after 4am (see the Phone cache, Last replaced on parts, Jobs re-sync section below). The version number stays 1.30.
**Update 2026-11-26:** **screenshots are admin-only**. Technicians can no longer add or replace a screenshot on a position or route; instead they tap **Request review** (or **Request a screenshot** where there is none) and every admin gets a message with a button that opens that position or route (see the Screenshots admin-only, Request review section below). The version number stays 1.30.
**Update 2026-12-01:** **no screenshot section where there is no SCADA map**: sorter carriers and the CBM.ULTS.124 air compressors, their tank and the route no longer show a screenshot, a "missing, click to add" link or Request review (see the No screenshot on carriers and compressors section below). The version number stays 1.30.
**Update 2026-12-01 (later):** **sorter shorthands in search**: **SL2** lists the shoe sorter lanes and **SC3** lists crossbelt sorter 01 with its carrier trains, manual inducts, takeaways and lane (see the Search SL2 and SC3 section below). The version number stays 1.30.
**Update 2026-12-02:** **parts shared by model**: a position's page now lists the parts used on the other positions with the same model, and links turn black once 3 different work orders on any position of that model back them (see the Parts shared by model section below). The version number stays 1.30.
**Update 2026-12-09:** **decimal point on the step-by-step keypad**: 3, 8, `.`, 3 now gives 38.3 and the dot shows as soon as it is pressed. Until now the `.` key blanked the box, so only the digits typed after it were kept (see the Step-by-step decimal point section below). The version number stays 1.30.
**Update 2026-12-16:** **only hot readings alarm**: a thermal reading now raises an anomaly flag or Open Alert only when it is more than 10°C ABOVE the component's median. A cooler reading never alarms; if it is more than 10°C below, a grey "was it running? If not, tick Ambient" note shows under the box (not an alert). Ambient wording now also covers equipment that isn't running. The standard is now cited correctly as ISO 18434-1 (see the Only hot readings alarm section below). The version number stays 1.30.

### Messages between users
- **New 💬 chat button at the bottom right** of the main screens (also **Messages** in the menu under Tools). A red number shows how many messages you have not read.
- **Technicians message one person at a time.** Tap **New message**, filter by name or login, tap the person. Any active user can be messaged (removed users are left out).
- **Admins can also send a group message:** tap **Group message**, tick **Everyone** or the people you want, write it and send. It goes out in one write, so everyone gets it or nobody does. Each person gets their own copy.
- **Replies to a group message go only to the admin who sent it**, never to the whole group. The reply box says so, and the admin sees the reply in their normal one-to-one conversation with a quote of the group message.
- **Admins see who has read a group message** ("Read by 9 of 14", plus who has not read it yet). In a one-to-one conversation the sender sees **Sent** or **Read** under each message.
- **In-app notifications only:** a new message pops up above the chat button while the app is open (tap it to read, or ✕ to dismiss; phones that support it give a short buzz). When you log in with unread messages, the pop-up tells you how many. Nothing is sent by email or push.
- **Opening a conversation marks it as read.**
- **4am sweep:** read messages are deleted at the next daily 4am cutoff, the same rule as completed jobs. Unread messages carry over until they are read.
- **Message Log (admins, menu → Tools):** a copy of every message, written in the same save as the message itself, so it can never be missed. It is kept after the 4am sweep and after a user is removed. Filter by person or by text; a group message shows as one row with its read count. Entries older than 12 months are removed automatically (same retention as the Activity Log). The inbox and Help page tell users that admins keep this copy.
- Sending is written to the audit log (`sendMessage`); the message text itself is only in the Message Log.
- Messages are up to 1,000 characters. Ctrl+Enter sends on a computer.
- On a phone the messages panel fills the screen; on a computer it opens as a window in the bottom-right corner. Browser Back goes from a conversation to the inbox, then closes the panel. Escape closes it.

### Announcements (admin broadcast pop-ups) - added 2026-10-23, still v1.30
- **An admin can send an announcement to everyone.** It pops up full-screen the **first time each person opens the app after it is sent** (or straight away if they already have the app open), and stays until they tap **Got it**. After that it does not come back for them.
- **Where:** menu → Tools → **Announcements** (admins also get an **Announcement** button in the Messages inbox). Write an optional title and the text (up to 1,000 characters), choose how long it stays live (7, 14, 30 or 90 days; 30 is the default) and tap **Send to everyone**. A confirm box shows exactly what will pop up and how many people will get it.
- **Admins see who has seen it:** each announcement shows "Seen by 9 of 14" and a "Not seen yet" list of names, updating live. **End now** stops it popping up for anyone who has not seen it yet (people who already saw it are not affected, and it stays in the list as Ended). Past ones show Active, Ended or Expired.
- **Everyone** can re-read the active announcements under **Announcements** in the menu (Tools). Ended and expired ones are hidden from technicians.
- **Seen is remembered per person, not per phone:** the tick is saved against the person's login in the database, and also on the device, so a shared phone shows each person their own, and a failed save can never make it pop up again and again.
- **It never pops up at a bad moment:** not behind the sign-in screen, not in the middle of the tour or a confirm box, and not over a half-typed entry (it waits until the box is empty). Escape does not close it; **Got it** does. If several are waiting they show together, oldest first, with one **Got it**.
- **The sender does not get their own pop-up.** Sending and ending are written to the audit log (`sendAnnouncement`, `endAnnouncement`); the audit entry has the title and length, not the text.
- Announcements are plain text (anything typed is shown as text, never as formatting). Records older than 12 months are removed automatically when an admin signs in.
- Also added: a **What's New** bullet, an **Announcements** card in Help & Reference, an admin Help line and an FAQ entry. The What's New banner itself is not re-shown to people who already dismissed it (the revision stays 1.30.0); the pop-up is the notice.

### Linked parts: orange until enough bookings back them - added 2026-10-26, still v1.30
- **Parts linked automatically from APM bookings (the weekly database update) now show in orange until the same part has been booked against the same position on 3 different work orders.** At 3 or more it turns normal black. Orange means "treat with caution": one wrong booking could have caused the link. The app still lists the part either way.
- **Where it shows:** the parts table on a position's page, Linked Parts on a position (page and Edit screen), and Linked Positions on a part (page and Edit screen). A short key explains the colour under any list that has an orange row. On a computer, hovering an orange row shows how many work orders back it; on the Edit screens the count is written under the row.
- **Links a technician adds by hand are never orange.**
- **No migration and no new version number.** The weekly job writes two small fields on each link (`unconfirmed`, `woCount`) and flips them itself when the third work order arrives; the threshold of 3 is a setting in that job (`confirm_wos`), not in the app. Until this build is uploaded the old app simply ignores the two fields.

### Last replaced: when each linked part was last booked - added 2026-10-26, still v1.30
- **New "Last replaced" card directly under Linked Parts on a position's page.** One row per linked part: name (the comment, else the description) over its APN, the date it was last booked in APM with "x months ago" under it, and how many times it has been booked there. Newest first; parts with no booking are last.
- **The date is the day the APM work order was completed.** Tap a row to see every date with its work order number (newest first).
- **Hand-made links get the date too.** "No APM record" is shown only when no booking of that part on that position was found in APM (tap the row for the explanation). On 2026-10-26 that is 164 of the 493 hand-made links: no booking on an FWO, or only bookings that were returned to stock. Bookings on other kinds of work order (repair, PM) are not looked at.
- **Only bookings that count for linking count here:** a work order where the part was returned to stock (any negative line) is ignored, the same as for linking.
- **Orange links stay orange** in this card, with the same short key underneath.
- **Plain table, fits a phone** (3 columns, rows at least 48px high). If the dates cannot be read the card is left out rather than showing a wrong "No APM record".
- **No migration and no new version number.** The weekly job writes a new database node `replaced/{position}/{APN}` = `"2025-12-23:1050942308,..."` and keeps it up to date itself (every Wednesday run, or `run.py --replaced-only --go`). First fill 2026-10-26: 6,859 position + part pairs on 2,099 positions, read back with 0 differences; undo with `undo.py <run> --repl`. Until this build is uploaded the old app simply ignores the node. The app reads one small node when a position page opens.
- Help (Linking parts) has one new line about it. Not shown on a part's page or on station (belt) positions yet.

### Linked Parts: columns reordered for the phone - added 2026-10-26, still v1.30
- **The Linked Parts table on a position's page now reads: Observations, Class, APN, Bin, Description, Qty, Criticality** (was APN, Class, Bin, Qty, Description, Criticality, Observations). The comment and the part identity come first, so on a phone they are on screen before any sideways scrolling; Qty and Criticality are now at the far right.
- Sorting (tap a heading) and the filter boxes under the headings follow the new order. Bin still sorts as a bin code. Colours (orange links) and the APN link to the part page are unchanged.
- Only this table changed. The Edit screen lists, the Parts Associated table and the station belts view keep their layout.

### Crossbelt carriers - added 2026-10-27, still v1.30
- **258 carrier positions, CARRIER.SC.001 to CARRIER.SC.258,** taken from APM. A carrier's page shows its **Train** (tap to open), the carrier it **Joins** (odd carriers: swivel joint to the axle of the carrier before; even carriers: axle to the swivel joint of the carrier after; 1 and 258 join, so the loop closes) and **< Carrier / Carrier >** buttons to step along the sorter (258 goes on to 1). Notes say Primary or Secondary carrier (primaries: 1, 17, 33).
- **Trains CB.SRT.01.CARR.01 to .16 hold 16 carriers each** (CARR.16 = 241 to 256). APM files carriers 257 and 258 under CARR.16 as well; the app puts them in a new app-only train **CB.SRT.01.CARR.17**, so every train page lists the right carriers. CARR.16's notes say so.
- **New "Carriers in this train" card on a train's page:** a numbered button per carrier (blue border = primary).
- **Pick a carrier on the train page (update 2026-10-27):** tapping a carrier number in **Carriers in this train** now shows that carrier's own parts and when each was last replaced, right there in the card (Part, Last replaced, Times; same as the carrier's own Last replaced card). Tap a row for that carrier's dates and work orders only. **Open carrier 003 >** opens the carrier's page. A train opens on its first carrier (e.g. 001); the **All** button and the whole-train summary have been removed. The picked carrier is remembered when you come back to the train.
- **No Last replaced card on a train page any more;** the Carriers card covers it.
- **Every carrier gets its standard parts:** 59584 Carrier body on all, 59997 Swivel joint on odd carriers, 84175 Axle connection on even carriers (516 links, black, "linked by Carrier pattern"). They follow the pattern even where APM booked one on the other carrier of the same joint.
- **Any other part is linked only when it was booked on that carrier in APM,** the same rule as general equipment: any work order type except Internal Repair, orange until 3 different work orders back it, returns to stock ignored.
- **APN 59584 (carrier body) now has a Repair Kit** built from the parts booked out on its Internal Repair work orders: 67890, 67889, 67929, 67522, 67496, 67524, 64091. (67980 was taken out on 2026-10-28 because it had only been booked once.)
- **Last replaced** works on carriers too (dates from the work orders booked on each carrier).
- **Search finds trains, not single carriers:** carriers no longer show in search results or live suggestions. "carrier 2", "sc 2" or "CARRIER.SC.002" finds its train, CB.SRT.01.CARR.01, as the only position, marked "Carrier 002 is in this train"; tapping it opens the train with carrier 002 already picked. "train 7" or "carr 7" finds CB.SRT.01.CARR.07. A carrier's own page is still one tap away: **Open carrier 002 >** in the train's card.
- **Linked Parts on a train page is one combined list (update 2026-10-27):** every part booked on any carrier, on any train, plus anything linked to a train itself. The trains are alike, so every CARR page shows the same list, each part once. A new **Carriers** column says how many carriers it is linked on (e.g. "9 of 258"; "Train" = linked to a train only), most carriers first. A part is orange only if it is orange on every carrier it is on. Qty and Observations are the train's own note if it has one, otherwise the most common one across its carriers. Each carrier's own parts are still in the Carriers card.
- **Parts Associated on every train page:** APM keeps none on the trains, so each train now shows APM's Parts Associated for all its carriers, combined (about 70 parts per train; Qty = the most common quantity per carrier). Anything already in Linked Parts is left out, the same rule as other positions, and the app also hides any part that gets linked later. Written once to the database on 2026-10-27 (undo file in Database backups, Weekly FWO links, 2026-10-27_1239_train_assoc).
- **A carrier's Train link opens the train with that carrier already picked.** Recently viewed shows a carrier as its train (e.g. "CB.SRT.01.CARR.01 Carrier 002"), never as a single carrier, and keeps the carrier you last picked on that train.
- **Saving a position on the Positions form now keeps fields the form does not show** (Active, class, and the carrier details: train, joint, carrier number, range). Before, saving dropped them.
- The weekly database update now also fetches carrier work orders and keeps carrier links, orange flags and Last replaced dates up to date. No new version number.

### Trend pop-up: tap the trend line for a proper chart - added 2026-10-28, still v1.30
- **The small green trend line is now a button.** On a job card (Home, Jobs) and on a route in the search results, tap it and a pop-up opens with a chart of the temperatures against their dates. A small bar-chart icon next to the line shows it can be tapped. Tapping it does not open or close the job card. The line itself (and so the pop-up) still appears from 2 readings.
- **The chart has real dates along the bottom,** so a long gap between two visits looks like a long gap. Tap or drag across it to see the temperature, the date and time, and who recorded it. It shows up to the last 60 readings (the small line still shows the last 12).
- **Choose what to show.** It opens on **All components (average)**, which is what the small line draws. Pick one component from the list to see just that one, with its **median** (grey) and the **+10°C** (red) and **-10°C** (blue) limit lines once it has 4 readings.
- **Same alert rule as Open Alerts:** a component whose latest reading is more than 10°C from the median of its earlier readings (last 15 visits) is marked red. In the average view a red box lists those components; tap one to jump to its chart. They are also listed first in the drop-down.
- **A table of the readings** (newest first, with who recorded each) sits under the chart. If the chart cannot load (for example no signal) the pop-up says so and the table is still there.
- The pop-up only reads the existing `readings`; nothing is written to the database. No new version number.

### Design refresh: an Apple-website look across the whole app - added 2026-10-29, still v1.30
- **Same colours, same logo.** The navy header, cyan accents, Amazon orange and the red, amber and green warnings are unchanged. The Amazon RME logo is untouched.
- **A plain white page.** Content uses the full width of the screen, without boxes around each section and without grey edges down the sides. Sections are separated by space and thin grey lines.
- **Large, clean headings** and the phone's own system font everywhere (San Francisco on iPhone, Roboto on Android), including buttons and boxes you type in.
- **Tabs** (Home, Positions, CBM, Parts) are plain text; the selected one is white with a cyan line under it. On a computer they sit in the middle.
- **Position and part pages** list their details like a specification sheet: the name of each detail on the left, its value on the right, with a thin line between rows (on a phone the name sits above the value).
- **Home:** a large greeting, light grey number tiles, and simple lists for What's left and Needs attention.
- **No coloured stripes down the left edge** of boxes any more (alerts, notes, announcements, messages); they use a light tint or a thin outline instead.
- **The chat button** at the bottom right has a clean white speech-bubble icon (the old emoji looked faded on some screens). On a computer the page keeps a wider margin on each side, so numbers on the right are not hidden under it.
- **Screenshots open big.** Tapping or clicking a screenshot (job list, position, route) now opens it at the same standard size every time, as large as the screen allows, instead of at whatever size it was saved. Small screenshots are enlarged, so they can look a little soft. Pinch to zoom still works on a phone.
- **Job cards and small items** are light grey rounded tiles. Buttons are rounded "pill" shapes with no shadows.
- **Pop-ups** blur the screen behind them. On a phone they slide up from the bottom, with a small grab bar at the top and full-width buttons.
- Respects the phone's **Reduce motion** setting.
- Look only: no buttons, screens or data were added, moved or removed, and nothing changes in the database. No new version number.

### Search by model - added 2026-11-02, still v1.30
- **The search box now also looks at the equipment model.** Type a model such as **2325** and a **Same model** section lists every position with that model, with its model, manufacturer and description. Tap a row to open the position.
- **It always comes last**, after CBM Routes, Positions and Parts, so model matches never push the normal results down.
- **Exact model matches come first**, then models that only contain what you typed (for example 2325 also finds X2325B). Two-letter searches only find an exact model.
- Up to 15 rows show straight away; **+ N more** shows the rest. The results summary adds "N by model".
- Inactive positions and individual crossbelt carriers are left out (carriers are reached through their train, as before). Type searches (Thermal, Ultrasound, CBM, Air leaks) and wildcard (*) searches do not show this section.
- A position can appear under Positions and under Same model if both match.

### Full code audit fixes - added 2026-11-04, still v1.30
A full check of the app and its code. Screens look the same; the changes are fixes, plus some unused code taken out (the file is about 5 KB smaller).

**Readings**
- **Offline readings are no longer lost during a sync.** A reading saved while the phone was still sending older offline readings used to be wiped when the sync finished. The phone now removes only what it sent, and sends the newer one a second later.
- **Offline readings can no longer be saved twice.** Each reading waiting to be sent now gets its own fixed ID first. If the phone closes after the database saved a reading but before the phone ticked it off, sending it again overwrites that same reading instead of adding a second visit.
- **The Record Readings box colour matches the alarm.** Red now means more than 10°C from the median (exactly 10 was red but raised no alarm). Amber means more than 7°C.
- The Thermal History chart's median line uses the same last-15-visits window as the alarm, so the line and the alarm always agree.
- Thermal History says "Could not load the reading history" if it fails, instead of staying empty. A slow load for a route you have already left no longer draws over the page you are on.
- The Excel export leaves out a stored 0 or an out-of-range value, the same as the screens do.
- Each sign-in (including re-entering your PIN after being away) used to add one more connection watcher behind the scenes. There is now only ever one.

**Jobs**
- **Editing an FWO job keeps all its parts.** The Edit form only shows the first part, and saving used to drop the others.
- Changing a job's type in Edit clears the fields that no longer apply (for example a route number left behind on a job changed from CBM to PM).
- **"Remove from Job list" on a search result or position page only removes your own single job** for that route or position. It used to delete a whole PM batch that held the position, and any FWO with the same name. For a batch, or a job shared with you, it now tells you to use the Jobs page.
- A position inside one of your PM batches now shows "Remove from Job list" on its page, not "Add to Job list".
- **Removing a position from a PM batch:** if every position left is done, the batch is ticked done (with who and when, and logged). A batch that was already done keeps its original done date.
- Adding positions to an existing PM batch saves in one write, so a dropped connection cannot leave a done batch holding new open positions.
- The "a batch needs at least one position" rule is checked again at the moment of saving, so two quick taps (or two people at once) cannot empty a batch.
- Saving a job now shows a message if it fails, instead of nothing happening.
- Add job (PM) with a new photo records who uploaded it, so that person can replace it later. A position auto-added by an FWO job shows up in search straight away.

**Admin edit and add**
- **Renaming a position or route to an ID that already exists is refused.** It used to overwrite the other record.
- **Add Position refuses an ID that already exists** (it used to overwrite it). Its photo records who uploaded it.
- Edit Position keeps a saved Type that is not in the list, and "Select type..." saves as blank.
- **Linking a part by APN finds that exact part first,** not an older part that lists the APN as its previous number.
- Adding or removing an Associated Part is safe when two people do it at the same time (no lost or doubled entries), and the database re-checks a part the phone thinks is already linked.
- Delete on a record that has just been removed by someone else no longer errors.

**Search, sign-in and screen**
- **Route search:** the loose match (characters in order, dots ignored) was dropping the letters of the route name and comparing only the digits, and a search containing a dot never matched. It now compares the full name, ignores case, and needs at least 3 letters or numbers.
- Sign-up and sign-in: a new account is no longer caught by the "away for a while" check, and the app waits for the account record to be saved before deciding the user's role (up to 10 seconds).
- Screenshots: anyone can now replace a SCADA or route screenshot (before, only an admin or whoever added it). This covers the Edit form, the quick screenshot link and the PM batch button. Who added it last is still recorded, and the job list shows the new screenshot straight away.
- Search suggestion lists: a short query no longer leaves an old pending search running.
- Pop-ups: opening one pop-up from another no longer stacks keyboard handlers or loses where focus goes back to.
- Names with quotes or other odd characters can no longer break buttons on Open Alerts, the dashboard, Record Readings (boxes, Ambient ticks, note, Cancel), Thermal History, Linked Parts, the Edit screens (Save Changes, Cancel, Delete Permanently) and Save Screenshot.

**Unused code removed (no change to what you see)**
- Old functions with no callers: the old edit screens for positions, parts and routes, the old v1.02 one-off clean-up, an old thermal check, an old "add thermal note to job" helper, the old returning-user login screen and switch-user, and a duplicate-endpoint clean-up that no longer had anything to clean.
- Styles no longer used by any screen (the old dashboard hero tiles, old thermal history rows, old filter and sort styles and a few more).

### Ambient, blanks and duplicate jobs - added 2026-11-04, still v1.30
**Temperatures**
- **0 is no longer accepted as a reading.** It was being typed when a true reading was not possible, and it caused errors when the numbers were copied into APM. Saving with a 0 shows a message: enter a real temperature, leave the box blank, or tick Ambient.
- **New Ambient tick next to every temperature box** (on Record Readings and in Edit Reading). Tick it when you cannot get a true reading: the box empties and locks, and the point is saved as **Ambient**, never as a number. Untick it to type a value again. The tick is kept in the draft if you leave the page, and counts as "entered" in the counter.
- **Ambient and blank points are left out of everything that uses numbers:** the median, the 10°C alarm, Open Alerts, the trend line, the trend pop-up and the charts. The median and the alarm also ignore any old 0 still stored.
- **Thermal History now lists every point of the route in APM order**, including the ones left blank ("blank") or ticked Ambient ("Ambient"), with a line on each visit such as "2 blank · 1 Ambient". Before, blank points were skipped, so every value below them moved up a line and was easy to copy into the wrong APM field.
- **Edit Reading** lists every point of the route, each with its own Ambient tick. Empty a box to make that point blank. Points left blank on that visit show as empty boxes: type a reading into one and Save Changes to fill it in (or tick Ambient). This works on any visit, old ones included, because Edit always loads the route's own point list.
- The Excel export writes "Ambient" for those points; the report table shows "Amb".
- The save message says how many points were left blank and how many were Ambient. The audit log records both counts.
- **One rule for "the latest visit" everywhere:** a visit where every point is blank or Ambient is "no new data". Open Alerts, the trend pop-up and the route report all judge the alarm on the latest visit that has a real number, so the three screens always agree (before, an all-Ambient visit made a route's alert disappear from Open Alerts but not from the trend pop-up).
- An old 0 still stored can never raise a "cold" alarm, and is left out of the small trend lines in search results, the trend pop-up and the Thermal History chart (and its median line).
- Thermal History and Edit Reading only list the points that Record Readings asks for (names ending Motor or Gearbox), so a point with no box is not shown as "blank" on every visit. Record Readings no longer shows an empty heading for such a point.
- **Edit Reading with an old 0:** the box loads empty with the hint "blank (was 0)", and saving removes the 0 (it used to block the save). Unticking Ambient in Edit puts the "blank" hint back.
- On the step-by-step keypad, the delete key leaves an Ambient tick alone; typing a digit still unticks it.
- **Data clean-up (2026-11-04):** the 42 stored 0 readings (8 visits on 7 routes) were removed, so they now show as blank. Backup and undo file: `Database backups\Zero readings 2026-11-04_1032\`.

**Duplicate jobs**
- **A route (CBM) or position (PM) can only be in your Job list once**, however it gets there: Add job, search results, a PM batch, recording readings, or accepting a share. Trying to add it again tells you it is already there (and, if it is, that it is shared by someone, ticked done, or inside a PM batch). Done jobs still count until the 4am sweep clears them.
- **FWO jobs can still be added more than once** for the same position, as there can be more than one follow-up.
- **A PM batch skips positions you already have** and says which were skipped.
- **Accepting a shared job you already have merges them.** The shared job is kept, the notes from your own copy (and PM findings) move onto it with their original author and time, and your own copy is removed. If your copy was inside a PM batch, only that position comes out of the batch; the rest stay. The invite card warns you before you accept, and the share window shows "Has this job already" next to a person who has it.
- **Accepting is blocked** (with the reason) if your copy was shared with you by someone else, or if you have shared your own copy with others. Leave or unshare that one first, or decline the invite.
- Merges are written to the audit log (`mergeJob`). The invite card says up front that your own copy's planned date and done tick are not kept (the shared job's are).
- The share window says when a person's copy is itself shared, so they must leave or unshare it before they can accept.
- **Add job (PM)** checks for a duplicate before anything is saved. Before, a refused duplicate had already registered the position and uploaded its photo.
- Recording readings auto-adds the route to your Job list unless a CBM job for it is already there; an FWO or PM on a position with the same name no longer counts.

**Other fixes**
- **Search suggestions close when you tap anywhere else** on the screen (on iPhones a tap on empty space sends no click, so the list used to stay open). This covers every suggestion list in the app.
- **Photo zoom on the phone follows your fingers.** Pinching zooms in on the spot between your fingers (it used to zoom on the middle of the photo, so the part you wanted slid away), lifting one finger no longer makes the photo jump, panning stops at the edges of the photo, and double-tap zooms in on the spot you tapped (double-tap again to zoom back out).
- **The X on a photo always closes it,** even when zoomed in (it could not be tapped while zoomed) or straight after tapping the photo. A second quick tap only counts as a double-tap when it lands near the first. Panning stops at the edges of the picture itself, not the black bars around a tall photo.

### Reset a CBM alert (admins) - added 2026-11-09, still v1.30
Admins can now clear an open thermal alert and say why. On **Open Alerts**, each route has a **Reset alert** button (admins only). It asks what happened:

- **Bad reading: disregard it** (line stopped or lightly loaded, wrong point measured, faulty or misread reading). That reading is left out of the median. Monitoring carries on against the existing median, so if the next reading is again more than 10°C out, it alarms straight away.
- **Something changed: new baseline** (motor replaced, gearbox replaced, repaired or adjusted, load or speed changed). Readings before the reset stop counting. The next 3 readings set the new median and alarms start again from the 4th. Until then the Record Readings form shows "new baseline since 9 Nov: 1 of 3 readings" next to that component.
- **Genuine reading: being dealt with** (fault confirmed and job raised, checked and no fault found, known issue being monitored). The reading is real, so it stays in the median. The alert clears now and comes back at the next reading if it is still more than 10°C out.

**How it works**
- Pick a reason from the list (each choice has its own reasons, plus "Other", which needs a note) and an optional note.
- **Apply to:** the flagged components are ticked. Untick any that should not be reset, or tick "Also the other N components on this route" (for example when the whole line was stopped). A new motor on one point does not wipe the history of the others.
- **No reading is changed or deleted.** The reset is saved separately (`alertResets/{route}`), and every place that works out a median or an alarm applies it the same way: Open Alerts and its red count, the dashboard, the trend pop-up, the Thermal History chart, the Record Readings hints and colours, the check when a reading is saved, the route report, and the trend line colour.
- **Visible to everyone:** the route's Thermal History shows an "Alert reset on this route" box (who, when, why, note). Disregarded values show as "(not counted)". In the trend pop-up they are grey on the chart and starred in the table. The route report lists the resets.
- **Undo:** admins can undo any reset from the "Recent alert resets" list on Open Alerts or from the route's Thermal History. The readings then count exactly as before.
- Every reset and undo is in the audit log (`alertReset`, `alertResetUndo`). Renaming a route carries its resets over to the new route number.

**Help text**
- The Help page and FAQ explain alert resets.
- The Help page and FAQ also said you could only replace a screenshot you had added yourself. Since 2026-11-04 anyone can replace any screenshot, so that wording is corrected in 4 places.

### Sign-in fixes: messages, Forgot PIN and coming back after removal - added 2026-11-16, still v1.30
A technician who forgot his PIN couldn't get back in, and the app never said why. There were two causes:

- **The sign-in screen hid its own messages.** Error and success messages, the **Forgot PIN** box and the loading spinner all opened *behind* the sign-in screen, so tapping **Forgot PIN?** or **Create account** seemed to do nothing. It had been like this since sign-in was added. They now show on top. Messages on the sign-in screen stay up for 6 seconds instead of 3, so the longer ones can be read. Inside the app they still clear after 3 seconds.
- **A removed user couldn't set up again.** Remove user deletes only the app profile. Their PIN login stays in Firebase, so signing up again failed with "already set up", and that message was hidden too.

**What happens now**
- **Set up your login with the same Amazon email and PIN** rebuilds a removed user's profile and signs them in. They come back as a technician (an admin can make them admin again). If their email was confirmed before, editing works straight away; if not, a new confirmation link is sent. It is in the audit log (`restoreUser`).
- If they are still set up and use Set up your login again, the app just signs them in. Their profile is not changed.
- **Same email, different PIN:** the app says the Login ID is already set up with a different PIN, switches to Sign in with the Login ID filled in, and points to **Forgot PIN?**.
- **Signing in with a removed login** now says: tap Set up your login and use the same Amazon email and PIN.
- **Wrong PIN on Sign in** now also points to Forgot PIN.
- The **Forgot PIN** box and the FAQ say the new PIN chosen on the reset page must be 6+ digits, numbers only. The reset page accepts letters, but the app's sign-in does not.
- The **Remove user** box now says what really happens: they are locked out, their PIN login is kept so they can come back with the same email and PIN, and to block them for good you also delete their login in the Firebase console (Authentication > Users).

### Audit fixes, batch 1: nothing happens silently - added 2026-11-19, still v1.30
From the 16 Nov audit. Every one of these made the app look like it had ignored a tap, or made a save look like it had failed when it had not. Ten items; the eleventh (an overdue job moved to Today) is left as it is, by design.

- **Messages, dialogs and the spinner now show on top of every screen.** They opened *behind* the photo viewer, an announcement, the Terms page, the tour, the menu and the messages panel - 15 cases, the same fault as the sign-in bug. A photo opened from inside a dialog (a PM batch preview) now sits above that dialog, with messages above the photo.
- **The chat button and the "readings waiting to sync" pill now show on top of position, route and part pages.** After an offline save the app returns to the route page, so the pill is exactly where it is needed. Both are hidden while the Record Readings Save bar is on screen, so nothing covers Save.
- **Messages stay up long enough to read, and never cover a button.** Errors stay 6 seconds, information 5, confirmations 3, and anything long gets 60 ms a letter up to 12 seconds. A second message no longer wipes an error: the error moves up and both can be read. The message now sits clear of the chat reply box and of a dialog's own buttons (on a phone a dialog is a bottom sheet), moving to the top of the screen if there is no room above it.
- **The spinner no longer gives up in silence.** It used to disappear after 15 seconds with no message, on a save that was still going, and people tapped again. It now says "Still working - check your signal. Wait for the result before you tap again." While a dialog is waiting for your answer the clock is paused, so a slow decision no longer sets it off.
- **A double tap cannot save twice.** Add note saved two notes; Save job and Save Readings could do the same on a slow signal. The second tap now says "Still saving - please wait" and nothing is saved twice. Save Readings is blocked from the moment it is tapped, not after the write.
- **Edit Reading and Reset alert keep what was typed.** A bad value used to close the dialog and lose everything. The dialog now stays open, the bad box is outlined in red and focused, and the message says what to change. "No changes made" now says "Change a value, or tap Cancel."
- **Photos: shrink first, then check the size.** A photo over 5 MB was refused before it was shrunk, although every photo is shrunk to 1200 px anyway, so ordinary phone photos were being turned away. The 5 MB limit now applies to the shrunk photo; only an original over 40 MB is refused outright. A photo the phone cannot read used to say "Error: undefined" and now says "This photo couldn't be read. Try a JPG or a screenshot."
- **Sign-in can no longer stall.** On a bad signal the PIN was accepted but the profile read stalled; the sign-in screen stayed and every further Sign in tap did nothing until the app was reloaded. The read now gives up after 20 seconds, signs you out and says "Couldn't load your profile. Check your signal and try again", so the next Sign in works.
- **Offline saves are honest.** If the phone cannot keep the readings (storage full, or iPhone private browsing) it used to say "Saved offline" when nothing had been kept. It now refuses the save, says so, and leaves your readings on screen. Readings that keep failing to sync turn the pill red with "N readings could not sync - retrying" and say so once in a message. The offline message now adds "Alerts are checked once synced", because the 10 °C check runs on the way into the database.
- **No more false "Error" after readings are saved.** If the readings saved but the job list or the route note failed after it, the app said "Error" and techs re-entered the readings, making a duplicate visit. It now says "Readings saved, job list not updated. Add the job yourself if you need it." (or the same for the note) and still goes back to the route.

### Audit fixes, batches 2 to 4: Back button, admin wording, polish - added 2026-11-19, still v1.30
From the 16 Nov audit, items 12 to 26.

- **The phone Back button now closes what is on top, one thing at a time.** Back closes a dialog first (the way its Cancel would), then a photo, the Terms page, the tour, the menu, the QR scanner, the messages panel (a thread goes back to the inbox first), the Add form, and then the page. An Edit form, a Link pop-up (Link Part has a Cancel button before you search now) and Record Readings go back to their item page, the same as their Cancel button. Back only leaves the app from Home. It used to need several presses for one page and could close the wrong thing. An announcement still needs Got it. On a laptop, Escape on a dialog now works the same way and leaves the page underneath open. Back on the thermal alert pop-up with a note typed keeps it open and says to tap Save Note or Save without note (it used to drop the note). On a slow phone, a page you open while the last one is still closing stays open.
- **Delete says what really happens.** The Danger Zone used to say "permanently... cannot be undone". Deleted items go to Recently Deleted, where an admin can restore them for 7 days. The box, the button ("Delete"), the confirm dialog and the message now all say so.
- **Restore puts a part back in its Repair Kits.** Deleting a part takes it out of every Repair Kit it was in. Restore used to say "Restored!" and leave it out. The kits are now remembered with the deleted copy and put back on Restore. The message says how many kits it went back into, and how many have been deleted since. Deleting the same ID twice keeps both copies (the older copy used to be overwritten). Restoring over a record added again since asks "Replace the current one?" first.
- **Removing a shared job says who else loses it.** "Remove for everyone?" lists the people it is shared with, because removing it takes it (with their notes and ticks) off their lists too. A remove that fails now says so.
- **Admins cannot lock the team out.** You cannot change your own role (the box is locked, and your row says "(you - another admin can change your role)"), and the last admin cannot be made a technician.
- **Role changes, approval and removal reach the phone straight away.** They used to wait for the next login. The app now re-checks your profile when it comes back to the front (and every 5 minutes): a new role or approval applies with a message, and a removed profile is signed out with a message saying how to come back. When a session ends (Log out, away too long, or removed), any page or pop-up that was open is closed, so the next person starts on Home.
- **Techs who have not confirmed their email see why, not a dead button.** Edit and + Link buttons are hidden until the email is confirmed. The Notes box says "Confirm your email to add notes." with a Resend link button, and the note box appears as soon as the email is confirmed. Record Readings stops before the form opens (it used to let you type every reading and refuse at Save). A PM batch tick that is refused flips back. Anything else that needs editing opens a "Confirm your email first" dialog with a Resend link button. Admins now get Edit and Delete on everyone's notes, matching what they were already allowed to do. Sign-in, PIN and Resend errors are in plain English (too many tries, no connection, login switched off). Forgot PIN says so when there is no signal or too many tries (it always said a link was on its way).
- **Recently Deleted fits a phone.** Long names wrap, and Restore / Delete Forever are full-size buttons.
- **Parts table: tap anywhere on a row** to open the part (only the small blue part number worked).
- **Tour fixes.** The tour starts from Home at the top, scrolls each highlighted item into view, keeps its line breaks, and says "Tap Unlink" (it said "click X").
- **Job drag stays within its day.** A job dragged into another day's group used to snap back. It now only moves within its own day. A job update that arrived during a drag shows once the drag ends (it used to be lost until the next change).
- **Done jobs.** Ticking a job done says "Done - it clears from your list at 4am." A done job no longer counts as a duplicate when you add the same job again, and it cannot be reopened while that new one is open (the message says which route or position).
- **Bin Location is optional** when editing a part (3 parts without a bin could not be saved). Emptying it also clears the old imported location, which used to show again.
- **Bigger tap targets:** the Terms and Privacy links and Resend link on the login screen, the PM batch "x Remove" button and the role boxes on the Users screen.
- **Group message:** an empty Send button now says "Tick someone first".

### Phone cache, Last replaced on parts, Jobs re-sync - added 2026-11-23, still v1.30
- **Positions, parts and routes are kept on the phone.** The app used to download all of them again every time it needed them after a minute (about 5.6 MB each time), which uses up the free Firebase plan's 10 GB a month. Now each phone keeps a copy and checks one tiny marker per list (`meta/dataVersion/equipment`, `parts`, `routes`). It downloads a list again only when that marker has changed, or when the copy is more than 12 hours old.
- **Every change moves the marker.** Any save, edit, delete, restore or import of a position, part or route by a technician or admin moves its marker, so every other phone picks up the change the next time it needs that list. Saving only a screenshot refreshes your own phone and does not make every phone download again (screenshots are stored separately). Aki's weekly jobs (FWO links, parts audit, CBM route sync) move the marker too.
- **Missing refreshes added.** A few saves did not refresh the list in memory: the old Parts pop-up, Import Equipment, the CSV and APM route saves (routes list), a new position from the Job wizard, and deleting a position that had parts linked. They now refresh like the rest.
- **No signal:** if the marker cannot be checked, the phone uses its saved copy, so lists still open on a poor connection.
- **Privacy:** the copy belongs to the login that saved it. Signing out from the menu, or a removed profile, clears it, and another login on the same phone downloads its own.
- **Site overview's refresh button** still forces a fresh download on that phone.
- **Last replaced on the part page.** A part now shows a **Last replaced** card under Linked Positions: each linked position, the last date the part was fitted there (from APM work orders) and how many times, newest first. The first 10 rows show, with **Show all** for the rest. Positions with no APM booking are counted underneath ("No APM record on 3 other linked positions"). Tap a row for that position's full replacement history. It reads only that part's dates, one small read per linked position.
- **Jobs refresh when you come back.** If the app was in the background for a minute or more, Jobs reloads when you return, so jobs added, moved or finished on another phone show up without refreshing the page. If the app stays open across 4am, finished jobs from the previous day clear and the list reloads (checked every 10 minutes). A note you were half-way through typing on a job card is kept when the list reloads. A drag in progress is never interrupted; the reload waits until you drop.
- **For the Firebase rules (when they are published):** allow read of `meta/dataVersion` for signed-in users and write for technicians and admins.
- **Help & Reference** has a line about Last replaced on the part page.

### Small tidy-up - added 2026-11-23, still v1.30
- **The app logo is easier to tap.** The logo at the top left takes you Home, but only a 28 px strip responded. It now responds over the full 44 px height (the size used for every other button). The header looks the same.
- **Help wording.** The FAQ "I made a mistake" answer still said you can only replace a screenshot you added yourself. It now says you can add or replace any screenshot, like the rest of the help. On a part's Linked Positions, admins now read "As an admin you can remove any link." instead of the technician wording.

### Screenshots admin-only, Request review - added 2026-11-26, still v1.30
- **Why:** the SCADA location screenshots for positions and the route maps are now generated from SCADA (conveyor in red), so they are kept correct centrally instead of being replaced on the floor. This replaces the 2026-11-04 rule that anyone could add or replace any screenshot.
- **Technicians' Edit screen** for a position or route now shows the screenshot (or "No screenshot yet.") without Replace or upload, and has **Done** instead of Save. Linked parts on a position and the walking order on a route still work there as before (they save on their own).
- **Position and route pages:** under the screenshot technicians see **🚩 Request review**. Where there is none they see "None yet" and **Request a screenshot**; the orange "missing, click to add" link is for admins only.
- **Request review** opens a box with an optional note (up to 500 characters) and sends one message to every admin, in a single save so no admin is missed. The message says which position or route, with its description, and carries an **Open position ...** / **Open route ...** button that closes Messages and opens it. Every request is in the Activity log (`requestScreenshotReview`).
- **Every other way in is closed for technicians:** the screenshot slot on PM job tiles, the screenshot box on the job form and in the Add Job wizard (a new position from a job gets no picture unless an admin adds it), and the picture on new or edited positions and routes. Each screenshot save also checks for an admin itself, so an old screen left open cannot save one.
- **Admins** are unchanged: Edit, paste or upload, and the orange add link all work as before.
- **Help & Reference, FAQ and Manage Users** now say screenshots are admin-only and explain Request review.

### No screenshot on carriers and compressors - added 2026-12-01, still v1.30
- **Why:** sorter carriers can't be photographed (the sorter is always running) and have no SCADA map of their own, and the ULTS.124 air compressors are not on SCADA (Tittus, 2026-12-01). Their pages kept asking for a screenshot that will never exist.
- **Which records:** every position with equipment class `CARRIER` (the 258 carriers, the 17 carrier trains CB.SRT.01.CARR.01-17 and CB.SRT.01.LN.FLAT), plus any position or route marked `noScreenshot: true`. Marked on 2026-12-01: COMP.AIR.1255, COMP.AIR.1269, COMP.AIR.1270, COMP.AIR.11558-10562529, COMP.TANK.A61586 and route CBM.ULTS.124.
- **What is hidden:** the whole screenshot block on the position or route page (picture, the orange "missing, click to add" link, "None yet", Request review and Request a screenshot), the screenshot box in Edit for admins and technicians, and the screenshot slot on PM job tiles. The technicians' Edit screen keeps only the notes and walking-order hints.
- **Saving keeps the mark:** Edit and the Add Position form both keep `noScreenshot`, so an edit cannot switch the screenshot back on. To bring it back, remove `noScreenshot` from the record (a data change).
- **Data change on the same day (scripted, with an undo):** CBM.ULTS.124 now points at the air compressors and the tank under their APM names, taken from the APM checklist (WO 1062790459), which also lists a fifth compressor, 11558-10562529. Until now the route used 1255, 1269 and 1270, which in the app are pinch points. Those pinch points are unchanged and now have their conveyor's SCADA picture.

### Search SL2 and SC3 - added 2026-12-01, still v1.30
- **Why:** Tittus asked for one search word per sorter (2026-12-01): SL2 for the shoe sorters, SC3 for the crossbelt sorter and everything linked to it.
- **SL2** (also `sl 2`, `sl.2`) lists the shoe sorter lanes: every position whose description has `SRT.SS.<number>`. On 2026-12-01 that is 114080 Receive, 140100 Routing, 160200 Ship, 702090 AFE 2.0 and 870910 AFE 3.0. Any position whose Type is set to SL2 is listed too. The Receive recirc (114100) and the conveyors around the sorters are not included.
- **SC3** (also `sc 3`, `sc.3`) lists every position starting `CB.SRT.01.`: the 17 carrier trains, the 10 manual induct stations and their 50 belts, takeaways 181200 and 181210, and the FLAT lane (80 on 2026-12-01), plus any position whose Type is set to SC3. Carriers are reached through their train, as before. The CB.SRT.02 sortation-expansion merges and the MRG.CB.SRT merge lanes are not included.
- **SC3 used to open carrier 3.** It now means the sorter; `carrier 3` (or `sc 03`) still opens the train with carrier 003 picked.
- **Only that sorter is listed** under Positions (no loose text matches and no Same model section), sorted by name, with a one-line note saying what the word covers. Parts and routes still match the word as before.
- Works in the suggestions under the search box too. The tour, Help & Reference and the FAQ mention it.

### Parts shared by model - added 2026-12-02, still v1.30
- **Why:** Tittus asked (2026-12-02) to class the equipment by model, share the parts across a model, keep Last replaced only on the position the part was replaced on, count 3 work orders across the same model as black, and carry over the best description. Copying every link onto every position of the model would have meant about 267,000 new links (about 60 MB), and one model number can cover several sizes (model 9405 has 10 snubber roller lengths, 8300 has 3 belt sizes), so the parts are shown, not copied.
- **Which positions:** every active position with a model number, when at least 2 active positions share it (upper/lower case and spaces ignored). Carriers and carrier trains are left out (they have their own Carriers card). On 2026-12-02 that is 52 models.
- **New card "Used on other model ... positions"** on the position page, under Last replaced: the parts linked on the other positions with that model but not on this one, grouped by name (the name most used on that model; pulley letters A-H are dropped, parts with no name go under Other). Each row shows the APN, bin and description, on how many of the model's positions it is linked, and when it was last replaced and on which position. Black = booked on 3 or more different APM work orders across all positions of the model, orange = fewer. Tap a row for the positions it is linked on (tap one to open it) and **Open part**. Long lists start closed with a filter box. Read-only: nothing is linked or copied.
- **Black by model:** the weekly APM job now counts the work orders across every position of the model, so a link booked once here but several times on the same model elsewhere turns black. On 2026-12-02 this turned 4,638 orange links black (0 turned orange); APM links are now 1,600 orange and 5,174 black. Positions with no model, or a model on one position only, are counted as before. Links made by technicians are still never flagged.
- **Best name:** a blank name on an APM link is filled from the same part on the other positions of that model, only when every named link there agrees, never with pulley letters and never over a name already there. 88 names were filled on 2026-12-02; 244 stay blank because the names disagree (all pulley-type parts).
- **Data:** the job writes a small summary node `modelParts/{model}/{APN}` = `n` (different work orders across the model), `u` (true when fewer than 3), `d` (newest date replaced) and `c` (the position it was booked on). 52 models, 1,692 entries. The app reads one model at a time (a few KB), only when the page is opened. Undo files are in `Database backups/Weekly FWO links/2026-12-02_1213_model/` (`FLAGS_UNDO.json`, `NAMES_UNDO.json`, `MODEL_UNDO.json`).
- Help & Reference and the FAQ explain the card.

### Step-by-step decimal point - added 2026-12-09, still v1.30
- **Why:** a technician reported (2026-12-09) that typing a reading such as 38.3 on the step-by-step keypad went wrong as soon as he pressed `.`.
- **Cause:** the reading box is a number box, and the phone's browser blanks a number box that holds a half-typed number such as `38.`. The keypad then carried on from the empty box, so 3, 8, `.`, 3 gave 3, and the delete key after a decimal emptied the box. This was there since the keypad came in (v1.10). Typing straight into the boxes in the Show all view was never affected.
- **Fix:** in step-by-step the reading boxes are now plain text boxes that only the keypad fills, so the dot shows straight away: 3, 8, `.`, 3 gives 38.3 and `.`, 5 gives 0.5. Delete takes off one character at a time and a second `.` is ignored. Show all turns them back into number boxes; a dot left at the end is dropped (`38.` becomes 38), and the same in the saved draft. Saving from the Notes box (Enter) while in step-by-step still picks up every reading.
- **Saved readings:** none look affected. On 2026-12-09 none of the 3,098 saved readings is below 15°C, so no reading was saved as just the digits after the dot.

### Only hot readings alarm - added 2026-12-16, still v1.30
- **Why:** Tittus asked (2026-12-16) to drop the alert when a temperature is below the median. A cooler reading comes from lighter load, a shorter running time and similar, there is nothing to act on, and most of the time it is not a fault. A reading above the median can point to a developing fault and needs investigating.
- **Rule now:** a reading alarms only when it is more than 10°C above that component's own median (last 15 visits, at least 3 earlier readings, ISO 18434-1). Below the median never alarms, however far.
- **Where it applies:** the pop-up after saving readings, Open Alerts (menu and dashboard count), the anomaly flags on the route page, and the trend pop-up all use the same check, so they all follow the new rule. While typing a reading, the box turns amber (7-10°C) or red (over 10°C) only when it is above the median; a cooler value stays green.
- **Charts:** the blue lower limit line (median -10°C) is removed from the route chart and the trend pop-up. The median and the red +10°C line stay.
- **"Was it running?" note:** while typing, a reading more than 10°C below the median (with 3 or more readings) shows a small grey note under the box: "Much cooler than usual – was it running? If not, tick Ambient. (not an alert)". The box stays green and nothing is raised. The note hides when the box is cleared or Ambient is ticked.
- **Ambient wording:** Ambient is for when you can't get a true reading OR the equipment isn't running, so a stopped motor's cold value never pulls the median down. The tick-box tooltip, the reading error message, the Edit Reading screen and the FAQ now say "or the equipment isn't running".
- **ISO reference corrected:** the app cited ISO 13373 (vibration monitoring). It now cites ISO 18434-1 (thermography for condition monitoring) in all 6 places.
- **Existing alerts:** an Open Alert raised only because a reading was below the median clears by itself, because Open Alerts are worked out from the readings each time. No data is changed.
- Help & Reference, the FAQ, the tour and the alert reset options now say "above the median".

### Small fixes
- **Position Type and Notes were being wiped.** An old one-off clean-up from v1.02 ran again whenever an admin signed in on a browser it had not run on before, and blanked Type and Notes on every position. On 2026-10-27 no position in the database had a Type or Notes left (the 22 and 23 Oct backups are the same). It is now switched off, so Type and Notes typed from now on are kept.
- Info messages (e.g. "You have been away for a while. Please re-enter your PIN.") were white text on no background, so they were unreadable. They now have a blue background.

### For the Firebase rules (when they are published)
- Allow read on `modelParts` for signed-in users; only the admin/job account writes it (2026-12-02).
- Allow read/write on `messages` (sender and recipient) and `messageLog` (write for signed-in users, read for admins only).
- Add `".indexOn": ["to", "from"]` on `messages` and `".indexOn": ["sentAt"]` on `messageLog`. Without the index the app still works but downloads the whole `messages` node and filters it on the phone (small, because read messages are cleared daily).
- When locking down, also check the sender on write: `newData.child('from').val()` must equal the signed-in user's login, so nobody can send as someone else.
- `announcements`: read for any signed-in user; create / set `active` for admins only; each person may write only their own `announcements/$id/ack/$login`. `orderByKey` needs no index; the 12-month clean-up uses `orderByChild('sentAt')`, so add `".indexOn": ["sentAt"]` on `announcements` too.
- `replaced`: read for any signed-in user; written only by the weekly job (admin/REST). Reads are one conveyor at a time (`replaced/$conveyor`), so no index is needed.
- `alertResets`: read for any signed-in user; write for admins only. Read as one node (small), so no index is needed.
- `equipmentImages`, `routeImages`, `equipmentImageMeta`, `routeImageMeta`: read for any signed-in user; write for admins only (since 2026-11-26). A message may now carry a `link` (`type`, `key`, `label`), so the `messages` / `messageLog` rule must allow it.
- `users`: a returning user's profile is written exactly like a new sign-up (only when none exists; technician, active, reviewed false), so the planned rule already covers it.


## v1.29 — 2026-10-22

**Status:** Built and verified in the working copy (clean bun build, LF-only, tested on a phone-sized screen against a read-only copy of the app). No Firebase migration: notes keep the same `jobNotes` / `findings` data, edits just add `editedAt`.

### Edit or delete your job notes
- **Two buttons at the end of each of your own notes on a Job list card:** ✎ edit and 🗑 delete. They show when you open the card (the same tap that shows the Add a note box), so the closed Job list stays tidy. On phones they are full finger-size (44px).
- **PM batch findings get the same buttons**, next to each finding you wrote.
- **Edit** opens the note in a box with Save / Cancel. An edited note shows "(edited)" after its time. An empty edit is refused (use delete instead).
- **Delete** asks first and shows the note text. It removes the note for everyone on the job (shared jobs included).
- **Only the person who wrote a note can change it**, the same rule as notes on Route and Position pages. The app re-checks who wrote it against the live record before saving, so a stale screen cannot change someone else's note.
- If you also saved the note to the Route or Position page ("Save to page?"), that copy is separate and is not changed. Edit or delete it on that page.
- Both actions are written to the audit log (`editJobNote`, `deleteJobNote`).


## v1.28 — 2026-10-07

**Status:** Built and verified in the working copy (clean bun build, LF-only, new functions top-level, logic tested against copies of real job data, independent re-verify). No Firebase migration: shares use the same `sharedWith` data as v1.26, so existing shares and invites keep working.

### Fix — 2026-10-20
- **Record New Readings now opens at the top of the form.** Opening it from lower down a route page (or from Open Alerts) used to keep the old scroll position, so the form appeared half-way down with the first positions hidden above. Every screen in the full-page view now starts at the top when you move to a different screen; refreshing the same screen (e.g. after adding a note) keeps your place.

### Share several jobs at once
- **New Share button at the top of the Job list** (next to + PM batch). Step 1: tick the jobs (only your own open jobs are listed, with Select all, and jobs already shared show "Shared with N"). Step 2: tick one or more people (same name filter as before). The button tells you what will happen, e.g. "Share 5 jobs with 2 people".
- **All invites go out in one write**, so it's never half-sent. Anyone who already has a job (accepted or invited) is skipped for that job, so an accepted share is never reset to an invite. People who already have every selected job can't be ticked.
- **One invite card per sender:** when a colleague shares several jobs with you, you see one card listing them with **Accept all** / **Decline all** (Decline all asks first), plus Accept / Decline on each job. A single shared job still shows the same card as before.
- The Share button on each job card is unchanged, as are Unshare, Leave shared job and the owner-only rule.

### Who completed a shared job
- A shared job is one job seen by everyone it's shared with, so completing it completes it for all of them (unchanged). The card now also says **who** completed it and when, e.g. "Completed by vladesca, 14:32 ✔" (or "by you"). Works for PM batches too ("All done by ..."). Jobs completed before v1.28 just show "Completed ✔".
- Completing or reopening a job is now a single write instead of two.

## v1.27 — 2026-10-07

**Status:** Built and verified in the working copy (clean bun build, LF-only, new functions top-level, Site Overview smoke-tested against a read-only snapshot of live data, independent re-verify). No Firebase migration and no data changes: everything below only affects how the app writes from now on.

### Site Overview (admins only)
- **New "Site Overview" page in the menu, under Tools (after Activity Log).** A read-only snapshot of the whole site on one screen:
  - **Team:** open jobs, overdue jobs (same 4am rule as the Job list), PM batches and shared jobs per person, plus jobs completed and actions in the last 7 and 30 days and when each person was last active.
  - **Activity:** active users, jobs added and completed, thermal readings, screenshots, part links and notes for the last 7 and 30 days (counted from the Activity Log).
  - **Thermal:** readings in the last 7 and 30 days, open alerts (linked to the route), how many reading routes have at least one reading, and every route that has been read with its reading count and last-read date. No "due" flags.
  - **Data coverage:** positions with a linked part, positions with a SCADA screenshot, routes with a route screenshot, repairable parts with a Repair Kit, and catalogue parts linked to a position, plus a by-area table (position ID prefix) so you can see where the gaps are.
- It never writes to the database and does not download any screenshots (it only counts them). **Refresh** at the top re-reads everything.

### Reliability fixes
- **Linking and unlinking parts is now safe when two people do it at the same moment.** Before, two links to the same part at once could overwrite each other and drop a link. All four link/unlink paths now use Firebase transactions.
- **Unlinking a part also removes its old qty/observations note.** Its quantity is still carried back to Parts Associated as before. (4 leftover notes from earlier unlinks are harmless and hidden; Site Overview counts them.)
- **Renaming a position (admin) now keeps everything attached to it:** its notes, its Parts Associated list, every linked part and each link's qty/observations move to the new ID. Renaming a route now keeps its notes. Before, these were left behind on the old ID.
- **PM batches:** when two people tick positions in the same batch at once, the batch status is now worked out in one atomic step, so it can't end up "done" with a position unticked (or the reverse). Finishing a PM batch is now recorded in the Activity Log as a completed job.
- **Notes:** only the person who wrote a note (or an admin) can edit or delete it. The buttons were already hidden for everyone else; the app now also checks before it changes anything.
- **Share a job:** only the job's owner (or an admin) can share or unshare it. The Share button was already owner-only; the app now also checks before it changes anything. Accept, Decline and Leave are unchanged.
- **Removed the old one-off parts migration** that ran at every admin login. It finished months ago, and if it had ever been triggered again it would have rewritten the whole parts catalogue.

### Shared jobs and the Record button
- **Recording readings on a shared route no longer duplicates the job.** After you save readings, the app adds the route to your Job list if it isn't there yet. That check only looked at jobs you own, so a route a colleague had shared with you was missed and a second copy appeared in your list. It now counts accepted shares too. The same fix applies to "Add to Job list" from search.
- **The Record button now shows on every thermal job that needs readings.** Jobs auto-added after a recording, and thermal jobs created from the Add job form, never saved the "readings required" flag, so they had no Record button. The app now falls back to the route's own setting (shows Record if it can't tell). Auto-added jobs now save the flag as well.
- One duplicate exists from before the fix (CBM.THERMO.563 for strtt, added 2026-10-07 12:01). It is harmless and can be deleted from the Job list.

### Thermal readings, step-by-step view
- **Keypad now uses phone layout:** 1-2-3 on the top row, then 4-5-6, 7-8-9 and `.` 0 ⌫ (it was calculator layout, 7-8-9 on top). Every key does exactly what it did before.
- **No more zoom when typing the same digit twice (44, 66):** keypad keys now respond as your finger lifts and cancel the phone's double-tap zoom, so both taps always count.
- **Double-tap zoom is switched off across the whole app** (CSS `touch-action: manipulation`). Two-finger pinch zoom still works everywhere, and taps feel slightly quicker because the phone no longer waits to see if a second tap is coming. The photo viewer and drag handles keep their own touch handling. (We deliberately did not use `user-scalable=no`: it also blocks pinch zoom and newer iPhones ignore it.)

### Job list
- **Screenshots on the Job list now load as you scroll** instead of all at once, so the list opens faster, especially on slower phones and with long PM batches.
- **Bigger labels:** OVERDUE, Shared with / Shared by, the PM "Done by" line and the trend label go from 10px to 11px.
- Removed two unused mobile CSS rules (they targeted header elements that no longer exist).

## v1.26 — 2026-09-11

**Status:** Built and verified in the working copy (bracket balance 0/0/0, clean bun build, independent re-verify). No Firebase migration — PM batches and shared jobs are ordinary children of an existing job record, and every existing job is untouched.

### Multi-equipment PM batch
- **Build one job that covers several positions.** Tap the new **+ PM batch** button at the top of your Job list, search and add each position, optionally jot a finding against each, then create the batch. It lands as a single card.
- **Tick each position off as you go.** The card shows a progress count (e.g. "3 / 8 done") and a bar; when every position is ticked the whole batch marks itself complete.
- **Findings and screenshots per position.** Each position in the batch has its own findings box and shows its SCADA screenshot. If a position has no screenshot yet, a **Add screenshot** button appears right there so you can add one on the spot.
- No parts list on a PM batch (by design — PMs don't need one). Follow-up FWOs are still raised per position as before.

### Share a job with a colleague
- **Open a job on your list, tap Share, and pick a colleague.** They receive an invite at the top of their own Job list to **Accept** or **Decline**.
- **Once accepted, you both see and update the same job, live.** Ticking an item, adding a finding or completing the job syncs to everyone it is shared with. This works for single jobs and PM batches.
- **You stay in control.** Only the job's owner sees the Share button and can add or remove people. Anyone a job is shared with can leave it themselves ("Leave shared job") without affecting the owner.
- Note: the "notification" is the invite banner that appears in the colleague's Job list in the app — there is no email or push (the app has none). They see it next time they open the app.

### Under the hood
- A PM batch is a job with `pmGroup:true` and an `items` map (each item = a position with its own `done`, `doneBy`, `doneAt` and `findings`). The parent status is derived from the items.
- A share is a `sharedWith` map on the job (`{login: "pending"|true}`, lower-cased logins). The Job list already loads the whole node and filters client-side, so it now shows a job when you own it **or** you have accepted a share, and collects any pending invites into the banner.

## v1.25 — 2026-09-09

**Status:** Built and verified in the working copy (bracket balance 0/0/0, clean bun build, independent re-verify). 10 master station records added to Firebase; no change to existing belt positions, parts or jobs.

### Manual Induct Stations — the whole station in one place
- **You can now open a Manual Induct Station as a single position** (e.g. `CB.SRT.01.ID11`). Its page lists all 5 belts (`.01` to `.05`) and, under each belt, the parts linked to that belt.
- **Add a PM for the entire station to your job list in one tap** — handy when the PM covers the whole station rather than a single belt. Follow-up FWOs are unchanged: you still raise those per belt.
- **Parts stay where they are.** The station page reads each belt's own linked parts live — nothing is duplicated. As you link parts to belts `.02`–`.05` over time, they appear on the station page automatically.
- There are 10 stations: **1–5 on the north row** (ID11–ID15) and **6–10 on the south row** (ID21–ID25).

### Easier to find a station
- **Search now understands more ways of asking.** "Manual Induct Station 6", "Manual Induct 6", "Induct Station 6" and the shorthands "MI 6" / "ID 6" / "IS 6" all bring up the station, with the station ranked at the top and its belts underneath.
- This works with both the friendly number (1–10) and the equipment number (11–15, 21–25).

### Fixes
- **A note added while putting a PM on your job list now shows straight away.** Before, the note only appeared after you added a second note — the job and its first note were written separately and the note lost a race with the screen refresh. They are now saved together in one write.
- **The job schedule date chip now opens the calendar on phones.** Previously it relied on a browser feature that iPhones and older Android phones do not support, so tapping it did nothing on those phones. The chip is now a proper tappable field that opens the native date picker directly.

### Under the hood
- Master stations are lightweight grouping records (`isStation` plus a list of their belts). The detail view unions each belt's linked parts on the fly, so there is no part-data duplication and no migration.
- Search boosts the matching station to the top for "Manual Induct …" queries, in both the search results and the live autocomplete.

## v1.24 — 2026-09-03

**Status:** Built and verified in the working copy (bracket balance 0/0/0, clean bun build, independent re-verify). No Firebase change - the new schedule date is an optional field on a job, and existing jobs are untouched.

### Schedule a job for a later day
- **Every job on your list now has a small date chip** (it reads "Today" by default) next to the job type, on the front of the card. Tap it and your phone's calendar opens, then pick any day.
- **This is for prepping ahead.** If you set up a job on a Friday evening for Monday morning, set its chip to Monday. The job sits on your list over the weekend and does **not** show OVERDUE. It becomes due on Monday and only turns OVERDUE from Tuesday 4am if it is still not done - exactly like a job you would add fresh on Monday morning.
- **Adding jobs has not changed.** One tap still drops a job straight onto today's list, same as always. The chip is only there if you want to move a job to a later day.
- The chip shows "Today", "Tomorrow" or the day (like "Mon 8 Sep") so you can see at a glance which jobs are set ahead. Picking today again clears the schedule and puts the job back to normal. You cannot pick a day in the past.
- The Home screen's "Jobs overdue" count uses the same rule, so a job you have scheduled ahead does not add to the overdue number.

### Under the hood
- A job now carries an optional `scheduledFor` day. If it is not set (every existing job, and every job you add normally), the app behaves exactly as before - overdue is still worked out from when the job was added. Only a job you deliberately schedule uses the new day. No database migration was needed and nothing about existing jobs changed.

## v1.23 — 2026-09-02

**Status:** Built and verified in the working copy (bracket balance 0/0/0, clean bun build, independent re-verify). No Firebase change - code only.

### Drag to reorder - works the same on phone and laptop
- **Your Job list and a route's Walking order now have a drag handle** (a grip icon on each item). Press and hold it, then drag up or down to reorder. It works the same way on a phone (touch) and on a laptop (mouse) - one single method everywhere.
- **On the Job list this replaces the up/down arrows.** The old arrows only moved a job one step at a time, and the desktop drag-and-drop did not work on a phone at all - so on a phone the arrows were the only way to reorder. The grip now sits on the left of each card and no longer covers the job's SCADA thumbnail on the right.
- **On a route's Walking order (behind Edit) this replaces the point up/down arrows** with the same grip on every point, including the Start and End points. As before, only the on-screen walk order and the Record Readings order change - Thermal History and the printed/Excel report always stay in APM order.
- The list scrolls automatically when you drag an item near the top or bottom of the screen, so you can move a job across a long list in one go.
- The order is still saved to your account, so an order you set on a laptop shows the same on your phone.

### Under the hood
- One reusable drag-sort engine (built on Pointer Events) now powers both lists, replacing two older separate mechanisms - HTML5 drag-and-drop for the Job list and arrow buttons for the walk order. The now-unused arrow and old drag code was removed.

### Hardening & fixes (2026-09-02, no version bump)
Applied after a full six-lens re-audit of the v1.23 build. No new features, no Firebase change - the drag-to-reorder design is unchanged (drag handles stay, no arrows added back). All items are under-the-hood fixes plus small polish.
- **Drag-reorder is more reliable.** A saved reorder can no longer be silently reverted if a live update arrives in the split-second after you drop it - the new order is captured the moment you let go, instead of being read back from a list that may have just refreshed. The drag also does one layout pass per frame instead of two (smoother on older phones), and a harmless console error on some touch cancels is gone.
- **Printed CBM report matches the screen.** The report's Median column now uses the same 15-reading window as the on-screen anomaly check (was 12), so the printed median matches the value that raised an alert. The report's Route Points list is now shown in APM walk order, the same order as the readings table in the same report.
- **Walking-order save is safer.** Saving a route's walking order now uses an atomic write, shows a "Walking order saved" confirmation, and reports a clear error if the save fails instead of silently looking saved.
- **Security hardening (behind the scenes).** Write-permission checks are tightened so editing is fully blocked before sign-in and after sign-out; the previous user's Job list is cleared on sign-out (shared devices); and a job's status value is escaped before it is written into the page.
- **Accessibility & readability.** Larger drag grips (easier to grab on touch), higher-contrast CBM label and grip colours, a visible focus outline on the "mark as done" row, and a short "drag the grip to reorder" hint under the Job list.
- **Broad searches stay snappy.** A very broad search (like "roller" or "belt") can match hundreds of parts. Search results now show the 150 most relevant matches with a short note ("Showing the 150 most relevant of N matches. Refine your search to see and sort them all.") instead of drawing every row at once, which briefly froze the screen on older phones. A specific search (an APN, a position or a route number) returns well under 150, so it shows everything and sorts the full list exactly as before. The same applies to the CBM routes results.
- **Full detail views now keep keyboard focus.** When a position, part or route detail (or the record-readings screen) is open, the keyboard Tab key now stays within it and focus returns to where you were when you close it, matching the pop-up dialogs. This only affects keyboard and screen-reader use; touch and mouse are unchanged (Escape already closed these screens).

### Route points: no more Start / Waypoint / End labels (2026-09-02, no version bump)
- **A route's points no longer show a "(Start)", "(Waypoint)" or "(End)" tag.** They are now a plain list of points you arrange freely by walking order. The tag was misleading because it re-labelled whichever point ended up first or last *after* you reordered - not the route's real start or end - so it caused more confusion than it saved.
- This affects only the on-screen **Route Points** list and the **Walking-order** editor (both behind a route's detail/Edit). Everything else is unchanged: the route's stored Start Point and End Point fields, the **Start** and **End** columns in search results and on a position, the route Add/Edit forms, and the printed / Excel report. APM order in Thermal History is untouched.

## v1.22 — 2026-09-02

**Status:** Built and verified in the working copy (bracket balance 0/0/0, clean bun build, independent re-verify). No Firebase change - code only.

### Tap a column header to sort - now on every table with headers
- **Search results, the Parts browser, the routes list on a position, and the Activity log now sort when you tap a column header** - the same behaviour the Linked Parts, Parts Associated and Repair Kit tables already had. First tap sorts descending, second tap ascending, third tap restores the original order. The header you sorted by shows an up/down arrow.
- Bin Location columns sort by bin order (aisle then position), not plain text, so the parts read in the order you would walk them.
- **The Parts section of search results now lists every match, not just the first 10.** The old "+N more" link is gone - you see the full list straight away and can sort it. The Parts browser also now sorts across the whole dataset, not just the page you are looking at.

### Job list now shows the full position name
- **A conveyor/position job on your Job list now shows its full name** (e.g. MRG.CB.SRT.LN.01.180015) instead of just the short conveyor number (180015). This applies to jobs you already have on the list as well as new ones - nothing to re-add.

### "Add to Job list" fixed on route search results
- **From a route in search results, "Add to Job list" now shows the correct state.** Previously it could show "Add" for a route already on your list (and vice-versa), and tapping it left a dead label. It now shows a red "Remove from Job list" when the route is already on your list and a green "Add to Job list" when it is not, and the list re-reads correctly after you tap.

## v1.21 — 2026-09-02

**Status:** Built and verified in the working copy (bracket balance 0/0/0, clean bun build, independent re-verify). The 25 Firebase routes were re-typed via REST at the same time. Firebase still open (rules not yet published).

### New route type: Air Leak
- **Routes CBM.ULTS.100 to CBM.ULTS.124 are now typed "Air Leak"** instead of Ultrasound. These 25 routes are air-leak checks that APM happens to number under the ULTS (ultrasound) prefix. The genuine ultrasound routes (CBM.ULTS.01 to CBM.ULTS.79 and the 2xx series) are unchanged. The route number itself is untouched - it still reads and transcribes back to APM exactly as before.
- **"Air Leak" is a pure label - it changes no recording behaviour.** Only Thermal routes generate motor/gearbox reading points; every other type, including Air Leak, is a plain observation route.
- **"Air Leak" was added to the route Type dropdowns** (add route, edit route, and the generated add form) and to the Help reference. This is required alongside the data change: without it, editing one of these routes would have blanked the type on save.

### Smarter search for Air Leak routes
- **Search "air leak"** now lists all 25 air-leak routes as a clean type search (same behaviour as searching "ultrasound"), ranked properly rather than as a low fuzzy match.
- **Search "air leak 100"** jumps straight to CBM.ULTS.100 with a high-precision score (same behaviour as "ultrasound 05"). This works in both the full search results and the as-you-type suggestion dropdown (the dropdown previously could not handle a two-word "air leak 100" query at all).
- **Matching keys off the route Type, never the ULTS number prefix.** Because air-leak routes share the CBM.ULTS prefix with the genuine ultrasound routes, matching on the prefix would have wrongly pulled the real ultrasound routes into air-leak results. Keying on the type field keeps them cleanly separate.

### Known limitation
- **Re-importing routes from APM would re-stamp these as "Ultrasound"** (the importer auto-maps any ULTS route number to the Ultrasound type). Route re-import is not currently used; if it ever is, the air-leak types would need re-applying afterwards.


## v1.20 — 2026-09-01

**Status:** Built and verified in the working copy (bracket balance 0/0/0, clean bun build, independent re-verify). Deployed 2026-09-01 (with a same-day refinement moving the walking-order arrows behind Edit - see the walking-order note below). This is a feature + hardening release that clears the entire Council re-audit backlog in one deploy. Firebase unchanged, still open (rules not yet published).

### Temperature anomaly detection (RME correctness)
- **Wider, steadier baseline.** Anomalies are now judged against the last **15** readings of each component (was 10), still using the **median** (robust to one-off spikes). A single odd reading is less likely to trip a false alarm.
- **Sparkline uses the median too.** The inline trend sparkline now colours against the median rather than the mean, matching the alert logic.
- **Editing or deleting a reading refreshes the alerts.** Both now clear the alert and sparkline caches, so a corrected reading updates the anomaly view immediately instead of after the 60-second cache expiry.

### Thermal trend chart (RME)
- Trend charts now draw a **median reference line** and a **±10°C band** (dashed), so an out-of-range reading is obvious at a glance against the same threshold the app uses to flag anomalies.

### "Due for a reading" removed
- The **"Due for a reading"** staleness reminder has been removed entirely. In practice it duplicated APM's own scheduling and added noise. **Open Alerts** now shows temperature anomalies only. Your **job list still ages overdue jobs** exactly as before - that is a separate feature and is unchanged.

### Set your own walking order (technician-editable)
- **Route Points are now reorderable.** Open a route and tap **Edit**: the **Route Points** list there shows up/down arrows next to each point. Tap them to set the order you actually walk the route. (The read-only route view stays clean - a short hint there points you to Edit.) The order defaults to **numerical** (unchanged from before) until you customise it, and is stored per route in a new `walkOrder` field. **Any signed-in user with edit access can reorder - including technicians** - a deliberate exception to the usual "route structure is admin-only" rule, because the walk order is a personal-convenience aid, not APM data.
- **The Record Readings form follows your walking order.** The reading points (and the step-by-step keypad flow, which reads the same rendered order) are listed in your custom walking order, or numerically if you have not set one. This replaces the earlier plan to list them in APM order.
- **Thermal History stays in APM order, always.** The Thermal History table (and the printed report / Excel export) is unchanged - it always lists points in the route's APM sequence, so results copy straight back into APM in the order the checklist expects.
- **Reset to numerical.** A button on the Edit screen's Route Points list clears a custom walking order and returns to numerical order (Thermal History is unaffected).
- **Refined 2026-09-01 (arrows behind Edit).** The reorder arrows and reset button were moved off the read-only route view and onto the route's **Edit** screen, for both admins and technicians. This keeps the view uncluttered and matches the app's convention that changes live behind Edit. The arrows still write the walk order directly (not through the route Save), so reordering stays safe.
- **Robustness + safety fixes (2026-09-01, targeted audit follow-up).**
  - Tapping a reorder arrow no longer discards unsaved edits. It now updates only the walking-order list in place, so any route fields you have changed (or a screenshot you have selected) but not yet saved are kept.
  - Editing a route's points (adding, removing or renaming a waypoint) now keeps a custom walking order tidy: removed points are dropped and new points are appended, so the order never carries stale entries.
  - Reordering is written with an atomic transaction, so two people reordering the same route at the same moment can no longer overwrite each other.
  - Hardened against malformed route data (a missing start/end point can no longer break the reorder list), duplicate points are de-duplicated, and the reorder controls are output-encoded for consistency with the rest of the app.

### One combined save prompt
- Saving readings that contain an anomaly used to show **two** dialogs in a row (the anomaly summary, then "save this note to the route page?"). These are now merged into **one** prompt, pre-filled with your reading note.

### Temperature floor
- The minimum accepted temperature is now **0°C** (was -50°C). Negative temperatures are not valid for this equipment and were only ever typos.

### Easier to use with gloves / accessibility
- **Bigger tap targets:** the job reorder arrows, the menu close button, the "mark done" toggle (the whole row is now tappable) and the image-viewer close button all meet the 44px minimum.
- **Keyboard and screen-reader support:** sortable column headings, per-column filter boxes, the top tabs and the burger-menu items now expose the right roles and labels, can be reached with Tab, and activate with Enter/Space. Press **Escape** to close the image viewer, a detail page, or the menu.
- **Clearer sort affordance:** every sortable heading shows a neutral ⇅ marker until you sort by it, then a ▲ / ▼.
- **Contrast:** the "Repair Kit archived" note uses a darker grey for legibility.

### Security (output-encoding hardening)
- This release also carries the **output-encoding hardening** built on 2026-08-31 (detailed in the v1.19 section below) that had not yet been deployed: user- and database-sourced values in ~22 onclick / innerHTML sinks are now consistently escaped (escapeAttrArg inside onclick attributes, escapeHtml elsewhere), and the conveyor-ID validator uses a character allowlist. No behaviour change for valid data.
- Import-wizard position checkboxes and the account-registration error message were tightened this release.

### Performance
- **Parts data no longer re-downloads on every login.** The one-time parts migration and duplicate-endpoint cleanup now run once (guarded in local storage) and read from the shared cache, so reopening the app in the same browser is faster.
- The Parts browser skips a full rebuild when its data is already loaded and fresh; the image cache is capped (LRU, 50 entries) so it cannot grow without bound; the APN lookup index is cached; and the delete-cascade reads the cache instead of re-fetching all parts.

### Code cleanup
- Criticality colours (HIGH / MED / LOW) now come from two small helpers (critFg / critBgColor) instead of seven copy-pasted colour blocks.
- The per-column filter reader and the part-type dropdown options are each defined once and reused.

### Deliberately not changed
- The auto-created pending CBM job is kept as-is (it is the APM-close reminder).
- Anomaly notes are kept even when their reading is deleted (they carry independent, attributed observations).
- Dead admin-form HTML was left in place: it holds DOM containers the live APM import still uses, so removing it is not safe without more work.
- A few refinements (arrow-key navigation between tabs, focus-trapping inside a detail page, tab-switch code de-duplication, a faster string-compare collator) were judged low-value or too risky to include this time and left for later.

### Version / banner
- APP_VERSION - 1.20; WHATS_NEW_REV - 1.20.0. The What's New banner re-shows once to everyone and lists the v1.20 changes.

## v1.19 — 2026-08-28

**Status:** Built and verified in the working copy (bracket-balanced, clean syntax build). **Deployed 2026-08-28.** This is a feature release: the headline is sortable table columns, bundled with a full round of audit fixes (Council Audit Round 7) and the completion of the session image cache. Firebase unchanged, still open (rules not yet published).

### Sortable table columns (feature)
- **Click any column header to sort.** On the three per-position / per-part tables (Repair Kit, Linked Parts and Parts Associated), clicking a column header now sorts by that column. First click sorts high to low, a second click flips to low to high, a third click returns to the original order. A ▼ / ▲ arrow on the header shows which column and direction is active.
- **Bin sorts down the aisles.** Because the bin format (A01-B-12) sorts naturally, sorting a Repair Kit by Bin ascending walks you A01-A-01, A01-B-01, A02, … in a single route through the stores, so refurbishing a part is one pass instead of back-and-forth. APN, class and description use the same natural alphanumeric sort; quantity sorts numerically.
- **Sort and filter stack.** Sorting keeps any per-column filters applied, and reorders every row including ones a filter is currently hiding.
- **Ephemeral by design.** Leaving and reopening the page resets to the original order; nothing about the sort is saved.
- On mobile the Repair Kit also gets a row of sort chips, because the table collapses to cards there and the header row is no longer tappable.
- Note: a sort function existed in the code but had never been wired to any header, so clicking a header did nothing. This release finishes and upgrades it (three-state, natural sort, arrow indicator).

### Council Audit Round 7 fixes
- **Repair Kit "Unlink" now respects view-only access.** unlinkComponent gained the same write-permission check as every other mutating action, so a look-only user can no longer remove a component.
- **Scan-to-fill is more reliable.** The scanner now captures its target field before it closes, and clears its state cleanly on close, so a scan always lands in the right box and a cancelled scan leaves nothing dangling.
- **Repair Kit "Qty" column relabelled "Qty/repair"** to make clear it is the quantity needed per repair, not stock on hand. (The short mobile sort chip stays "Qty".)
- **Thermal-anomaly dialog button relabelled.** The "Dismiss" button is now "Save without note": it always saved the reading, so the old label was misleading. The behaviour is unchanged.
- **Bigger touch targets in the Repair Kit.** The Edit Qty and Unlink buttons now meet the 44px minimum tap size.
- **Faster detail pages.** Opening a position, part or route now fetches its cached data and its image in parallel rather than one after another, and images are cached for the session, so repeat views are quicker.
- **Turning off "Repairable" now warns you** if the part already has a Repair Kit, so you do not hide a populated kit by accident.
- **Accessibility:** every scan button now carries a screen-reader label ("Scan QR or barcode").
- **Link-part attempt counter resets** when the popup opens, so the "ask an admin to add this APN" prompt counts attempts correctly per session.

### Image cache completed (follow-up during this release)
- Saving a route that has a picture (saveManualRoute) and auto-registering a new position from a job (saveWork) now refresh the caches immediately. Without this, an edited route image could show the old picture until something else cleared the cache, and a newly auto-registered position could take up to 60 seconds to appear. Both now update straight away.

### Version / banner
- APP_VERSION — 1.19; WHATS_NEW_REV — 1.19.0. The What's New banner re-shows to everyone once and now lists the v1.19 changes.

### Mobile fixes (same-day follow-up, 2026-08-28)
- **Sort chips now show on the phone, on every parts table.** On a phone these tables collapse to cards, so sorting is done from a row of "Sort:" chips above the table rather than by tapping a column header. A CSS ordering bug (a base "hide" rule sitting after the mobile rule) was hiding those chips on every screen size, so sorting looked broken on mobile. The chips now appear on the phone as intended, and they have been added to all three parts tables on a position's detail page - **Linked Parts**, **Parts Associated** and the **Repair Kit** - so you can sort any of them by Bin on your phone and walk the stores in one pass.
- **Fewer, clearer filter boxes on the phone, standardised across all three tables.** On mobile each per-column filter box now shows its column name instead of the generic "Filter" (the header row is hidden in the card view), and all three parts tables now show the same standard set of filters on the phone: **APN, Class, Bin and Description**. The less useful columns are dropped on mobile to keep the row short (Qty on all three; plus Criticality and Observations on Linked Parts) - they are all still filterable on desktop.
- **Parts Associated now has a Bin column.** The imported associated-parts list did not carry a bin location, so the Bin column is filled in from the matched part in the Parts database (matched by APN). Where there is no match, or the matched part has no bin recorded, the cell is left blank. This adds Bin to the Parts Associated table on every screen and completes the standard APN / Class / Bin / Description filter set on the phone.
- No version change (bug fix / mobile polish); the What's New banner is not re-shown.

### Performance + search fixes (follow-up, 2026-08-28)
- **Faster position pages — the parts tables no longer lag.** Earlier the same day the three per-position parts tables (Repair Kit, Linked Parts, Parts Associated) were changed to collapse into stacked cards on the phone. On a position with a long associated-parts list that card layout made the page slow to open and jerky to scroll. They are plain tables again that scroll sideways on the phone, exactly like the main Parts browser at the top of the Parts tab, which is fast. Desktop is unchanged.
- **Sorting still works, and Bin now sorts down the aisles.** You sort by tapping a column header (this works on the phone too now that the tables are plain). The separate mobile "Sort:" chip bars are gone along with the cards. Sorting by Bin now understands the bin format (e.g. A03-E-07): it orders by section, then aisle, then bay, then shelf, so Bin ascending walks the stores in one pass. Bins that do not match the format, or blank bins, sort to the end.
- **The phone keyboard's Go / Search key now runs the search.** Each search box (Home global search, Positions, CBM Routes) is wrapped in a form, so pressing Go / Search / Enter on the phone keyboard runs the search and closes the suggestions list. This mainly fixes the Home search, which has no Search button, where the phone keyboard's key previously did nothing.
- **Parts Associated shows the catalogue's Class and Description.** When an associated part's APN matches a part in the Parts database, its Class and Description now come from that catalogue record (the Bin column already did this), falling back to the imported text when there is no match.
- No version change (bug fix / mobile polish); the What's New banner is not re-shown.

### Security + orphan-cleanup fixes (Council follow-up, 2026-08-28)
- **Search-result buttons now escape the item name.** The "+ Add to Job list" / "Remove from Job list" buttons in the search results build their onclick handler from the position, route or part name. That name is now passed through the same attribute-escaping helper used everywhere else in the app (escapeAttrArg), closing a self-injection gap and bringing these three buttons in line with the rest of the code. No visible change for ordinary names.
- **Deleting a part now clears it out of other parts' Repair Kits.** Previously, permanently deleting a part left a dangling entry in any *other* part's Repair Kit that referenced it - a row with a dead APN link and blank class / bin / description. Deleting a part now also removes it from every Repair Kit that listed it, so no orphaned components are left behind. (Admin-only action. The part's own Repair Kit still travels with it into Recently Deleted, so a restore is unaffected; it does not, however, restore the deleted part back into other kits it used to be in.)
- **Source version comment corrected.** The HTML comment at the very top of the file still read v1.14; it now reads v1.19.
- No version change (security hardening + bug fix); the What's New banner is not re-shown.

### Repair Kit archive indicator (2026-08-31)
- **Turning off "Repairable" now shows an "archived" note instead of the Repair Kit vanishing silently.** When a part has a saved Repair Kit but is not currently marked Repairable, its detail page now shows a small muted note: "Repair Kit archived - N components saved but hidden while this part is not marked Repairable. Turn on Repairable in Edit to view or edit the kit." The kit data was already preserved on toggle-off (the Repairable toggle only hides the card, it has never deleted components - it saves with .update() so the components branch is untouched) and turning Repairable back on restores the full kit exactly as it was; this note just makes the hidden kit visible so nobody assumes it was lost.
- No version change (minor UI addition); the What's New banner is not re-shown.


### Output-encoding hardening (Council re-audit, 2026-08-31)
A fresh six-lens audit of v1.19 found that about two dozen places built part of the page from stored data - a position ID, route number, part APN, part type, a quantity, a saved thermal reading, or a field from an import file - without first passing it through the app's standard escaping. Every real value renders exactly as before; this only matters when a value contains HTML or quote characters, which the app's own convention has escaped everywhere else for a long time. These were the remaining gaps, now closed.
- **Button handlers now escape the value they carry.** About ten on-tap actions (Record reading, Record from a job, Link part, Link associated part, Remove associated part, the APN search box, Confirm link) build their handler from a position ID, route number or APN. Each now passes that value through the attribute-escaping helper (escapeAttrArg), the same one the search-result buttons already use.
- **Text and input fields now escape the value they show.** The part Type in search results, the position ID in the Add-Part picker, the Repair Kit quantity, the value in the Edit-reading box, and the position ID / description fields shown while importing a route are now HTML-escaped (escapeHtml) before display.
- **Position IDs are validated more strictly.** A new position ID must now be letters, numbers, dots, dashes or underscores; it may no longer contain quotes or angle brackets. Every real LCY2 format still passes (6-digit numbers, 6-digit-plus-letter, and dot-separated tags like CB.SRT.01.M1.01) - this only blocks characters that could break the page.
- Why it matters: while the database is still open (rules not yet published), anyone who can write to Firebase could otherwise store a value that runs code when another user opens that record. Escaping and validation close that off. No visible change for normal use.
- No version change (security hardening); the What's New banner is not re-shown.


## v1.18 — 2026-08-14

**Status:** Core v1.18 deployed and verified live 2026-08-14. All the 2026-08-17 batches below — job-card display, FWO parts no longer auto-linked, user-account fixes, admin Remove-user, session security, Terms & Conditions / Privacy Policy acceptance, guided-tour and Job-list wording, the "does not replace APM" clarity, the rename to "RME Shift Personal Tracker", the full guided-tour rewrite with a role-aware Help & Reference page and FAQ, switching thermal anomaly detection from the mean to the median, and tightening the technician/admin permission split (screenshot ownership, field locking, and making decommission, delete, reactivate and creating new records admin-only) — were deployed and verified live on 2026-08-17. A further small field-feedback batch (see "Field-feedback refinements" immediately below) is built and verified in the working copy, plus the **2026-08-21** batch immediately below it (Repair Kit for repairable parts, QR/barcode scan added to the Link Part popup, the raise-a-job wizard, and the Add / Edit Position, Part and Route forms) — all **deployed and verified live on 2026-08-27** (the displayed version stayed 1.18). Firebase unchanged — still open (rules not yet published). **Superseded by v1.19 (2026-08-28), see the section above.**

### Repair Kit + expanded QR / barcode scan (2026-08-21, deployed & verified live 2026-08-27)
- **Repair Kit on repairable parts.** Any part flagged **Repairable** in the catalogue now has a **Repair Kit** section on its detail page, with a **+ Link Part** button that opens the same "search by APN" popup used for linking parts to positions — including the 📷 QR / barcode scan button, so you can scan a component straight into the kit. The kit lists each component's APN, class, bin location, quantity per repair and description, with an APN link straight to the sub-part. The point is to record, over time, exactly which bearings, shafts, seals and sub-parts a given repairable part contains, so the next person rebuilding it can see everything they need at a glance instead of tearing it down first. Nothing is pre-populated — the catalogue holds ~697 repairable parts and we'll fill in the components as we work through them. **Edit Qty** is available to any writer; **Unlink** requires either an admin or the technician who added that component (mirrors the linked-parts ownership pattern introduced in v1.16). Self-linking and duplicates are blocked. As with the standard Link Part flow, an APN not in the catalogue after two attempts prompts the technician to ask an admin to add it first. The kit table carries the same **per-column filter row** as the Linked Parts table (filter by APN, class, bin, qty or description) - it is, in essence, the same kind of parts list.
- **QR / barcode scan on four more places.** The camera scan button (📷) now appears next to the input on: (1) the **Link Part popup** (link a catalogue part to a position by scanning the APN); (2) the **raise-a-job wizard** parts search (scan the APN of a part you'll need); (3) the admin **Add / Edit Position, Part and Route** forms (position conveyor number, part APN, route start and end points); and (4) the new **Repair Kit "+ Link Part" popup** (scan a sub-part's APN to add it to a repairable part's kit — see the Repair Kit bullet above). The existing scanners on Home global search, the Positions tab and the Link Position popup are unchanged. All scans still use the browser's native BarcodeDetector when available with ZXing as a fallback, and each one flows the scanned value straight back into the input plus the field's own search or lookup handler where relevant.
- **Filter box on a part's Linked Positions.** When a part is linked to more than one position, the Linked Positions card now shows a small filter box above the chips so you can quickly narrow a long list (matches on the position name / number). Single-position parts are unchanged.
- **What's New (v1.18) banner** bumped (`WHATS_NEW_REV` → `1.18.2`) with two new bullets at the top of the list so both features get a heads-up prompt to existing users. The displayed app version stays 1.18 — this is a feature refresh within v1.18.

### Field-feedback refinements (2026-08-17, deployed & verified live 2026-08-27)
- **Route search results now carry a "+ Add to Job list" shortcut.** In the CBM tab, each route row's Actions cell shows a green **"+ Add to Job list"** link. It replaces the old "Record" shortcut, which was redundant (recording still lives on the route itself and on the job card). Clicking adds the route to your Job list in place and flips the link to an "in Job list" confirmation without navigating away. It applies to every route type, not just thermal.
- **FAQ "Who do I contact about the app?" now names the current admins.** The answer reads "The app admins — …" and fills the list of names from whoever currently holds the admin role, falling back to "Tittus (strtt) or Alex (vladesca)" if the user list can't be read. Note: once the database is locked (rules published) technicians may no longer be able to read the user list, in which case they will simply see the fallback names rather than a live list — so keep the fallback names current.
- **Confirmed (no change needed):** the position screenshot thumbnail already shows on PM and FWO job cards, not just route cards, whenever that position has a saved SCADA screenshot. The card render adds the thumbnail slot for every job and loads the position's stored screenshot; it only appears when one exists.
- **Fixed: a technician couldn't replace or remove a screenshot they had just added themselves.** Two "add a screenshot" paths — the "Screenshot missing — click to add" quick link on a position or route, and the photo step in the raise-a-job wizard — saved the image but never recorded who added it. Without that ownership stamp the app treated the screenshot as having no owner (which means admin-only), so the technician who added it was blocked from replacing or removing it. Both paths now stamp the uploader as the owner (`equipmentImageMeta` / `routeImageMeta`), and the ownership of the screenshots already in the app was reconstructed from the Activity Log so nobody is locked out of their own uploads. The quick-add link now also respects view-only access.

**Highlights:**
- **Reorganised into four tabs.** The single universal-search screen is replaced by four purpose-built tabs: **Home**, **Positions**, **CBM** and **Parts**. Each does one job well. Nothing about how the data works has changed — only where things live on screen.
- **Home is now a "what's on today" screen.** Your personal Job list sits right under the dashboard, so you land on your work. The global search box stays on Home as a quick escape hatch that still finds anything (positions, parts, routes) and jumps straight to it.
- **Positions tab — raise a job in a few taps.** Find any equipment, open it, and **"+ Add to Job list"** now opens a short wizard: choose a **PM** or a **FWO**, optionally add a **photo** of the position (saved to the position, so everyone sees it), **notes**, and — for a FWO — the **parts** you'll need (search the catalogue or type free text; add as many as you like).
- **Parts tab — browse the whole catalogue.** All parts, 100 to a page, with a **filter box under every column** (APN, Description, Class, Bin, Criticality) that combine, plus Prev / Next paging. Tap any APN to open the part.
- **CBM tab** keeps the existing route search and its "Add to Job list" for route checks, unchanged.
- **Job comments are always visible** on the card now — you no longer have to expand a job to read the notes on it.
- The **guided tour** and the **What's New** note are updated for the new layout.

**Detail:**

### Navigation / information architecture
- Tab bar is now Home | Positions | CBM | Parts. The old standalone "Job list" tab is retired; the job list moved onto Home (its realtime listener is unchanged, still filtered to the signed-in user).
- The dashboard KPI cards ("assigned", "overdue") now scroll down to the Job list on Home instead of switching tabs.
- The "+ Add New Job" button was removed from Home — jobs are now raised from a Position (Positions tab) or a route (CBM tab).

### Search engine (reused, not rebuilt)
- The Positions and CBM tabs reuse the existing search and scoring engine unchanged; each tab simply scopes results via an additive parameter (Positions → equipment only, CBM → routes only). The Home global search still searches everything. Predictive suggestions, keyboard navigation and the wildcard `*` search all behave exactly as before.

### Parts browse
- Filters across all parts held in memory, then paginates, so a column filter always searches the whole catalogue rather than just the visible page. Reuses the same per-column filter-row pattern as the "Parts Associated" table.

### Raise-a-job wizard (Positions)
- On a position, "+ Add to Job list" opens a wizard instead of silently adding a PM. Routes (CBM) are unchanged.
- Jobs are written exactly like any other job: same `workAssigned` shape, same auto-registration of the position, same duplicate check. A PM's notes become the job's first comment; a FWO's job details are stored on the job (field `details`) and shown on the job card. FWO parts are recorded on the job as the parts needed and shown on the card, but are **not** auto-linked to the position or auto-created in the catalogue — link them via the normal flow once confirmed. An uploaded photo is saved to the position's shared image, only offered when the position has no photo yet.

### Job-card display refinements (follow-up, 2026-08-14)
- FWO job cards now show the **job details** in bold at the top of the card, and each part on its own line as **APN — description — Bin location** (previously just the APN and part type). The FWO edit form gained a matching "Job details" field so edits round-trip.
- The job card's **Delete** button was renamed **Remove from Job list** for clarity (matching the wording already used on the route detail view).
- **FWO parts are no longer auto-linked.** Parts you add when raising a FWO are recorded on the job as the parts you'll need (and shown on the card), but the app no longer automatically adds them to the parts catalogue or links them to the position — they might not be right. A technician links them properly via the normal flow once they've confirmed them. This applies to both the Positions-tab wizard and the classic Add/Edit Job form.

### User accounts (follow-up, 2026-08-14)
- **Fixed phantom duplicate users.** When someone signed in with an account that had no profile record, the app used to silently create a bare one (no name or email). Combined with the recent move to `@amazon.com` logins, this could leave a person with two rows — one full record and one bare duplicate. The app no longer auto-creates records: an account with no profile (never set up here, or removed by an admin) is signed out and sent to "Set up your login" instead. The existing bare duplicates were cleaned up.
- **Admins can now remove a user.** Manage Users has a **Remove** button on every account except your own. It signs that person out and locks them to look-only until they set up their login again, and it is logged in the Activity Log. Note: this removes their access to the app but does not delete their underlying Firebase login account — a full deletion is done in the Firebase console if ever needed.

### Session security (follow-up, 2026-08-17)
- **You stay signed in, but not forever.** The app remembers you on your own device so you don't sign in every time. If the account then goes **unused for 7 days**, the next time you open it you're asked for your **PIN** again (your Login ID stays filled in, so it's just the PIN). This limits how long a forgotten or lost device stays open.
- **"This is a shared device" option on the sign-in screen.** Tick it when you're on a shared or borrowed laptop: as soon as that browser is closed the session ends, and the next person gets a **completely blank sign-in screen** (your Login ID is not remembered). Leave it unticked on your own phone or laptop for the normal "stay signed in" behaviour.
- Under the covers: personal devices use persistent sign-in with a 7-day idle re-lock; shared devices use session-only sign-in that clears on close. Activity is tracked quietly (throttled) so an active user is never interrupted.

### Terms & Conditions and Privacy Policy (follow-up, 2026-08-17)
- **New sign-ups must accept the Terms & Conditions and Privacy Policy.** The "Set up your login" screen now has a required tick-box — "I have read and accept the Terms & Conditions and Privacy Policy" — with links that open each document in full. Creating the account is blocked until it is ticked, and the acceptance (with the policy version, currently 1.0, and a timestamp) is recorded against the person's account (`termsAccepted`, `termsVersion`, `termsAcceptedAt`).
- **Both documents are available any time** from the menu (☰) under **Help**: "Terms & Conditions" and "Privacy Policy". Each opens in a full-screen reader with a Close button; the same reader is used from the sign-up tick-box links.
- The documents are the v1.0 texts (effective 14 August 2026). Note: these are still with HR/Legal for review — if the wording changes, the version recorded on new acceptances will be bumped and existing users can be asked to re-accept.

### Guided tour and Job-list wording (follow-up, 2026-08-17)
- The guided tour and the Help page now describe how the Job list actually behaves: a job you **tick complete** is cleared automatically at the **daily 4am sweep**; anything you leave unfinished **carries over and shows in red as overdue** until you complete it (then it clears at the next 4am sweep). The Help page previously said jobs go "overdue after 12 hours", which was wrong — now corrected.
- **Fixed a tour bug:** on the "Job list" step the pop-up could run off the bottom of the screen, so the text was cut off and you could not reach Next / Back to advance. The tour now keeps every pop-up on screen so it stays fully readable.

### Made clear this does not replace APM (follow-up, 2026-08-17)
- The wording throughout now makes plain that this is a **personal shift tracker, not a replacement for APM**. You **add** a PM or FWO to **your own Job list** for the shift — the old wording said "raise a job", which sounded like APM. **Nothing you do here is sent to or recorded in APM:** you keep completing your APM checklists and booking labour and parts in APM exactly as you do now.
- This message now appears everywhere you might wonder about it: a **bold notice on the "Set up your login" screen**, a line inside the **Add to Job list** wizard, the guided **tour**, the **What's New** note and the **Help** page.

### Renamed to "RME Shift Personal Tracker" (follow-up, 2026-08-17)
- The app is now called **RME Shift Personal Tracker** everywhere: the browser tab, the sign-in screen, the header (shown on desktop; it was already hidden on phones to keep the top bar clean), the Help page, the printed route-report footer, and both the **Terms & Conditions** and **Privacy Policy**. The earlier names ("RME App", "RME CBM Reliability App", "LCY2 Reliability App") no longer appear in the app or the policy documents.
- This is a name change only — nothing about how the app works has changed. The Terms and Privacy version stays 1.0 (the documents are still with HR/Legal; the version will be bumped at sign-off).


### Guided tour rewrite, Help & Reference overhaul and FAQ (follow-up, 2026-08-17)
- **The guided tour is now a complete walk-through of everything a technician can do.** It gains a short **Welcome** (with the "this does not replace APM" message up front), a dedicated **Recording CBM readings** step (open a thermal route → Record New Readings → Motor and Gearbox temperatures → Save, with a reminder to also enter them in APM), and an **Anomaly flags & Open Alerts** step explaining what gets flagged and where the alerts collect. The search step now mentions the **wildcard `*`**, the detail step explains **adding photos**, and the FWO wording is corrected (a FWO is one **assigned to you in APM** — the app note is your on-the-floor reference for the equipment, instructions and parts; and if you spot something new, add a job with a note to make raising the FWO in APM easier).
- **Help & Reference rewritten to be comprehensive and role-aware.** Technicians now see only what they can actually do; the admin-only items (Add New, Manage Users, Activity Log, Manage Inactive, Recently Deleted) appear as a separate section for admins only, and the tips are filtered the same way. New sections cover getting around the four tabs, recording readings and alerts, and your account (stay-signed-in, shared device, 7-day PIN re-lock, Change / Forgot PIN). The CBM routes section now states clearly that **thermal readings still have to be entered into APM in the route's checklist** — the app does not send anything to APM.
- **FAQ added to the bottom of the Help page** (rather than a separate menu item): 13 plain-language questions and answers covering APM, PM vs FWO, when jobs clear, recording readings, anomaly alerts, editable fields, linked vs associated parts, photos, searching, staying signed in, PINs, refreshing, and who to contact (the LCY2 RME Reliability Team — Tittus or Alex).

### Thermal anomaly detection now uses the median (follow-up, 2026-08-17)
- Thermal alerts previously compared a new reading against the **mean (average)** of a component's history. They now compare against the **median** — the component's typical reading. The median ignores the odd one-off spike (which is exactly what you are trying to catch), so a single past fault reading can no longer inflate the baseline and hide the next real fault. The 10 °C threshold and the ISO 13373 basis are unchanged.
- The change is applied consistently everywhere the statistic is used: the alert detector, the live green / amber / red tint while you type a reading, the reading hint next to each field, and the "Median" column in the printed route report. All on-screen wording that said "avg" or "baseline" now reads "median".


### Clearer split of what technicians and admins can change (follow-up, 2026-08-17)
This tightens who can change what, so the shared data stays trustworthy while every technician can still do their job and **fix their own mistakes**. Nothing here changes what the app does day to day for the people already using it well; it mainly stops accidental edits and puts the structural changes in admins' hands. No version bump (stays 1.18) and — by request — it is **not** mentioned in the What's New banner.

- **Positions and routes.** A technician can **add a screenshot** when there isn't one, **replace a screenshot they added themselves**, and **add notes** (their own notes can be edited or deleted, as before). The descriptive fields — the ID / number, type, description, and for routes the waypoints and the temperature-reading-required toggle — are now **admin-only**. If one of those is wrong, a technician asks an admin (Tittus / strtt or Alex / vladesca) to correct it.
- **Parts.** A technician can edit the **Bin Location** and the **Repairable** toggle, and add notes. The **APN** is now **admin-only** (it still keeps the old APN searchable as a "Previous APN" when an admin changes it). Everything else stays system-managed from the stores database as before.
- **Screenshot ownership.** (1) If a position, route or part has no screenshot yet, any technician can add one and it is stamped with their name. (2) Once a screenshot exists, only the technician who added it — or any admin — can replace it, so nobody's photo is overwritten by accident. (3) Older screenshots with no recorded owner can only be replaced by an admin.
- **Decommission, delete and reactivate are admin-only.** Marking a position, route or part inactive (the Active toggle), deleting it permanently, and reactivating it are all restricted to admins. (The Active toggle and Delete button no longer appear in the Edit screen for technicians.)
- **Creating new records is admin-only, with a helpful nudge.** If a technician tries to add a **FWO for a position that is not yet in the app**, or to **link a part whose APN is not in the catalogue**, the app no longer creates it silently — it shows a short message asking them to contact an admin (Tittus / strtt or Alex / vladesca) to add it first. The "Add New" create forms are admin-only too.
- **What technicians can still do, unchanged:** add PMs and FWOs to their own Job list, record thermal readings, add / edit / delete their own notes, link existing catalogue parts to positions and unlink links they made, add and replace their own screenshots, and correct a job on their own list.
- **Docs updated to match.** The guided tour, the Help & Reference page and the FAQ now describe this split. Help sections and the FAQ are role-aware: technicians see what they can do, and admins additionally see the fuller picture (editing every field, decommissioning, deleting and creating records). New FAQ entries cover "Why can't I change the ID, type or description?", "I made a mistake — can I fix it myself?", "Can I change a screenshot someone else added?" and "The position or part I need isn't in the app."


## v1.17 — 2026-08-13

**Status:** Deployed and login switched ON 2026-08-13. Login experience refined 2026-08-14 (email-confirmation gate; see the dedicated section below). Firebase rules not yet published (database still open).

**Highlights:**
- **Security build, login stays off until switched on.** All the server-side pieces needed to lock the database down are now in the app and ready. Nothing changes for anyone today: the app still opens with no login. Turning the lock on is a deliberate, separate step done in the Firebase console plus a one-line switch (`AUTH_ENABLED`), documented in `SECURITY_SETUP.md`.
- **New people are look-only until an Admin approves them.** Once login is on, the first time someone signs in they can view everything but cannot edit. They see a "waiting for admin approval" banner; an Admin approves them in Manage Users (the existing "Role review required" flag), after which they can edit normally. This stops a stranger who finds the public URL from changing data.
- **Complete database rules.** The rules now cover every part of the app, including the photo stores, the associated-parts catalogue and the Activity Log that were added after the first rules were written. The Activity Log is append-only (technicians can add entries but not edit or delete them; only Admins prune) and indexed on time.
- **More complete backup.** "Download Backup" now also captures route and equipment photos, the associated-parts catalogue and the Activity Log.

### Login experience & email-confirmation gate (2026-08-14)
Refines how people get in and how editing is unlocked. No version bump (still v1.17).

- **Set up your login** now collects the person's **name** and **Amazon email** and asks them to **confirm their PIN**. The Login ID is the part of the email before the @ (e.g. `strtt`). The login credential is standardised on `<alias>@amazon.com`, which is deliverable for every Amazon employee (confirmed by test), so sign-in stays simple (Login ID + PIN) and works regardless of whether someone normally uses `@amazon.co.uk` etc.
- **Approval by an Admin is replaced by email confirmation.** A new person can view immediately; the app emails them a confirmation link (Firebase built-in verification). When they click it and return to the app, editing unlocks automatically to technician level - Admins never need to review anyone. `canWrite()` for a technician now means "email confirmed" (or an Admin override). Admins can still bump anyone to Admin in Manage Users, and the "Mark reviewed" button remains as a manual override for stuck cases.
- **Forgot PIN** link on the sign-in screen sends a reset link to the Amazon inbox (Firebase password reset).
- **Change PIN** replaces "Switch User" in the menu (Logout stays below it). It re-checks the current PIN, then sets the new one.
- **Dashboard greeting** now uses the person's name ("Good morning, Tittus"); everything else (comments, Activity Log, attribution) still uses the alias (`strtt`).
- Sign-in no longer silently creates an account on an unknown Login ID; it points new people to "Set up your login".
- The pending banner now explains "confirm your email to unlock editing" and carries a **Resend link** button. The app re-checks verification when you return to the tab (and on refresh).
- **Fixed:** the guided **Tour** now reliably auto-starts for a brand-new user after their first login. Previously a background timer ran the tour check while the login screen was still up, which quietly used up its one-time trigger before login finished; the check now waits until you are actually in the app. (Existing users who already completed the tour still won't see it again unless they clear the app data / use a fresh browser.)
- **For the eventual locked-down rules:** technician writes should also be gated server-side on `auth.token.email_verified` (noted for the SECURITY_SETUP runbook).


**Detail:**

### Approval gate (look-only until reviewed)
- New self-registrations are created as `technician` with `reviewed:false`. Until an Admin approves them, `canWrite()` returns false, so every edit is blocked client-side (with a clear "waiting for approval" message) and server-side by the rules. A persistent amber banner explains the state and the body carries a `role-pending` class. Admins and already-approved technicians are unaffected.
- Approval reuses the existing "Role review required (N)" flag and the "Mark reviewed" button in Manage Users — no new screen.

### Firebase rules (see SECURITY_SETUP.md / firebase_rules_v117.json)
- Rewritten for the two-role model and expanded to every node the app now uses: `equipment`, `parts`, `routes` (create/edit for approved technicians, delete Admin-only), `readings`, `workAssigned`, `notes`, `routeImages`, `equipmentImages`, `associatedParts` (approved technician + Admin), `trash` and `users` (Admin-managed; self-registration limited to your own reviewed:false technician record), and `auditLog` (Admin read/prune, append-only for approved users, `.indexOn:["ts"]`).
- Self-registration cannot self-approve or self-promote: the rule forces `role=technician`, `reviewed=false` on the first write.

### Housekeeping
- `AUTH_ENABLED` stays `false` in this build — the security code is dormant until the console rollout. Download Backup node list corrected (added the photo/catalogue/audit nodes, dropped the unused `workLog`). Version bumped to 1.17 and the What's New banner refreshed. `SECURITY_SETUP.md` rewritten with the two-role model, the approval flow and an ordered switch-on runbook.


## v1.16 - 2026-08-13

**Status:** Not deployed yet — deploys together with v1.17.

**Highlights:**
- **Two access levels instead of three.** The old view-only "viewer" role has been retired. Everyone is now either a **Technician** (record readings, link and unlink parts, manage the Job list, add notes) or an **Admin** (everything, plus user management, imports, deletes and the new Activity Log). Any existing viewer accounts are treated as Technicians.
- **New Activity Log (Admins only).** A running, append-only record of who changed what and when: adds, edits, links and unlinks, deletes, readings, notes, jobs, role changes and imports. Open it from the Menu, filter by user, action or item. Entries older than 12 months are removed automatically.
- **Links now remember who created them.** Every part-to-position link records who made it. Once login is enforced, a link can be removed only by the person who made it or by an Admin, so you cannot accidentally undo someone else's work. Legacy links with no recorded owner are Admin-only to remove.
- **The guided tour is now role-aware.** Technicians get the core tour; Admins get extra steps covering the admin tools and the Activity Log. If you have already seen the tour and later become an Admin, you are shown just the new admin steps. "Take the Tour" in the Menu always replays the full tour for your role.

**Detail:**

### Roles collapsed to two (Technician / Admin)
- `normalizeRole()` maps anything that is not `admin` to `technician`, so legacy `viewer` records read as `technician`. All role defaults, the sign-up path, the Manage Users dropdown and the role-change validation now use `['technician','admin']`. View-only wording was removed from the users screen and the login hints.

### Audit log
- A `logAudit(action, entityType, entityId, details)` helper pushes an entry to `auditLog/` on every user-facing mutation: `{ ts, user, role, action, entityType, entityId, details }` with a Firebase server timestamp. It is fire-and-forget and never blocks or fails the underlying action.
- 31 call sites wired in across positions, parts, routes, part links, thermal readings, notes, job-list actions, screenshots and role changes. Bulk equipment import is logged as a single summary entry (imported / skipped counts) rather than one row per record.
- The recorded user is the typed name (no-auth mode) or the login ID (once auth is on). `pruneAuditLog()` deletes entries older than 12 months; it runs on login and whenever an Admin opens the Activity Log.

### Activity Log viewer (Admins)
- `openActivityLog()` shows the most recent 500 entries, newest first, in a filterable table (When / User / Action / Item / Details), reached from a new Menu item. Free-text filters for user, action and item combine.

### Per-user unlink
- Links now store `linkedBy` and `linkedAt` in `parts/<key>/conveyorNotes/<position>`. Unlink is blocked unless you are the link owner or an Admin, on both the position-edit and part-edit screens. Editing a link's Qty/Observations preserves the original `linkedBy`.
- Note: with login not yet enforced, everyone is effectively an Admin, so per-user unlink only starts to bite once the security work lands. Until then it quietly records ownership on every new link.

### Housekeeping
- Version bumped to 1.16 and the What's New banner refreshed. No data migration required: everything above is app behaviour plus new `auditLog/` writes. Existing data is untouched.
- Security follow-up (next project): publish Firebase rules (including `.indexOn: ["ts"]` on `auditLog`), enable backups, then flip `AUTH_ENABLED` to true. Until then the audit log is record-keeping rather than tamper-proof, and per-user unlink is dormant.


## v1.15 — 2026-08-11

**Status:** Deployed 2026-08-13.

**Highlights:**
- **Positions now show their full APM name everywhere**, with the short 6-digit number kept right alongside for scanning. Search results, the position page, route point lists, the Record Readings form, Thermal History, the picker and the printed report all now read the descriptive name (e.g. `AFE2.0.DIS.LN.01.703010`) instead of just `703010` — nothing was renamed in the database, this is a display change and no data was lost.
- **Tap any position, part or route anywhere in the app to open its full detail page.** That includes the APN entries under a position's “Parts Associated” list — they are now links: known parts open the part page, and APNs not yet in the parts database open a small info card built from the imported APM catalogue reference.
- **Decommissioned equipment has been cleared out of the live routes and moved to Inactive Items**, and the affected routes had their end-points corrected.
- **Your Job list order now syncs across devices.** The order you set with the arrows (or drag) on your laptop now shows in the same order on your phone — the plan is saved to the database instead of only to the device you arranged it on.
- **Search now understands a `*` wildcard:** e.g. `CB.SRT.01.*.01` lists all ten induction `.01` positions at once, and `CBM.ULTS.*` lists every Ultrasound route.
- **Filter the Linked Parts and Parts Associated lists on a position.** Each of those two tables now has a small filter box under every column heading (APN, Class, Bin, Qty, Description, Criticality, Observations for Linked Parts; APN, Class, Qty, Description for Parts Associated). Type in one or more boxes to narrow a long list instantly — filters combine, so you can e.g. find a part class with a matching description in one step.

**Detail:**

### Full position names (display only, no data change)
- A `positionName` field (the full APM equipment name) was written to 3,497 position records. The short conveyor/position number is unchanged and stays the scannable ID.
- A shared `posDisp()` helper renders “full name + grey short number” consistently across: position search results and the predictive dropdown, the position detail header, the route detail Route Points list, the Record Readings point titles, the position picker, the Linked Positions on a part page, Thermal History headings, and the printed route report's Route Points list.
- After a follow-up audit, another 173 positions were matched 1:1 to a unique APM name and assigned (143 live, 30 decommissioned). The remaining 169 keep showing their number only: 89 are ambiguous (a short tag like `01` or `12` matches many assets) and 80 are absent from the APM export entirely. See `Position name audit v1.15.xlsx`.

### Cross-linking everywhere
- Every place that names a position, part or route is now a link into that asset's detail view: routes-containing-this-position (Start/End cells), the burger-menu Alerts and Due lists, Linked Parts and Parts Associated tables, and existing search/job links.
- “Parts Associated” APNs: 2,985 of 3,464 associated APNs matched a part record and link straight to the part page; the remaining ones open an info popup (“not in the parts database yet”) from the imported reference so nothing is a dead end.

### Decommissioned points moved to Inactive
- Using a status-aware reconciliation against the APM export (`equipment_status` I = installed, D = decommissioned), 27 reading-points across 5 active routes that mapped only to decommissioned equipment were removed from those routes; none had recorded readings, so no history was lost.
  - `CBM.THERMO.562` and `CBM.THERMO.862`: dropped `180070`, new end-point `180170`.
  - `CBM.THERMO.903`: whole route was decommissioned — set inactive.
  - `CBM.ULTS.46`: dropped `270220/230/240/250`, new end-point `270210`.
  - `CBM.ULTS.114`: dropped 12 dead points, new end-point `182210`.
- 17 decommissioned equipment records were set inactive (they now live under “Manage Inactive Items” and can be restored). End-point rule used: the largest 6-digit number becomes the new end-point.
- All changes were backed up to `Database update\decomm_backup_20260811_141039.json` before applying.

### Job list order now syncs across devices
- Previously the order you arranged your jobs in was saved only to that device's browser (`localStorage`), so a plan built on the laptop never reached the phone.
- The order is now stored in Firebase as a `sortIndex` on each job and read back when the list renders, so any device signed in as you shows the same order in real time. Re-ordering writes are debounced (rapid arrow clicks = one save). Completed jobs still sort to the bottom.
- Note: the very first time you open the list after this update your existing order resets to newest-first — just re-arrange once and it will stick everywhere.

### Route point ordering (unchanged, confirmed)
- Route detail and the Record Readings form stay numerical ascending; Thermal History and the printed / Excel report stay in APM walk order (as decided in v1.13).

### Wildcard search
- Search now accepts a `*` wildcard so you can pin the parts of an ID you know and let the rest vary. `CB.SRT.01.*.01` returns all ten induction `.01` positions (ID11.01–ID25.01); `CBM.ULTS.*` lists every Ultrasound route; `*.ID23.*` returns the five ID23 sub-positions.
- Rules: dots stay literal, each `*` matches any run of characters, and the pattern is anchored at both ends (so `CB.SRT.01.*.01` excludes `.02`–`.05`). It applies to the ID field of positions, parts and routes, in both the full search and the live dropdown. A query with no `*` behaves exactly as before — nothing existing changes.

_Note: v1.15 ships together with the still-undeployed v1.12 hotfix, v1.13 and v1.14 in one deploy._

## v1.14 — 2026-08-06

**Status:** Not deployed yet.

**Highlights:**
- **Redesigned home screen** — the landing page now leads with a scan shortcut and three at-a-glance counts: Jobs assigned, Jobs overdue (shown in red) and Open thermal alerts. Below that, a “What’s left” panel breaks your open jobs down by type (e.g. 3 thermal routes, 1 ultrasound route, 1 PM). On phones it uses a field-first layout with a large “Scan a QR code” button; on laptops it stays a compact console. The old “Due for reading” tile was removed.

**Detail:**

### New landing dashboard (mobile field-first / desktop console)
- `renderDashboard` was rewritten to read live from `workAssigned` (filtered to the signed-in user) instead of counting rendered cards. Counts:
  - **Jobs assigned** = your jobs not yet marked done.
  - **Jobs overdue** = open jobs carried past the 4 a.m. work-day rollover, using the exact same rule as the Assigned Jobs tab (`createdAt` before the most recent 04:00). The tile turns red when the count is above zero.
  - **What’s left** = your open jobs grouped by work type; CBM jobs are split into Thermal / Ultrasound / Other by their CBM type. PM and FWO show as single lines for now (a fuller PM/FWO breakdown is planned for a later release).
  - **Open alerts** = the existing thermal anomaly scan (unchanged).
- The “Due for reading” tile was removed from the dashboard per field feedback. The 4 a.m. sweep and overdue logic themselves are unchanged — the dashboard only surfaces them.
- Responsive from one set of markup: at ≤ 640 px (phones) it shows the large cyan “Scan a QR code” hero and stacks the KPIs; above that (laptops) it shows a three-across KPI console, with scanning available from the existing camera button next to the search box.
- The scan shortcut opens the existing QR scanner (positions and parts).

### Home tab refinements (mobile field feedback)
- The **Search tab is renamed to Home**, since it now carries both the dashboard and the search bar.
- **Mobile search results now wrap correctly.** Long part descriptions were running off the right edge on iPhone (an iOS Safari flexbox quirk with the responsive result cards), which pushed the whole page sideways. The result cards were switched to a wrap-safe layout, so descriptions wrap onto multiple lines and the page no longer scrolls horizontally.
- **The camera button next to the search box is hidden on phones** (it duplicated the big “Scan a QR code” button on the home screen). It stays on laptops/desktop, where there is no scan hero.
- **The dashboard is now pinned to the Home page.** Returning to Home from a detail view used to leave the page blank until you tapped the RME logo; now the dashboard re-appears automatically whenever there is no active search.
- **“Assigned Jobs” is renamed to “Job list”** (the tab, its page heading and all the related messages), and the job buttons on search/detail views now read **“+ Add to Job list”** / **“− Remove from Job list”**. The dashboard’s “Jobs assigned” count keeps its name (it is a number, not the list itself).

### Link a position from the part screen (two-way linking)
- The part detail’s **Linked Positions** card now has a **“+ Link Position”** button. Until now you could only link a part *from* a position (the “+ Link Part” button on a position); you can now do it from either side.
- Tapping it opens a small form where you **scan or type a conveyor / position number** (with type-ahead suggestions), then enter the **quantity** and any **observations** — the same details as the existing part-linking flow. Confirming links the part to that position, records the quantity/observations, and (as before) removes it from that position’s APM “associated parts” suggestions.

### Route Points shown in numerical order on the route screen
- On a route’s detail screen the **Route Points** list is now sorted in numerical ascending order (matching the Record Readings form). It previously showed the APM walk order. The **Start / Waypoint / End** tags follow that same order to reflect the physical walk — the lowest-numbered point is Start, the highest is End, everything in between is a Waypoint. Thermal History (and the printed report / Excel export) is unchanged — it stays in APM walk order.

## v1.13 — 2026-08-06

**Status:** Not deployed yet.

**Highlights:**
- **Thermal History is now locked to APM order, for good** — the thermal history on a route's detail screen always lists reading points in APM walk order, and stays that way even if someone re-orders the route's points by editing the route. Each route now carries its own authoritative APM sequence (imported directly from APM), and the history reads from that instead of from the editable points list. The Record Readings form and the Route Points list stay in numerical order as before.

**Detail:**

### APM order decoupled from the editable route
- Previously the thermal history followed the order of the route's `motors` (reading-points) list. That list is rebuilt whenever the route is edited, and gets rebuilt in numerical order, which would silently undo any APM ordering. With 100+ people able to edit routes, that ordering was fragile.
- Each route now stores an authoritative `apmOrder` field (the list of position tags in APM walk sequence, imported from the APM export). Two new helpers — `apmOrderKeys` (for the history's point headings) and `apmOrderComponents` (for the print/PDF report and the Excel export) — sort by this field, falling back to numerical order when a route has no `apmOrder` recorded.
- `apmOrder` was imported for 639 routes (every route whose points all resolve against the APM export, including all 51 routes that currently have readings). The 15 routes that don't cleanly resolve keep the previous numerical-order behaviour via the fallback.
- The field is additive: it does not touch the `motors` list, so editing a route (which rebuilds `motors`) no longer affects the history order. Readings are keyed by component name, not by position, so re-ordering never detaches a reading.
- No stored readings are changed. This complements the v1.12 display-time ordering by giving it a stable source of truth that route edits cannot disturb.

## v1.12 — 2026-08-03

**Status:** Not deployed yet.

**Highlights:**
- **Screenshot on the job card** — the Assigned Jobs list now shows the route (or position/SCADA) screenshot right on each job card, in the space beside the job title. Tap it to open fullscreen and pinch to zoom, the same as anywhere else in the app. Cards grow a little to fit the image while keeping its aspect ratio.
- **Readings appear in the order that makes sense** — the Record Readings form now lists points in tag/number order (703245 before 703250, ID12.05 before ID13.01), so entering readings follows the physical walk. Reviewing a route's thermal history now always shows past readings in APM order (the order the components appear in the route), no matter what order they were recorded or edited in.
- **Edit a linked part's quantity and observations** — when you edit a position, each linked part now shows its current quantity and observations and has an "Edit Qty/Obs" button next to Unlink. You can add or correct these at any time, not only when you first link the part.
- **Parts Associated protected from accidental removal** — the remove (✕) button in the Parts Associated list is now hidden until you tap "Edit list" in that section. The "Link" button is always available; you can only remove an imported reference after deliberately entering edit mode.
- **New app logo** — the header now shows the proper Amazon "amazon rme" wordmark with the real Amazon smile, in white, replacing the old hand-drawn arrow. It reads cleanly on the dark header.
- **Security and quality hardening** (bundled with this release, no separate version bump) — text you type (descriptions, notes, waypoints, part/supplier fields) is now fully escaped everywhere it is shown, so it can never be treated as page code; the six external libraries the app loads (Firebase, Chart.js, XLSX, the barcode scanner) are pinned with integrity checks so a tampered copy is rejected; keyboard focus outlines and image alt text were added for accessibility; and an unused block of leftover styling was removed.

**Detail:**

### Assigned Jobs screenshot thumbnail
- Each job card renders a thumbnail of the linked route screenshot (CBM route jobs) or position SCADA screenshot (equipment jobs), sized to fit within roughly 210×110 px on desktop and 120×78 px on mobile, aspect ratio preserved.
- The image loads on demand using the same lazy-load path added in v1.11 (`routeImages` / `equipmentImages`), and is cached per session so re-rendering the list (e.g. ticking a job done) does not re-download it.
- Tapping the thumbnail opens the existing fullscreen viewer with pinch-to-zoom / pan / double-tap, and does not expand the card.
- Jobs with no screenshot simply show no thumbnail; the card layout is unchanged for those.

### Reading order
- The **Record Readings** input form now sorts reading points by tag using a natural sort, so `703245` comes before `703250` and `CB.SRT.01.ID12.05` before `CB.SRT.01.ID13.01` (and 9 before 10, not "10 before 9"). This matches the order you physically walk the route. Step-by-step mode follows the same order.
- The **thermal history** on the route detail screen now shows each reading's components in APM order (the order they appear in the route's list), regardless of the order the reading was recorded or later edited in. This is a display-time ordering only: no stored data is changed and nothing is migrated. A component that is no longer in the route's current list is shown at the end rather than dropped, so nothing disappears from history.

### Linked part quantity & observations
- A part's quantity and observations for a position (stored as `conveyorNotes`) could previously only be entered at the moment you linked it. If you skipped them, or needed to correct them later, there was no way back in.
- The position edit screen's "Linked Parts" list now shows each part's current Qty and observations inline, with an "Edit Qty/Obs" button that opens a small dialog pre-filled with the current values. Saving writes the updated note (`parts/<part>/conveyorNotes/<position>`); no other data is touched, and the list refreshes in place.

### Parts Associated — remove hidden behind Edit mode
- The Parts Associated list (the imported catalogue reference) showed a red ✕ to remove an entry, which was easy to hit by accident. That ✕ is now hidden by default and only appears after you tap "Edit list" in the section header (admin only). Tapping it again ("Done") hides the remove buttons. Linking a part is unaffected and always available.

### New app logo
- The header logo was replaced with the Amazon "amazon rme" wordmark using the correct Amazon smile. "amazon" is shown in white (reversed for the dark navy `#232F3E` header) with "rme" and the smile in the app cyan (`#00A8E1`). It is embedded inline as a PNG at 28 px height, in place of the previous hand-drawn SVG arrow, whose shape never looked quite right.

### Security and quality hardening (bundled, no version bump)
- **Cross-site-scripting cleanup.** Every place that displays text entered by users — equipment/route/part descriptions, notes, waypoints, APN, bin location, manufacturer and supplier fields, and thermal component names/values — now passes through the standard HTML-escaping helper, closing several XSS gaps that remained in the edit forms and thermal history. The note-edit button (which lives inside an `onclick` handler) uses a dedicated helper that also neutralises single quotes and backslashes so a note can't break out of the handler. The old partial `.replace(/"/g,'&quot;')` pattern (which missed `< > &`) was replaced throughout.
- **Subresource Integrity (SRI).** The six external scripts loaded from CDNs — three Firebase 9.23.0 modules, Chart.js 4.4.0, XLSX 0.18.5, and the ZXing 0.19.1 barcode library — now carry SHA-384 `integrity` hashes and `crossorigin="anonymous"`, so the browser refuses to run them if the delivered file doesn't match the expected content.
- **Keyboard focus visibility.** Added a `:focus-visible` outline for links, buttons, and form controls so keyboard users can see where they are (previously only text inputs had a focus style).
- **Image alt text.** Added `alt` descriptions to the four SCADA/route detail-screen images.
- **Dead CSS removed.** Deleted an orphaned `.work-job-card` style block (about 16 rules); the Assigned Jobs cards actually use `.work-card`, so this styling was never applied.

## v1.11 — 2026-07-31

**Status:** Deployed 2026-07-31; migration complete (cache 6.67 MB → 1.52 MB).

**Highlights:**
- **Faster startup, especially on mobile data** — route and position photos are no longer bundled into the main data the app downloads on open. They now load on demand, only when you open that specific route or position. The core data pulled on startup drops from about 6.7 MB to 1.6 MB, so searching and browsing feel quicker on a phone in the building.

**Detail:**

### Image split (startup performance)
- Route screenshots and position (SCADA) screenshots were previously stored inline inside the `routes` and `equipment` records. Because the app loads those records in bulk for search and matching, every screenshot was downloaded on startup even though a screenshot is only ever shown when you open one route or position. 89 route images (4.3 MB) and 14 position images (0.8 MB), about 5.1 MB in total, rode along on every load.
- Images now live in separate `routeImages` / `equipmentImages` stores and are fetched individually when a detail or edit screen opens (each is roughly 50 KB, so it appears instantly). The `routes` data the app caches shrank from 4.9 MB to 0.6 MB.
- No visible change to how you add, view, or replace a screenshot: same buttons, same screens. Existing images were migrated automatically, so there is nothing to re-upload.


## v1.10 — 2026-07-29
**Status:** Deployed 2026-07-29; field-tested 2026-07-31. This upload folded every unreleased change into a single drag-drop: the v1.10 batch below plus the v1.09 items (iOS scanning, smart scan routing, search-box upgrades, results summary, code-audit fixes) and the older v1.07/v1.08 items still pending (Parts Associated, route audit, overnight-work fix, dead-code sweep, DB cleanup).

**Highlights:**
- **Home dashboard** — the Search tab now opens on a small dashboard: a greeting, today's date, a big Scan button, and three tap-through tiles (Pending jobs, Open alerts, Due for reading). If any routes need attention, the top three appear as red cards you can tap straight to the route.
- **Open Alerts view** — a new burger-menu entry lists every thermal route whose most recent reading is more than 10°C from the component's own baseline (ISO 13373). A red badge on the burger button shows the count. The same screen has a "Due for a Reading" section for thermal routes recorded before but not in the last 7 days.
- **Record form redesigned** — opening a thermal route to record readings now shows a per-component baseline hint (last value, historical average, sample count), and each input tints green / amber / red as you type based on the deviation from that component's baseline. A sticky save bar shows the running "N of M entered" counter.
- **Step-by-step recording mode** — optional mode that walks you through one reading at a time with a large on-screen number pad (great for gloves / cold hands). Inputs become read-only so a stray tap can't overwrite them.
- **Drafts survive interruptions** — partly-typed readings are saved to the phone as you go, so if you lock the phone, get called away, or the app closes mid-route, the numbers are still there when you reopen it.
- **Offline reading buffer** — if you take readings without signal, they save locally and a small "waiting to sync" banner appears at the top. As soon as the phone reconnects, they upload automatically and the banner clears.
- **Grouped anomaly summary** — when a reading trips more than one alert, they now appear in one summary modal with a single shared note, instead of one modal per component.
- **Search results become tap-cards on mobile** — the wide routes and parts tables now stack into readable cards on narrow screens; on desktop they stay as tables.
- **Reorderable work cards** — drag work cards on desktop or tap the ▲ / ▼ arrows on mobile to change job order. Your order is remembered locally per user. Times on cards show "just now / Nm ago / HH:MM / Yesterday HH:MM".
- **Trend sparklines** — route search results and thermal work cards show a tiny 12-reading line chart, colored green / amber / red by the last vs average deviation.
- **Print / Save PDF route report** — every route detail has a Print button that opens a clean printable report (route metadata, points, last 6 thermal readings per component with average, latest anomaly flags, and route notes). No new library; works from the browser's standard print dialog (including "Save as PDF" and iOS Safari's Share → Print).
- **Higher-contrast tabs** — the inactive Search / Work Assigned tab is lighter and heavier, and the active tab has a bright cyan accent so it's obvious which section you're looking at.

**Detail:**

### Home dashboard
- Fills the empty state of the Search results area on load and whenever the search box is cleared. When you run a real search it's replaced by results; clearing the search brings it back.
- Pending jobs count comes from the live Work Assigned list, so it's always in sync with the Work tab.
- Alerts and Due tiles read from a shared thermal-scan (2-minute cache) so opening the dashboard, the burger badge and the Open Alerts view all reuse one set of Firebase reads.
- Big Scan button uses the same universal scanner as the Search box (native `BarcodeDetector` on Android/desktop, ZXing fallback on iPhone).

### Open Alerts + Due for a Reading
- The scan iterates only active thermal routes with defined motors/gearboxes and pulls each route's last 15 readings in parallel. Routes with fewer than four total readings are skipped for alert scoring (need a latest reading plus at least three prior for a baseline).
- Each component's baseline is computed from prior readings only (the reading being scored is excluded), matching the semantics used at record-time. Threshold is 10°C in either direction.
- Due list: thermal routes that have at least one reading on record but whose most recent one is older than 7 days. Never-recorded routes are deliberately excluded so the list doesn't flood with un-initialised routes.
- Alerts sort by biggest deviation first; Due sorts by oldest first.

### Record form
- Layout groups each reading point (Motor + Gearbox) as one card. Motor first, then Gearbox, per the memory convention.
- Baseline hint reads the route's last 10 readings and per component computes: last value, average, and sample count. Fewer than 3 samples shows "no history yet" or "(3+ for alerts)" so it's clear when tinting will kick in.
- Live tint (`recTint`): green under 7°C deviation, amber 7–10°C, red at 10°C or more. Uses each component's own average.
- Sticky bar (`.rec-savebar`) at the bottom shows a running "N of M readings entered" counter and holds the Save / Cancel buttons within thumb reach on mobile.
- Step-by-step mode (`enterStepMode`) hides all but the active point, sets every input `readonly`, and reveals a 3x4 number pad plus Prev / Show all / Next / Save controls. The bottom progress bar fills as you go. Focusing a specific point jumps the step index.
- Drafts (`saveDraft` / `loadDraft` / `clearDraft`): keyed per route in localStorage under `rme_draft_<routeKey>`, storing every non-empty input by its DOM id (plus the note text under `__note`). Fires on every keystroke. Restored on open with a "Draft restored" toast that names the count. Cleared on successful save (online or offline).

### Offline / sync
- `.info/connected` and `navigator.onLine` are watched; if either drops, an offline banner shows at the top of the app.
- Saving a reading while offline stores the payload in localStorage (`rme_pending_readings`) with the route key, route number, readings, note, timestamp, and recorded-by. A "sync status" strip shows the pending count.
- When the app reconnects, `flushPendingReadings` pushes everything to `readings/` and any notes to `notes/routes/`, then clears the buffer and shows a synced confirmation. The push order matches the order captured, so the earliest offline reading gets the earliest server timestamp.

### Anomaly summary
- `_detectAnomaly(component, currentValue, sharedHistory, displayLabel)` is now pure and returns a structured alert (or null). `saveRecordedReadings` runs it in a loop and collects a list before deciding to prompt.
- If any component alerts, one `showAnomalySummary` modal appears with a per-component card (over/under, reading vs average, deviation) and a single note textarea. Save writes one note per component to `notes/routes/<key>` with the prefix `[THERMAL ALERT]`, sharing the user note text at the end.

### Responsive search tables
- The Routes and Parts result tables carry `class="rtable"` with `data-label` on every `<td>`. Under 640 px they collapse to tap-cards using CSS `td::before { content:attr(data-label); }`, with the header row hidden.

### Work reorder + relative times
- Non-done cards carry `draggable="true"` on desktop; the existing drag handlers are now wired up.
- Every card also has a top-right ▲ / ▼ pair that swaps the card with its non-done sibling in the given direction.
- Order is persisted in `localStorage` under `work_order_<login>` on every reorder and on every Done toggle. `loadWorkAssigned`'s sort applies: done last, then saved-order index, then createdAt descending, so a new job lands at the top the first time it appears.
- Added-time and note-times use `formatWorkTime` (just now / N minutes ago / HH:MM / Yesterday HH:MM / date HH:MM) instead of the previous raw locale time.

### Tab contrast
- `.tab` inactive color moves from `#d5dbdb` to `#eaeeef` and weight 500 → 600; `.tab.active` gets a bright `#4cc3ef` foreground, weight 700, and a subtle `rgba(255,255,255,0.06)` background so the active section is obvious.

### Sparklines
- `sparklineSvg(values, w, h)` hand-draws a `<polyline>` plus a last-point dot inside a fixed-size SVG (green / amber / red by last-vs-average deviation, thresholds 7 and 10). No external library.
- `_getSparkValues(rk)` reads the last 12 readings for the route (with a 90-second per-route cache), averages each entry's numeric readings into one trend point, and returns the array.
- Placeholders (`<span class="rspark" data-rk="<key>">`) are injected on thermal-route search rows and thermal CBM work cards; `renderSparklines(container)` fills them asynchronously after render.

### Print / PDF route report
- Every route detail page has a **Print / Save PDF** button (`printRouteReport(routeKey)`). It builds a print-only report into a hidden `#print-root` container, adds `body.printing`, calls `window.print()`, and cleans up on `afterprint`.
- Print CSS hides every direct body child except `#print-root`, sets `@page { margin: 14 mm }`, and avoids page-breaks inside sections and table rows.
- Report content: header (title, generated timestamp, user); metadata table (route number, type); description; route points (Start / waypoints / End); thermal readings (last 6 per component with an average column); anomaly flags on the latest reading; the last 30 route notes.
- No new library, no CSP change. Works from every browser's standard print dialog (including "Save as PDF" and iOS Safari's Share → Print sheet).

### Version stamps + caches
- `APP_VERSION` → `1.10`; HTML top comment → v1.10; What's New banner → v1.10 with a new bullet list. New readings invalidate both the alerts scan cache and the affected route's sparkline cache so the dashboard, badge and lists refresh on the next open.


## v1.09 — 2026-07-29
**Status:** Deploying in OPEN mode. This one upload bundles everything pending: the v1.09 items here, the v1.08 items (barcode scan in Search, search-Enter fix), and the v1.07 items (Parts Associated, route audit, overnight-work fix, dead-code sweep, DB cleanup).

**Highlights:**
- **Barcode / QR scanning now works on iPhone** — the scanner previously relied on a browser feature (`BarcodeDetector`) that iOS Safari doesn't have. It now falls back to an in-page scanning library, so iPhones scan too. Android and desktop Chrome/Edge keep using the fast built-in detector.
- **Scan straight to what you need** — scanning a route number jumps directly into recording a reading for that route; scanning a position or part opens its detail page; anything else drops into the search box and runs the search.
- **Search box upgrades** — arrow keys move through the suggestions and Enter opens the highlighted one; a clear (x) button empties the box in one tap; recent items you've opened appear when the box is empty.
- **Torch and buzz while scanning** — a flashlight button appears when the device supports it (for low light), and the phone gives a short vibrate on a successful scan. Both are no-ops on iPhone (the browser doesn't allow them there) and harmless.
- **Results summary + remembered filters** — the results page shows a short count (e.g. "Found 3 positions and 1 route"), and your Positions / Parts / Routes filter choices are remembered between searches.

**Detail:**

### iOS / universal scanning
- When the browser has a native `BarcodeDetector` (Android, desktop Chrome/Edge) the scanner uses it directly — fast, nothing to download.
- Otherwise (notably iOS Safari) it lazy-loads the ZXing library from the existing allowed CDN and decodes from the live camera stream. This is the change that makes iPhones work.
- The rear camera is preferred (`facingMode:environment`); the stream and library are always torn down on close, so there's no lingering camera light.

### Smart scan routing
- On a successful read the scanned value is matched against the data: an exact route number goes to record-a-reading; an exact position or part opens its detail page; otherwise the value fills the search box and runs a normal search.
- A double-fire guard marks the scanner inactive before the first async step so a single scan can't trigger two actions.

### Search box
- Suggestions are keyboard-navigable: ArrowDown / ArrowUp highlight an item, Enter opens the highlighted suggestion (or runs a full search if none is highlighted), Escape closes the list.
- A clear (x) button appears inside the box when it has text and empties it in one tap.
- Recent items (the last few positions, parts, or routes you opened) appear when the box is focused and empty. They're stored locally on the device.

### Torch, vibrate, and results
- The torch/flashlight toggle appears in the scanner only if the camera reports the capability; it toggles the camera track's torch constraint.
- A short `navigator.vibrate` fires on a successful scan where supported.
- The results page prints a count-summary line, and the Positions / Parts / Routes section filters are saved to and restored from local storage.

### Code audit fixes
A static-analysis pass over the whole file (function references, handlers, DOM IDs, Firebase paths, duplicate declarations) found and fixed the following. All are folded into this same v1.09 upload; none change how the app looks or behaves for normal use.
- **Faster, lighter startup** — on load the app was silently subscribing to the entire equipment, parts, and routes data (the routes data alone is several MB of embedded images) to fill three on-screen lists that no longer exist, then discarding it. Those three subscriptions are removed, so the app opens with less network traffic and memory use.
- **"Add it now" for an unregistered route now works** — when adding a CBM job for a route that isn't registered yet, choosing "add it now" used to target an old, permanently-hidden form and appeared to do nothing. It now opens the proper Add Route form with the route number pre-filled.
- **Side-menu no longer pops open unexpectedly** — opening an add-form from outside the side menu (e.g. the "Add New Part" button shown when a part search finds nothing) could accidentally slide the menu open. The add-form now only closes the menu if it was already open.
- **Thermal export filename** — the "Export to Excel" button on a thermal route now names the file with the route number instead of leaving it blank (e.g. thermal_readings_route_CBM.THRM.01.xlsx).
- **Housekeeping** — removed an old unused thermal-save function (superseded by the current save path) plus the three dead list functions above, and corrected a stale code comment. About 110 lines / 8 KB trimmed, no behaviour change.


## v1.08 — 2026-07-29
**Status:** Superseded by v1.09 (never shipped on its own) — its items are included in the single v1.09 deploy. Bundles the pending v1.07 work below (dead-code sweep, overnight-work fix) plus the two new items here.

**Highlights:**
- **Scan a barcode / QR code from Search** — a camera button next to the search box opens a live scanner; a successful scan drops the value into the search box and runs the search automatically. (Rebuilds the old removed `startQRScan` stub properly, wired to a real button.)
- **Fix: search now responds immediately on Enter** — pressing Enter closes the predictive-suggestions dropdown and shows the results straight away; no more clicking elsewhere to dismiss the dropdown first.

**Detail:**

### Barcode / QR scanning in Search
- New camera button (📷) sits to the right of the search input.
- Uses the browser's built-in `BarcodeDetector` with a rear-facing camera (`facingMode:'environment'`). Detects QR plus common 1-D/2-D barcodes (Code 128/39/93, EAN-13/8, UPC-A/E, Codabar, ITF, Data Matrix, Aztec, PDF417) — the exact set is filtered to whatever the device supports.
- Full-screen scanner overlay with a live video preview, a green aiming line, and a Cancel button. On a successful read the overlay closes, the code is written to the search box, a toast confirms it, and `searchAll()` runs.
- Graceful fallbacks: if `BarcodeDetector` isn't available (e.g. iOS Safari) it explains to use the phone's Camera app and paste; if the camera permission is denied or unavailable it shows a clear message and closes. The camera stream is always stopped on close (no lingering camera light).

### Fix: predictive search closing on Enter
- Previously, pressing Enter ran the search but the suggestions dropdown stayed open (a debounced suggest timer re-opened it ~300 ms later), so you had to click elsewhere to clear it.
- `searchAll()` now cancels any pending suggest timer and hides the dropdown as its first action; the Enter handler also blurs the input (closing the on-screen keyboard on mobile). Clicking the Search button behaves the same way.


## v1.07 — 2026-07-16
**Status:** Deploying in OPEN mode (login / permissions stay off until the secure-mode rollout).

**Highlights:**
- **Parts Associated** — imported catalogue reference list on every position; link parts straight from it (see below).
- **Route data audit** — all 372 active routes reconciled to the master CBM sheet.
- **Accessibility** — modal focus management, keyboard/Escape handling, ARIA roles.
- **Login switch (dormant)** — `AUTH_ENABLED` flag; ships open, flip to secure later.
- **Technician permissions** + **security-rules compatibility** groundwork (active only in secure mode).
- **Fix: thermal readings failed to save on any dotted-name position** (SLAM, CB, AFE, ESTOP, etc.) — see below.
- **Fix: unlinked/linked parts lingered until manual refresh** — stale cache; the list now updates instantly, see below.
- **Add to Work ↔ Remove from Work toggle** — on a position/route detail page, once a job is added the green button becomes a red “Remove from Work” button (and flips back on removal). No more hunting through Work Assigned to undo a mis-tap.

Full detail of each item below.


## Cleanup — dead-code sweep (2026-07-29)
**Status:** In working file, deploys with v1.07. No behaviour change — only unreachable code removed.

Removed 19 functions that were never called anywhere in the app (leftovers from earlier Quick iterations, since superseded by the current wired equivalents), plus two orphaned globals and some dead CSS:

- **Removed functions:** addRouteToWork, addWorkNote, burgerBulkImport, clearAllJobs, clearForm, deleteEntry, deleteJob, detailDelete, filterTable, loadThermalRoute, printBlankSheet, relinkRoute, removePicture, replacePicture, saveNewRoute, startQRScan, toggleRouteActive, stopQRScan, and the already-noted markJobDone/checkOverdueJobs.
- **Removed globals:** `qrStream` (only used by the dead QR-scan stub).
- Live functionality is unaffected — deletes go through `deleteWork`/`confirmDetailDelete`, notes through `saveWorkJobNote`, thermal recording through `goRecordThermal`, route creation through the import flow, etc. Every remaining on-click handler was verified to resolve to a defined function.

**Net:** ~300 lines removed, file ~365 KB (was ~385 KB). Syntax verified, braces/parens balanced.

**Note — QR/barcode scanning:** the removed `startQRScan` was a stub for scanning a position's QR/barcode to auto-fill the number. It referenced UI elements that no longer exist and was never reachable. If we want QR scanning as a real feature later, it should be rebuilt and wired to a button properly.


## Fix — uncompleted work no longer deleted overnight; overdue now shows in red (2026-07-29)
**Status:** In working file, deploys with v1.07

**The bug you hit:** thermal routes left assigned but not marked complete were being *deleted* at the 4am day-boundary. `cleanupOldWork()` was removing every job older than the cutoff regardless of status.

**Fixed / added:**
1. **Uncompleted jobs carry over.** The overnight cleanup now only removes jobs that were already marked **done** before the cutoff. Anything still pending stays in your queue the next day.
2. **Overdue jobs show in red.** A pending job created before today's work-day boundary now renders as a red card with an **OVERDUE** badge. (The old `checkOverdueJobs()` never worked — it read a `createdAt` attribute the card never set, styled a class name that didn't match the card, and only ran once so live updates wiped it. Overdue state is now computed inline on every render, so it's always correct.)
3. **Completing an overdue job clears it instantly.** Toggling an overdue carry-over to done removes it from the queue immediately (rather than leaving it greyed until the next 4am sweep). Same-day jobs still grey out and clear on the normal overnight cycle.

**Dead code removed:** the broken `checkOverdueJobs()` function, the unused `markJobDone()` function, and two orphaned `.work-job-card.overdue` CSS rules. (Noted: the wider `.work-job-card` CSS block, ~14 rules, is entirely unused — safe to remove in a later tidy-up.)


## Feature — Add to Work / Remove from Work toggle (2026-07-28)
**Status:** In working file, deploys with v1.07

Previously, adding a position or route to Work Assigned from its detail page simply hid the “+ Add to Work” button; removing the job meant navigating to the Work Assigned tab. Now:

- Clicking **+ Add to Work** adds the job and the button immediately becomes red **− Remove from Work**.
- Clicking **− Remove from Work** deletes your matching job(s) and the button flips back — both with a confirmation toast.
- Only your own jobs are affected (matched on login + route/position number). Completed jobs are untouched — they already move to the work log.


## Fix — Recently Deleted now actually purges after 7 days (post-v1.07 scan)
**Date:** 2026-07-28
**Status:** Fixed in working file, deploys with v1.07

The Recently Deleted screen has always said "Items are permanently removed after 7 days", but no purge code existed — trashed items from early June were still in the database. Opening the screen (admin) now deletes anything trashed more than 7 days ago before the list renders. Items without a valid `deletedAt` are left alone.

## Database cleanup — full app + database scan (2026-07-28, no code change except the purge fix above)
A record-by-record integrity scan of all Firebase nodes. App code came back clean (no ID collisions, no stale-cache paths, syntax OK). Database fixes applied directly:

- **Orphaned thermal history recovered** — routes 506 and 888 had readings stored under legacy bare-number keys from before the APM rename; invisible to history/charts/anomaly baselines. Migrated to `CBM_THERMO_506` / `CBM_THERMO_888` (3 recording sessions) and the legacy keys removed.
- **Ghost record deleted** — `equipment/undefined` (an orphaned 65 KB screenshot with no position data).
- **Duplicate part removed** — APN 67846 existed twice (`parts/64846` was a key-typo duplicate); the correctly-keyed record kept.
- **Unreachable trash item rescued** — an old code version wrote one deleted route to `trash/route` (singular), which the Recently Deleted screen never lists. Moved to `trash/routes`.
- **Leftover TEST job deleted** from Work Assigned (created 03/07 during testing).
- **13 orphaned import stubs deleted** (`VFD01`–`VFD11`, `SLAM116`, `284504`) — empty position records auto-created by the 06/07 route import and no longer referenced by any route, part link, catalogue entry or reading. The other 477 description-less stubs (e.g. `01`–`25`, `ALIGN`) ARE referenced by route waypoints/motors and the parts catalogue, so they were kept.

Full pre-cleanup backup of every node: `Downloads/db_scan_backup_2026-07-28/`.


## Fix — thermal readings crash on dotted position names (post-v1.06)
**Date:** 2026-07-16
**Status:** Fixed in working file, not yet deployed
**Trigger:** Recording a reading on `SLAM.306.DVT1` (and every other position whose name contains a dot) failed with `push failed: value argument contains an invalid key ... Keys must be non-empty strings and can't contain ".", "#", "$", "/", "[", or "]"`.

### Cause
Each reading was stored under a key built from the position name plus " Motor" / " Gearbox" (e.g. `SLAM.306.DVT1 Motor`). Firebase forbids `.` `#` `$` `/` `[` `]` in keys, so the whole save was rejected. Only purely numeric positions (e.g. `140060 Motor`) saved — they have no illegal characters — which is why the bug looked intermittent.

### Fix
Reading keys are now run through the existing `sanitizeKey()` (dots → underscores) so they are always Firebase-legal, and a parallel `labels` map is saved alongside each reading batch mapping the sanitized key back to its original display name (`SLAM.306.DVT1 Motor`). History, charts, Excel export, the edit dialog and anomaly alerts all read the display name from `labels`, so the UI is unchanged — positions still show their real dotted names.

- **Backward compatible:** old readings (numeric positions) have no dots, so `sanitizeKey` is a no-op and the value lookups are identical; where a `labels` map is absent the code falls back to the key itself, which for old data equals the display name.
- Touched: `saveThermalReadings`, `saveRecordedReadings`, `renderThermalHistory`, `renderChart`, `exportThermalExcel`, `editThermalReading`, `checkThermalAnomaly` (16 edits total).


## Fix — linked/unlinked parts didn't update until manual refresh (post-v1.06)
**Date:** 2026-07-16
**Status:** Fixed in working file, not yet deployed
**Trigger:** After unlinking a part from a position, it stayed in the Linked Parts list until the page was manually refreshed.

### Cause
Parts are cached in memory for 1 minute (`CACHE_TTL`). `unlinkPart` and `confirmLinkPart` wrote the change to Firebase but re-rendered from the still-valid cache, so the screen showed the old list. Linking from the Parts Associated card already refreshed correctly because it invalidated the cache.

### Fix
- `unlinkPart` and `confirmLinkPart` now invalidate the parts cache before re-rendering, so the list reflects the change immediately.
- `unlinkPart` (only ever used on the Edit screen) now refreshes the Edit screen's linked list **in place** instead of jumping to the read-only Detail view, so you can unlink several parts in a row without losing your place.

### Also covered (2026-07-16 follow-up)
Audited every action that changes cached data and re-draws the screen. All now refresh instantly:
- **SCADA screenshot** add / replace / remove (`confirmQuickSS`, `replacePicture`, `removePicture`) now invalidate the equipment/route cache so the search list and edit screen never show a stale image.
- Verified already-correct: edit position/route/part, delete, decommission/reactivate, link from Parts Associated, remove from Parts Associated. No remaining gaps.


## Fix — "Route not found" when adding a CBM job (post-v1.06)
**Date:** 2026-07-20
**Status:** Fixed in working file, not yet deployed
**Trigger:** On Work Assigned, "+ Add New Job" > CBM would reject a valid route with "Route not found".

### Cause
The Route Number field was free text with a misleading placeholder ("e.g. 42"), but routes are stored under their full identifier (route `CBM.THERMO.575` is keyed `CBM_THERMO_575`, `routeNumber: "CBM.THERMO.575"`). The lookup only matched if you typed the exact full name, so a short number or different casing failed.

### Fix
- The Route Number field is now a **searchable picker** (datalist) listing the real routes, filtered by the selected CBM Type, so you choose an existing route instead of guessing its exact name.
- The lookup is now **forgiving**: if the exact key misses, it falls back to a case-insensitive / `routeNumber` match against the route catalogue and uses the canonical route before ever showing "Route not found".
- Typing **just the number** (e.g. `575`) now works: the lookup resolves it to the full route by matching the trailing number, disambiguated by the selected CBM Type when the same number exists under multiple types (verified: 575/897/850/875 unique; 42 disambiguated Thermal vs Ultrasound vs Ranger). Ambiguous cases fall back to the picker rather than guessing.


## Security hardening — red-team items 3–8 (2026-07-28)
**Status:** Applied in working file, ships with v1.07 deploy.
Pre-rollout hardening ahead of the 60–70 user expansion. No functional behaviour changes for normal use.

| # | Item | Change |
|---|---|---|
| 3 | **5 MB image cap** | `fileToBase64` now rejects files over 5 MB with a toast before reading — prevents quota exhaustion on Firebase free tier |
| 4 | **sanitizeKey strips `'` and `"`** | Single and double quotes in position/route names can no longer break `onclick` attribute strings |
| 5 | **CSP + X-Frame-Options** | Added `Content-Security-Policy` and `X-Frame-Options: SAMEORIGIN` meta tags — blocks clickjacking and limits script injection surface |
| 6 | **Save cooldown** | 5-second cooldown after each thermal reading save (`saveThermalReadings`, `saveRecordedReadings`) — prevents accidental or malicious write flooding |
| 7 | **Auto-clear label corrected** | Removed "All entries auto-clear at 04:00 daily" — the feature is not implemented; the misleading label is gone |
| 8 | **`maxlength` on key inputs** | Added limits to all main text inputs: identifiers 30–60 chars, descriptions/notes 300–500 chars, observations 300 chars |

**Remaining (require Firebase console / deploy decision):**
- C1/C2: Lock Firebase security rules + enable Auth (`AUTH_ENABLED=true`) — see `SECURITY_SETUP.md`
- C2: Restrict Firebase API key to your GitHub Pages origin in GCP Console
- H1: `currentUser` spoof protection resolved automatically by locking rules + Auth

---

## Parts Associated (imported catalogue reference) (post-v1.06)
**Date:** 2026-07-16  
**Status:** Built in working file, not yet deployed  
**Trigger:** Tittus wants each position to show the parts the maintenance catalogue says belong to it, as a reference the technician can turn into real linked parts.

### What it does
Each position detail now shows a second card, **Parts Associated**, below Linked Parts. It is an imported, read-only reference list (APN, class, quantity, description) pulled from the site parts catalogue. The catalogue is known to be noisy, so the list is treated as a suggestion, not truth.

- **Link** (technician+): opens the normal qty/observations popup, pre-filled with the imported quantity (which the tech can correct). On confirm it links the part to the position and the entry moves up into Linked Parts. If the APN is not yet a real part record, a minimal one is created from the reference first (promotion), then linked.
- **Unlink** (from the Edit screen, unchanged location): now also **restores** the part to Parts Associated, so the reference is never lost.
- **Remove ✕** (admin only): prunes a wrong entry from the associated list without touching any linked part.
- **One list per position:** an APN is either Linked or Associated for a position, never both. Linking (by any path) drops it from Associated; unlinking sends it back.

### Storage / performance
- Stored in a **separate top-level node** `associatedParts/{positionKey}`, **not** nested in `equipment`, so the app's startup load is unchanged.
- Loaded **lazily** — one small read only when a position detail is opened (a few KB), never the whole 10 MB.
- Import was filtered from a 94 MB / 661k-row region BOM down to **10.2 MB / 107,633 entries across 3,371 positions** by keeping only positions that exist in the app (matched by the last dotted segment / trailing digits of the catalogue equipment tag) and de-duping by APN.

### Data model
`associatedParts/{sanitizeKey(conveyorNumber)}` = array of `{apn, description, partType, qty}`.

### Re-import note
Re-import is an Aki-run REST operation (admin file → filtered → written). A future re-import must **merge**, not overwrite, or it would clobber admin removals and the Linked/Associated state. Not scheduled yet.

## Login Switch — Open vs Secure Mode (post-v1.06)
**Date:** 2026-07-16  
**Status:** Ready to deploy  
**Trigger:** Tittus wants to ship the v1.07 improvements now without turning on the login gate — the app is contained (3 users) and the login/PIN/permissions rollout can wait.

### What changed
A single flag, **`AUTH_ENABLED`**, near the top of the login code decides how the app behaves:
- **`false` (the shipped default) — OPEN mode.** No Firebase login. On first load the app asks once for a name (remembered in the browser, used to attribute readings/notes), then gives full access — exactly like the original pre-auth build. Deployable immediately with **zero** Firebase console work.
- **`true` — SECURE mode.** The full Firebase login (Login ID + PIN) with viewer/technician/admin roles. Flip this only when doing the login rollout, and only after enabling Email/Password in the console and publishing the locked rules (see `SECURITY_SETUP.md`).

### How it works
- Startup dispatches to `initNoAuth()` in open mode instead of the Firebase auth listener.
- The existing login overlay is reused as a name-only prompt (the PIN field, its label, and the account hint are hidden); the prompt reads "Enter your name to continue".
- "Logout" in open mode simply switches the remembered name (no Firebase sign-out).
- Nothing else changes: same screens, same data, same features. Flipping the flag is the only action needed to move between modes.

## Technician Permissions Expansion (for v1.07 deploy)
**Date:** 2026-07-14  
**Status:** Ready to deploy  
**Trigger:** Requested by Tittus — technicians should be able to do day-to-day data upkeep, not just record readings. Deletion, decommissioning, bulk imports, and user management stay admin-only.

### What changed
Technicians (not just admins) can now:
- **Add and edit positions, parts, and routes** — the create forms and the edit forms both save for technicians now (previously the edit form opened but the Save button was blocked).
- **Add, replace, and remove SCADA location screenshots.**
- **Link and unlink parts to/from positions.**
- **Edit route waypoints** (start point, waypoints, end point).

Still **admin-only**: deleting positions/parts/routes, decommissioning (the active/inactive toggle), restoring or permanently purging from Recently Deleted, bulk position imports, full-database backup, and managing users/roles.

### How it's enforced (both layers)
- **In the app:** 16 functions were moved from an admin-only guard (`requireAdmin`) to a write-access guard (`requireWrite`, i.e. technician or admin): the position save/edit paths, the part save/edit paths, the route save/edit paths (`smartSaveRoute` and the manual/APM/CSV single-route savers it dispatches to), the SCADA picture add/replace/remove functions, and the link/unlink-part functions. The delete, trash, decommission, bulk-import, backup, and user-management functions keep their admin-only guard.
- **In the Firebase rules** (`SECURITY_SETUP.md`): for `equipment`, `parts`, and `routes`, the collection-level write stays admin-only, and a new per-item (`$key`) rule additionally allows a technician to write an item **only while the result still exists** (`newData.exists()`). Creating and editing satisfy that; deleting (nulling a node) does not — so technicians can create/edit but the database itself still refuses to let them delete. Single-item paths under those nodes (a route's waypoints, a part's `conveyorNotes` link) are covered because rules cascade down to child paths.

## Accessibility (Modal/Keyboard) & Security-Rules Compatibility (post-v1.06)
**Date:** 2026-07-14  
**Status:** Ready to deploy  
**Trigger:** Completing the 3 Critical + 4 High accessibility findings that Round 6 explicitly **deferred** ("tackle as its own focused pass"), plus preparing the app so it stays fully functional once the locked server-side Firebase rules in `SECURITY_SETUP.md` are published.

### Accessibility — dialog & tab semantics (was deferred in Round 6)
- **The confirmation modal and the three full-screen overlays (detail page, add-item form, login) now announce themselves as dialogs.** Added `role="dialog"` + `aria-modal="true"` to each, gave the confirm modal `aria-labelledby` pointing at its title, and gave the overlays descriptive `aria-label`s. Screen readers now correctly announce "dialog" and its purpose instead of reading it as an anonymous block of page content.
- **The Search / Work Assigned tabs are now proper tabs.** The tab strip is marked `role="tablist"`, each tab is `role="tab"` with `aria-selected` reflecting the active state (kept in sync by `switchTab`/`switchTabDirect`), and the global keyboard handler now activates a focused tab on Enter/Space the same way it does buttons. Previously they were generic `role="button"` elements with no selected-state announced.

### Accessibility — modal focus management (was deferred in Round 6)
- **The confirmation modal now traps and restores keyboard focus.** When it opens, focus moves into the dialog; Tab / Shift+Tab cycle only within the dialog's own controls instead of leaking to the page behind it; and when it closes, focus returns to whatever element the user was on before it opened. Keyboard and screen-reader users can no longer get "lost" behind an open modal.
- **Escape now closes the modal.** Pressing Escape triggers the modal's Cancel action (its secondary button) when one is present, matching standard dialog behaviour. Previously the only way out was a mouse click.

### Security-rules compatibility (so nothing breaks when the locked rules go live)
The locked rules in `SECURITY_SETUP.md` set the database root to no-read / no-write and only open specific top-level nodes. Four code paths assumed root-level or unconditional access and were adjusted so they keep working (and stop generating permission-denied noise) once the rules are published:
- **"Download Backup" no longer reads the database root.** It read `db.ref('/')` for a whole-tree dump; under the locked rules that single call is denied even for an admin (read permission does not cascade up from child nodes to the root). It now reads each of the nine covered nodes individually and assembles them into the same backup file — same output, but permitted.
- **The three login-time maintenance routines now check role before writing.** `oneTimeCleanup` (writes equipment) and `cleanupDuplicateEndpoints` (writes routes) are now admin-only; `cleanupOldWork` (removes stale Work Assigned entries) now requires write access. They run for every user on login, so without these guards a viewer's login would have fired writes that the locked rules deny. (`migratePartsData` was already guarded.)

### Verified
- Cross-checked every Firebase path the app reads/writes against the rules in `SECURITY_SETUP.md`: all nine top-level nodes the app touches (`equipment`, `parts`, `routes`, `readings`, `trash`, `users`, `workAssigned`, `workLog`, `notes`) are covered, and all dynamic `db.ref(collection + '/' + key)` calls resolve to a covered node. The only uncovered access was the root-level backup read, now fixed above.
- File passes a JavaScript syntax check with balanced braces (1422/1422) and parentheses (4819/4819).

### Still outstanding (not in this batch)
- **Predictive search dropdown keyboard navigation** (arrow-key / Enter selection) — one of the Round 6 High findings, still deferred. Genuinely separate work from the modal/tab pass and lower risk to users than the modal trap, which is why it wasn't bundled here.


## Performance, Quality & Contrast Fixes (post-v1.06) — Council Audit Round 6
**Date:** 2026-07-14  
**Status:** Ready to deploy  
**Trigger:** Second half of the follow-up verification audit — Performance, Code Quality, and UX/Accessibility auditors, run alongside the Security/Correctness/Domain pass above. Zero Critical findings from Performance and Quality. UX/Accessibility found 3 Critical (modal focus/keyboard-trap gaps) which are **not** included in this batch — see "Deferred" below.

### Performance
- **Work Assigned no longer re-downloads the whole job list on every check.** Eight different actions — saving a thermal reading, the daily cleanup, opening a detail page, clearing all jobs, adding an item to Work Assigned, adding a thermal note, adding a route, and editing a thermal reading — each independently pulled the *entire* `workAssigned` collection from Firebase just to check "is this already in my queue?". Since the Work Assigned tab already keeps a live, continuously-updated copy of that same data (via its real-time listener), all eight now reuse that in-memory copy instead of making their own network round trip. On a busy day this cuts roughly 8 redundant full-collection downloads down to 0–1.
- **Recording thermal readings no longer re-reads the same history multiple times.** Each temperature measurement was checked against its own 3-reads-of-history lookup, so a route with 6 motors/gearboxes fired 6 near-identical Firebase reads for one save. History is now fetched once per save and reused for every component's anomaly check.

### Code quality — cache freshness
- **New positions, routes, deletions, and reactivations now show up immediately instead of after up to 60 seconds.** Four write paths (`saveNewPosition`, `saveNewRoute`, `deleteEntry`, `reactivateItem`) wrote to Firebase but never told the app's 60-second in-memory cache that its copy was stale — so a newly added position, a freshly created route (and the positions it auto-creates), a deleted item, or a reactivated item could still show as absent/present/inactive in search and duplicate-checks for up to a minute. All four now invalidate the relevant cache right after saving.

### Accessibility
- **Low-contrast secondary text now meets readability guidelines.** A light grey (`#9ca3af`) used throughout the app for hints, timestamps, and empty-state text failed the minimum WCAG contrast ratio against a white background (roughly 2:1 vs. the 4.5:1 required). Swapped app-wide for a darker grey (`#6b7280`, already used elsewhere in the app for the same purpose) — same visual hierarchy, actually readable.
- **Burger menu button no longer silently drops its positioning style.** The hamburger button had two `style=` attributes on one element; browsers only honour the first, so the `position:relative` needed by the "what's new" notification dot was being discarded. Merged into one attribute.
- **A dead real-time listener and a page-init failure now tell the user something's wrong** instead of only logging to the browser console. If the Work Assigned list's live connection drops, or if login setup fails partway through, the user now sees a toast telling them to refresh, instead of a silently frozen or empty screen.

### Deferred (flagged, not fixed this round — bigger scope, higher regression risk if rushed)
The UX/Accessibility auditor found 3 Critical and 4 High findings that are all real but represent a bigger, riskier unit of work: the confirmation modal has no `role="dialog"`, no keyboard focus-trap, and no Escape-to-close; the predictive search dropdown has no keyboard navigation; the Search/Work Assigned tabs and three full-screen overlays (burger menu, detail page, add-item form) are missing dialog semantics and don't manage keyboard focus. Recommending this be tackled as its own focused pass — touching focus/keyboard behaviour across every overlay in one hurried batch is exactly the kind of change that should get its own attention and testing rather than being bundled in.

---

## XSS Hardening & Follow-up Fixes (post-v1.06) — Council Audit Round 5
**Date:** 2026-07-14  
**Status:** Ready to deploy  
**Trigger:** Follow-up verification audit (3 focused auditors — security, correctness, domain) run against the Round 2 fixes above, to confirm no Critical/High issues remained before deploy. Zero Critical findings. One live HIGH (DOM-XSS) and 8 live Medium/Low escaping gaps fixed below; several other reported findings turned out to be dead code from the pre-v1.03 tabbed UI (see "Investigated, no action needed" below) and were left alone.

### Security — remaining XSS gaps closed
- **Search: typing HTML into the search box no longer risks injecting markup.** The "No results found for…" message echoed the raw search text into the page; a search for something like `<img onerror=...>` would have executed. The searched text, and an inactive-item name shown in the "Found in inactive items" panel, are now escaped.
- **Thermal recording form now escapes everything sourced from Firebase.** The route number and notes in the recording form's heading, each measurement point's label, and the hidden component identifiers on the Motor/Gearbox inputs were all inserted unescaped — now all escaped.
- **Work Assigned list now escapes job type, equipment name, and linked part fields** (APN and part type) shown on each job card.
- **Position detail's Linked Parts table** now escapes the Bin Location/Location column (every other column in that row was already escaped — this one was missed).
- **Route detail** now escapes each route waypoint's display name and the component names listed in the "View trend for" dropdown.
- **`editNote` now checks write permission directly** (it was only ever called from an already-guarded caller, but the guard belongs on the function itself, matching the pattern used by `deleteNote` right next to it).
- **Burger menu now escapes the displayed username** when the menu is reopened (the very first render already escaped it; this only affected the secondary update).

### Domain — thermal anomaly detection
- **A reading of exactly 0°C no longer silently skips anomaly checking.** `checkThermalAnomaly`'s guard used `!currentValue`, and in JavaScript `!0` is `true` — so a genuine 0°C reading (which, per the bilateral fix above, is exactly the kind of under-temperature/sensor-detachment signal this check exists to catch) was treated as "no value" and ignored. The guard now checks for null/undefined/empty-string/NaN explicitly instead of falsiness.

### Investigated, no action needed
- The verification audit flagged several functions (`loadEquipmentList`, `loadPartsList`, `loadRoutesList`, the bulk equipment CSV/XLSX import, the QR scanner, and the old standalone Thermal Readings tab) as referencing HTML elements that don't exist. Traced each one: they all belong to the "Manage Equipment/Parts/Routes" and "Thermal Readings" tabs that were removed in v1.03 — the markup was left in the file but wrapped in `display:none!important` with no code path that ever un-hides it. Confirmed dead and unreachable by any current user action; no fix applied. Candidate for a future cleanup pass (delete the orphaned HTML/JS) but zero runtime risk today.
- `showPartsPopup`'s missing permission guard was also traced to the same dead "Add Part Used" button inside the removed Manage Equipment tab — unreachable, no fix needed.

---

## Security Hardening & Consolidated Fixes (post-v1.06) — Council Audit Round 2
**Date:** 2026-07-14  
**Status:** Ready to deploy  
**Trigger:** Consolidated Critical/High/Medium findings from a two-round, six-angle audit (security, correctness, UX, performance, code quality, reliability-engineering domain). Applied as 12 guarded patch batches, each verifying exact match counts before writing; final file passes a JS syntax check with balanced braces/parens.

### Security — permission guards (client-side)
- **12 state-changing actions now check the user's role before running.** Functions that edit or delete data — editing a thermal reading, marking a job done/undone, editing a note, reactivating a deleted item, removing/replacing a picture, toggling a route active, clearing all jobs, opening the edit form, running the parts-data migration, downloading a full backup, and opening the Recently Deleted screen — previously ran regardless of whether the user was a viewer, editor, or admin. Each now enforces the appropriate write- or admin-level guard. (These are client-side guards; server-side Firebase Security Rules are the real enforcement layer and are tracked separately in SECURITY_SETUP.md.)
- **PIN validation tightened.** Login now requires a PIN of 6 or more digits (digits only), rejecting short or non-numeric input that the previous length-only check would have let through.

### Security — HTML escaping (XSS hardening)
- **26 places that displayed user-entered text now escape it first.** Anywhere a record's free-text fields (descriptions, notes, areas, serial numbers, criticality, store/bin locations, manufacturer/supplier, conveyor numbers, route waypoints, search queries reflected back on screen) were dropped straight into the page, a crafted value could have injected markup or broken the layout. All of these display sites now run through `escapeHtml()`. Covers position detail, part detail, route detail, the link-part popup, inactive-item search, autocomplete, and the Recently Deleted list.

### Correctness — data safety
- **CRITICAL: deleting from the detail page no longer skips the trash.** `confirmDetailDelete` was hard-deleting the record outright, bypassing the soft-delete `trash/` collection that every other delete path uses — so those items were unrecoverable and never appeared in Recently Deleted. It now moves the record to `trash/{collection}/{key}` with a `deletedAt` timestamp first, matching the rest of the app.

### Correctness — dead/mismatched code
- **Work Assigned drag-to-reorder, overdue detection, and the tab count now actually work.** A cluster of functions (`updateWorkCount`, `renumberJobs`, `saveJobOrder`, `checkOverdueJobs`, and all the drag handlers in `initJobDragDrop`) targeted DOM that doesn't exist — the class `.work-job-card`, the id `#work-jobs-list`, and `dataset.jobId` — while the actual render uses `.work-card`, `#work-list`, and `data-key`. These had silently never worked; the selectors are now corrected to match what's rendered.
- **Programmatic tab switches to Routes no longer depend on a stray click event.** Three call sites (`editRoute`, `relinkRoute`, and one more) called `switchTab('routes')`, which relies on the implicit `window.event` — undefined when the call isn't triggered by an inline click, so the switch could misbehave. They now call `switchTabDirect('routes')`.
- **Route detail loads thermal history consistently.** The route branch of `openDetail` used one condition to decide whether to *show* the thermal-history card and a different one to decide whether to *load* it. Both now use the shared `routeReadingRequired(route)` helper.
- **Editing a note with an apostrophe no longer breaks the note list.** `refreshNotesList` was substituting `&apos;` into an inline onclick attribute, which broke the handler's parsing. It now escapes correctly.
- **Role changes refresh the user list.** `changeUserRole` now awaits `openUsersScreen()` so the list reflects the change.
- **"Done by" is now recorded.** Marking a job done now saves `completedBy` so it's clear who completed it.

### Domain — thermal anomaly detection (CBM correctness)
- **Cold faults are now detected, not just hot ones.** The anomaly check only ever alerted on over-temperature. Per ISO 13373, a sudden drop (sensor detachment, a cooling fault reading unrealistically low) is just as diagnostic. The check is now bilateral — it alerts on a 10 degC deviation from a component's own historical average in *either* direction, with the alert wording and colour reflecting hot vs cold.
- **Valid cold readings are no longer discarded from the baseline.** The historical-average calculation filtered readings with `value > 0`, silently dropping legitimate near-zero/cold readings. It now filters on `value >= TEMP_MIN`, so the baseline reflects real history.

### Performance
- **Fewer full-database reads.** Several paths that re-pulled entire collections from Firebase now reuse the in-memory caches: route/part lookups when opening a detail page, duplicate-APN checks in `savePart`/`saveNewPart`, the edit-linked-parts list, part-to-link search, and the three-collection inactive-item search. `saveNewPart` also now invalidates the parts cache after saving, so new parts appear immediately.

### UX & accessibility
- **Login fields are now labelled** (`<label>` elements for the login ID and PIN inputs) for screen-reader and autofill support.
- **Toast notifications announce themselves** to screen readers (`role="alert"`, `aria-live="assertive"`).
- **Viewers no longer see controls they can't use** — the note-input box and Add-note button are hidden from view-only users.
- **Cleaner logout.** `burgerLogout` guards its listener-detach calls (`.off()`) against a missing database handle and re-applies role-based visibility after logging out.

---

## UX & Accessibility (post-v1.06) — Council Audit Round 4
**Date:** 2026-07-14  
**Status:** Ready to deploy  
**Trigger:** UX/accessibility findings from the multi-angle audit. Aimed at glove/thumb use on the shop floor and basic keyboard/screen-reader support.

- **Bigger touch targets.** Tabs and search autocomplete rows are now at least 44px tall (Apple/WCAG minimum), and the small remove/add buttons get a 44px minimum height on mobile, so they're easier to hit with a thumb or glove.
- **No more iOS zoom-jump on inputs.** iOS auto-zooms when you focus an input smaller than 16px. All inputs are now forced to 16px on mobile, so focusing a field no longer yanks the layout around.
- **Numeric keypad for temperature entry.** The four thermal reading fields now request a decimal numeric keypad (`inputmode="decimal"`), so technicians get digits instead of the full keyboard.
- **Spinner can't get stuck.** The loading overlay now has a 15-second safety timeout — if a Firebase call hangs (bad Wi-Fi), the spinner clears itself instead of trapping the user on a frozen screen.
- **Offline indicator.** A red "You are offline" banner now appears automatically when the device loses connectivity and disappears when it returns, so technicians know their changes may not be saving.
- **Keyboard access.** The tabs and burger-menu items are now reachable by Tab and can be activated with Enter or Space (they carry `role="button"` and `tabindex`), with a single shared key handler.

---

## Performance (post-v1.06) — Council Audit Round 3
**Date:** 2026-07-14  
**Status:** Ready to deploy  
**Trigger:** Performance findings from the multi-angle audit. No user-facing behaviour change; the app just loads and runs lighter, especially on poor warehouse Wi-Fi.

- **Faster first load — heavy libraries no longer block the page.** Chart.js (~200KB) and the XLSX/Excel library (~860KB) were loaded up front via a render-blocking `document.write`, stalling the whole app behind ~1.3MB of downloads before anything appeared. Only Firebase now loads up front; Chart.js and XLSX load lazily on demand (and quietly preload in the background a second after login), via a small `loadScriptOnce` helper. All chart and Excel import/export code now `await`s the relevant library, so nothing breaks if you use a feature before its library finishes loading.
- **Search is dramatically cheaper.** `searchAll` re-downloaded the entire equipment, parts, and routes database (including any base64 images stored on records) from Firebase on every single search. It now reuses the same 60-second in-memory cache the autocomplete uses, so repeated searches are instant and don't re-pull the whole DB each tap.
- **Route detail opens faster.** The route detail page validated each route point with its own sequential Firebase round-trip (N points = N blocking reads). It now reads the equipment cache once and checks all points in memory — one fetch instead of N.
- **Work Assigned list no longer stacks listeners / flickers.** `loadWorkAssigned` is called after every work add/edit/delete, and each call attached a *new* realtime listener without removing the old one, so the list re-rendered multiple times (visible flicker) and leaked memory. It now detaches the previous listener before attaching a fresh one.
- **Thermal chart is cleaned up on close.** Leaving a route detail page now destroys the Chart.js instance, freeing the canvas and avoiding a slow memory creep across many route views.

---

## Bug Fixes (post-v1.06) — Council Audit Round 1
**Date:** 2026-07-14  
**Status:** Ready to deploy  
**Trigger:** Full multi-angle audit (security, correctness, UX, performance, code quality, reliability-engineering domain).

### Thermal / Anomaly Detection (core safety feature — was silently broken)
- **Anomaly detection now fires on the main Thermal tab.** Readings recorded from the Thermal tab were checked against a component key of `reading-0`, `reading-1`... which never matched the stored keys (e.g. `"<point> Motor"`), so no alert could ever trigger from that path. The check now maps each input to its real component via `currentThermalItems`, so it matches the stored reading key exactly.
- **Anomaly alert notes now actually save.** The anomaly modal's buttons used `{className, action}`, but `showCustomModal` reads `{class, value}` and resolves with `value` (it never calls `action`). The "Save Note" callback therefore never ran. Rewritten to check the resolved value and save the note.
- **Anomaly baseline no longer self-contaminates.** The new reading was written to Firebase *before* the anomaly check read the last-10 history, so the reading polluted its own baseline average. The check now runs before the save.

### Work Assigned
- **Job notes no longer corrupt after the first save.** Notes were stored as a JS array via `.set([...])`; Firebase returns that as an object on re-read, so the second `.push()` threw and the list stopped rendering. Now appended with `.push()` and rendered via `Object.values()`.

### Recently Deleted
- **Deleted Positions/Parts/Routes are now restorable again.** `detailDelete` wrote soft-deletes to `trash/part/` and `trash/route/` (singular), but the Recently Deleted screen reads `trash/parts/` and `trash/routes/` (plural), so those items were invisible and unrestorable. The write path now uses the plural collection names to match.

### Search freshness
- **Edits and deletes now appear in search immediately.** `detailDelete`, `confirmDetailDelete`, `saveEditPosition`, `saveEditRoute`, and `saveEditPart` now invalidate the relevant 60-second search cache, so changes show up in the predictive dropdown and full search right away instead of after up to a minute.

### Reliability / memory
- **Firebase listeners no longer leak on logout.** `equipment`, `parts`, `routes`, and `workAssigned` real-time listeners are now detached (`.off()`) in `burgerLogout`, preventing them stacking up (and the associated memory growth / post-logout `currentUser` crash) across repeated logins on a shared device.

### Consistency (native dialogs removed)
- **Replaced all 6 remaining native `confirm()`/`prompt()` calls with the app's custom modal** (`promptEditNote`, `addWorkNote` note + save-to-entity, `addThermalNoteToWork`, `saveRecordedReadings`, `saveWorkJobNote`). Native dialogs block the JS thread, can't be styled, and misbehave on mobile/PWA. All now use styled `showCustomModal` prompts and Yes/No confirmations.

### Also fixed
- **Help & Reference page can now be closed.** `openHelpPage` showed the overlay with an inline `style.display='block'`, but every close path only removes the `active` class — so the Back button did nothing. It now opens via `classList.add('active')` to match.

### Round 1 (continued) — deferred structural fixes
- **Thermal recording UI now appears on new/imported routes immediately.** Routes were created with the field `needsTemp`, but the Record button, thermal-history section, and Work Assigned Record button all gated on a *different* field, `readingRequired` — which only the Edit form ever wrote. A freshly created or imported route showed no recording UI until someone opened Edit and re-saved. Added a single `routeReadingRequired(route)` helper (prefers `readingRequired`, then `needsTemp`, then falls back to `type === 'Thermal'`) used at all 6 read sites, and made all 5 write sites set **both** fields to the same value. `saveEditRoute` now derives both from the checkbox instead of hardcoding `needsTemp` to `type === 'Thermal'`.
- **Editing a Work Assigned job no longer risks permanent data loss.** `editWork` previously deleted the record and opened a blank Add form — if you closed without re-saving, the job was gone. It now fetches the job, opens the modal pre-filled in a true "Edit Work Assigned" mode, and saves via an `update()` (preserving `createdAt`, adding `updatedAt`) instead of delete-then-recreate.
- **`saveRecordedReadings` anomaly baseline no longer self-contaminates.** Like the main Thermal tab fix, the route-detail recording path now runs all anomaly checks *before* writing the new readings to Firebase, so a reading can't pollute its own historical average. The old post-save anomaly loop was removed.

---

## v1.06 — Edit-Only Delete/Unlink + Design Polish
**Date:** 2026-07-09  
**Status:** Ready to deploy  
**File:** `index.html` (334,131 bytes)

### Security / UX
- **Delete and Unlink restricted to Edit screen only:** removed all Del buttons from the Positions, Parts, and Routes list tables (search/browse views). Removed the ✕ Unlink button from the Linked Parts table in position detail, and from the linked-position chips in part detail. Removed the Delete button from thermal reading history. All destructive actions are now only accessible through the Edit overlay (accessed via the ✎ button or Edit button from the detail page).
- **Unlink sections added to Edit overlay:** when editing a Position, the Edit screen now shows all linked parts with an Unlink button next to each. When editing a Part, it shows all linked positions with Unlink buttons. Unlinking from here triggers the full confirmation modal (below).
- **Unlink confirmation modal:** all Unlink actions now open a warning modal (`⚠️ Unlink Part`) showing the position name and any saved Qty/Observations for that link before confirming. Cancel/Unlink buttons. The part itself is never deleted by an unlink.

### Design Polish
- **Active tab highlight:** selected tab now shows a blue bottom border (`#00A8E1`) in addition to the text colour change, making the active tab immediately obvious.
- **Touch targets enlarged:** `.btn-sm` buttons now have `min-height: 36px` (desktop) and `44px` (mobile), meeting minimum touch-target guidelines.
- **Loading overlay:** the spinner is now presented inside a white card with a "Loading..." label and a subtle `backdrop-filter: blur(2px)` behind it — easier to read against any background.
- **Header title centred:** the "RME App" title in the header is now absolutely centred regardless of the logo or burger-menu button width.
- **Position Number in detail view:** the Position ID field (conveyor number) is now displayed at `font-size: 20px; font-weight: 700` — matching the APN styling on part detail pages.
- **Predictive search dropdown CSS:** `.autocomplete-item` class added; dropdown items have hover state and bottom border separators.

### Internal
- **liveSearchSuggest now uses Firebase cache:** predictive search reads from `getEquipmentCache()`, `getPartsCache()`, and `getRoutesCache()` instead of making fresh Firebase calls every 300ms. Reduces read overhead during live typing.

---

## v1.05 — RME App Rebrand + UX Fixes
**Date:** 2026-07-09  
**Status:** Ready to deploy  
**File:** `index.html` (324,005 bytes)

### Features
- **Predictive (typeahead) search restored** on the main Search bar: results appear in a dropdown as you type (2+ characters), showing matching Positions, Parts, and Routes with type badges. Clicking a result opens the detail page directly. Pressing Enter still runs the full search as before. Dropdown dismisses on outside click.
- **Logo is now interactive:** clicking the Amazon RME logo in the header returns to the Search tab, closes any open overlays, and clears the search state — equivalent to a home button.
- **Link Part to Conveyor — Quantity + Observations fields added:** when linking a part to a conveyor (from position detail page), two new fields now appear after confirming the part: *Qty on this conveyor* (how many of that part are used) and *Observations* (optional free text, e.g. “described as end pulley, but actually tension roller”). Both values are saved to Firebase under `parts/{key}/conveyorNotes/{conveyorKey}`.

### Bug Fixes
- **Pinch-to-zoom on mobile now works:** removed `maximum-scale=1.0, user-scalable=no` from the viewport meta tag, which was blocking native zoom on touchscreens.
- **Deleted item now disappears from screen immediately:** after deleting any item (from detail page or search results table), the search results auto-refresh so the deleted record is no longer visible. Previously the stale row / card remained until the next manual search.
- **Burger menu dividers corrected:** removed the duplicate divider between Tools and Help; added the missing divider between Help and Account. Menu sections are now consistently separated.

### Rebrand
- **App renamed from “Reliability App” to “RME App”** across all surfaces: browser tab title, header, login screen. More inclusive naming for the site.

### Notes
- Menu section header font sizes confirmed consistent: all section labels (Add New, Tools, Help, Account) are `12px` uppercase; all menu items are `14px`. No changes needed.

---

## v1.04 — Thermal History Toggle + Carrier Position Import
**Date:** 2026-07-08  
**Status:** Deployed  
**File:** `index.html` (317,935 bytes)

### Bug Fix
- **Thermal History section on route detail page** now correctly respects the `readingRequired` toggle: hidden when off, shown when on, and re-hides if toggled off again. Previously it could remain visible regardless of the toggle state.

### Data
- Imported 17 **CARRIER**-class positions from the RME building position spreadsheet (`CB.SRT.01.CARR.01`–`CARR.16` + `CB.SRT.01.LN.FLAT`), each enriched with manufacturer (DEMATIC), model (SC3CAR.GRP), and criticality data. Import skips any position already in the database.
- Remaining RME position classes from the same spreadsheet (CONV, GUARD, CNTRL, STN, BLDG, SUB, GATE, CHUTE, SRT, STCKR — roughly 3,900 positions) were reviewed but **not imported** — decision deferred, on hold until requested.

---

## v1.03 — UI Restructure: Simplified Navigation
**Date:** 2026-07-03  
**Status:** Deployed  
**File:** `index.html` (235 KB)

### Overview
Major UI simplification. Removed all data-entry tabs. Everything is now accessed through Search + burger menu. Two-tab interface: Search + Work Assigned.

### Navigation Restructure
- **6 tabs → 2 tabs:** Search + Work Assigned only
- **Burger menu (hamburger icon, top-right)** replaces all other navigation:
  - Account: logged-in user, Switch User, Logout
  - Add New: Position, Part, Route (opens overlay form)
  - Tools: Bulk Import (APM), Download Backup
- **"Reliability App" title** centered in header
- **Clear/Backup buttons removed from header** (Clear is automatic on tab switch; Backup moved to burger menu)
- **Login/username removed from header** (now in burger menu Account section)

### Detail Page Redesign (View Mode)
- **Screenshot displayed** if one exists (full image visible)
- **"Screenshot missing — click to add"** warning link when no image. Clicking opens inline upload (drag & drop, paste, or browse) with preview + Save confirmation. No need to go to Edit page for this.
- **Edit button** opens the Edit form overlay (see below)
- **Add to Work button** adds to Work Assigned queue
- **Record Readings button** (thermal routes) opens inline recording form
- **Notes section** at bottom (chronological, author-only edit/delete)
- **No Delete button** on the view page (moved to Edit page Danger Zone only)

### Edit Page (from Edit button)
- Opens as an overlay (same detail panel, different content)
- **All fields pre-populated** with existing data
- **Screenshot:** if exists → shown with "Replace" button. If none → upload box shown.
- **Route waypoints:** editable, add/remove
- **Active/Inactive toggle** (routes only)
- **Danger Zone at bottom:** requires typing "DELETE" + confirmation modal
- **Save + Cancel buttons**

### Add New Forms (from burger menu)
- **Add New Position:** ID, Type, Description, Notes, Screenshot upload
- **Add New Part:** Position, APN, Part Type, Store Location, Notes
- **Add New Route:** Route Number, Type, Description, Start/Waypoints/End
- **Bulk Import:** APM Checklist drag & drop with preview
- All open as overlay forms, close back to Search

### Active/Inactive System (All Entity Types)
- **Positions, Parts, and Routes** all now have an `active` toggle in their Edit page
- **Search hides inactive items** by default (equipment, parts, routes all filtered)
- **"Found in inactive" prompt:** when a SPECIFIC search (contains numbers/dots) returns no active results, the app checks inactive items and shows: "⚠ Found in inactive items" with Reactivate/View buttons
- **Generic searches** (like "Thermal", "CBM", "Manual Induct") do NOT trigger the inactive prompt — only specific IDs/numbers do
- **"Manage Inactive Items"** in burger menu: dedicated page with search box + filters (Positions/Parts/CBM Routes) to find and reactivate archived items
- **Reactivate button:** instantly sets `active: true` and opens the detail page

### Removed
- Manage Equipment tab (Edit from detail page)
- Add Parts tab (Add from burger menu)
- Manage CBM Routes tab (Edit from detail page)
- Thermal Readings tab (Record from route detail)
- Clear button (tab switch auto-clears)
- Header username display (now in burger menu)
- Remove/Replace Picture buttons from detail view top

---

## v1.02 — Notes System, Work Assigned Overhaul, Manual Induct Mapping
**Date:** 2026-07-03  
**Status:** Deployed  
**File:** `index.html` (187 KB)

### Database Cleanup (one-time, automatic)
- All equipment **Type** fields wiped (were incorrectly set during bulk imports)
- All equipment **Notes** fields wiped (will be re-added by users with correct data)
- Runs automatically on first load after update - no user action needed

### UI Changes
- Tab renamed: "Add Equipment" -> **"Manage Equipment"**
- Label renamed: "Conveyor Type" -> **"Type"**
- Removed "Re-Import Route Points" button from route detail page (all edits via Edit menu only)
- Removed "Saved Positions" table from Manage Equipment tab (use Search to find equipment instead)
- Removed "Saved Routes" table from Add CBM Routes tab
- Removed "Saved Parts" table from Add Parts tab
- **Tab switch clears everything:** switching tabs now clears all inputs, search results, detail overlays, and form previews across ALL tabs — fresh start every time



### Tab & Navigation Changes
- Tab renamed: "Add CBM Routes" → **"Manage CBM Routes"**
- **Thermal Readings tab REMOVED** — recording is now accessed from:
  - Route detail page ("Record Readings" button)
  - Work Assigned tab ("Record" button on thermal CBM jobs)
  - Search results → route detail → record
- Route type dropdown now includes: **Oil, Ranger, Strobe, Vibration** (in addition to Ultrasound, Thermal, Other)

### Active/Inactive Routes
- All routes now have an `active` field (true/false)
- **Toggle switch** on each route's detail page (above Danger Zone)
- Inactive routes are **hidden from search** and cannot be added to Work Assigned
- All 950 routes imported as `active: true` by default
- After uploading PM-assigned routes file, non-PM routes can be toggled inactive

### Thermal Recording Redesign
- Recording form now appears **inside the route detail overlay** (no separate tab)
- Shows grouped by point: Motor above Gearbox
- Notes field with Enter-to-submit
- After saving: auto-adds to Work Assigned, runs anomaly check, returns to route detail
- "Record" button available on thermal CBM jobs in Work Assigned tab

### Manual Induct Search Mapping
- Search "Manual Induct 6" or "MI 6" or "ID 6" -> returns all CB.SRT.01.ID21.XX equipment
- Search "Manual Induct" or "MI" -> returns ALL induct stations
- Full mapping: MI 1-5 = North (ID11-15), MI 6-10 = South (ID21-25)
- Searching by internal ID also works (e.g. "ID21" returns the same results)

### Notes/Comments System (NEW)
- **Notes on every entity** - Routes, Equipment, Parts all have a Notes section at the bottom of their detail page
- **Add notes from:** Detail page, Thermal Readings, Work Assigned
- **Ownership:** Only the author can Edit/Delete their own notes
- **Timestamps:** Today/Yesterday/Day name/Full date (relative formatting)
- **Thermal Readings notes:** auto-adds the route to Work Assigned if not already there; prompts to save note permanently to route page


### Bug Fixes (continued)
- **Duplicate route in Work Assigned:** Fixed — route can no longer be added twice. Existence check now correctly matches on routeNumber/equipment field. addThermalNoteToWork no longer creates its own job entry.
- **Ctrl+V paste fix:** Paste now works in Edit mode (detail overlay open), uses FileReader directly as fallback if DataTransfer isn't supported, shows error toast if paste fails. Also works with ._pastedFile fallback for save functions.
- **Delete safeguards:** Delete button removed from top of detail pages. Deletion now requires: (1) scroll to bottom "Danger Zone", (2) type "DELETE" in confirmation field, (3) confirm via modal dialog. Triple-safeguard prevents accidental deletion.


### Bug Fixes
- **Work Assigned auto-add:** Fixed — route now correctly appears in Work Assigned after saving thermal readings. Root cause: Firebase `orderByChild` queries require a pre-configured index; replaced with client-side filtering.
- **Delete refreshes screen:** Fixed thermal history container ID — deleting/editing readings now immediately updates the displayed list without needing a tab switch or page refresh.
- **Enter key support:** Enter now triggers actions on: Search box, Thermal route input, Note input fields. No need to click buttons.
- **User filtering:** Work Assigned job existence check now correctly filters by current user (won't collide with other users' jobs).

### Thermal Readings Edit/Delete
- **Edit button** on each historical reading entry (author only) - prompts to change individual values
- **Delete button** on each historical reading entry (author only) - with confirmation
- Records who edited and when (editedBy/editedAt stored in Firebase)

### Thermal -> Work Assigned (Fixed)
- Saving thermal readings **always** auto-adds the route to Work Assigned (not just when notes are entered)
- If route is already in Work Assigned, it won't duplicate

### Thermal Anomaly Detection
- After recording thermal readings, compares each value to the **historical average** (last 10 readings)
- If current reading is **>7 degrees C above average** -> warning toast + prompt to add a note
- Only triggers when there's enough history (3+ readings)
- High baselines don't trigger false positives (alerts based on deviation from THAT point's normal)

### Work Assigned Overhaul
- **Job numbering:** Jobs show as Job 1, Job 2, etc. - numbers update when reordered
- **Drag to reorder:** Drag jobs up/down to plan work sequence
- **Mark as Done:** Green highlight, strikethrough - stays in queue for reference
- **Overdue (12h+):** Red highlight + "OVERDUE" badge (not auto-deleted anymore)
- **Delete individual jobs** + **Clear All** button to empty the queue
- **Notes on jobs:** "Add Note" under each job. Prompts to save to Route/Position permanently
- **Job counter in tab:** "Work Assigned (4)" shows active job count
- **"Add to my Work Assigned" button** on every detail page
- **Permanent work log:** Completed and overdue jobs logged for future team dashboard

### Mobile Optimization
- Flex header (title hidden on mobile, compact buttons)
- Scrollable tables, larger touch targets, iOS zoom prevention
- Logout/Switch User dropdown from header username

---

## v1.01 — Bug Fix + Tab Rename
**Date:** 2026-07-03  
**Status:** Deployed

### Fixes
- **Critical:** Removed stray `async` keyword (line 1171) that caused `ReferenceError: async is not defined` — broke all JS execution (login, tabs, search, everything). Bug originated in the build session, not a deployment error.
- **Tab renamed:** "Add Equipment" → "Manage Equipment"

### Additions
- **Logout / Switch User:** Tap the username in the header → dropdown with Switch User and Logout options
- **Mobile optimization:** Flex header (title hidden on mobile), compact tabs, larger touch targets, iOS zoom prevention, scrollable tables

---

## v1.00 — Initial Full Release

**Date:** 2026-07-03**Status:** Deployed**File:** `index.html` (163 KB)

### Overview

Complete rebuild of the Reliability App from the original proof-of-concept into a production-ready tool with 6 tabs, login system, work assignment tracking, and comprehensive CBM route management.

---

### 🔐 Login System

- Login prompt on first open (Login ID, no password)
- Remembers user on device (localStorage)
- "Continue as [user]?" on returning visits
- **Switch User / Logout** via clickable username in header
- Auto-fills `recordedBy` for thermal readings and work entries

### 🔍 Search

- **Fuzzy word matching** — splits query into words, matches if ALL appear anywhere in record
- Searches across: conveyor number, type, APN, store location, part type, route number, start/end points, waypoints, notes/description
- **Keyword shortcuts:** type "Ultrasound" / "Thermal" / "CBM" to see all matching routes
- **Clickable results** — each result is a hyperlink opening a detail page
- **Detail page** shows: all record fields, related parts, related routes, images
- **Edit / Delete buttons** on detail page
- **"Record New Readings"** link on thermal route details → pre-fills Thermal tab

### 🔧 Add Equipment

- Equipment types: Nitta, Transnorm, Transport conveyor, V-Belt, Intralox, SL2, Manual Induct Belt 1/2-4/Finger Belts, ECC, SC3, Ambaflex Spiral, Gappers, Fives, SWD, Other
- **Non-standard equipment IDs supported:** CB.SRT.01.ID22.01, SLAM.314.DVT1, 180000A (SPRL with letter suffix)
- Validation: pure digits = 6 required; alphanumeric = accepted; SPRL = 6 digits + optional letter
- SCADA screenshot upload: **click, drag & drop, or paste (Ctrl+V)**
- "Have you used any parts?" popup after save → quick-add parts inline
- **Equipment Description** field (separate from Notes)
- **Notes** field: textarea, 500 char limit with counter
- Bulk import: CSV/Excel with drag & drop

### 🔩 Add Parts

- Part types: Drive roller, End roller, Tension roller, Snubber roller, Bearing, Motor gearbox, Pulley A-F, Belt, Chain, Sprocket, Guide rail, Sensor, Other
- Duplicate APN detection (prompts to edit existing)
- Conveyor linking

### 📋 Add CBM Routes

- Route types: Ultrasound, Thermal, **Other**
- **Equipment Description field** (mandatory, red asterisk) — auto-filled from APM checklist "Equipment Description" column on route header line (CBM.ULTS.XX)
- **End Point is optional** (only start point mandatory)
- Waypoints: add, remove, drag to reorder
- Route location screenshot: click, drag & drop, or paste
- **Bulk Import (APM Checklist):**- Drag & drop Excel file onto import zone
- Auto-detects CBM.ULTS.XX and CBM.THERM.XX route headers
- Extracts conveyor numbers (last 6 digits), sorted lowest→highest
- Equipment Description captured from route header row
- Preview table before importing (shows Route, Type, Equip. Desc., Start, End, Waypoints)
- Smart duplicate handling — prompts to update or skip existing routes
- Route diff: shows what changed if re-importing an existing route
- Auto-creates equipment entries for new conveyors (blank notes)
- No Excel files stored in Firebase — processed client-side only

### 🌡️ Thermal Readings

- Motor displayed **above** Gearbox (consistent order)
- Recording form only in Thermal tab (history moved to search detail page)
- Login ID auto-filled from app login
- Excel export & print blank sheet

### 📝 Work Assigned (NEW TAB)

- Record daily assigned work per technician
- Work types: **FWO, PM, CBM**
- **FWO:** equipment + parts (Part Type dropdown + APN). If part exists → auto-links. If new → asks for store location + saves automatically
- **PM:** equipment only. If not registered → offers to save + optional SCADA screenshot
- **CBM:** choose Ultrasound/Thermal → route number. If exists → hyperlinked. If not → offers to create
- Hyperlinked routes and equipment (click to open detail)
- Edit / Delete buttons on each job
- **Auto-cleanup:** entries deleted 12 hours after creation (client-side on app load)
- Per-user: each technician only sees their own jobs

### 📱 Mobile Optimization

- Flex header: logo + username left, buttons right, title hidden on mobile
- Compact tabs (11px), scrollable
- Full-width inputs at 16px (prevents iOS auto-zoom)
- Tables horizontally scrollable
- Reduced padding and margins
- Toast notifications centered at bottom
- Detail page responsive

### ⚙️ Infrastructure

- **Firebase offline persistence** enabled
- **Database cleanup on login:** routes with endPoint === startPoint → endPoint cleared
- **Edit bug fix:** changing route/equipment number during edit correctly deletes old key + creates new (no orphaned records)
- Images: auto-resized to max 1200px, JPEG 0.85 quality, stored as Base64 in Firebase RTDB
- Soft delete (7-day trash) for manual deletions
- Full database backup/export as JSON (⬇ Backup button)

### 🔄 Auto-Backup (PowerShell Script)

- **Script:** `ReliabilityAppBackup.ps1`
- Runs daily via Windows Task Scheduler (no browser needed)
- Pulls full Firebase DB via REST API
- Saves to `\\ant.amazon.com\dept-eu\LCY2\Support\RME\16 - Reliability\6. Reliability App Back-Up`
- Keeps only 3 most recent backups, deletes older
- Requires one always-on PC with network + internet access

---

## Development History (Pre-v1.00)

| Date | Change |
| --- | --- |
| May 2026 | Initial proof-of-concept (Search, Equipment, Parts, Routes, Thermal) |
| Jun 2026 | Firebase Realtime Database integration, GitHub Pages hosting |
| Jun 2026 | QR scanner, image upload, bulk import, thermal charts |
| Jun 2026 | APM checklist parser, duplicate detection, soft delete |
| Jun 9 | "Other" dropdown, mandatory notes, drag & drop, paste, fuzzy search |
| Jun 9 | Clickable search results → detail page, edit/delete from detail |
| Jun 9 | APM description capture into Equipment Description field |
| Jun 30 | Full rebuild: login system, Work Assigned tab, validation overhaul, thermal restructure |
| Jul 1 | Batched deployment (A → B → C → Final) |
| Jul 3 | Logout dropdown, mobile optimization → **v1.00 release** |

---

## FAQ

**Q: Where is the data stored?**A: Firebase Realtime Database (Google Cloud, europe-west1 region). Project: lcy2reliability-3dafa. No data is stored on any local device except the localStorage login ID.

**Q: Do I need internet to use the app?**A: Yes for first load. Firebase offline persistence caches data, so previously loaded data is viewable offline, but new saves require internet.

**Q: Can multiple people use it at the same time?**A: Yes. Firebase syncs in real-time. Two technicians can add equipment/parts simultaneously without conflict.

**Q: What happens if I import the same APM checklist twice?**A: The app detects existing routes and prompts you to update or skip. Equipment entries that already exist are not overwritten (unless notes are empty and the import has a description to add).

**Q: Are uploaded images stored in Firebase Storage?**A: No. Images are Base64-encoded and stored directly in the Realtime Database. This avoids needing a paid Firebase plan but means images should be kept small (auto-resized to 1200px max width).

**Q: What's the Equipment Description vs Notes?**A: Equipment Description is the formal identifier from APM (e.g. "CBM, ULTS.SHP.DISCHARGE & RCRC"). Notes is free-text for anything the technician wants to record (observations, reminders, etc.).

**Q: Why does Work Assigned clear after 12 hours?**A: It's designed for daily shift use — record your assigned work at the start of shift, reference it during the day, and it auto-clears so the next shift starts fresh.

**Q: Can I recover deleted data?**A: Manual deletions go to a 7-day trash (soft delete). Auto-cleared Work Assigned entries are permanently deleted. The daily auto-backup to the shared drive provides a safety net.

**Q: How do I add a non-standard equipment ID like CB.SRT.01.ID22.01?**A: Just type it in. The app auto-detects: if the ID contains letters or dots, it accepts any format. If it's digits only, it enforces exactly 6 digits.

**Q: What does the Backup button do?**A: Downloads the entire database as a JSON file to your device. This is a personal backup — separate from the automated daily backup to the shared drive.

**Q: Who can access the app?**A: Anyone with the URL (lcy2reliability-dev.github.io/reliability-app). There's no password protection — the login is just an identifier for tracking who recorded what.

---

## Known Limitations

- **No password authentication** — login is an honour system identifier only
- **Image size** — Base64 in RTDB means large images slow the database. Keep SCADA screenshots minimal
- **Firebase free tier (Spark)** — 1GB storage, 10GB/month downloads. Monitor usage if team grows
- **Auto-backup requires** one always-on PC — if the machine is off when the task fires, backup is missed (will run at next boot if Task Scheduler is configured with "run ASAP after missed")
- **Offline writes** — Firebase caches locally but queues writes. If the app is closed before reconnecting, writes may be lost

---

## Future Roadmap

- [ ] Team dashboard (who recorded what, completion stats)
- [ ] Photo annotation (draw on screenshots to mark locations)
- [ ] Barcode/QR generation for equipment labels

---

*Last updated: 2026-07-03*
