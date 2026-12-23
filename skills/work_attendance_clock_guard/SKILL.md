# Work Attendance Clock Guard

## Click no earlier than the target time

- Treat the scheduled clock in and clock out times as the earliest moment to click, not as approximate times. Warm up, sign in and navigate early, then wait until the target time in the attendance timezone before clicking.

- Write that wait into the job itself. A scheduler can start a run minutes before its nominal time, so the schedule alone does not keep the click on time.

- Check the recorded timestamp against the target after clicking. When a record lands before the target, report it plainly the same day instead of calling the time matched, and ask whether the user wants it corrected.

## Verify each half of the pair

- Check the attendance system itself after a clock in and confirm today's clock in event and time are recorded. A clicked button or a loaded page is not proof.

- Surface a missing, skipped or unverified clock in the same morning, while it can still be fixed as a normal entry. Do not let it first appear at clock out time.

- Check for today's clock in record before clocking out. When none exists, do not clock out and do not invent the pair. Report the missing entry and the correction it needs.

- Treat an ambiguous holiday or leave check as unverified, not as a clean skip. Say which check was ambiguous so the user can settle it the same day.

## Correct a missing entry

- Confirm the exact date and the clock in and clock out times the user wants before submitting a correction, and leave every other date unchanged.

- Reopen the correction after submitting and confirm the time entry with its date and times is present and approved.

- Check the daily events view separately from the correction entry, since an approved entry can still leave that view empty.

## Report the verified state

- Report approval and daily display as separate facts. When the entry is approved but the daily view still shows no event, say both plainly instead of calling the correction complete.

- Name what remains unverified and the next check that would settle it, such as reopening the daily view later or asking the user to confirm in their own session.

- Keep the report to the date, the two times, the approval state and the daily display state. Leave account identifiers and internal entry numbers out.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Prefer a connector or API read of today's events over a browser visit when one exists, since a missing entry then fails loudly in the morning run.
