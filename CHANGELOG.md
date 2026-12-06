# Changelog

## 2026-12-05

### Site-wide visual refresh (no functional changes)
- **css/style.css rewritten** with a more modern look: Inter body font + Fraunces display headings (Google Fonts), softer neutral background with subtle tartan, rounded cards with soft shadows, pill-style nav and category badges, timeline-style Upcoming Events panel, calmer notice ticker (pauses on hover), dark two-column footer with icons. All existing class names/IDs kept so `ui.js` rendering is unchanged.
- **New shared header markup** on every page: `a.site-title` with `.brand-mark` (inline SVG flame) + `.brand-name` / `.brand-sub`. Header is sticky.
- **New shared footer markup** on every page: `.footer-inner` with `.footer-brand` and `.footer-links` (inline SVG icons); `#footer-phone` / `#footer-email` IDs preserved for `applyConfig()`.
- **index.html** — hero gains location label and boxed hall-booking note; section headings use `.section-head` with the "View all" link on the right; events in an `.events-panel` card (moves above posts on mobile); slideshow wrapped in an "Around the Hall" section (`#photo-section`, revealed only when photos load).
- Admin pages without `<main>` now keep the footer at the bottom of the viewport (`.page-wrap > footer { margin-top: auto; }`).

## 2026-08-17

### manage.html
- **Edit panel now supports changing/removing the post attachment.** Previously the edit form only showed a static "File cannot be changed here" note. It now shows the current attachment (with a thumbnail for images) plus a **Remove** button, and a file input to replace or add an attachment, with client-side type/size validation and a pending-change preview before saving.

### Code.gs
- `edit` action now accepts `fileBase64`/`fileName`/`fileType` (uploads a new file to Drive and overwrites FileURL/FileName/FileType) or `removeFile: true` (clears those columns). The previously-attached Drive file is best-effort trashed via a new `trashDriveFileByUrl()` helper — failure to trash (already deleted, not owned by this account, etc.) never blocks the edit.
- Extracted the base64-decode-and-upload logic shared by post-create and post-edit into `uploadPostFile()`.
- Bumped `doGet` version string to `BS34 Endpoint v5` to make this deployment identifiable when verifying the live URL.

## 2026-06-15

### Navigation
- **Removed "Minutes" nav link** from all pages — the standalone `firedept.html` (Meeting Minutes) page is no longer linked from the header nav.

### Pages
- **pages/firedept.html** — old Meeting Minutes page deleted; `pages/meetings.html` renamed to `pages/firedept.html`. The renamed page now serves as the canonical Fire Dept. page (linked as "Fire Dept." in the nav).
- **pages/firedept.html (formerly meetings.html)** — added Documents and Minutes section (Drive folder `MINUTES`) above the FireDept posts grid.
- **pages/community.html** — moved Community Documents section above the posts grid.
- All nav links across 11 pages updated from `meetings.html` → `firedept.html`.

## 2026-06-11

