# cancel-save-offer

People writing a cancellation reply.

One question. The email's only dollar amount is the real offer, or there is no dollar amount.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/cancel-save-offer
```

Manual:

```bash
cp -r skills/cancel-save-offer ~/.claude/skills/cancel-save-offer
```

## Command

```bash
python skills/cancel-save-offer/scripts/check.py check skills/cancel-save-offer/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
