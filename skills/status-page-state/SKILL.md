---
name: status-page-state
description: "Status is investigating, identified, monitoring, or resolved. Resolved posts do not promise a next update. Use when writing a status page update or an incident notice."
license: MIT
---

# Status page

The status is one of the four. The update is at least eight words. A resolved update does not include a next-update time.

This is for People posting an incident to a status page. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Say the status and what customers should know.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "status": "identified",
  "update": "We identified a bad invoice total and paused sending."
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the update. Do not post it from here.

Ask: Ship it, or change it?
