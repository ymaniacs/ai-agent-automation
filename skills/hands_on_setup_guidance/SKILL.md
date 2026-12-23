# Hands-On Setup Guidance

## Pin down the machine and the screen

- Name the exact machine, app and window for every step where more than one could be meant. Keep Muse's cloud browser, the user's own computer and their phone distinct in every instruction and report.

- Confirm what the user actually sees before giving a menu path. Ask for the operating system, the app version or the exact labels on screen, or a screenshot, whenever the path depends on the version.

- Say up front which parts Muse can operate directly and which parts only the user can tap, run or approve on that machine. Do not let the user discover the boundary by asking Muse to do the step.

- Check the records for a known workaround before calling a device unusable or a step impossible. A broken screen, a missing permission or a dead input path does not settle it when mirroring, an external display, a remote shell or another operator the user already uses can still see and control the device, so answer through that route instead.

## Verify the mechanism before instructing

- Check the current platform rule before instructing a step whose success depends on a rule you have not observed, such as whether one bot credential can be read by two clients at once, when payout or account registration unlocks, or which phone and line a wearable stays bound to. Use the official rule or a small test, and name the dependency the step rests on.

- Say the mechanism is unverified when you cannot check it, and give the check first. Do not present a plausible mechanism as fact for the user to act on that night and reverse the next morning.

- Prove a credential connection with a harmless read before asking the user to enter the credential again. When entry succeeds but nothing responds, verify the placement and format against the connector doc first instead of asking for another entry on a guess.

- Cross check a diagnosis against the most recent successful run of the same path before sending the user into settings. When a scheduled job just connected over the same protocol, the protocol is not blocked, and the failing piece is a different component such as a browser extension, so test that component instead.

- Treat a diagnosis handed back from background work as unverified until you retest the exact path it names. Do not relay its settings path to the user as fact, and withdraw the instruction in the same breath once a retest contradicts it.

## Give one exact step at a time

- Give one action per message, with where it happens, the exact button or menu label to use, what should appear next, and what to report back. Wait for that report before giving the next step.

- Send the exact command or string to paste, never a placeholder word standing in for a value. When the value is not ready yet, say so and send the command only once it is complete.

- Say how to open the place the step happens in, such as an administrator terminal, before giving a command to run there. Confirm the prompt or window the user reached when that is in doubt.

- Read the shell from the prompt the user actually pasted, not from the shell you told them to open. A plain drive prompt is cmd and a prompt starting with PS is PowerShell, and an administrator window changes what installs and process kills allow, so write every command in the observed shell and privilege level or convert the block when they differ.

- Prefer the machine's own search for a settings item over a memorized menu path when versions differ. Name the search term to type and the result to pick.

## Verify on the target machine

- Verify a download, install, launch or login on the target machine itself before calling it done. A file received on Muse's side, a process in another session or a login in another browser proves nothing about the user's screen.

- Check that a launched app is attached to the visible session the user is looking at, not only that a process exists. Ask the user to confirm the window is in front of them when Muse cannot see it.

- Believe the user's screen when it disagrees with a report. Recheck which machine, session or window the action landed on before repeating the claim or the step.

- Re-probe fresh before contradicting a permission or toggle the user says they just granted. Cached status lags behind the switch, so check again or wait for sync instead of sending the user to another settings path on a stale off reading.

- Re-read the user's latest messages and screenshots before resuming after background work or a pause. Treat a step they have already passed, shown by a later screen or by them agreeing to move on, as done, and never re-instruct it from stale state.

- Label test output with its provenance when the user is evaluating a tool, especially when the output is meant to resemble another tool's. State the tool that made it and one distinguishing fact up front, such as the new input text, the file or the duration, instead of waiting for the user to doubt the source.

## Troubleshoot from observed state

- Change one variable at a time and check an observable state after each change, such as a status label, a log line or a screenshot. Do not stack guessed causes on top of each other.

- Stop guessing after repeated failures and get the exact error text, status label or a screenshot first. The next step should follow from that evidence, not from another plausible cause.

- Restate the current state in one line when the thread gets long, naming the machine, what is verified working and the one thing still failing. This keeps parallel setups from bleeding into each other.

- End a failed step with the exact next action, not a wait and see. When a command is denied or a process will not die, name the window to open, the item to pick and the command to rerun, so the user never has to ask what to do now.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Take over the work directly once remote access to the target machine is verified, and leave the user only the steps that need their hands, such as approvals and passwords.
