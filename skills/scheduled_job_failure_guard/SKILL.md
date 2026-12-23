# Scheduled Job Failure Guard

## Check the destination before the work

- Put a cheap existence check for the destination first when you write or update a recurring job that saves to an artifact, page, board or account. Confirm the target and the save action are reachable before collecting, reading or generating anything.

- Fail fast on a missing destination. Report that one cause and stop the run instead of finishing the collection work and failing at the save step.

- Keep the check read-only. A probe that writes test data into the destination is not a preflight.

- Retrofit an existing job at run time. When the run history or the job log shows the destination was already missing on the last run, do the read-only destination check before any collection step in this run, even when the job body lists collection first, and stop there if it is still missing. Moving a read-only check ahead of collection changes neither the purpose, the scope nor the schedule, so it needs no separate approval.

## Treat the second identical failure as the decision point

- Check the run history with `cron.runs` before deciding anything about a failure handoff, including staying silent, even when the report looks routine or like a duplicate. The handoff alone does not show how many runs have already failed the same way, and the same cause twice in a row is a broken job, not bad luck.

- Repair within the scope the user already approved, then verify with a read that proves the destination works, or one run after checking it will not duplicate completed actions. Never call it fixed from the edit alone.

- Surface one decision to the user by the second identical failure when the repair needs their choice, such as recreating a missing destination or pausing the job. Name the cause, how many runs have failed, what each further run costs or misses, and the exact change you propose.

- Offer the choices as one tap options when they are bounded, such as recreate the destination or pause the job until they decide. Apply a pause or body change only as the current instructions allow, and say plainly that the job keeps firing until they choose when it stays enabled.

- Do not let a quiet on success instruction swallow failures. Silence applies to routine success, never to a job that can no longer do its work.

- Verify delivery before staying silent. A worker report saying a decision is needed is not delivery. Before treating a repeated failure as already reported, find the actual message to the user that carried the decision, in the chat or the sent record. If none exists, surface the decision on this run however many identical failures have already passed, because duplicate suppression only starts after proven delivery.

- Put the exact body rewrite in that same decision message when the job body still collects before checking its destination. Name the new first step and the stop condition alongside the recreate or pause choices, since shortening later runs only where the body already allows it never happens while the body stays unwritten.

## Verify before reporting a device or service down

- Treat one failed run as proof that run failed, not that the device or service it reached is down. A single connection failure can be transient while the device stays up.

- Re-probe with a harmless read-only check and look at the last successful run of the same path before telling the user a device is disconnected. Report the device as down only when that fresh probe also fails, and name the probe and its time.

- When the probe succeeds, say that run failed transiently and the device answers now, or stay silent when the job retries soon on its own and nothing with a deadline was missed. Do not send a disconnected alert the next run would contradict.

## Keep later identical failures from becoming noise or waste

- Count further identical failures without repeating the full report each run, once delivery of the decision is proven. Remind the user once more only when the cost grows, a deadline passes, or the cause changes.

- Shorten the run while the decision is pending. Check only whether the destination is back and stop, instead of repeating the full collection each time.

- Close the loop when the user decides or the job succeeds again. Confirm the next run time and the first verified success, so a repaired job is not left assumed healthy.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Prefer a silent direct action schedule over an agent run for a simple recurring refresh when the destination supports one, since it fails in run history without spending a full agent turn.

- Lower the cadence of a job whose input rarely changes, and state the tradeoff to the user before changing it.
