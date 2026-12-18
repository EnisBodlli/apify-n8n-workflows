# n8n workflows for Google Sheets and Apify

**Which employers added jobs this week?** [Start with two boards](automation/README.md). Keep a daily history of openings and removals, or rank employers by the change in open roles over seven days. A missing board gets a warning instead of a zero.

[Daily watch](automation/daily-watch.json) · [Weekly report](automation/weekly-report.json) · [CRM screening](automation/crm-screen.json) · [Novos CNPJs](automation/cnpj-recent.json) · [MP3 and captions](automation/script-captions.json)

The [five new workflows and setup guide](automation/README.md) and 11 original templates below use built-in n8n nodes. Each starts inactive. Downloading the workflows is free. Running them uses your own service accounts and can consume paid credits.

## Start with five sample leads

![Example showing five rows, three unique email checks, four updates and no new checks on a rerun](media/email.svg)

[Get the workflow JSON](https://raw.githubusercontent.com/EnisBodlli/apify-n8n-workflows/main/workflows/email-review.json) · [Get the CSV](examples/email-review.csv) · [Follow the walkthrough](guides/email-review.md)

A1 and B1 share an email address. Keep both IDs, check the domain once and skip A4 because it has already been reviewed. You can inspect the grouped input in n8n before making an API call.

## Pick a workflow

Open a JSON file and use **Download raw file**. In n8n choose **Import from File**. The CSV link gives the exact tab name and headers. [Connect your accounts](guides/setup.md) before testing on a copy. All schedules and optional email delivery are disabled.

| Workflow JSON | Tab and CSV | Suggested cadence | Actor and pricing | Run limit |
| --- | --- | --- | --- | ---: |
| [Email review](workflows/email-review.json) | [Leads](examples/email-review.csv) | Daily | [email-validator](https://apify.com/enisbodlli/email-validator) | $0.06 |
| [CRM intake](workflows/crm-intake.json) | Parent workflow | On demand | [email-validator](https://apify.com/enisbodlli/email-validator) | $0.06 |
| [Hiring pulse](workflows/hiring-pulse.json) | [Hiring](examples/hiring-pulse.csv) | Weekly | [ats-job-postings](https://apify.com/enisbodlli/ats-job-postings) | $0.10 |
| [Engineering jobs](workflows/engineering-alerts.json) | [Jobs](examples/engineering-alerts.csv) | Daily | [ats-job-postings](https://apify.com/enisbodlli/ats-job-postings) | $0.10 |
| [Voiceover and captions](workflows/narration-queue.json) | [Scripts](examples/narration-queue.csv) | Daily | [kokoro-tts](https://apify.com/enisbodlli/kokoro-tts) | $0.08 |
| [Instagram brands](workflows/brand-growth.json) | [Brands](examples/brand-growth.csv) | Weekly | [instagram-follower-tracker](https://apify.com/enisbodlli/instagram-follower-tracker) | $0.01 |
| [Shazam movers](workflows/chart-movers.json) | [Movers](examples/chart-movers.csv) | Daily | [shazam-chart-tracker](https://apify.com/enisbodlli/shazam-chart-tracker) | $0.03 |
| [Crossref reading list](workflows/doi-library.json) | [Papers](examples/doi-library.csv) | Weekly | [academic-paper-monitor](https://apify.com/enisbodlli/academic-paper-monitor) | $0.07 |
| [Flipp baskets](workflows/basket-comparison.json) | [Baskets](examples/basket-comparison.csv) | Weekly | [flipp-basket-monitor](https://apify.com/enisbodlli/flipp-basket-monitor) | $0.06 |
| [Economic calendar](workflows/calendar-windows.json) | [Calendar](examples/calendar-windows.csv) | Daily | [forex-factory-calendar-api](https://apify.com/enisbodlli/forex-factory-calendar-api) | $0.09 |
| [Campinas companies](workflows/cnpj-watch.json) | [Empresas](examples/cnpj-watch.csv) | Every 28 days | [brazil-cnpj-company-search](https://apify.com/enisbodlli/brazil-cnpj-company-search) | $0.02 |

The last column shows the configured Apify request limit in USD. Actual usage varies. Repeated runs have separate limits. Review each Actor’s current pricing and your account balance before enabling a schedule.

## Walkthroughs

- [Review email queues and route CRM signups](guides/email-review.md) with separate paths for uncertain results.
- [Compare weekly hiring and collect new jobs](guides/hiring.md) with an optional private Gmail digest.
- [Create narration, subtitles and a weekly media review](guides/media.md) with Kokoro, Shazam and Instagram snapshots.
- [Interpret the research and registry sheets](guides/research.md) when data is incomplete or revised.

## What was checked

The 11 JSON files were imported into a local n8n 2.50.12 installation. Each request was checked against the corresponding Actor input schema. Transformation tests used local results or illustrative fixtures, including simulated changes in chart ranks and brand counts. The email example also ran in n8n with fixture nodes standing in for Google Sheets and the API. Live credentials, live sheet writes and Gmail delivery were outside these tests.

I maintain the [Apify Actors used here](https://apify.com/enisbodlli) and can earn revenue from paid use. For help, [open an issue](https://github.com/EnisBodlli/apify-n8n-workflows/issues) with the workflow name, n8n version and a fictional input row. Never include a token, spreadsheet ID, customer record or private run link.
