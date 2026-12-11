# Tickets and time

[Home](https://github.com/NaturalCarr/connectwise-timesheet-helper/wiki) · [User guide](https://github.com/NaturalCarr/connectwise-timesheet-helper/wiki/User-guide) · [FAQ](https://github.com/NaturalCarr/connectwise-timesheet-helper/wiki/FAQ)

Enter a CW ticket number, title text, or a new issue. Add time entries, choose the status, and select **Find or Create Ticket**. A CW number takes priority; title text is the fallback.

The helper searches before creating, verifies Company and Site, enters one time record at a time, and checks saved rows. Ambiguous matches and uncertain saves stop for review. Existing tickets can be transferred to the configured Company/Site while keeping their IDs and time records.

Work JSON can supply a requestor email, an actual due date, and the full Board → Type → Subtype → Item path. Dependent choices and saved values are checked before time entry. See the [Daily JSON reference](https://github.com/NaturalCarr/connectwise-timesheet-helper/blob/codex/reconstructed-history/docs/DAILY_JSON.md).
