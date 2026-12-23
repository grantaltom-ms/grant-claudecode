# Milestone Properties — AI Inbox Assistant
## System Reference Document

> Upload this file to a Claude project to give Claude full context on how this system is built, what it does, and how to extend or debug it.

_Last verified against code: 2026-07-27._

---

## What This System Does

This is a fully custom AI email assistant for Grant Carlson (grant@milestoneproperties.net) at Milestone Properties. It has three parts:

1. **Morning Digest** — **Turned off 2026-12-22 at the owner's request.** The code is still here and can be run by hand; to turn it back on, add `{ "path": "/api/digest", "schedule": "30 14,15 * * 1-5" }` to `crons` in `vercel.json`. While it ran: a Vercel Cron job at 7:30 AM Pacific, Monday to Friday, year-round (fires at 14:30 and 15:30 UTC and runs only in the 7 AM Pacific hour; at most one digest per day, `?force=1` to re-run; see "Cron Schedule" below) that reads the email that has arrived since the last digest, filters spam, drops work-order mail and threads Grant has already replied to, and posts the Action Required items to the Slack channel #inbox-digest, with a short reply under the post for mail that must always be shown (money, legal, government, insurance, and key people).

2. **Interactive Assistant** — Grant can message the bot directly in #inbox-digest at any time. The bot can read, search, summarize, and draft emails, then send them after Grant explicitly approves.

3. **Memory pipeline** — a set of Supabase-backed backfill and maintenance endpoints (`pages/api/backfill-*.js`, `memory-maintenance.js`) that ingest email into a layered memory system (entities, thread summaries, projects, commitments, open loops) so the assistant has context beyond a single conversation. See `docs/inbox-memory-architecture.md` for the full design.

