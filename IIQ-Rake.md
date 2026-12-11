# IIQ Rake

[Home](https://github.com/NaturalCarr/connectwise-timesheet-helper/wiki) · [User guide](https://github.com/NaturalCarr/connectwise-timesheet-helper/wiki/User-guide) · [FAQ](https://github.com/NaturalCarr/connectwise-timesheet-helper/wiki/FAQ)

Select signed-in IIQ and CW tabs. Use a CW Service Board with its top filters set to **View All**, enter your Resources pattern, such as `*your-login*`, and scan. Review the proposed changes before applying them.

Rake reads IIQ and updates CW only. It ignores Pending Closure, Completed, and Closed tickets and never creates tickets or time records.

The gear at the bottom-right of the Rake card opens its settings. Set the IIQ URL, Resources filter, scope, and newest-ticket count there or under **Settings → IIQ Rake settings**. Close with **×** to return. Changed scan settings require a new preview; replacing browser tabs preserves the current preview.

After a stop, use **Continue selected changes to CW**. Clipboard buttons remain available for copying diagnostics during a scan or apply.
