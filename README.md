# Zone Office Rotation

Live schedule for the Applications Team: who is in the office, remote, or on leave for each working day.

- Single static file: `index.html` (no server, no database)
- Dec 20, 2026 – Feb 28, 2027 is the source schedule; later weeks repeat the same 10-week pattern automatically.
- English and Arabic are available from the language toggle. Arabic uses right-to-left layout and IBM Plex Sans Arabic.
- Desktop shows the full month with Day detail in a sidebar. Use Previous/Next to step through working days; weekends are skipped. On phones, choose a working day to see the team roster and office assignments.

Status codes: `I` In Office · `R` Remote · `L` On Leave · `H` Holiday · `U` Unavailable · `M` Moved · `N` Not joined · `''` Not set

## Update the schedule
Edit the `SEED` array in `index.html` (one object per person, 51 status codes each), then commit the change. The standalone `Zone_Office_Rotation_Looping.html` copy should be kept in sync.