Everything lives in a single Next.js project deployed on Vercel. The system is backed by Supabase (Postgres + pgvector) — it is **not** stateless; there are 15 numbered migrations under `supabase/migrations/` and 18+ tables tracking email, memory, and operational state.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Runtime | Vercel Serverless Functions (Node.js) |
| Framework | Next.js 14 (Pages Router) |
| Email source | Microsoft 365 Outlook via Microsoft Graph API |
| AI | Anthropic Claude (claude-sonnet-5-5) |
| Interface | Slack (Bot in #inbox-digest, channel ID: C0AS84GA607) |
| Scheduling | Vercel Cron (Pro plan required) |
| Background tasks | `@vercel/functions` `waitUntil` |

---

## Project Structure

```
inbox-assistant/
├── pages/
│   └── api/
│       ├── inbox-assistant.js   # Slack webhook + interactive agent
│       └── digest.js            # Morning digest cron handler
├── docs/
│   ├── system-reference.md      # This file
│   └── todoist-agent-instructions.md  # Instructions for Todoist routine agent
├── package.json
├── vercel.json                  # Function config + cron schedule
└── .env.example                 # Required environment variables
```

---

## Environment Variables

All secrets live in Vercel's environment variable settings. Never commit them to git.

See `SETUP.md` for the complete, verified environment variable table (it also covers the Supabase, OpenAI, Comply bot, and cross-project sync variables that aren't listed here). The short version:

| Variable | Purpose |
|---|---|
| `ANTHROPIC_API_KEY` | Anthropic API access |
| `SLACK_BOT_TOKEN` | Slack bot posting (xoxb-...) |
| `SLACK_SIGNING_SECRET` | Vercel webhook signature verification |
| `AZURE_TENANT_ID` | Azure AD tenant ID for Graph auth |
| `AZURE_CLIENT_ID` | Azure app registration client ID |
| `AZURE_CLIENT_SECRET` | Azure app secret value (regenerate if compromised) |
| `SUPABASE_URL` / `SUPABASE_SERVICE_ROLE_KEY` | Supabase project powering the memory pipeline |
| `CRON_SECRET` | Shared secret for authenticating cron and backfill calls |
| `VERCEL_TOKEN` | Vercel API token — used by bot to save triage rules |
| `TRIAGE_RULES` | JSON array of custom triage rules (managed by bot) |
| `MAX_SENDS_PER_DAY` | Optional. Hard cap on `send_draft` calls per rolling 24h (default 25) — see "Send safety" below |
| `TRUSTED_DOMAINS` | Optional. Comma-separated domains exempt from the first-time-recipient flag (default `milestoneproperties.net`) |
| `HANDOFF_CONTACTS` | Optional. JSON list of `{key, name, email}` the digest's "Hand off…" menu forwards to. Unset = menu hidden. See "Running to-do list" below |
| `DIGEST_HISTORY_MIN_EXCHANGES` / `DIGEST_HISTORY_WINDOW_DAYS` / `DIGEST_HISTORY_MAX_MESSAGES` | Optional. Tune the digest's correspondent-history enrichment (defaults 3 / 180 / 1000) — see "Correspondent History Enrichment" below |

Don't commit actual Azure tenant/client IDs, project IDs, or team IDs to this doc or any other file in the repo — reference them by variable name only. (This revision removes IDs that a previous version of this file had inlined directly.)

---

## Azure App Registration

**App:** registered in Azure Active Directory  
**Auth flow:** Client Credentials (no user login required — server-to-server)  
**Required Microsoft Graph Application Permissions:**
- `Mail.Read` — read inbox
- `Mail.ReadWrite` — create drafts, move/archive emails
- `Mail.Send` — send emails
- `MailboxSettings.Read` — pre-send mail tips (out-of-office, full mailbox, delivery restrictions) via `getMailTips`; without this, `getMailTips` calls fail and are silently skipped (mail tips are advisory and non-fatal by design — see "Pre-send mail tips" below)
- `Calendars.ReadWrite` — read Grant's calendar (`list_calendar_events`, `find_availability`) and create/update/cancel events (`apply_calendar_event`) — see "Calendar (`lib/calendar.js`)" below
- `MailboxFolder.ReadWrite` — create and manage the native Outlook triage folders (Needs Reply, Waiting On, Snoozed) and move messages into them — see "Native mail folders (`lib/mailbox-folders.js`)" below
- `MailboxItem.ImportExport` — required for Graph to honor `receivedDateTime`/`sentDateTime` on message create (`import_historical_email`) and for raw MIME export (`export_email_mime`) — see "Historical import/export (`lib/mail-import.js`)" below

Admin consent must be granted after adding permissions. Delegated permissions will NOT work — must be Application permissions.

---

## Slack App Configuration

**App name:** Bot Assistant  
**App ID:** A0AGXH1MG0N  
**Bot scopes required:**
- `chat:write` — post messages
- `channels:history` / `groups:history` — read channel messages
- `conversations.replies` — read thread history

**Event subscriptions:**
- `message.channels` — public channels
- `message.groups` — private channels (required — #inbox-digest is private)

**Request URL:** `https://inbox-assistant-one.vercel.app/api/inbox-assistant`

**Interactivity & Shortcuts Request URL:** `https://inbox-assistant-one.vercel.app/api/inbox-interactions` — handles calendar approval button clicks (`pages/api/inbox-interactions.js`); no additional scopes required (`chat:write` already covers `chat.update`).

**Optional env:** `SLACK_APPROVER_USER_ID` — Slack user ID allowed to click calendar approval buttons. Defaults to Grant's own ID (`U03DSPRS10R`) if unset.

---

## Cron Schedule

Defined in `vercel.json`, which is the source of truth — see that file directly rather than trusting a copy pasted here. As of this revision there is one job (the digest is turned off):

| Job | UTC schedule | Pacific time (PDT) | Pacific time (PST) |
|---|---|---|---|
| `/api/digest` | Off since 2026-12-22 (was `30 14,15 * * 1-5`) | — | — |
| `/api/memory-maintenance` | `0 19 * * *` | 12:00 PM | 11:00 AM |

The digest is currently not scheduled. When it was, it ran at both UTC candidates because one of them is 7:30 AM Pacific in summer (14:30 UTC, PDT) and the other in winter (15:30 UTC, PST); `digestGate` runs only the one that lands in the 7 AM Pacific hour. (The two hours must be 14 and 15 — 15 and 16 would be 8:30 and 9:30 AM in summer and the gate would skip both.) The Weekday One Priority post was retired; its table `daily_priority_suggestions` is left in place.

Vercel Cron runs on UTC with no daylight-saving adjustment, so each job's Pacific time shifts an hour twice a year. Cron requires a Vercel Pro plan. `vercel.json` also sets explicit `maxDuration` values per function under its `functions` block — check that file for current values, since digest and the backfill endpoints do enough sequential Claude/Graph work that they need more than Vercel's default timeout.

---

## File 1: `pages/api/inbox-assistant.js`

Handles all interactive Slack messages. When Grant sends a message in #inbox-digest, Slack POSTs to this endpoint.

### Flow

1. Verifies Slack signature (HMAC-SHA256)
2. Returns 200 immediately (Slack requires response within 3 seconds)
3. Uses `waitUntil` to keep the function alive for background processing
4. Posts "_On it..._" to the thread
5. Fetches thread history if Grant is replying in an existing thread (for context like "send it")
6. Runs the agentic loop: calls Claude with tools, executes tool calls, loops until Claude produces a final text response
7. Posts Claude's response back to the Slack thread

### Claude Tools Available to the Interactive Agent

| Tool | What it does |
|---|---|
| `list_emails` | Lists recent emails from Inbox, Sent, or Drafts. Supports unread filter. |
| `search_emails` | Searches by keyword across subject, body, sender. |
| `get_email` | Fetches full body + metadata of a specific email by ID. |
| `create_draft_reply` | Creates a reply draft **and posts it in the Slack thread with the approval prompt**. Automatically fetches and preserves CC recipients from original. Sends as HTML to maintain thread continuity. |
| `create_new_draft` | Creates a new outbound email to specified recipients **and posts it in the Slack thread with the approval prompt**. |
| `get_recent_drafts` | Retrieves most recent drafts — used to find the draft when Grant says "send it". |
| `send_draft` | Sends a saved draft. Only called after Grant explicitly approves. |
| `update_triage_rules` | Adds/removes/lists custom triage rules stored in Vercel env vars via Vercel API. |
| `list_calendar_events` | Lists events on Grant's calendar in a date range. |
| `find_availability` | Computes free time slots from Graph's `getSchedule` free/busy data. |
| `propose_calendar_event` | Stages a create/update/cancel calendar action in `calendar_event_drafts`. Never touches the calendar. |
| `get_recent_calendar_drafts` | Lists pending calendar drafts — used to find the draft when Grant says "book it". |
| `apply_calendar_event` | Applies a staged calendar draft to Graph (creates/updates/cancels the event, sending invites/notices to attendees). Only called after Grant explicitly approves. |
| `discard_calendar_event` | Marks a staged calendar draft discarded without touching the calendar. |
| `list_mail_folders` | Lists top-level Outlook folders with unread/total counts. |
| `create_mail_folder` | Creates a new Outlook mail folder. |
| `move_email_to_folder` | Moves a message into Inbox, Archive, or one of the native triage folders (created on first use). |
| `import_historical_email` | Imports a genuinely historical email with its true original date preserved. Never used for anything being sent now. |
| `export_email_mime` | Exports an email's raw MIME source (full headers), truncated to 20,000 characters. |

### Key Implementation Details

**CC preservation on replies:**
`create_draft_reply` fetches `ccRecipients` from the original email, then calls Graph's `createReply` endpoint (which sets `conversationId` and reply headers) with the reply text passed directly as the `comment` field — converted to per-line `<div>` HTML so Outlook renders it correctly. This is a single call, not a create-then-PATCH sequence; CC recipients are preserved but the original body is not fetched or re-quoted.

**The draft card (`lib/inbox-blocks.js`'s `formatDraftSummary`):**
`create_draft_reply` and `create_new_draft` post the saved draft into the Slack thread themselves — subject, To:, Cc:, body, plus any `first_time_recipients` / `mail_tip_warnings` — ending in the approval prompt `Reply *send it*, *edit it*, or *discard*.` The model is told to answer with one short sentence and neither repeat the draft nor ask the question. This is a structural fix, not cosmetics: in production the model once wrote a reply to a correspondent in prose, asked "Send it, edit it, or discard?", and never called `create_draft_reply` at all — so when Grant answered "Send it" there was no draft in Outlook to send. Keeping the prompt inside the tool's own output means it cannot appear unless a draft really was saved. The post goes through the local `slackPost` wrapper, which never throws, so a Slack failure cannot undo a draft already saved in Outlook.

**Phantom-draft guard (`runAgent`):**
A second line of defence behind that card, since a prompt rule alone cannot rule out the model fabricating the question anyway (the same lesson as the `[#N]` numbering contract below). `runAgent` records the name of every tool that completed successfully in a run — a tool that *threw* is deliberately not recorded, since a failed `create_draft_reply` means there is no draft. At `end_turn`, `isPhantomDraftApproval()` flags a reply that asks Grant to approve a send (`looksLikeEmailSendApproval`: mentions discarding *and* sending, but not "book it") when no draft-aware tool ran — `create_draft_reply`, `create_new_draft`, `get_recent_drafts`, `send_draft`, `delete_draft`, or any of the calendar draft tools, whose card wording is close enough to be worth exempting outright. On a flag, the loop injects `PHANTOM_DRAFT_CORRECTION` as a user turn and runs **exactly once** more (never a loop): the model either saves the draft properly or confirms an existing one with `get_recent_drafts`. If the second attempt is still phantom, Grant gets the model's text plus `PHANTOM_DRAFT_WARNING` — an explicit "no draft was actually saved" — rather than a silent stall he only discovers when "send it" fails.

**Send approval gate:**
There is no code-level approval gate — the system prompt explicitly prohibits sending without approval, and `send_draft` is an ordinary tool Claude can call at its own judgment. The entire safety boundary is the model correctly waiting for a phrase like "send it", "looks good", or "go ahead" before calling it. (See `docs/PLAN-tier1-2-reliability.md`, item 6, for a hardened design using Slack approval buttons — modeled on the pattern already used by the Comply-or-Vacate bot — that removes `send_draft` from the model's available tools entirely and requires a button click to actually send.)

**Send safety (`lib/send-safety.js`):**
Two independent checks, neither of which is the approval gate above — they exist underneath whatever calls Graph's send endpoint, today's `send_draft` handler:
- `checkSendRateLimit` — a hard backstop, not advisory. Before `send_draft` calls Graph, it counts rows in the `send_log` table (migration `021_send_log.sql`) for the last rolling 24h and refuses if `MAX_SENDS_PER_DAY` (default 25) is reached; `recordSend` logs every actual send afterward. This exists to bound the damage of a runaway loop or a bad approval, not to restrict who Grant can email.
- `flagNewRecipients` — advisory only, never blocks. `create_draft_reply` and `create_new_draft` check each recipient against `TRUSTED_DOMAINS` and this mailbox's saved `email_messages` history (as sender, To, or Cc); anything neither trusted nor previously seen comes back as `first_time_recipients` in the tool result and is rendered on the draft card. A strict allowlist was deliberately not used here — Grant emails new tenants/vendors as normal business, so blocking unknown recipients would break real usage.

**Pre-send mail tips (`lib/graph.js`'s `getMailTips`/`summarizeMailTips`):**
`create_draft_reply` and `create_new_draft` call Graph's `getMailTips` for the draft's recipients (out-of-office replies, full mailbox, delivery restrictions) and return any findings as `mail_tip_warnings` on the tool result, which the draft card renders alongside the draft. Advisory only — wrapped in try/catch so a failed or unsupported mail tips call (e.g. missing `MailboxSettings.Read`, or an external domain that doesn't expose mail tips) never blocks drafting.

**Calendar (`lib/calendar.js`):**
Mirrors the email draft/approval pattern, but staged in Supabase instead of in Outlook — Graph has no unsent-draft state for calendar events, and a `POST /events` call with attendees sends real invites immediately. `propose_calendar_event` writes a row to `calendar_event_drafts` (migration `023_calendar_event_drafts.sql`, action `create`/`update`/`cancel`, status `pending`) and never calls Graph; it also posts a Block Kit card (`lib/inbox-blocks.js`'s `buildCalendarApprovalBlocks`) with ✅ Book it / ✏️ Edit / 🗑️ Discard buttons. Clicking a button is handled by `pages/api/inbox-interactions.js`, which calls the same `executeTool('apply_calendar_event' | 'discard_calendar_event')` used by the typed flow — typed approval ("book it", "discard it") still works as a fallback. Only `apply_calendar_event` — gated the same way `send_draft` is, by requiring explicit approval (button or words) — calls Graph: `createEvent`/`updateEvent`/`cancelEvent` (the last via `POST /events/{id}/cancel` rather than `DELETE`, so a `cancel_comment` can be included in the notice sent to attendees). Before calling Graph, `apply_calendar_event` atomically claims the draft (`UPDATE ... WHERE status='pending'` to `applying`) so a double-click or a click racing a typed approval can only reach Graph once; draft `status` values are therefore `pending` → `applying` → `sent`/`failed`, or `discarded`. `find_availability` decodes Graph's `getSchedule` `availabilityView` digit string (`lib/calendar.js`'s `freeSlotsFromAvailability`) into free time windows.

**Native mail folders (`lib/mailbox-folders.js`):**
`move_email_to_folder` moves a message into Inbox, Archive (both Graph well-known folder names), or one of three custom triage folders (Needs Reply, Waiting On, Snoozed). `resolveTriageFolderId` resolves a folder's Graph ID via a Supabase cache (`mailbox_folders`, migration `024_mailbox_folders.sql`); on a cache miss it lists Inbox's child folders by display name (so a folder Grant already created by hand is reused, not duplicated) and only creates one if it's truly missing. `update_digest_item_status` and `update_forgotten_item_status` also file the underlying email as a best-effort side effect of a status change (`waiting`→Waiting On, `snooze`→Snoozed, `dismiss(ed)`/`done`→Archive; `open`/`drafted`/`priority` leave it where it is) — wrapped in try/catch so a failed move never fails the status update itself, and surfaced back as `filed_to` when it succeeds.

**Historical import/export (`lib/mail-import.js`):**
`import_historical_email` is for genuinely historical content only (e.g. correspondence recovered from a legacy system) — a plain `Mail.ReadWrite` message create ignores `receivedDateTime`/`sentDateTime` and Graph stamps the actual call time regardless of what's posted; `MailboxItem.ImportExport` is what makes Graph honor those fields, so the message shows its real original date instead of "today." `export_email_mime` fetches an email's raw MIME (`GET /messages/{id}/$value`) for cases where a summary isn't enough (e.g. proving exact send time) — this bypasses `lib/graph.js`'s `graph()` helper since `$value` returns raw text, not JSON, and is truncated to 20,000 characters before being returned to Claude/Slack.

**Prompt caching:**
The system prompt is sent with `cache_control: { type: 'ephemeral' }` to enable Anthropic prompt caching, reducing latency and cost on repeated calls.

**Thread history reconstruction:**
When Grant replies in a thread, the handler fetches the full thread via `conversations.replies` and reconstructs the conversation as alternating user/assistant messages. This gives Claude context like "earlier I drafted X, now Grant is saying send it."

### System Prompt Summary

Claude is instructed to:
- Write as Grant Carlson in first person
- Never send an email, or create/update/cancel a calendar event, without explicit approval
- Never write a draft out in prose and ask for approval — only `create_draft_reply`/`create_new_draft` put a draft in front of Grant, and their card shows To:, CC:, and the prompt
- Save triage rules when Grant gives priority feedback
- Use `move_email_to_folder` when Grant asks to file/organize an email, and mention `filed_to` when a status change files one automatically
- Only use `import_historical_email` for genuinely historical mail Grant is re-filing, never for anything being sent now
- Format Slack responses with bold, bullets, and code blocks for drafts

**Writing style baked into system prompt:**
- Professional, calm, direct, collaborative
- "Hi {Name}, hope you're doing well." opener
- "Thanks," / "Thanks!" / "-Grant" closing
- Short paragraphs, one ask at a time
- No corporate filler, no over-apologizing
- Full signature block only on new external emails:
  `Grant Carlson | Milestone Properties | (C) 206-553-9098 (O) 206-775-7335`

---

## File 2: `pages/api/digest.js`

Not scheduled since 2026-12-22 (it ran at 7:30 AM Pacific, Monday to Friday, via Vercel Cron). Generates and posts the morning email digest.

### Flow

1. Verifies `Authorization: Bearer {CRON_SECRET}` header
2. `digestGate` skips the off-hour cron fire and any day that already has a posted digest (`?force=1` bypasses both); returns 200 immediately, runs digest in background via `waitUntil`
3. **Works out the lookback window** (`resolveWindow`, `lib/digest-rules.js`): from the end of the last successful digest run to now — about 24h on a normal weekday, about 72h on Monday so the weekend is covered, longer after a missed day, never more than 96h; 24h if no earlier coverage time is stored. See "Lookback window" below.
4. Fetches that window of inbox mail via `fetchInboxEmails` — a fixed-window pull by default (cap scales with the window: about 100 per 24h, never below 50, at most 150), or delta sync once bootstrapped; see "Inbox fetch: delta sync" below. `toRecipients` and `ccRecipients` are fetched too.
5. Loads custom `TRIAGE_RULES` from environment
6. **Spam pre-pass:** sends email list to Claude for spam classification, archives identified spam via Graph API (only when `AUTO_ARCHIVE_SPAM=true`), removes from working set. Mail from the named priority people is never treated as spam.
7. Memory upkeep on everything that passed the spam filter (thread summaries, entity extraction) — unchanged
8. **Drops** (before anything is rendered or saved): all work-order mail, and every email on a thread Grant has already replied to — see "What never reaches the digest" below
9. Saves the remaining emails as `digest_items` (numbered 1..N — the `[#N]` contract below), and **triage pass:** sends them to Claude with full formatting instructions, including each email's `To:` and `Cc:` lines
10. `lib/digest-format.js` turns the model's reply into the posted digest: the dated title and Action Required only, plus a thread reply carrying any must-show mail (the hard floors) that isn't in Action Required
11. Saves verified Action Required items to the to-do list, runs the stale-draft cleanup and the to-do sweep (closing replied items, expiring old ones — nothing from it is posted), posts to #inbox-digest, posts the thread reply if there is must-show mail, and stores this run's coverage end time

### Lookback window

Each digest covers "since the end of the last successful digest run", not a fixed 24 hours. A successful run (`status` `posted`, `no_emails` or `no_actionable`) stores `coverage_end` in its `digest_runs.metadata` — the moment its fetch started, so mail arriving while the digest runs is picked up next time rather than skipped. The next run loads the newest `digest_runs` row that has one (no new table or migration) and looks back from there.

| Situation | Window |
|---|---|
| Normal weekday | ≈ 24h |
| Monday | ≈ 72h (covers the weekend) |
| After a missed day | longer, e.g. ≈ 48h |
| Anything longer than 4 days | capped at 96h |
| No stored coverage time at all (the first run after this change is deployed) | 24h |
| `?force=1` right after a normal run | at least 24h (so a manual re-run is not an empty digest) |

`coverage_end` is deliberately NOT stored when the Slack post failed or the triage model returned no text; the next run then starts from the most recent run that did store one, so that mail is still covered.

The fetch cap scales with the window (`fetchCapForWindow`: about 100 per 24h, never below 50, at most 150 — so 24h → 100 and anything from 48h up → 150). It counts everything in the inbox, including work-order mail that is dropped afterwards. If a window still has more mail than the cap, the newest mail up to the cap is reviewed and the older mail is not; this is **not** announced in Slack (the owner chose a clean post), but it is logged and recorded as `fetch_truncated` in the run's `digest_runs.metadata`.

### Previewing the digest (read-only)

`/api/digest?preview=1` (same `Authorization: Bearer {CRON_SECRET}` as the cron) runs the whole digest on real mail and answers with the result as plain text instead of posting it. It exists so the owner can see what a digest looks like at any time without a real run's side effects. If `force=1` is added too, preview wins.

A preview **does**: fetch the inbox (always the plain fixed-window pull, never the delta cursor), look back at least 24 hours (so there is something to show even right after a real run), run the spam question and the triage question to Claude, drop work orders and already-replied threads, apply the hard floors, and render the main post, the must-show reply, the list of buttons that would appear, and a few counts of what was left out.

A preview **does not**: post to Slack, write to the database (no `digest_runs` row, no `digest_items`, no `email_messages` or thread/entity memory, no to-do marking), move, file, archive or delete any mail (`AUTO_ARCHIVE_SPAM` is ignored), clean up old drafts, sweep the to-do list, or advance `inbox_delta_state`. So it cannot change the next real digest's lookback. Not simulated: the auto-filer's "Filed by Bot" step and the to-do sweep. The code is `runDigest({ preview: true })` and `lib/digest-preview.js`; `test/digest-preview.test.js` records every write to every outside service and asserts there are none, and that the preview's text is identical to what a real run posts.

### Spam Filtering

The spam pre-pass uses a separate lightweight Claude call that returns only a JSON array of indices (`[0, 3, 7]`). It is intentionally conservative — only marks emails as spam when they are clearly cold solicitations, mass marketing, or phishing. It never marks:
- Known contacts
- Invoices (even unknown vendors)
- Anything property/tenant/deal related
- Government or legal notices

Identified spam is archived via `POST /users/{email}/messages/{id}/move` with `destinationId: 'archive'`. Archive failures are logged and counted (not silently discarded): a failed archive produces a warning line at the end of the digest (`⚠️ N spam emails failed to archive — still in Inbox`) and is recorded in the `digest_runs` row's metadata. Successful archives and filtered-spam counts are not printed. Mail from the named priority people (see "Hard floors") is never marked spam.

### Inbox fetch: delta sync

`fetchInboxEmails` (top of `digest.js`) checks `inbox_delta_state` for this mailbox before deciding how to fetch:
- **No bootstrapped cursor (default today):** falls back to `fetchInboxViaFixedWindow` — the same `$filter=receivedDateTime ge {since}` pull this system has always used, unchanged.
- **Bootstrapped cursor present:** walks it forward via `walkDeltaPages` (`lib/graph.js`), filters out `@removed` entries and anything outside the lookback window in code (Graph's mail delta query doesn't support filtering by `receivedDateTime`), and persists the advanced cursor back to `inbox_delta_state` for next time.
- **Cursor expired (`410 Gone`):** resets `inbox_delta_state` (`is_bootstrapped: false`, `cursor_url: null`), falls back to the fixed-window pull for that run, and records the resync in both a warning line at the end of the digest and `digest_runs.metadata.delta_resynced` — not just a server log.

**Bootstrapping:** call `/api/backfill-inbox-delta` (Bearer `$CRON_SECRET`) repeatedly until it responds `bootstrap_complete: true`. Establishing the first cursor requires walking the *entire* Inbox once — Graph's mail delta query has no way to scope the initial call to a recent window — so on a mailbox with years of history this can take many calls. Each call processes up to `max_pages` (default 20, query param) and picks up where the last one left off. This is deliberately decoupled from the digest cron: `digest.js`'s fetch path doesn't change until bootstrap finishes.

### Digest Format

The main post is the dated title and the Action Required items. Nothing else.

```
🚨 AUTHENTICATION FAILURE DETECTED …     (only when the fraud check fires)

🌅 Morning Digest — [Weekday, Month Day]

🔴 Action Required
• [#N] [Sender] — [Subject] [Property tag]: summary          (uncapped, with buttons)

  *Grouped deal:*
  ↳ [#1] Sender — action needed
  ↳ [#2] Sender — action needed

⚠️ …                                                        (only a genuine failure: see below)
```

Underneath it, **only when there is must-show mail** that is not already in Action Required, one reply in the digest's thread (no buttons):

```
🔒 Always shown (money, legal, government, insurance, key people)
• [Sender] — [Subject]: summary
• [Sender] — [Subject]: summary (owner: [Name])             (when the ask is for someone else)
```

What is **not** posted: 👀 Watching, 🟡 FYI and 📌 Still open from earlier (all three were removed from the post on Nov 6, 2026, at the owner's request), the "N emails total" line, every count footnote (spam, filtered, archived, filed, drafts, to-do closures), the "too much mail" and "volume cap" warnings, and the follow-up message explaining the buttons. Mail that is discarded is simply absent. The only things that can still follow the Action Required items are real failures: a failed archive, and an expired delta cursor. Buttons stay on the Action Required items, plus the **🗂 See what I filed** button when the auto-filer moved anything.

There is **no 🔧 System Alerts bucket** and no rendered "⚪ Low Priority / Noise" section. The triage prompt tells the model to silently discard routine confirmations, newsletters, routine system reports, Adobe Acrobat comment notifications, AppFolio automated confirmations and system/automation mail (Zapier etc.), unless that mail independently qualifies as Action Required under the normal rules. If the model writes either section anyway, `finalizeDigest` drops it.

**What the model decides vs. what the code decides.** The model still sorts every email into Action Required / Watching / FYI and writes the one-line summaries (it needs those buckets to keep cc'd and someone-else's mail out of Action Required, and the auto-filer reads the lists so it never files away something the model judged worth knowing). `lib/digest-format.js`'s `finalizeDigest` owns the rules that must hold every day, because a prompt alone can't promise them: it writes the dated title itself (the model is given today's date but its title is ignored), posts only Action Required in the main post, builds the thread reply from the must-show mail, adds back any must-show email the model left out, removes `[#N]` markers from everything but Action Required, and strips any closing count line or footnote the model writes anyway. The model puts each email's own `[#N]` on every line in every bucket (that is how a line is tied back to an email).

**The addressee rule.** Each email in the prompt shows `To:` and `Cc:` lines (and `Grant is only cc'd` when he is in Cc but not To). If Grant is only cc'd, or the ask in the email is addressed to someone else, the item is NOT Action Required: the model files it under 👀 Watching with `(owner: [the person the ask is addressed to])`. That keeps it out of the main post; it appears only if it is also must-show mail, in which case the thread reply shows it with its owner (a Watching line with no owner is marked `(owner: unclear)`). The exception — it involves money, a legal matter, or a deadline within 48 hours — keeps it in Action Required. Watching items get no buttons, are **not** saved to the to-do list (no `digest_items` row is marked `action_required`, so there is no new `classification` value and no migration), and never carry over.

**The thread reply has no cap.** A must-show email is a promise, so every one is listed, in the model's order (what it called Watching, then FYI, then anything it left out). The reply is posted under the digest message itself, so it is part of the same thread as `digest_runs.slack_thread_ts`. If the digest posted but the reply could not be, the run does not count as delivered: its coverage time is not stored and the next run covers the same mail. The auto-filer counts the reply as "shown", so must-show mail is never filed away.

#### What never reaches the digest

Dropped before triage, so they are never rendered, never saved as digest items, and never added to the to-do list:

- **Work-order mail** — every kind (notifications, requests, updates, completions), from any sender or system including AppFolio, no exceptions. Detected in code (`isWorkOrderMail`): "work order" / "work-order" / "workorder" in the subject, the first lines of the body, or the sender's display name. Not overridden by the hard floors. (The fraud check below still looks at it.)
- **Threads Grant already replied to** — including a reply sent the same day the email arrived. `dropRepliedEmails` (`lib/todo.js`) runs the same Sent Items check the carry-over sweep uses (`loadSentTimes` + `repliedAfter`: any message Grant sent on the email's `conversationId` after the email arrived), once per thread. A reply sent *before* the email arrived does not count, so a newer message on an old thread is still shown. A failed check keeps the email (never drop on a guess). Read-but-unreplied mail is judged normally.

#### Hard floors

Some mail must always appear, even if the model would have discarded it. It appears in Action Required if that is where it belongs, and otherwise in the thread reply under the digest (see above). The model is told about them (each such email's line is tagged `🔒 MUST APPEAR (reason)`), and `finalizeDigest` adds back anything the model left out.

- **(a) Mail about money, legal, government, or insurance** — a keyword check in `lib/digest-rules.js` (`floorTopic`) aimed at things that ask something of Grant or put something at stake (invoices, past due, wire/banking details, loans, taxes; attorney, court, eviction, subpoena, notice to vacate; city/county/state notices, permits, any `.gov` sender; insurance, policy, premium, claim, coverage). Routine receipts such as "payment received" are deliberately not floored.
- **(b) Mail from Rhoda Altom, Conor Murphy, Caitlin Brisson, or Helmut Hummes** — matched by sender **email address**, never by display name (so Caitlin Sogn at College Club does not match Caitlin Brisson). The addresses live in `DEFAULT_PRIORITY_SENDERS` in `lib/digest-rules.js` plus the `DIGEST_PRIORITY_SENDERS` environment variable (JSON; see SETUP.md). Anyone with no address on file is logged on every run (`priority_senders_without_address` in the run's metadata too). Mail from these four is also never marked spam.

A floor guarantees the item appears (in Action Required or the thread reply); whether it is an action item still follows the addressee rule, and the work-order drop and the already-replied drop still apply.

#### Authentication forensics are not affected by the drops

The deterministic phishing banner (see "Authentication Forensics") looks at everything that passed the spam filter, including mail the work-order and already-replied drops keep out of the digest — a spoofed payment-change request is no less dangerous for being labelled a work order. Such an item appears in the banner without a `[#N]`.

**Reply buttons.** The digest message carries one `✍️ Reply #N` Block Kit button per numbered Action Required item (`lib/inbox-blocks.js`'s `extractDigestItemNumbers` + `buildDigestBlocks`; capped at 10 buttons, 5 per row). Clicking is handled by `pages/api/inbox-interactions.js` (`handleEmailInteraction`), which deliberately drafts nothing: it resolves the item and posts "✍️ Reply to #N — sender — subject / What do you want to say?" into the digest thread, and Grant's next message drives the normal typed drafting flow through `create_draft_reply` (send approval still required). Because the button rides on the top-level digest message, `payload.message.ts` is the digest thread ts that `digest_runs.slack_thread_ts` stores. A digest with no numbered items posts as plain text with no blocks.

**The `[#N]` numbering contract — and why it is verified, not assumed.** `resolve_digest_item` looks up `digest_items.item_number`, which `saveDigestItems()` writes as the 1-based position in the list of digest candidates (the emails that survive the spam filter, the work-order drop and the already-replied drop — so numbers can skip) — the same position the triage prompt renders as the leading `N.` on each email line. So `[#N]` in the digest text only resolves correctly if the model **reuses that input number** rather than renumbering its Action Required items 1, 2, 3. Nothing structurally enforces that: in production the model did renumber, so `✍️ Reply #5` opened a reply to a different email than the one displayed as `[#5]` (and the older typed path — "draft reply to #1" — was mis-resolving the same way, silently, before the buttons existed). Two things now hold the contract together: the NUMBERING section of the triage prompt in `digest.js` explicitly requires reusing the email's own number and warns that the resulting numbers are usually non-contiguous, and `verifyDigestItemNumbers()` corroborates every `[#N]` against the saved `digest_items` row (sender name, sender address, or a subject fragment appearing on that item's line) before any button is built. Verification is fail-closed and all-or-nothing — one uncorroborated item drops the buttons for the whole digest and logs `Digest item numbering failed verification`, since a systematic renumber corrupts every mapping, not just one. Sending Grant one click away from replying to the wrong correspondent is worse than shipping no buttons that day.

The same check also runs **at click time** in `handleEmailInteraction`, against `payload.message.text` — the digest exactly as it was posted. This is not redundant: a Slack message carries whatever button values it was posted with, so every digest posted before the numbering fix still points at the wrong rows and no build-time check can reach back and repair one. A click whose resolved row doesn't match the `[#N]` line the reader actually saw is refused with a message naming who it *would* have opened, rather than opening it.

### Digest Intelligence Rules

| Signal | Behavior |
|---|---|
| Sender = "Milestone Properties" (generic) | Resolve to actual source: AppFolio, Internal, etc. |
| 2+ Action Required emails about same deal/property | Group under shared header with ↳ arrows |
| Property address in subject/body | Append [Renton], [Burien], [SeaTac] tag |
| Invoice past due date | Prepend ⚠️ OVERDUE |
| Deadline within 48h | Prepend 🕐 DUE SOON |
| Grant only cc'd, or the ask is addressed to someone else | Not Action Required (kept out of the post, with the owner noted) — unless money, legal, or a deadline within 48h, then Action Required |
| Work-order mail (any kind, any sender) | Dropped in code before triage; never shown |
| Thread Grant already replied to (even same day) | Dropped in code before triage; never shown, saved, or added to the to-do list |
| Mail about money / legal / government / insurance; mail from the four named people | Always shown: in Action Required, or in the thread reply under the digest (hard floors) |
| Automation error (Zapier, etc.) and other system mail | Discarded unless it independently qualifies as Action Required |
| Successful daily reports | Silently discarded (not shown anywhere in the digest) |
| Adobe Acrobat comment notifications | Silently discarded unless a reply is explicitly required |
| Custom TRIAGE_RULES in env | Applied before other categorization, but they cannot override the hard floors or the work-order rule |
| SPF/DMARC auth failure + payment/banking/wire language | Prepends a `🚨 AUTHENTICATION FAILURE DETECTED` banner ahead of the whole digest — a deterministic code check, not the triage model's judgment (see "Authentication forensics" below) |
| Sender crosses the correspondence-history threshold (3+ prior exchanges, at least one sent) | That line's `History:` note is available to the triage model, which is instructed to write a context-aware one-liner instead of restating the subject (see "Correspondent History Enrichment" below) |

### Authentication Forensics

Every inbox pull now requests `internetMessageHeaders` and reads the `Authentication-Results` header Microsoft 365 already stamps on inbound mail (`lib/email-parse.js`'s `parseAuthResults`/`isAuthFailure` — no cryptographic verification is performed here, it just reads Microsoft's own verdict). Two things happen with it:

1. The spam pre-pass prompt is told that `spf=fail`/`dmarc=fail` combined with a payment/banking-change request is a spoofing signal even when the display name looks like a known vendor.
2. Independently of what the spam/triage model decides, `digest.js` checks every email that survives the spam filter against `isAuthFailure()` and a payment/wire-fraud keyword heuristic (`looksLikePaymentRequest`). Any match gets a `🚨 AUTHENTICATION FAILURE DETECTED` banner prepended to the digest — this is a hardcoded check, deliberately not routed through the LLM, because the cost of a missed positive (funds sent on a spoofed instruction) is asymmetric to the cost of a false positive.

`digest_runs.metadata.auth_flagged_count` records how often this fires.

### Correspondent History Enrichment

Pilot feature: makes the triage prompt's one-line summaries context-aware for frequent/high-value senders, without a second Claude call or a new digest section.

`runDigest()` loads `loadCorrespondentStatsMap` (`lib/correspondent-history.js`) **concurrently with the inbox fetch, and before today's emails are saved into `email_messages`** — this ordering is load-bearing: if the stats load happened after that save, today's own arrivals would count toward "prior" correspondence, misclassifying a true first-time sender who sends 2-3 emails in one day. The stats map covers both `Inbox` and `SentItems` mail (up to `DIGEST_HISTORY_WINDOW_DAYS` back, capped at `DIGEST_HISTORY_MAX_MESSAGES` rows) for every external contact (any address off the owner's domain).

A sender's line in the triage prompt gets a `History:` note only if it *qualifies* (`qualifiesForHistoryNote` in `digest.js`): at least one prior **outbound** message (so a purely automated one-way sender like DocuSign doesn't qualify just by sending 3+ notifications) and `DIGEST_HISTORY_MIN_EXCHANGES` (default 3) combined inbound+outbound exchanges. The triage system prompt is told to use that note to write a context-aware summary (e.g. "4th follow-up on the BECU refi") rather than restate the subject — it's never told to fabricate history for lines without a note.

`digest_runs.metadata.history_enriched_count` records how many lines got a note each run; the exact note text is also `console.log`'d per qualifying sender for easy comparison against what the model actually wrote.

New optional env vars, same style as `MAX_SENDS_PER_DAY`/`TRUSTED_DOMAINS`:

| Variable | Purpose | Default |
|---|---|---|
| `DIGEST_HISTORY_MIN_EXCHANGES` | Minimum combined inbound+outbound exchanges to qualify for a `History:` note | 3 |
| `DIGEST_HISTORY_WINDOW_DAYS` | How far back the correspondence-history query looks | 180 |
| `DIGEST_HISTORY_MAX_MESSAGES` | Row cap on the correspondence-history query | 1000 |

This shares its underlying stats logic (`lib/correspondent-history.js`) with `backfill-draft-candidates.js`'s existing (stricter) gate for draft-candidate creation — the two keep separate thresholds since they serve different purposes.

---

## Triage Rules System

Grant can update email triage rules by messaging the bot in Slack:
> "Emails from Crystal Li should always be Action Required"
> "AppFolio automated notifications should always be discarded"
> "What are my current triage rules?"

The bot uses the `update_triage_rules` tool which:
1. Reads current `TRIAGE_RULES` from `process.env`
2. Adds or removes the rule from the JSON array
3. Calls the Vercel API (`PATCH /v9/projects/{id}/env/{envId}`) to update the env var
4. Rules take effect on the next morning digest

Rules are stored as plain-English strings in a JSON array in the `TRIAGE_RULES` environment variable.

**Requires:** `VERCEL_TOKEN` env var (create at vercel.com/account/tokens)

---

## Deployment

The project is deployed to Vercel. Project and team IDs live in `.vercel/project.json` (linked via `vercel link`) — not repeated here, since this file may be more widely shared than the Vercel project settings should be.

**To deploy:**
```bash
npx vercel --prod
```
Run from the repo root, wherever it's checked out locally.

**To trigger digest manually:**
```bash
curl -X POST https://your-vercel-url.vercel.app/api/digest \
  -H "Authorization: Bearer $CRON_SECRET"
```

---

## Company Context

**Grant Carlson** — Head of Operations  
**Email:** grant@milestoneproperties.net  
**Company:** Milestone Properties — property management, Seattle/Burien/SeaTac area  
**Tools:** AppFolio (property management), Grasshopper (texting)

**Internal team:**
- Rhoda — principal
- Conor Murphy — accounting (accounting@milestoneproperties.net)
- Jamie Masterson — leasing
- Kelsey Dempsey — property manager
- Sabrina, Jeremy, Jeri — staff

**Key external contacts:**
- Josh — Alpine CPAs
- Crystal Li, Jawad Habibi — BECU (lender)
- Shannon Jensvold — Psomas (consultant)
- Merritt Hess — Windermere (agent)

**Known properties:** Burien, SeaTac, Renton, Tukwila

---

## Grant's Email Writing Style

The interactive assistant writes all emails in Grant's voice. Key principles:

- **Opening:** "Hi {Name}, hope you're doing well." — brief and human
- **Body:** 1–2 sentences context, one clear ask, optional delegation
- **Closing:** "Thanks," / "Thanks!" / "-Grant" — no long blocks on replies
- **Signature** (new external emails only): `Grant Carlson | Milestone Properties | (C) 206-553-9098 (O) 206-775-7335`

**Use:** "Could we" / "Do you mind" / "When you have a chance" / "Let me know" / "I'll let {Name} take it away"  
**Avoid:** "Per my last email" / "Kindly advise" / "At your earliest convenience" / "Please don't hesitate" / over-apologizing

Authority is implicit — frame decisions as shared, ask for confirmation, delegate rather than direct. Informality is OK with known collaborators, never with lenders or legal counsel.

---

## Todoist Integration

A separate routine agent (not part of this codebase) reads emails after the morning digest and creates Todoist tasks. Full instructions are in `docs/todoist-agent-instructions.md`.

**Key deduplication rules:**
1. Load all open `email`-labeled Todoist tasks before creating anything
2. Load completed `email`-labeled tasks from last 14 days
3. Skip creation if a matching task (by sender, subject keywords, invoice number) already exists open or was recently completed
4. Re:/Fwd: threads don't generate new tasks unless a genuinely new action is requested
5. Always report skipped count in the Slack summary

---

## Known Limitations & Future Improvements

- **Triage rules are the one thing still stored in env vars** (`TRIAGE_RULES`) rather than Supabase — everything else (email, memory, digest history, conversation state for the Comply bot) is in the database. Interactive-assistant conversation history is still reconstructed from the live Slack thread on each message rather than stored separately.
- **Fetch cap per digest** — the fixed-window pull is a single page (no pagination): about 100 emails per 24h of lookback, never fewer than 50, at most 150 (so a Monday run of ~72h gets 150). The cap counts everything in the inbox, including work orders and receipts that are dropped afterwards. When a window still has more mail than that, the newest mail up to the cap is triaged and the older mail is not. This is no longer announced in the digest (nor are the 12-thread-summary and 20-email-entity-extraction caps): look for `fetch_truncated` and `skipped_thread_summaries` / `skipped_entity_extractions` in `digest_runs.metadata`, or the server log line `Digest fetch hit its cap`. Adding real pagination is tracked in `docs/PLAN-tier1-2-reliability.md`, item 5. The cap only applies to the fixed-window fetch path; the delta path reports a cut-off when it stops at its page limit.
- **Spam filter is conservative by design** — borderline emails are not archived; when `AUTO_ARCHIVE_SPAM` isn't set to `true`, they're filtered out of the digest entirely and don't appear anywhere (not routed to a visible section).
- **Triage rule updates require `VERCEL_TOKEN`** — without this, the bot can read rules but not save new ones.
- **Thread context limited to 20 messages** — very long Slack threads may lose early context.
- **Send approval is prompt-enforced only**, not a hard gate — see the "Send approval gate" note above and `docs/PLAN-tier1-2-reliability.md` item 6 for the planned fix.

**Potential future additions:**
- Calendar awareness (flag emails referencing meetings today)
- Attachment summarization (summarize PDFs/docs mentioned in emails)
- Sentiment analysis on tenant emails (flag escalating issues)
- Weekly summary digest (Friday recap of the week's email patterns)
- Read-status tracking (mark emails as read after drafting a reply)

For a fuller, verified-against-code list of reliability gaps and a step-by-step plan to close them, see `docs/PLAN-tier1-2-reliability.md` and `docs/PLAN-tier3-structural.md`.


---

## Running to-do list (`lib/todo.js`, `lib/todo-actions.js`)

Every verified Action Required item is saved as a `digest_items` row with `classification = 'action_required'` (migration `026_digest_todo_list.sql`). Each digest shows today's items with **✍️ Reply / ✅ Done / 💤 Tomorrow / Hand off…** buttons (values carry the row id, so clicks are exact even on old digests). Items still open from earlier days used to be listed again under **📌 Still open from earlier**; that section was removed from the post on Nov 6, 2026 (the code to build it, `formatCarryOverSection`, is still in `lib/todo.js`, unused). The to-do list itself is unchanged and is still maintained every morning: `sweepCarryOver` closes items Grant has replied to and expires old ones, so the data stays correct if the section is ever brought back.

An item closes when Grant clicks Done (`done`), hands it off (`handed_off`, the email is forwarded via Graph with a short note and counted against the send limit), replies to the thread from Outlook (`replied`, checked in Sent Items each morning; a failed check never closes anything), when a newer digest lists the same thread (`carried`), or after 7 days (`expired`). Closures happen quietly: the digest does not print how many items were closed or dropped. Only Action Required items are saved here — Watching and FYI items are not. 💤 Tomorrow sets `snoozed_until` to the next Seattle date.

### Auto-drafted replies (`lib/auto-drafts.js`) — no longer written by the digest

The digest used to write a reply draft for every Action Required item each morning. It **no longer does**: the `writeAutoDrafts` call was removed from the digest run (the function is still in `lib/auto-drafts.js`, unused by the digest). Replies are drafted on request only — the **✍️ Reply** button and the thread assistant (`create_draft_reply`) still write drafts, and sending still needs Grant's explicit approval.

What remains is the clean-up for drafts that already exist. Each morning `cleanupStaleDrafts` still deletes bot drafts older than 3 days **only if** Graph's `lastModifiedDateTime` still matches what the bot saved, so drafts Grant edited are never deleted — the drafts already sitting in Outlook age out on their own, silently (no count is posted). Rows that still carry a draft keep their **📝 Review draft** / **🗑 Delete draft** buttons, and the thread's `auto_draft` tool (`get`, `revise`) still works on them; new rows show a plain **✍️ Reply**. Columns: migration `027_digest_auto_drafts.sql`.

### Auto-filing noise (`lib/auto-file.js`)

Each morning, after triage, the model proposes clear noise from the day's emails: automated confirmations, newsletters, receipts, and auto-replies. Hard rules in `keepReason()` have the final say and keep an email in the Inbox if any of these apply:
- Grant has ever written to the sender.
- The digest text mentions it.
- It failed the payment-spoofing auth check.
- It's marked high importance.
- It mentions money, a deadline, legal matters, or an emergency (invoice, past due, motion, attorney, leak, and so on).
- Its sender is in `auto_file_exceptions`.

Kept emails move into the Outlook folder **Filed by Bot**, a child of Inbox created on first use. It's `TRIAGE_FOLDERS.filed_by_bot`. The limit is 40 per day. If the exceptions list can't be read, nothing is filed.

The digest no longer prints a count of what was filed; the **🗂 See what I filed (N)** button under the digest lists them in the thread, each with **↩️ Put back**. Only emails that were digest candidates can be filed, so work-order mail and threads Grant already replied to are left where they are. Put back moves the email to the Inbox and adds its sender to `auto_file_exceptions`. Graph gives a moved message a new id, so it's stored in `filed_message_id` (migration `028_digest_auto_file.sql`).
