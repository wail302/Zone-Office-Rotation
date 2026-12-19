# Zone Office Rotation

Live schedule for the Applications Team (Principal Buyer): who is in the office, remote, or on leave for each working day.

- Single static file: `index.html` (no server, no database)
- Dec 20, 2026 – Feb 28, 2027 is the source schedule; later weeks repeat the same 10-week pattern automatically.
- Desktop shows the full month with Day detail in a sidebar. Use Previous/Next to step through working days; weekends are skipped. On phones, choose a working day to see the team roster and office assignments.
- ✎ Edit changes cells in the browser; Export CSV saves a copy. Edits reset on reload.

## Update the schedule
Edit the `SEED` array in `index.html` (one object per person, 51 status codes each), then commit.

Status codes: `I` In Office · `R` Remote · `L` On Leave · `H` Holiday · `U` Unavailable · `M` Moved · `N` Not joined · `''` Not set

## Update workflow
1. Open the live page and click **⬇ Download updated file** (keeps any Edit changes).
2. Replace `index.html` in this repo with the downloaded file and commit.
3. Excel updates: click **⬆ Upload schedule**, choose the updated `.xlsx` (same layout), then download.
