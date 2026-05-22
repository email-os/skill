# Email Digest Workflow

Use this workflow when the user asks to get an email digest, get mail since the last digest, check latest mail up to a saved point, or uses a typo such as "get emial digest".

## Command

Resolve the MailOS binary first, then run:

```bash
mailos digest
```

Use the resolved binary path consistently if it is not `mailos` on `PATH`:

```bash
$HOME/.local/bin/mailos digest
```

## Useful Flags

```bash
# Preview without moving the checkpoint.
mailos digest --no-update

# Show latest inbox mail regardless of the previous checkpoint.
mailos digest --all -n 10

# Machine-readable output.
mailos digest --json

# Use a specific checkpoint file.
mailos digest --checkpoint ~/.email/digest-checkpoint.json
```

## Behavior

`mailos digest` reads the previous checkpoint, prints inbox messages since that point, then saves a new checkpoint timestamp for the next run. Treat it as a read/checkpoint workflow: it reads mail and writes local digest state, but it does not send, delete, archive, or mark messages.

## Reporting

Report:

- the command used;
- whether the checkpoint was updated;
- the checkpoint path;
- the new checkpoint timestamp;
- the latest message UID, sender, subject, and timestamp when any messages were found.
