# Contacts and Owners

[Home](https://github.com/NaturalCarr/connectwise-timesheet-helper/wiki) · [User guide](https://github.com/NaturalCarr/connectwise-timesheet-helper/wiki/User-guide) · [FAQ](https://github.com/NaturalCarr/connectwise-timesheet-helper/wiki/FAQ)

Staff lookup uses the supplied requestor email within the exact ticket Company. Display names may differ; the helper doesn't choose a similar name or create a Contact automatically. It waits for a visible **Select a Contact** window with editable fields; hidden stale controls don't count.

If the ticket now shows the expected email, use **Recheck requested Contact and resume**. **Keep current Contact and resume** is a separate exception for that ticket. The helper closes only its identified Contact search, verifies the retained Contact, and records the original requestor and your choice.

Under **Settings → Site fallback contacts**, configure an optional exact Company/Site/Contact email. Imported settings can be reviewed before saving. Only a fresh completed zero-result requestor search can use the fallback; duplicate and unavailable results still stop.

When the requestor isn't in the directory, retain the selected/default Contact while setting the ticket Email to the supplied requestor address. A site fallback Contact also keeps the original requestor's ticket Email. Both fields must retain their expected values after one Save and reload. Notification recipients stay unchecked.

For a missing Ticket Owner, **Use my Ticket Owner and resume** uses the owner saved in Settings for that ticket. The helper verifies the saved owner before continuing. Recovery choices and failures stay in diagnostics.
