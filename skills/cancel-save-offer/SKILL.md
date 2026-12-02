---
name: cancel-save-offer
description: "One question, and a discount may appear only when the real offer already states it. Use when writing a cancellation email or a save offer."
license: MIT
---

# Cancel save offer

One question. The email's only dollar amount is the real offer, or there is no dollar amount.

This is for People writing a cancellation reply. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Give the offer you are allowed to make. Leave it empty if there is no offer.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "offer": null,
  "email": "Sorry to see you go. Do you want the export of your invoices before we close the account?"
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the email. One question.

Ask: Ship it, or change it?
