# IIQ Rake

[Home](https://github.com/NaturalCarr/connectwise-timesheet-helper/wiki) · [User guide](https://github.com/NaturalCarr/connectwise-timesheet-helper/wiki/User-guide) · [FAQ](https://github.com/NaturalCarr/connectwise-timesheet-helper/wiki/FAQ)

Select **Include IIQ replies as an Internal ticket note** before scanning to collect responses from everyone in the displayed IIQ timeline. Open **Preview IIQ ticket history** on each ticket to review the exact text. The latest new reply appears first with its author and timestamp. Earlier new replies follow under **IIQ Ticket History** in reverse chronological order. Status events and attachments are excluded.

Clear **Add Internal note** for a status-only change. Choose the current CW status to add only the note. Apply saves one note per selected ticket, checks it after reload and then applies any status change. This adds no time and selects no email recipients. The local preview contains conversation text. Copied diagnostics omit that text.

If Rake cannot confirm an earlier note Save, inspect the Internal tab before continuing. It will check the saved note again without sending another Save. If the timeline is incomplete or the note controls are unavailable, review the ticket and rescan.

Select signed-in IIQ and CW tabs. Use a CW Service Board with its top filters set to **View All**, enter your Resources pattern, such as `*your-login*`, and scan. Review the proposed changes before applying them.

Rake reads IIQ and updates CW only. It ignores Pending Closure, Completed, and Closed tickets and never creates tickets or time records.

The gear at the bottom-right of the Rake card opens its settings. Set the IIQ URL, Resources filter, scope, and newest-ticket count there or under **Settings → IIQ Rake settings**. Close with **×** to return. Changed scan settings require a new preview; replacing browser tabs preserves the current preview.

After a stop, use **Continue selected changes to CW**. Clipboard buttons remain available for copying diagnostics during a scan or apply.
