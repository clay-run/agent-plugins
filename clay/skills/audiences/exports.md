# Export a saved segment to CSV

Admins and members can export up to 100,000 people or companies per segment. A workspace can start one export per minute. If the segment is too large, narrow its filters. If the start is rate-limited, wait `details.retryAfter` seconds before retrying.

Look up field IDs with `clay audiences fields list --entity-type people` (or `--entity-type companies`). Pass them in the requested CSV column order.

```bash
clay audiences export start audseg_abc --fields first_name,last_name
```

Save the returned `exportId`. If the command returns `approval_required`, approval starts the export. In a managed GTM session, present the request with `presentApprovalRequestToUser` and read `result.body.exportJobId` from its successful reply. In the standalone CLI, read the same field with `clay approvals get <requestId>` after approval.

```bash
clay audiences export get <exportId>
```

While the job is `active` or returns an unfamiliar status, poll the same ID with increasing delays (for example 2, 4, 8, then 15 seconds). If you reach your time budget, return the ID and last status so the same user can resume.

On `finished`, use `downloadUrl` to download or share the CSV. The link lasts up to 15 minutes. Run `get` again for a fresh link until the file expires at `expiresAt`, 24 hours after completion. After that, offer a new export. On `failed`, report the error.
