---
name: terry-room
description: Open the Terry Trip Room beside the conversation, or link it when this host has no plugin UI.
---

# Open the Trip Room

Follow the **terry** skill.

Trip or view the traveler named: $ARGUMENTS

Call `terry_open_room` — with no trip it opens the authorized trip chooser.
If this host has no MCP Apps UI, say so plainly and offer the shared web Room
link from the returned `workbench_url` instead. Opening the Room is not a
decision: re-read context before advising.
