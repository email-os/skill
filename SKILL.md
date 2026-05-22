---
name: emailos
description: Use MailOS CLI for email retrieval, inspection, rendering, conversion, digest checkpoints, and safe outbound previews. Use this skill whenever the user asks to search inbox data, read or summarize specific messages, get an email digest, get emial digest, work with IMAP-backed email, inspect .eml/.mbox/.emlx/.msg files, convert email artifacts to markdown/json/html/text, save attachments, preview templates, or verify MailOS email behavior. Prefer this skill over ad hoc parsers whenever email content or MailOS commands are central to the task.
compatibility: universal
metadata:
  author: mailos
  category: email
  tools: Read, Bash, Glob
---

# MailOS Email Ops

Use this skill to run reliable MailOS CLI workflows for email retrieval and rendering. The goal is to preserve mailbox safety, avoid invented parsers, and return evidence from the actual CLI command that handled the email task.

## Use This For

- Searching, filtering, reading, summarizing, or exporting account-backed email.
- Getting an email digest or latest-mail checkpoint with `mailos digest`.
- Rendering or converting local email files such as `.eml`, `.mbox`, `.emlx`, and `.msg`.
- Saving attachments or writing markdown, JSON, HTML, or text artifacts from messages.
- Previewing outbound email rendering, templates, or send configuration without sending live mail.

## Do Not Use This For

- General prose email drafting when no MailOS command, mailbox, or email file is involved.
- Live send/delete/archive actions unless the user explicitly requests the side effect.
- Non-email document conversion tasks where the primary artifact is PDF, DOCX, XLSX, or web content.

## Start Procedure

1. Resolve binary path in this order:
    - `./mailos` if present and executable in the repo.
    - `$HOME/.local/bin/mailos` if present and executable.
    - `mailos` from `PATH` otherwise.
2. Verify CLI availability before workflows:
    - `<mailos-bin> --help`
3. Keep fetch operations read-only unless user explicitly requests write/send/delete actions.
4. Write generated artifacts to `/output/...` instead of home or arbitrary repo folders.
5. Test email system behavior through MailOS commands directly, not Python or other external readers.

## Workflow Selection

- Use `search` + `read` for fetching inbox/server messages.
- Use `digest` when the user asks for an email digest, "get email digest", or "get emial digest"; read [references/email-digest.md](references/email-digest.md).
- Use `read --file` for one local email file.
- Use `convert` for batch rendering/conversion of email files.
- Use `send --preview` and `template` for outbound HTML rendering checks.
- Read [references/command-recipes.md](references/command-recipes.md) when the task needs exact flags, batch examples, attachments, or troubleshooting.

## Fetch Workflow (IMAP or account-backed)

1. Search first to identify candidate message IDs:
   - `<mailos-bin> search --recent -n 20`
   - Add filters (`--from`, `--subject`, `--days`, `--has-attachments`) as needed.
   - Use `--json` if downstream processing is required.
2. Read one message using stable identifiers:
   - `<mailos-bin> read <uid>`
   - `<mailos-bin> read --uid <uid>`
   - `<mailos-bin> read --message-id "<id@domain>"`
3. Export renderings when needed:
   - Markdown: `<mailos-bin> read <uid> --write-md /output/read/<uid>.md`
   - JSON: `<mailos-bin> read <uid> --json`
   - Attachments: `<mailos-bin> read <uid> --save-attachments /output/attachments`

## Render Workflow (file-backed or format transforms)

1. Render one local file:
   - `<mailos-bin> read --file email.eml`
2. Convert file/folder to explicit output formats:
   - `<mailos-bin> convert email.eml --format markdown`
   - `<mailos-bin> convert email.eml --format html`
   - `<mailos-bin> convert ./emails --format json --output-dir /output/converted`
3. For outbound HTML preview:
   - `<mailos-bin> send --to test@example.com --subject "Preview" --body "Hello" --preview --template`
   - `<mailos-bin> template --open-browser` for template-only visual checks.

## Safety and Reliability Rules

- Prefer `--dry-run` when command intent may change mailbox state.
- Use `search --resync` if results are stale or missing.
- Keep recipient examples synthetic unless user provides real addresses.
- Avoid logging sensitive message bodies unless explicitly requested.
- Quote message IDs, file paths, subjects, and addresses because email identifiers often contain shell-significant characters.
- If a command fails because an account is not configured, report the missing prerequisite instead of inventing message content.

## Response Format

When reporting results, include:

- The MailOS command that produced the result, with secrets redacted.
- The identifier used to select each message, such as UID, Message-ID, or file path.
- The artifact path for any generated markdown, JSON, HTML, text, or attachment export.
- Any uncertainty caused by missing configuration, ambiguous search results, or failed rendering.

## Additional Recipes

For compact command recipes and handoff patterns, read [references/command-recipes.md](references/command-recipes.md).
