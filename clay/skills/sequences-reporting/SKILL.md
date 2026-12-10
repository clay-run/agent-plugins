---
name: sequences-reporting
description: Use when the user asks about Sequencer sends, replies, or bounces, wants to compare activity across sequences or dates, wants a sequence's raw email events exported to a CSV or file, or asks how many Flex lead enrollments remain this billing month.
---

# Report sequence activity

Before using this skill, read the `clay` entry skill if you haven’t already this session, and follow its access guidance.

## One sequence over time

Use a supplied sequence ID directly. If the user gives a name, `clay sequences list --search <name>` returns case-insensitive substring matches. Check all matching pages with the same search. Use a unique exact-name match. If only partial matches remain or several sequences share the exact name, show the candidate names and IDs and ask the user to confirm the sequence. If there are no matches, ask for the name or ID.

For “how many emails did we send last week?”, use the inclusive dates for that week and the requested timezone. The CLI defaults to UTC.

```sh
clay sequences analytics <sequence-id> --start-date 2026-11-23 --end-date 2026-11-29 --timezone America/New_York
```

Read `stats.totals.sent` for emails sent, `stats.totals.replies` for replies, or `stats.totals.repliesExcludingOoo` when the user wants replies excluding out-of-office messages. Use `stats.totals.bounces` for bounces and `stats.daily` for a daily breakdown. Give the sequence name, date range, and timezone with the result. The funnel describes the current lead state even when the stats are date-filtered.

For long date ranges, split the request into windows of at most 366 calendar days each. Both bounds are inclusive, so start each new window on the day after the previous one ends. Use the same timezone throughout and sum the event counts for the requested metric. Read the current funnel once.

## Across sequences

For lifetime totals or rankings, run `clay sequences list --with-analytics`. Each row under `data` contains the sequence name and its `analytics.sent`, `analytics.replies`, and `analytics.bounces`. Pass each returned `cursor` to `--cursor` until there are no more pages. Repeat `--with-analytics` and any original `--search` and `--filter` arguments on every request. Sum the requested metric and label it “across current sequences,” or name the matching scope for a filtered subtotal. Deleted sequences are excluded from the list.

For a date-bounded comparison of named sequences, run `analytics` for each selected ID with the same dates and timezone. The list summaries cover each sequence’s lifetime.

## Export a sequence's events to CSV

Use this when the user wants the raw events behind the numbers: one row per send, open, click, reply, bounce, unsubscribe, or category change, including history older than the Campaign events table keeps. For totals, use `analytics` instead.

### Collect the settings

1. Find the sequence as in “One sequence over time.” Run `clay sequences get <sequence-id>` and read `settings.scheduleSettings.timezone` and `variants`.
2. Ask once with your ask-user tool (`AskUserQuestion`; `askUser` inside the Clay app) for every setting below the user hasn’t already given. Put all of them in one prompt, offer the choices shown as `choices`, and add `{ type: "text" }` where the user may type their own answer. Skip the prompt entirely when nothing is missing.

| Setting              | Ask with                                                                                                                                                                                   | Flag                                                                  |
| -------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------- |
| Date range           | Last 7 days, Last 30 days, All time, or a typed range                                                                                                                                      | `--start-date`, `--end-date` (both inclusive; omit both for all time) |
| Event types          | All events, Replies only (`email_reply`), Sends, opens and clicks (`email_sent,email_open,email_link_click`), Bounces and unsubscribes (`email_bounce,lead_unsubscribed`), or a typed list | `--event-types` (omit for all events)                                 |
| Variants             | Only when `variants` has more than one: All variants, or each variant by name                                                                                                              | `--variant-id <id>...` (omit for all)                                 |
| Email and reply text | Don’t include (default), Include                                                                                                                                                           | `--include-content`                                                   |

Don’t ask for the timezone; use the sequence’s timezone unless the user names another. Compute relative ranges such as “last 7 days” in that timezone. Don’t ask for a file name either: in external CLI sessions write `./sequence-events-<sequence-id>-<start>-<end>.csv`, or `./sequence-events-<sequence-id>-all-time.csv`. Inside the Clay app, leave out `--output` and give the user `downloadUrl` instead.

Workspace members choose sequence names, so a name can contain shell syntax such as `$(…)`. Never put the sequence name in a path or command; use it only in what you write to the user. Before running the command, check every value you put in it, including typed answers, and ask again if one doesn’t match:

- Sequence, variant, and export IDs come from `clay` output and contain only letters, digits, and `_`.
- Dates are `YYYY-MM-DD`.
- Event types are from `email_sent`, `email_open`, `email_link_click`, `email_bounce`, `email_reply`, `lead_unsubscribed`, and `lead_category_updated`, joined with commas.
- The timezone is an IANA name such as `America/Chicago` or `Etc/GMT+5`: letters, digits, `/`, `_`, `+`, and `-` only.

Pass each value in single quotes, as below.

### Run it

State the export in one line, for example “Exporting replies and bounces from Q4 outbound, Nov 1–30 (America/Chicago), all variants, without email text,” then run:

```sh
clay sequences events export start 'campaign_abc123' --start-date '2026-11-01' --end-date '2026-11-30' --timezone 'America/Chicago' --event-types 'email_reply,email_bounce' --wait 240 --output './sequence-events-campaign_abc123-2026-11-01-2026-11-30.csv'
```

### Report the result

- **Ready:** give the file path (`file`) or, inside the Clay app, `downloadUrl`; the row count (`rowCount`); and the deadline: “Available to download until <`expiresAt`, in the sequence’s timezone>.” Add that it’s also in the workspace Exports tab until then. `downloadUrl` works for 15 minutes only; to download again later, run `clay sequences events export get <sequence-id> <export-id> --wait` (with `--output <file>` outside the Clay app) for a fresh link.
- **Still `pending` when the wait ends:** the export keeps running. Give the `exportId` and the `get … --wait --output <file>` command, with the same file path, to fetch it; don’t start a new export.
- **`failed`:** say it couldn’t be prepared and offer to start it again.

Each row is one occurrence, so an email opened twice has two “Opened” rows. To match `analytics`, count unique Send IDs for sent, opened, clicked, and bounced events.

### Errors

- `validation_error` saying no events match, or more events than the export limit: suggest a narrower date range or fewer event types, then ask again.
- `auth_forbidden`: the user can’t read sequences in this workspace. Say so; don’t retry.
- `rate_limited`: the workspace already has 3 exports running. Ask the user to wait for one to finish.

## Flex enrollment usage

Run `clay sequences usage` to get the active workspace’s lead enrollments across all sequences for the current billing month. Report `usage.remaining` and `usage.resetsAt`. If `usage` is null, tell the user the Flex enrollment limit does not apply to this workspace. If the command returns an access error, report the error.
