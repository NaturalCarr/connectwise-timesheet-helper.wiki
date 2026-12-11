# History and Resume

[Home](https://github.com/NaturalCarr/connectwise-timesheet-helper/wiki) · [User guide](https://github.com/NaturalCarr/connectwise-timesheet-helper/wiki/User-guide) · [FAQ](https://github.com/NaturalCarr/connectwise-timesheet-helper/wiki/FAQ)

After a partial save, Resume the same run instead of importing the full JSON again. If a CW tab was closed, select its replacement in the runner's **ConnectWise tab** picker, then Resume. Confirmed work stays in the saved run.

**Background action** shows the action, start time, caller status, and last confirmed step. **Check pending action / recover** waits for active work to finish, checks the stopped draft, and searches for an existing ticket without creating or saving anything. Copied diagnostics retain the original failure and recovery checks.

Resume can leave an unfinished Time Entry only when its complete contents match one planned entry on the known ticket. It chooses **Don't Save**, then checks saved rows again. Different edits and unknown prompts stop for review.

A blank New Ticket can be dismissed only when its defaults match the stopped plan and it has no work text, changed fields, scheduled resources, or nonzero finance estimates. Recovery uses the exact Ticket prompt's **Don't Save**, then repeats the duplicate search. It never uses that prompt's Save button.

Use **Delete validated run** for an unused validation. Use **Delete from history** for an older stopped or completed run; its evidence stays available to reports and duplicate checks. **Undo last deletion** restores it. Neither action deletes CW tickets or time records.
