# CRM verification slide

A self-contained HTML app that turns the Forwood supervisor verification list report (.xls) into a one-slide monthly "CRM MTD" table with KPI cards, and exports it as PNG or PowerPoint.

## Files

- `CRM_verification_slide.html` – standalone, works offline. Download it and open it in Chrome or Edge.
- `index.html` + `lib/` – same app, loading the spreadsheet library from a CDN.

## Monthly use

1. Open the app.
2. Load the verification list report (.xls).
3. Check the month, supervisor counts and the "Check the counting" panel.
4. Download PNG or PowerPoint.

The team export and user list are built in (8 Dec 2026). Load new copies in the app to replace them.

## How it counts

- Completed = critical controls checked (or verification forms, switchable), credited to the verifier's department from the team lists.
- Planned = supervisors × 10 (editable per department).
- Verification % = completed / planned.
- Non-compliance % = non-compliant / (compliant + non-compliant).
