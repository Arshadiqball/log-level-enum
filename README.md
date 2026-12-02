# log-level-enum

People choosing a log level from the project's scale.

The level is debug, info, warn, or error.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/log-level-enum
```

Manual:

```bash
cp -r skills/log-level-enum ~/.claude/skills/log-level-enum
```

## Command

```bash
python skills/log-level-enum/scripts/check.py check skills/log-level-enum/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
