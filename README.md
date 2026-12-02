# status-page-state

People posting an incident to a status page.

The status is one of the four. The update is at least eight words. A resolved update does not include a next-update time.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/status-page-state
```

Manual:

```bash
cp -r skills/status-page-state ~/.claude/skills/status-page-state
```

## Command

```bash
python skills/status-page-state/scripts/check.py check skills/status-page-state/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
