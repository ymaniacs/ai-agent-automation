# Daily streak login guard

## Set up the guard

- Treat a scheduled daily login as a deadline task, not a reminder. Name the reset time and what is lost when a day is missed before you schedule anything.

- Schedule the attempt early in the day with `cron.add`, leaving room for a second attempt and for the user to act before the reset.

- Write the job so it reports the verified end state, such as the streak day count, never only that the job ran.

## Verify the day counted

- Check the site itself after logging in and confirm the streak advanced for today. A loaded page or a submitted form is not proof.

- Record the verified state and the date in the report, so the next run can tell a counted day from a missed one.

- Run a same day backup check when the first attempt cannot verify the state. Do not let an unverified day roll into the next morning.

- Verify claimability on the specific benefit card itself before announcing a benefit can be claimed. A streak day count or an aggregate number of unlocked benefits does not prove the one benefit the user wants is open, and a claim button can still lead to a locked detail page.

## Escalate blockers the same day

- Surface a paused or blocked run to the user the same day, in one plain sentence naming the exact action only the user can take and the reset deadline.

- Ask for permission before sending or entering any mail or SMS verification code, and ask early enough that the answer can still save the day.

- Never report a streak as kept when the run paused, failed, or could not verify. Say it is at risk and what happens next.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Prefer a connector or API check over a browser login when one can read the streak state, since it fails loudly instead of pausing silently.

- Move the attempt earlier when a site resets at midnight in another timezone, and state which timezone the reset uses.
