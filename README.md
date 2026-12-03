# holiday-cover

People naming who covers a day off.

The cover task names an owner on the roster and a date on or after today.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/holiday-cover
```

Manual:

```bash
cp -r skills/holiday-cover ~/.claude/skills/holiday-cover
```

## Command

```bash
python skills/holiday-cover/scripts/check.py check skills/holiday-cover/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
