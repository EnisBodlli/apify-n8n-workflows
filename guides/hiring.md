# Compare hiring activity and capture engineering openings

![Illustrative weekly job calculation](../media/jobs.svg)

A recruiter may want both a weekly employer comparison and a daily shortlist. The two workflows use the same [ATS Job Postings Actor](https://apify.com/enisbodlli/ats-job-postings) with different output modes. They run independently.

## Build the weekly comparison

[Workflow](../workflows/hiring-pulse.json) · [Hiring CSV](../examples/hiring-pulse.csv)

1. Follow [setup](setup.md). Start with the two example boards. Replace them in **Set search inputs** with supported public board URLs after the first test.
2. Check `status` and the board link before comparing employers. `share_pct` is recent postings divided by open jobs, rounded to one decimal place. For example, five recent postings out of 40 open positions gives 12.5%. Missing dates limit coverage. This measures postings, not hires.
3. A day and board make the snapshot key. A rerun on the same UTC day updates that row. Compare the same weekday across weeks. Check the latest dataset for missing boards.

## Keep a daily job list

[Workflow](../workflows/engineering-alerts.json) · [Jobs CSV](../examples/engineering-alerts.csv)

Set a unique `monitorName` for each feed before the first call. The starting filter looks for engineer titles from the past seven days. Expect a first batch of matching roles and later batches of unseen ones. A quiet day can yield nothing. The sheet matches on ATS, company and job ID. If a write fails after a successful call, recover the original Apify dataset before running the monitor again.

Leave Gmail disabled until you inspect the links and add your own inbox and credential. The optional digest includes up to 25 openings. It never applies to jobs. If a large employer exceeds the run limit, narrow the feed and inspect coverage before relying on it.
