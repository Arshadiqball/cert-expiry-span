---
name: cert-expiry-span
description: "Checks that a certificate end date is after the start date. Use when writing a certificate note."
license: MIT
---

# Certificate window

The end date is after the start date, and both dates are in the note.

This is for People recording when a certificate starts and ends. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the spec, schema, or allow list first. The draft may use only names and numbers copied from it.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "start": "2026-06-01",
  "end": "2027-06-01",
  "note": "Certificate runs 2026-06-01 through 2027-06-01."
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the draft and the spec line it came from. Do not deploy, merge, or run it against production.

Ask: Ship it, or change it?
