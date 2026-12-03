# persona-cover

People checking a persona note against the required words.

Every required term is in the note or listed as a gap.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/persona-cover
```

Manual:

```bash
cp -r skills/persona-cover ~/.claude/skills/persona-cover
```

## Command

```bash
python skills/persona-cover/scripts/check.py check skills/persona-cover/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
