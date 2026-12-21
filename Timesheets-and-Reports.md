# Timesheets and reports

[Home](https://github.com/NaturalCarr/connectwise-timesheet-helper/wiki) · [User guide](https://github.com/NaturalCarr/connectwise-timesheet-helper/wiki/User-guide) · [FAQ](https://github.com/NaturalCarr/connectwise-timesheet-helper/wiki/FAQ)

For a partially saved week, exclude verified time from the new file. If a ticket still needs completion, use a [status-only Multi-Day item](https://github.com/NaturalCarr/connectwise-timesheet-helper/blob/main/docs/DAILY_JSON.md#complete-an-existing-ticket-without-entering-time). Review the ticket number and site before starting.

If a stopped draft reports a billing mismatch, check that the open form belongs to that entry. Correct the Billable field to the requested choice and resume without manually saving. The helper leaves changed drafts open for review.

For separate ConnectWise tickets, give each task its own item in the daily JSON. The ticket title also appears in the Daily Report. Use `endOfDayNotes` for report wording such as bracketed equipment moves. Put purchase links and quantities in `endOfDay.purchases` to list them at the bottom of the report.

Open **Multi-Ticket (Timesheets and Reports)**, load JSON, validate it, and review the preview before running. Example files are available inside the helper. JSON works with any agent that can produce it.

Preview and copy the Daily Report before submitting, or build it from verified saved work afterward. Reports can include inventory, document-camera findings, purchases, and arrival/departure times. Lunch and Payroll Wrap stay out of the report. Set `omitFromEod: true` on an item to exclude it while keeping its ticket and time.

The first row centers the report title across all four columns. If the subject omits the date, the helper adds it on the same line. Copy with formatting to keep the merged row in your email.

Report-only rows can show work separately without creating another ticket or time entry. A stopped run can leave the verified report incomplete; review it before sending.
