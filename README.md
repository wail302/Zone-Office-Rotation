# Zone Office Rotation

Live schedule for the Applications Team (Principal Buyer): who is in the office, remote, or on leave for each working day.

- Single static file: `index.html` (no server, no database)
- Dec 20, 2026 – Feb 28, 2027 is the source schedule; later weeks repeat the same 10-week pattern automatically.
- ✎ Edit changes cells in the browser; Export CSV saves a copy. Edits reset on reload.

## Update the schedule
Edit the `SEED` array in `index.html` (one object per person, 51 status codes each), then commit.

Status codes: `I` In Office · `R` Remote · `L` On Leave · `H` Holiday · `U` Unavailable · `M` Moved · `N` Not joined · `''` Not set
