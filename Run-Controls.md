# Run controls

[Home](https://github.com/NaturalCarr/connectwise-timesheet-helper/wiki) · [User guide](https://github.com/NaturalCarr/connectwise-timesheet-helper/wiki/User-guide) · [FAQ](https://github.com/NaturalCarr/connectwise-timesheet-helper/wiki/FAQ)

The pre-run review becomes the live ticket list when you start. The target under each title is the requested ConnectWise status. The right side shows the current step or the verified ticket number and status. You can keep a ticket expanded while the run advances.

| Card | Meaning |
| --- | --- |
| White · Ready | Review the plan before starting. |
| Gray · Queued | Waiting for its turn. |
| Yellow · Working | The helper is processing this ticket. |
| Green · Passed | The helper verified the ticket and its planned time entries. |
| Orange · Deferred | Auto-retry will revisit a temporary initial search failure after the other tickets. |
| Red · Stopped | The run halted on this ticket. Check the step and logs before resuming. |

**Stop run** finishes the current time entry/save and verification before stopping. **Cancel action** stops at the next safe checkpoint; a Save already underway finishes verification first. Neither control clears an uncertain write.

**Auto-retry** is optional, with 1–5 additional attempts for transient reads/loading. Ambiguous matches and uncertain writes still stop. Resume retains saved progress.

Mute completion/failure sounds with the checkbox or preview them with the test buttons. Completion uses a synthesized riff inspired by “It's Not Unusual”; failure uses a Destiny-inspired chime. Carlton dances slowly before starting, freezes without his smile when stopped, and dances while working or after success.
