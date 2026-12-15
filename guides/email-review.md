# How to check only new Google Sheets rows with n8n

If one address appears on two orders, both order IDs still matter. This workflow sends the address once per batch and writes a decision back to each ID. A second run skips completed rows.

[Open the workflow JSON](../workflows/email-review.json) · [Sample CSV](../examples/email-review.csv) · [Email Validator on Apify](https://apify.com/enisbodlli/email-validator)

## Rehearse on five rows

1. Import the CSV into a private spreadsheet and rename its tab **Leads**. Keep the header in the first row. Use plain text for IDs.
2. [Import and connect](setup.md) the workflow. Point both Sheets nodes at the same document. In **Update by lead_id**, check that the match column is `lead_id` and mapping is automatic.
3. Run **Read Leads** and then **Group unchecked addresses** only to inspect the batch without starting the Actor. Expand `request.emails`. You should see three entries. Inspect `rows` to see the four IDs the workflow will update.
4. Check the [current price](https://apify.com/enisbodlli/email-validator) before running the complete workflow. Keep the schedule disabled for this test.

| Input | Expected on the sample fixture | Why |
| --- | --- | --- |
| A1 and B1 | pass on both rows | The sample domain passed. The case variants shared one check. |
| A2 | review | The sample used a disposable domain. |
| A3 | reject | The address is malformed. |
| A4 | review, unchanged | It already had a verdict. |

Domain results can change. The important checks are the ID mapping and the untouched A4 timestamp. Sort the sheet **between** runs, then rerun. With no new rows execution stops at grouping. Clear B1's verdict and repeat the grouping step to see one pending address.

## Run a real intake queue

- Use unique IDs such as `L001` with 1–64 letters, digits, underscores or hyphens, starting with a letter. Keep both ID and email free of surrounding spaces. A duplicate ID stops the batch before the API call.
- Each run takes up to 100 eligible rows in sheet order. Empty addresses and nonblank verdicts are skipped. Deduplication ignores case within that batch only. Avoid simultaneous edits, especially sorting while the write runs.
- Filter `verdict` for **review** or **missing**. A missing response gets a timestamp and stays on hold until you inspect the run and clear that verdict. Editing an address also requires clearing its verdict.
- **Pass** means the checks returned a favorable domain result. It cannot prove mailbox ownership, inbox delivery or consent. Nothing is emailed. Use only data you have permission to process and keep execution logs private.

## Already using a CRM?

Import [CRM intake](../workflows/crm-intake.json). Test with **Example signups**, or call it from an Execute Sub-workflow node in **Run once with all items** mode. Supply up to 100 items with unique `lead_id` and `email`, with no verdict. Split larger batches upstream.

```json
[{"lead_id":"L001","email":"demo@example.org"},{"lead_id":"L002","email":"bad-address"}]
```

Add a Switch on `action` in the caller. Send `accept` to your normal intake, `review` to a person and `hold` to a correction queue. Use `lead_id` to join back to your own records. No CRM write or message is included.
