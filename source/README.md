# Clinic Check-In Prototype

FIU Capstone I • Fall 2026 • Week 8 Team 2 (IT)

Pedro Rafael Suarez (team leader), Stewart Eckert, Erick Hechavarria and Omar A Aryan

## Run locally

Extract the ZIP if needed. Open clinic-check-in-demo.html in a modern browser. The file contains the HTML, CSS and JavaScript. No installation, server or database is required.

Use fictional data only. Reloading the page clears all entries.

## Try the workflow

1. Enter Sam Example, born May 20, 1990, with a 9:10 AM arrival and a 9:15 AM appointment. Choose Checked in and select Save check-in. Verify both times in Saved check-ins.
2. Enter another fictional name, birth date and arrival time. Select Appointment not found. The appointment field should become unavailable. Choose Needs staff follow up and save. Check that the newest row shows Not found.
3. For a mismatch, enter the scheduled time and manually choose Needs staff follow up. The form cannot compare details with a clinic schedule.
4. Reload the page to clear the table.

## Known limits

Staff choose the status manually. The form allows Checked in even when an appointment is missing. There are no user accounts, shared records or audit logs. This prototype is for demonstration only.
