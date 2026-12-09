# Write records

For a one-off request to create or update a few people or companies, use `clay audiences records write`. When creating or updating a workflow that should save records to Audiences, add or reuse a **Write to Audiences** node (`upsert-audiences-record`) so each workflow run writes its own results. Follow the [workflow writeback guidance](../workflows/audiences.md#decide-whether-to-write-back).

An **alias** is an identifier Audiences associates with a record, such as a work email or an ID from your CRM. One record can have several aliases. A **lookup key** tells Audiences which incoming value to try when finding that record. A single input can update up to 100 records that share the first matching alias. For example, if two people share the same email and email is the first match, both can receive the update. To target one known record, use only its Audiences `recordId` for lookup. If all lookups miss and at least one usable alias was supplied, Audiences creates a record. An ID-only write requires an existing record.

Without `lookup`, Audiences tries these identifiers in order, skipping missing or blank values:

| Entity    | Default lookup order                                                               |
| --------- | ---------------------------------------------------------------------------------- |
| People    | `recordId` → `fields.email.value` → `fields.linkedin_url.value`                    |
| Companies | `recordId` → `clayCompanyId` → `fields.linkedin_url.value` → `fields.domain.value` |

**Set explicit matching rules whenever you can, especially for imports and retries.** An explicit `lookup` list replaces the defaults. Each entry has a `field` (a writable field ID from `fields`) and an `aliasType` (how to interpret its value). Put the value once in `fields[field].value`. Audiences checks a selected record ID first, then tries the selected aliases in order. Each record needs at least one usable lookup value.

| `aliasType`          | Applies to | Value to supply                                                                          |
| -------------------- | ---------- | ---------------------------------------------------------------------------------------- |
| `id`                 | Both       | Numeric Audiences record ID from `records get` or `records search-ids`.                  |
| `external_source_id` | Both       | Stable ID from the source system, preferably source-prefixed, such as `crm:contact:123`. |
| `linkedin_url`       | Both       | LinkedIn person profile URL for people or company page URL for companies.                |
| `email`              | People     | Email address identifying the person.                                                    |
| `phone`              | People     | Phone number identifying the person.                                                     |
| `clay_company_id`    | Companies  | Numeric Clay company ID. The workspace’s Audiences record ID uses `id`.                  |
| `domain`             | Companies  | Company domain, such as `example.com`.                                                   |

Prefer a stable external source ID as the first alias. Add a fallback only when it reliably identifies the same entity. A shared domain such as `instagram.com` can match unrelated companies.

For example, a CRM import can match a person by CRM ID first, then by work email, and fill the title only if it is empty. Run `clay audiences fields list --entity-type people` to find the workspace’s writable CRM ID field. This example assumes its ID is `crm_contact_id`.

```bash
clay audiences records write --entity-type people --input - <<'JSON'
{
  "lookup": [
    {"field": "crm_contact_id", "aliasType": "external_source_id"},
    {"field": "email", "aliasType": "email"}
  ],
  "fields": {
    "crm_contact_id": {"value": "crm:contact:123"},
    "email": {"value": "avery@example.com"},
    "title": {"value": "Director of Revenue Systems", "writeMode": "write_if_empty"}
  }
}
JSON
```

`writeMode` controls how a field changes after matching. The default `always_write` writes nonblank values, `write_if_empty` fills an empty field, and `always_write_including_blanks` can clear a field where clearing is enabled.

## Batch writes

Use `--batch` for an array of 1–100 records of the same entity type. If no records remain after filtering, skip the write and report that there was nothing to update.

Give each entry a distinct `key` within the batch. The key labels the entry; `recordId` or `lookup` determines which record to update. Invalid lookup data rejects the batch before enqueueing.

To update two existing people, use their Audiences IDs from `records search-ids` or `records get`. Replace the example IDs with the IDs you verified. An ID-only lookup prevents a missing record from being created.

```bash
clay audiences records write --entity-type people --batch - <<'JSON'
[
  {"key": "analyst", "recordId": 123, "fields": {"title": {"value": "Senior Analyst"}}},
  {"key": "director", "recordId": 456, "fields": {"title": {"value": "Director of Analytics"}}}
]
JSON
```

For a batch that can also create records, give each entry its own `lookup` and corresponding `fields`, as in the single-record example. The command also accepts a JSON file path with `--batch`.

## Delivery and rate limits

A `queued` response means Kafka acknowledged the batch. Allow time for processing, then use `clay audiences records get --entity-type people --ids 123,456` to verify the updated fields. For newly created records, find their IDs with `records search-ids` first.

After a timeout or `5xx` response, some entries may already be queued. Reusing a batch `key` can send the same write again. Allow time for processing, check the intended records, and retry only the entries that still need the change.

Write requests share the workspace’s Audiences rate limit with other callers and endpoints. Group related changes in a batch. If the CLI returns `rate_limited`, wait `details.retryAfter` seconds before retrying.