### Bug Fixes
- **"Access denied: DriveApp" when non-owners post images via manage.html** — the uploaded file was created successfully in the Drive folder, but `driveFile.setSharing(...)` threw for users other than the site owner (they lack permission to change sharing on a file created in someone else's folder), aborting the whole post. Fixed by wrapping `setSharing()` in a try/catch — failure is now non-fatal since the file still inherits the parent folder's sharing.
- **manage.html "Edit" created a duplicate post instead of updating it, "Delete" failed with "Missing field: category"** — neither `action: 'edit'` nor `action: 'delete'` had handlers in Code.gs, so both fell through to the generic post-creation path. Added dedicated handlers: `edit` updates date/category/title/body/start_date/end_date in place by `sheetRow` (file columns untouched); `delete` removes the row via `sheet.deleteRow()`.

### Code.gs
- Added `edit` and `delete` action handlers for the Posts sheet.
- Wrapped `driveFile.setSharing()` in try/catch during post creation.

## 2026-06-04

### New Pages
- **book-hall.html** — mockup of the public hall booking request form. Deployed but not linked from the main nav yet.
- **booking-manage.html** — mockup of the admin bookings management page. Deployed but not linked from the main nav yet.

### Appearance
- **manage.html / all post lists** — posts now sorted newest-first by Date column rather than by sheet row order.

## 2026-05-19

### Bug Fixes
- **Recurring calendar events** — events created with a repeat pattern were only showing the first occurrence in Google Calendar. Root cause: the live Apps Script `cal-create` handler was not calling `createEventSeries()` / `createAllDayEventSeries()` when a recurrence payload was present (it fell through to `createEvent()` instead). Fixed by rewriting the handler with a `buildRecurrenceRule()` helper that correctly maps the frequency, weekday codes (MO/TU/WE etc. → `CalendarApp.Weekday` enums), and end conditions (`times()` / `until()`) onto the `RecurrenceRule` returned by `addDailyRule()` / `addWeeklyRule()` / etc.

### Appearance
- **Post image filenames** — removed the filename label (`📷 filename.jpg`) that was displayed below every post image. Images now display without any caption.

### Code.gs
- Rewrote `appscript/Code.gs` to include the complete calendar handlers (`cal-create`, `cal-edit`, `cal-delete`) alongside the existing post handler. Previously the calendar code existed only in the live Apps Script and was not tracked in the repo.
- Extracted `buildRecurrenceRule()` and `parseDateTime()` helpers.
- `doGet` now returns `service: 'BS34 Endpoint v3'` for version verification.

## 2026-05-02 (session 2)

### upload.html
- Post Date field is now read-only — always shows today's date, cannot be edited by the user.

## 2026-05-02

### Analytics
- Added Google Analytics tag (G-SKSZ174GDR) to all 12 HTML pages via gtag.js.

## 2026-04-29

### New Features
- **events-manage.html** — recurring event support: new event form now has a Repeat toggle with frequency (Daily/Weekly/Monthly/Yearly), weekday picker for weekly events, and end condition (never/after N times/on date). Recurring event instances show a "↻ Recurring" badge in the list.
- **events-manage.html** — editing recurring events offers a scope choice: "This occurrence only" or "Entire series" (series edits restricted to title, description, location). Deleting recurring events prompts for occurrence vs. entire series.
- **manage.html** — posts now grouped by category (Notice/Fire Dept/Community/Project Updates) then by status (Active/Future/Expired) within each category. Status determined by start/end dates.
- **ui.js** — post body text now auto-linkifies `http(s)://` URLs via `formatBody()`.

### Appearance
- Removed posted dates from all post cards.
- Event date headers in Upcoming Events now display as green pill badges.
- Divider lines between event day groups strengthened to 2px muted green.
- Phone number updated to 902-871-2482 across all pages.

### Apps Script (Code.gs) — manual changes required by user
- `cal-create` block updated to support recurrence via `CalendarApp.newRecurrence()` and `createEventSeries()` / `createAllDayEventSeries()`.
- `cal-edit` block updated to handle `edit_scope: 'series'` — calls `ev.getEventSeries()` for series edits.
- `cal-delete` block updated to handle `delete_scope: 'series'` — calls `ev.getEventSeries().deleteEventSeries()`.

## 2026-04-20 (session 2)

### New Features
- **events-manage.html** — new token-gated admin page for creating, editing, and deleting Google Calendar events. Actions post to Apps Script with `cal-create`, `cal-edit`, `cal-delete` actions.

### Bug Fixes
- Fixed `CONFIG.APPS_SCRIPT_URL` in config.js — it was pointing to a stale old deployment again (third distinct URL found). Removed dead `FORMS_ENDPOINT` alias that was causing confusion.
- Fixed `cal-edit` and `cal-delete` returning "Missing field: category" — the doPost in Apps Script was missing `return output;` after the cal-edit block, causing fall-through to the default create path.
- Fixed "TypeError: Not enough arguments" when creating calendar events — `createEvent` is a reserved DOM method name (`document.createEvent()`). Renamed to `submitNewEvent()`.
- Fixed new event panel staying open after successful create — added `toggleNewForm()` call in the success path.
- Fixed upload.html staying on page after posting — now redirects to manage.html after 1.5 seconds.

### Apps Script (Code.gs) — manual changes required by user
- Added `cal-create`, `cal-edit`, `cal-delete` action handlers to `doPost`.
- Added `https://www.googleapis.com/auth/calendar` to `oauthScopes` in `appsscript.json` to allow CalendarApp write access.
- Each action block must have an explicit `return output;` — fall-through to the create path causes "Missing field: category".

## 2026-04-20

### Architecture
- Consolidated all content into a single **Posts tab** in the Google Sheet. Removed all individual sheet tab reads (Notices, FireDept, Community, Projects) from the website. All category pages and index.html now read exclusively from `Posts` via `fetchPostsByCategory(category)`.

### New Features
- **upload.html** — added "Visible From" and "Visible Until" date fields so posts automatically appear and disappear based on a date range. Both fields are optional (empty = always visible).
- **manage.html** — new admin page for editing and deleting posts directly from the browser without touching Google Sheets. Token-gated. Loads posts via Sheets API; writes via Apps Script.
- **Post cards** — `UI.buildPostCard()` renders Posts tab rows with category badge, date, body text, and optional image or PDF attachment.
- **Image rendering** — fixed Drive image display by switching from `uc?export=view` (frequently blocked) to `thumbnail?id=...&sz=w800` (same format used by header and slideshow photos).
- **manage.html** — added "+ New Post" button linking to upload.html.

### Layout
- **index.html** — two-column layout: posts (Fire Dept, Community, Projects) on the left; Upcoming Events calendar on the right (sticky). Stacks to single column below 860px.
- **Calendar display** — replaced wide four-column table with a compact stacked list: date as a bold header, then time + event title on the same line below. Fits the narrow right column cleanly.

### Bug Fixes
- Fixed `APPS_SCRIPT_URL` in config.js — it was pointing to an old stale deployment. All upload/edit/delete operations were silently hitting the wrong endpoint.
- Added missing `.post-card`, `.post-meta`, `.post-category`, `.post-date`, `.post-title`, `.post-body` CSS classes.
- Added `min-width: 0` and `overflow-x: hidden` to home grid columns to prevent events table from overflowing its column.

### Apps Script (Code.gs) — manual changes required by user
- `doPost` updated to handle `action: 'edit'` and `action: 'delete'` in addition to the default create flow.
- `sheet.appendRow` extended with two new columns: `StartDate` (col 9) and `EndDate` (col 10).
- Posts tab header row should be: `Timestamp | Date | Category | Title | Body | FileURL | FileName | FileType | StartDate | EndDate`
