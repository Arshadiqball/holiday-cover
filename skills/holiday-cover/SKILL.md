---
name: holiday-cover
description: "The cover task has an owner on the roster and a date on or after today. Use when writing holiday cover, a day off, or a backup owner."
license: MIT
---

# Holiday cover

The cover task names an owner on the roster and a date on or after today.

This is for People naming who covers a day off. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Name who covers and the date.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "roster": [
    "Sam",
    "Nia"
  ],
  "today": "2026-04-01",
  "items": [
    {
      "task": "Watch the invoice queue",
      "owner": "Sam",
      "due": "2026-04-03"
    }
  ]
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the cover.

Ask: Ship it, or change it?
