---
name: sequences-reporting
description: Use when the user asks about Sequencer sends, replies, or bounces, wants to compare activity across sequences or dates, or asks how many Flex lead enrollments remain this billing month.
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

## Flex enrollment usage

Run `clay sequences usage` to get the active workspace’s lead enrollments across all sequences for the current billing month. Report `usage.remaining` and `usage.resetsAt`. If `usage` is null, tell the user the Flex enrollment limit does not apply to this workspace. If the command returns an access error, report the error.
