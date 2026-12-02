# redis-stream-group-allow

People reading a consumer group that exists.

Every group is on the stream list.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/redis-stream-group-allow
```

Manual:

```bash
cp -r skills/redis-stream-group-allow ~/.claude/skills/redis-stream-group-allow
```

## Command

```bash
python skills/redis-stream-group-allow/scripts/check.py check skills/redis-stream-group-allow/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
