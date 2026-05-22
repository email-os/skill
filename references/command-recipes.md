# MailOS Command Recipes

Use these recipes when the task is specifically about fetching, rendering, exporting, or previewing email content. Keep `SKILL.md` focused on workflow; use this reference for exact commands and recovery paths.

## Quick Command Map

- Find candidate emails: `mailos search ...`
- Get checkpointed latest-mail digest: `mailos digest`
- Read one email by ID/message-id: `mailos read ...`
- Render local message files: `mailos read --file ...`
- Convert email files across formats: `mailos convert ...`
- Preview outbound rendering: `mailos send --preview ...`

## Binary Resolution Pattern

```bash
# Prefer a repo-local binary, then a rebuilt local install, then PATH.
./mailos --help
$HOME/.local/bin/mailos --help
mailos --help
```

Use one resolved binary path consistently within a workflow so outputs are attributable to the same MailOS version.

## Common Fetch Recipes

```bash
# Get mail since the last digest checkpoint and save a new checkpoint
mailos digest

# Preview the digest without moving the checkpoint
mailos digest --no-update

# Latest 20 emails (human-readable)
mailos search --recent -n 20

# Filtered fetch with machine-friendly output
mailos search --from "billing@vendor.com" --days 30 --json

# Read exact message from search output
mailos read --uid 12345 --json

# Read by Message-ID when UID is unknown
mailos read --message-id "<abc123@example.com>" --markdown
```

## Common Rendering Recipes

```bash
# Write one IMAP-backed message to markdown artifact
mailos read --uid 12345 --write-md /output/read/12345.md

# Render one local EML file to markdown
mailos convert ./fixtures/sample.eml --format markdown --output /output/render/sample.md

# Render folder of email files to HTML
mailos convert ./fixtures --format html --output-dir /output/render/html

# Convert local archive to pretty JSON for analysis
mailos convert ./archive --format json --pretty --output-dir /output/render/json
```

## Attachment and Export Recipes

```bash
# Save attachments for a specific message
mailos read --uid 12345 --save-attachments /output/attachments/12345

# Save markdown snapshots of search results
mailos search --subject "invoice" --save-markdown --output-dir /output/search/invoices
```

## Preview-Only Outbound Recipes

```bash
# Render a send without delivering it.
mailos send --to "test@example.com" --subject "Preview" --body "Hello" --preview

# Preview with the configured template system.
mailos send --to "test@example.com" --subject "Template preview" --body "Hello" --preview --template

# Open template preview when the task is visual inspection only.
mailos template --open-browser
```

## Reporting Checklist

- State the command run and whether it was read-only, preview-only, or side-effecting.
- Include UID, Message-ID, or file path for every referenced message.
- Include `/output/...` paths for generated artifacts.
- If multiple messages match, say how candidates were narrowed before reading one.

## Troubleshooting

- `no emails found`: widen filters, increase `--days`, or run `mailos search --resync`.
- `authentication failed`: check configured account and credentials with `mailos configure`.
- `conversion issue on .msg`: convert `.msg` to `.eml` first, then run `mailos read --file` or `mailos convert`.
- `command not found`: resolve `./mailos`, `$HOME/.local/bin/mailos`, or install/build MailOS before continuing.
- `ambiguous message`: rerun `search` with `--from`, `--subject`, `--days`, or `--json` and ask the user only if ambiguity remains.
