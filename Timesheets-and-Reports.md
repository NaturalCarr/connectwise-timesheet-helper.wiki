# Timesheets and reports

[Home](https://github.com/NaturalCarr/connectwise-timesheet-helper/wiki) · [User guide](https://github.com/NaturalCarr/connectwise-timesheet-helper/wiki/User-guide) · [FAQ](https://github.com/NaturalCarr/connectwise-timesheet-helper/wiki/FAQ)

For separate ConnectWise tickets, give each task its own item in the daily JSON. The ticket title also appears in the Daily Report. Use `endOfDayNotes` for report wording such as bracketed equipment moves. Put purchase links and quantities in `endOfDay.purchases` to list them at the bottom of the report.

Open **Multi-Ticket (Timesheets and Reports)**, load JSON, validate it, and review the preview before running. Example files are available inside the helper. JSON works with any agent that can produce it.

Preview and copy the Daily Report before submitting, or build it from verified saved work afterward. Reports can include inventory, document-camera findings, purchases, and arrival/departure times. Lunch and Payroll Wrap stay out of the report. Set `omitFromEod: true` on an item to exclude it while keeping its ticket and time.

Report-only rows can show work separately without creating another ticket or time entry. A stopped run can leave the verified report incomplete; review it before sending.
