# EmailOS Skill

Reusable AI agent skill for working with MailOS, the AI-powered command-line email client.

Use this skill when an agent needs to search inbox data, read or summarize messages, render local email files, convert email artifacts, save attachments, preview templates, or verify MailOS email behavior through the actual `mailos` CLI.

## Install

```bash
npx skills add email-os/skill
```

Using Codex's built-in `skill-installer` helper, this repository is a repo-root skill. Install it with an explicit root path and destination name:

```bash
python3 ~/.codex/skills/.system/skill-installer/scripts/install-skill-from-github.py \
  --repo email-os/skill \
  --path . \
  --name emailos
```

The `--name emailos` flag is required for this helper because `--path .` would otherwise derive the invalid skill name `.`.

For global installation, if supported by your agent setup:

```bash
npx skills add email-os/skill -g -y
```

## What It Adds

- MailOS-first workflows for `digest`, `search`, `read`, `convert`, `send --preview`, and `template`.
- Group management guidance for saved groups and `send --group` file-backed recipient lists.
- Forwarding guidance for known messages with `send --forward-message-id` or `send --forward-message-link`.
- Safety guidance for read-only mailbox operations and preview-only outbound checks.
- Artifact conventions for generated markdown, JSON, HTML, text, and attachments.
- Reporting guidance so agents cite the command used, message identifier, output path, and any uncertainty.
- Command recipes in `references/command-recipes.md` for common fetch, render, attachment, and template-preview tasks.

## When Agents Should Use It

Use `emailos` for tasks involving:

- Searching, filtering, reading, summarizing, or exporting account-backed email.
- Getting a checkpointed email digest with prompts such as "get email digest" or "get emial digest".
- Working with IMAP-backed messages through MailOS.
- Managing recipient groups or sending to a local `.md`, `.markdown`, or `.txt` recipient metadata file with `mailos send --group`.
- Forwarding a specific email when the user already has its raw Message-ID or macOS Mail `message://` deeplink.
- Inspecting `.eml`, `.mbox`, `.emlx`, or `.msg` files.
- Converting email content to markdown, JSON, HTML, or text.
- Saving attachments from selected messages.
- Previewing outbound MailOS sends or templates without delivering real email.

Do not use it for general prose email drafting when no MailOS command, mailbox, or email file is involved.

## Example Prompts

```text
Find recent emails from billing@vendor.com, read the most relevant invoice message, and save a markdown copy plus any attachments under /output/invoices.
```

```text
Convert ./fixtures/support-thread.eml to both markdown and JSON so I can inspect it outside MailOS.
```

```text
Preview a templated MailOS send to test@example.com with subject "Rendering check" without delivering a real email.
```

```text
Forward the email with Message-ID <abc123@example.com> to finance@example.com with a short note first, and preview it before sending.
```

```text
Forward the email with Mail deeplink message://%3cabc123%40example.com%3e to finance@example.com with a short note first, and preview it before sending.
```

```text
Send a dry-run update to the recipients in ./groups/personal.txt using mailos send --group, and confirm the parsed To, CC, BCC, name, and signature.
```

## Repository Layout

```text
.
├── SKILL.md
├── evals/
│   └── evals.json
└── references/
    └── command-recipes.md
```

## Related Project

MailOS is a command-line email client for sending, reading, searching, converting, and managing email across providers.

Install MailOS:

```bash
npm install -g mailos
```

Common MailOS commands covered by this skill:

```bash
mailos search --recent -n 20
mailos digest
mailos read --uid 12345 --json
mailos read --file email.eml
mailos convert ./emails --format markdown --output-dir /output/converted
mailos groups --update team --emails "alpha@example.com,beta@example.com"
mailos send --group ./recipients.txt --subject "Update" --body "Hello team" --plain --dry-run
mailos send --to recipient@example.com --subject "Fwd: Subject" --body "See below." --forward-message-id "<abc123@example.com>" --preview
mailos send --to recipient@example.com --subject "Fwd: Subject" --body "See below." --forward-message-link "message://%3cabc123%40example.com%3e" --preview
mailos send --to test@example.com --subject "Preview" --body "Hello" --preview
```

## Evaluation

The `evals/evals.json` file contains realistic prompts for checking that agents:

- Use MailOS commands instead of ad hoc parsers.
- Keep generated files under `/output/...`.
- Avoid live send/delete/archive side effects unless explicitly requested.
- Report command evidence and stable message identifiers.
