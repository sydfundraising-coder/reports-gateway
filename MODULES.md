# Portal code — which file does what (v11.3)

`index.html` is now just the page layout and the list of files below. Each part of the portal is its own file,
so a problem in one part only takes that part down: its pages show "This section couldn't load" and everything
else keeps working. Any error inside a page shows "Something went wrong on this page" instead of a blank portal.

**Must load (the shell):** `css/portal.css`, `js/core.js`, `js/app.js`. If one of these is broken the portal can't start.

| File | What it holds |
|---|---|
| css/portal.css | All styling |
| js/core.js | Supabase connection, sign-in, roles and access, menu, page frame, shared helpers (incl. Jholi helpers and link addresses) |
| js/email.js | Email composer and sending |
| js/income.js | Income overview (dashboard) |
| js/events.js | Event Sponsorship: dashboard, sponsors, reports |
| js/jholi-sabhas.js | Jholi: Sabhas & sponsors, Donor links, Sabha slides, sabha window |
| js/jholi-donors.js | Jholi donors, donor window, merge, move |
| js/jholi-reports.js | Jholi reports |
| js/dik.js | Donation in Kind |
| js/projects.js | 10 Cents, Small Hands Big Hearts, prasangs |
| js/email-activity.js | Email activity log |
| js/invites.js | Event invitations |
| js/admin.js | Users & Roles, Centres, Modules (switches) |
| js/banners.js | Banners (Canva) |
| js/jholi-reminders.js | Jholi payment reminders & invitations |
| js/home.js | Home (each card fails on its own) |
| js/donors.js | Donors — everyone in one list |
| js/jholi-counter.js | Counter sevā, donor look-up |
| js/jholi-import.js | Import donors |
| js/rts.js | Payment allocation (RTS receipts), RTS log, RTS Maintenance, donor pull |
| js/profile.js | Donor giving profile |
| js/app.js | Search, keyboard, back button, page registry, start-up, live updates — loaded last |

Deploy: upload `index.html`, the `js` folder and the `css` folder together (GitHub: commit all three).

## Switching modules on and off (Admin → Modules, Super Admin)
Each module is **On**, **Reports only** (pages, Home cards and "+ New" hidden; figures stay in Reports and the dashboard) or **Off** (hidden everywhere, left out of reports, its js files not loaded). Payment allocation is off whenever Jholi Seva is off; Banners is off unless Event Sponsorship is on. Settings are stored in `app_settings` (key `modules`) and changed only through `set_modules` (67_modules.sql).
