# Connect a template safely

1. Choose a JSON link in the [catalog](../README.md). Download the raw file, or copy its raw URL. In a new n8n workflow use the menu to [import from a file or URL](https://docs.n8n.io/workflows/export-import/).
2. For a Sheets workflow, import its CSV into a new private Google Sheet and rename the tab exactly as shown in the catalog. The first row contains the required headers. Some examples contain headers only. Leave no blank rows in the middle. Select your own Google Sheets credential in each Sheets node. In **Document → By ID**, enter the part of the sheet URL between `/d/` and `/edit`. Check the tab name, automatic mapping and first-column match after reconnecting.
3. In n8n create a **Header Auth** credential. Set the header name to `Authorization`. In its private value field type `Bearer`, a space and your own Apify API token. Select that saved credential in the HTTP Request node. Never put secrets in a URL, a sheet, the workflow JSON or a support issue. Review the destination before attaching credentials. The only HTTP destination in these files is `api.apify.com`.
4. Check the search settings in the first Code node. For a no-charge preview, read the examples and inspect the preparation step without executing the HTTP Request. Running the full flow uses your accounts. Check prices and remaining credits first. [Apify documents the run limit](https://docs.apify.com/api/v2/actor-run-sync-get-dataset-items-post) in `maxTotalChargeUsd`. The limit is per request. A month of scheduled runs can add up. Other providers have their own limits.
5. Try the manual trigger on a test copy. Inspect the Actor dataset and compare its row keys with the sheet. For repeat use, set the workflow time zone, enable the schedule node and publish only when ready. The default time is 08:15. Leave the Gmail node disabled unless you want a private digest and have set its recipient.

## If something goes wrong

| Symptom | Check |
| --- | --- |
| No rows after grouping | The queue may be empty. Check the exact header names and verdict or status fields. |
| HTTP error or timeout | Look in Apify Runs before retrying. The run may have started. Check the dataset, price limit and credentials. |
| Unavailable or partial output | Inspect the run log and source coverage. Reducing the input is safer than an automatic retry. |
| Spreadsheet error | Reconnect both Sheets nodes, check permissions and match column, then compare row 1 with the CSV. Recover any missing output from the existing dataset first. |
| No Shazam changes | A first run establishes history. The sheet contains movements only. |

Keep your runs and spreadsheets private. Treat files, links, and results as untrusted input before sharing or exporting. Review your n8n execution retention and Apify storage settings. To pause recurring checks, disable the trigger and republish or unpublish the workflow.
