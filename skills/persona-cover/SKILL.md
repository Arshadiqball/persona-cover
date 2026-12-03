---
name: persona-cover
description: "Every required term is in the note or listed as a gap. Use when checking this note for missing terms."
license: MIT
---

# Persona cover

Every required term is in the note or listed as a gap.

This is for People checking a persona note against the required words. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the note. List a term as a gap only if it is truly absent.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "terms": [
    "clinic",
    "calls"
  ],
  "page": "The clinic loses calls after hours.",
  "gaps": []
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the note and any gaps.

Ask: Ship it, or change it?
