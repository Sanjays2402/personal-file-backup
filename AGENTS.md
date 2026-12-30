# AGENTS.md

Instructions for AI coding agents, and a quick start for people.

Copies every file uploaded to one S3 bucket into a backup bucket and emails a receipt. Runs on AWS Lambda.

## Set up and check

```bash
pip install -r requirements-dev.txt
python -m pytest tests/ -q
sam validate --template template.yaml --region us-west-2   # only if you changed template.yaml
```

All tests run locally with fake AWS services. No AWS account, credentials or network are needed. Never deploy as part of a change.

## Where things are

- `src/app.py`: the Lambda that copies, verifies and notifies
- `scripts/restore.py`: gets files back from the backup
- `template.yaml`: all AWS resources and permissions
- `tests/`: the tests

## Rules for this project

- Never report a backup as successful unless it was checked.
- A failure must raise an error, so AWS tries again. Don't swallow it.
- S3 can deliver the same event more than once, so copying twice must be safe.
- Copy inside S3. Don't load whole files into memory.
- Never delete or change anything in the inbox bucket.
- If a change needs a new permission, add only that one and explain why.

## Pull requests

- Fix one issue per pull request, and keep the change small.
- Start with a test that fails, then fix the code. The test should pass afterwards.
- Run every check above and say in the pull request what you ran and what happened. If something fails, say so.
- Link the issue, for example `Fixes #1`, and explain in plain words what was wrong and why the change fixes it.
- Don't reformat code you didn't change, add dependencies without a reason, or weaken a test to make it pass.
- Never commit keys, tokens or personal data. Use made-up values in tests.

Good places to start: [issues labelled `agent-friendly`](https://github.com/Sanjays2402/personal-file-backup/issues?q=is%3Aissue+is%3Aopen+label%3Aagent-friendly). Each one says when the work counts as done.
