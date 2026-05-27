---
name: emailos
description: Use MailOS CLI for email retrieval, inspection, rendering, conversion, digest checkpoints, group management, forwarding known messages by raw Message-ID or macOS Mail message:// deeplink, and safe outbound previews. Use this skill whenever the user asks to search inbox data, read or summarize specific messages, manage MailOS groups or file-backed recipient groups, forward a specific email they already have the Message-ID or Mail deeplink for, get an email digest, get emial digest, work with IMAP-backed email, inspect .eml/.mbox/.emlx/.msg files, convert email artifacts to markdown/json/html/text, save attachments, preview templates, or verify MailOS email behavior. Prefer this skill over ad hoc parsers whenever email content or MailOS commands are central to the task.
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
- Managing MailOS recipient groups, including saved groups and file-backed `.md`, `.markdown`, or `.txt` recipient metadata used with `send --group`.
- Forwarding a specific account-backed message when the user already has its raw Message-ID or macOS Mail `message://` deeplink.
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
6. For live sends, run from the intended project/current directory and inspect the resolved identity first:
    - `<mailos-bin> configure --values`
    - `<mailos-bin> whoami`
   MailOS can discover project `emailos.json` from the current working directory and parent directories. Do not run from `/tmp` or another neutral directory when the project sender, signature, or media from `emailos.json` should apply. Use `/tmp` only when deliberately avoiding project context for a body-only send, and then set sender/signature explicitly if needed.

## Workflow Selection

- Use `search` + `read` for fetching inbox/server messages.
- Use `digest` when the user asks for an email digest, "get email digest", or "get emial digest"; read [references/email-digest.md](references/email-digest.md).
- Use `read --file` for one local email file.
- Use `convert` for batch rendering/conversion of email files.
- Use `groups` for saved group CRUD, and `send --group <path>` when the user wants to send to recipients defined in a local `.md`, `.markdown`, or `.txt` metadata file.
- Use `send --forward-message-id "<message-id>"` when the user wants to forward or reply-forward a known message and already provides the raw Message-ID.
- Use `send --forward-message-link "message://%3c...%40...%3e"` when the user provides a macOS Mail or Raycast Mail deeplink instead of the raw Message-ID.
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

## Group Management Workflow

Use saved groups when the user wants a named recipient set managed by MailOS:

```bash
<mailos-bin> groups
<mailos-bin> groups --update "team" --emails "alpha@example.com,beta@example.com" --description "Team recipients"
<mailos-bin> groups --list-members "team"
<mailos-bin> send --group "team" --subject "Update" --body "Hello team" --dry-run
```

Use file-backed recipient groups when the user points at a local `.md`, `.markdown`, or `.txt` file. The file may use YAML-style frontmatter or plain `key: value` metadata. At least one `to`, `cc`, or `bcc` recipient is required. The message body still comes from `--body`, stdin, or `--file`.

```text
to: alpha@example.com, beta@example.com
cc: ops@example.com
bcc: archive@example.com
name: Team Updates
signature: "Regards, Andrew"
```

```bash
<mailos-bin> send --group ./recipients.txt --subject "Update" --body "Hello team" --plain --dry-run
```

Before a live group send, run the identity check from the intended send directory and dry-run the exact command. Remove `--dry-run` only when the user explicitly asks to send.

## Forward Known Message Workflow

When the user provides a specific identifier for the email they want forwarded, choose the flag by identifier type instead of searching again:

- Raw RFC Message-ID such as `<abc123@example.com>`: use `--forward-message-id`.
- macOS Mail/Raycast deeplink such as `message://%3cabc123%40example.com%3e`: use `--forward-message-link`.

The `message://` deeplink is a Mac Mail convenience reference. The portable account-backed identifier is the raw Message-ID. In Mail deeplinks, `@` is usually percent-encoded as `%40`.

```bash
<mailos-bin> send --to "recipient@example.com" --subject "Fwd: Subject" --body "Intro note" --forward-message-id "<abc123@example.com>" --preview
<mailos-bin> send --to "recipient@example.com" --subject "Fwd: Subject" --body "Intro note" --forward-message-id "<abc123@example.com>" --dry-run
<mailos-bin> send --to "recipient@example.com" --subject "Fwd: Subject" --body "Intro note" --forward-message-link "message://%3cabc123%40example.com%3e" --preview
<mailos-bin> send --to "recipient@example.com" --subject "Fwd: Subject" --body "Intro note" --forward-message-link "message://%3cabc123%40example.com%3e" --dry-run
```

Quote the Message-ID or deeplink, verify sender identity from the intended working directory, and only remove `--preview` or `--dry-run` when the user explicitly wants the live forward sent.

## Safety and Reliability Rules

- Prefer `--dry-run` when command intent may change mailbox state.
- Before any live send, verify `Project Config`, `Effective From`, `From Name`, signature, and media with `configure --values` or `whoami` from the same working directory that will run `send`.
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
