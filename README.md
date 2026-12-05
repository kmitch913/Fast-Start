# Fast Start: Life App Tracker

A single-page tracker for the number of life apps and annual premium per team member, grouped by agent office.

- Add offices and team members at the bottom of the page.
- Log an app by typing its annual premium on a team member's row and pressing **+ App**.
- Filter totals by period (this month, last month, this quarter, year to date, all time) and by office.

Data is stored in the browser's local storage. Use **Back up data** to download a JSON copy and **Restore backup** to load it on another device or browser.

## Deploy

Static site with no build step. On Vercel, import this repo with the "Other" framework preset and leave the build command empty.
