# MailOS Command Recipes

Use these recipes when the task is specifically about fetching, rendering, exporting, or previewing email content. Keep `SKILL.md` focused on workflow; use this reference for exact commands and recovery paths.

## Quick Command Map

- Find candidate emails: `mailos search ...`
- Get checkpointed latest-mail digest: `mailos digest`
- Read one email by ID/message-id: `mailos read ...`
- Manage saved groups: `mailos groups ...`
- Send to a file-backed recipient group: `mailos send --group ./recipients.txt ...`
- Forward a known email by raw Message-ID: `mailos send --forward-message-id ...`
- Forward a known macOS Mail deeplink: `mailos send --forward-message-link ...`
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

## Group Management and File-Backed Recipients

Saved groups live in MailOS group storage and are managed with `mailos groups`:

```bash
# List saved groups.
mailos groups

# Create or replace a saved group.
mailos groups \
  --update "team" \
  --emails "alpha@example.com,beta@example.com" \
  --description "Team recipients"

# Inspect membership before sending.
mailos groups --list-members "team"

# Dry-run a send to the saved group.
mailos send --group "team" --subject "Update" --body "Hello team" --dry-run
```

`mailos send --group` can also point at a local `.md`, `.markdown`, or `.txt` file with recipient metadata. This is useful for portable recipient sets outside `~/.email/groups.json`. Supported metadata keys include `to`, `cc`, `bcc`, `subject`, `name`, `from_name`, `description`, `preheader`, `signature`, `group`, `priority`, and `file`; at least one `to`, `cc`, or `bcc` recipient is required.

```text
to: alpha@example.com, beta@example.com
cc: ops@example.com
bcc: archive@example.com
name: Team Updates
signature: "Regards, Andrew"
```

```markdown
---
to:
  - alpha@example.com
  - beta@example.com
cc: ops@example.com
signature: "Regards, Andrew"
---

Optional notes about this recipient set.
```

```bash
# Dry-run a plain-text send using a file-backed recipient group.
mailos send \
  --group ./recipients.txt \
  --subject "Update" \
  --body "Hello team" \
  --plain \
  --dry-run
```

For live group sends, run `mailos configure --values` and `mailos whoami` from the same directory that will run `send`, then dry-run the exact command before removing `--dry-run`.

## Forward a Known Message by ID or Deeplink

Use this when the user already has the exact reference for the email they want to forward. This avoids re-searching ambiguous mailbox results and appends the original message chain to the outbound send.

- Raw RFC Message-ID, for example `<abc123@example.com>`: pass it to `--forward-message-id`.
- macOS Mail or Raycast Mail deeplink, for example `message://%3cabc123%40example.com%3e`: pass it to `--forward-message-link`.

The `message://` deeplink is macOS Mail-specific and should stay in the `--forward-message-link` flag. The raw Message-ID is the portable account-backed form. In deeplinks, `@` is usually encoded as `%40`.

```bash
# Preview the composed forward by raw Message-ID without delivery.
mailos send \
  --to "recipient@example.com" \
  --subject "Fwd: Original subject" \
  --body "Adding a short note before the forwarded message." \
  --forward-message-id "<abc123@example.com>" \
  --preview

# Dry-run the same forward before a live send.
mailos send \
  --to "recipient@example.com" \
  --subject "Fwd: Original subject" \
  --body "Adding a short note before the forwarded message." \
  --forward-message-id "<abc123@example.com>" \
  --dry-run

# Preview the composed forward by macOS Mail deeplink without delivery.
mailos send \
  --to "recipient@example.com" \
  --subject "Fwd: Original subject" \
  --body "Adding a short note before the forwarded message." \
  --forward-message-link "message://%3cabc123%40example.com%3e" \
  --preview

# Dry-run the same deeplink-based forward before a live send.
mailos send \
  --to "recipient@example.com" \
  --subject "Fwd: Original subject" \
  --body "Adding a short note before the forwarded message." \
  --forward-message-link "message://%3cabc123%40example.com%3e" \
  --dry-run
```

Quote the Message-ID or deeplink because it may contain shell-significant characters. For live forwarding, run the project-config check from the same working directory first, then remove `--preview` or `--dry-run` only when the user explicitly asked to send.

## Live Send Project-Config Check

Run these from the same project/current directory that will run the live send:

```bash
mailos configure --values
mailos whoami
mailos send --to "recipient@example.com" --subject "Subject" --body "Body" --dry-run
```

Confirm `Project Config`, `Effective From`, sender name, signature, and media before sending. MailOS may discover `emailos.json` from the current directory or a parent directory. Running from `/tmp` bypasses that project context; use `/tmp` only for intentionally config-neutral sends and set sender/signature explicitly if needed.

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
