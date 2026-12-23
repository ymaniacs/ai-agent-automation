# Bulk Organize Approval Preflight

## Check the approval path before bulk work

- Read the connector doc for the app you will organize in before you start, and note which operations ask the user on an approval card and whether a standing allow exists for them.

- Treat a blanket approval for the whole job as approval of the outcome, not as a promise that the chosen path will run without cards. Say up front when the path is expected to ask again per item.

- Run one representative item first when the job has many items. Count the approval cards that one item triggers before you commit the whole batch to that path.

- Switch paths early when the first item shows per item cards and another supported path does the same work with fewer interruptions. Replan after the first repeated card instead of grinding through the batch.

## Talk about approval options accurately

- Name only approval options you have seen on an actual card or read in the connector doc. Never tell the user to press an always allow option you have not verified exists for that operation.

- Stop and report plainly when approval cards time out or the user tells you to stop. Check what was already saved before you resume, so finished items are not moved or trashed twice.

- Keep moving, trashing and permanent deletion distinct, and report deletions the way the user asked for that job. Trash duplicates only after checking their contents, and never permanently delete without item level approval.

## Verify and report the result

- Verify the end state with counts the user can check, such as items remaining at the top level, items moved and items trashed. Say plainly what was not verified.

- Report which path finished the work and whether it needed approval cards, so the next bulk job starts on the path that already worked.

## Available connectors

- [Google Drive](/opt/hatch/connectors/google_drive/CONNECTOR.md) for finding and organizing files and for its approval rules on moves and permission changes.

- [Notion](/opt/hatch/connectors/notion/CONNECTOR.md) for organizing pages and databases in the user's Notion workspace.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Split a large reorganization into a small first batch the user can review, then run the rest on the approved pattern.

- Leave a linked index in place when moving originals would trigger many approvals and an index gives the user the same retrieval.
