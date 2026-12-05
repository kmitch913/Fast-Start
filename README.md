# Fast Start: Life App Tracker

A single-page tracker for the number of life apps and annual premium per team member, grouped by agent office.

- Add offices and team members at the bottom of the page.
- Pick a month, type each team member's total apps and total annual premium for that month, and press **Save**. Saving again replaces that month's numbers.
- Totals filter by the selected month, its quarter, its year, or all time, and by office. A month-by-month table shows the history.
- The ranking report lists team members or offices, sortable by apps, premium, or name, and exports to Excel (.xlsx, with a monthly detail sheet) or PDF.

Data is stored in the browser's local storage. Use **Back up data** to download a JSON copy and **Restore backup** to load it on another device or browser.

## Deploy

Static site with no build step. On Vercel, import this repo with the "Other" framework preset and leave the build command empty.
