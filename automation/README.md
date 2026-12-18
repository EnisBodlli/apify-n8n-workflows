# Hiring changes in Google Sheets and four more n8n workflows

A board had 40 open roles yesterday and 43 today. Did three new roles appear? It could have added five and removed two. Use the daily workflow to see both numbers. Use the weekly report to rank companies by the change in total openings.

| What you want | Import into n8n | Sheet name and starter columns | Apify cap per run |
|---|---|---|---:|
| Daily openings and removals | [Daily watch](daily-watch.json) | [Changes](daily-watch.csv) | $0.10 for two boards |
| Weekly growth by employer | [Weekly report](weekly-report.json) | [HiringHistory](weekly-report.csv) | $0.10 for two boards |
| Check opt-in CRM signups | [CRM screen](crm-screen.json) | No sheet required | $0.06 per batch |
| Encontrar empresas abertas nos últimos 90 dias | [Novos CNPJs](cnpj-recent.json) | [Empresas](cnpj-recent.csv) | $0.02 |
| English MP3 and timed captions | [Script queue](script-captions.json) | [Scripts](script-captions.csv) | $0.08 per clip |

I maintain the Apify Actors used here and can earn from paid use. The templates are free. Running a workflow uses your own accounts and can consume credits. All schedules start disabled.

## Try two job boards before scaling

1. Download the workflow JSON and CSV. In n8n select **Import from File**. Import the CSV into a private Google spreadsheet and give the tab the exact name above. Select your document and Google Sheets credential in each Sheets node. Confirm the first column is the match key.
2. In n8n create a private Header Auth credential for Apify. Use the name `Authorization` and the Bearer scheme. Select it on every HTTP Request node in the template. Never paste credentials into code, URLs or the sheet.
3. In **Configure watchlist**, choose a unique monitor name and start with the two sample boards. Run manually. A complete first observation writes `baseline` with the open count. The change fields stay empty until the next complete observation. Follow the run ID in Apify Console if a row shows `missing` or `review`.
4. On another day, use the same monitor and board URLs. Each completed check writes a new history row. Filter for `change`. A removed posting disappeared from the board. It may have closed, moved or expired. Column `net` counts additions less removals. Jobs that vanish and return between checks are invisible.
5. To recover a failed Sheets write, copy the successful Apify run ID into `recoveryRun` with the original board list. Execute manually while the dataset still exists. The workflow reads the existing dataset and matches on run ID plus board. Clear the field after recovery. After a timeout, check Apify before starting again.

### How to read a daily hiring report

Suppose an employer adds five listings and takes down two. Here is what the same board would look like across three checks. These rows are illustrative.

| Check | state | open | new_postings | removed_postings | net |
|---|---|---:|---:|---:|---:|
| Monday | baseline | 40 | | | |
| Tuesday | change | 43 | 5 | 2 | 3 |
| Wednesday | missing | | | | |

Filter for `state = change` and `new_postings > 0` to find new openings even when total headcount demand looks flat. Keep a separate view for `review` and `missing`. If Wednesday's response is missing, check its run ID before reporting any decline. To test recovery, replay Tuesday's successful run with the same list. Look for one Tuesday row per board with the original event ID.

### Monitoring 100 companies

Replace the array in **Configure watchlist** with your own HTTPS board URLs. [100 example URLs](sample-100.json) come from an October 2026 directory and can go stale. The list is an input example. Coverage depends on each board. Use a private sheet, one schedule and a stable monitor per list. Do not overlap runs. The Actor keeps its own history, so deleting rows will not reset the baseline.

The workflow asks [ATS Jobs](https://apify.com/enisbodlli/ats-job-postings) for summaries only. It polls one run for up to roughly 20 minutes and reads at most 100 company rows. To scale to 100 boards, raise the cap deliberately to $4.10 after checking your budget. At the listed Free/Bronze rates, 100 successful new checks cost $4 and 100 successful repeat checks cost $0.20 plus run starts. A month with one baseline and 29 repeats costs $9.80 before starts if every board qualifies. A replacement board can be billed as a first check. The cap applies separately to each execution.

## Which employers added open roles this week?

Run **Weekly report** once a week with one or two boards. Keep the same time zone and day. It reads the HiringHistory sheet before writing. A complete snapshot of the same board on the UTC date exactly seven days earlier is required. For 32 roles last week and 40 now, `delta` is 8. `posted_7d` uses publication dates where available. Do not treat either number as hires. Repeating on the same UTC date updates the day's row. A missing week, ambiguous history or changed source yields no comparison. Archive old rows periodically, retaining at least the last two weeks.

For a weekly shortlist, filter to today's UTC date and `signal = growing`, then sort `delta` largest first. If a row says `no comparison`, look up last week's date and board in `snapshot`. Check that there is exactly one prior row, coverage is complete and the source URL matches. Leave the delta blank if any of those checks fail.

## How to check email domains before importing contacts

Call **CRM screen** as a sub-workflow with 1–100 pending records, each with a unique `lead_id` starting with a letter and an `email`. Use only records you have permission to process. The manual example includes two IDs for the same address. The workflow sends each distinct address to [Email Validator](https://apify.com/enisbodlli/email-validator) once per batch and returns both decisions. Join to your records by ID.

Route `accept` to your import step, `review` to a person, and `hold` away from the import. Missing results, roles and typo suggestions need review. Disposable or malformed addresses go on hold. A domain check cannot verify a mailbox or permission to send. The workflow never emails anyone or modifies your CRM.

Try the manual example first. Stop after **Group unchecked addresses** and inspect the output before spending credits. There should be four entries in `rows` and three in `request.emails`. A1 and B1 share one check. After a live run, expect one decision per ID. In the parent workflow, branch on `action` and save the decision by `lead_id` after the destination succeeds. Pass a nonempty `verdict` on completed records or exclude them from the next batch. A rerun with only completed rows should stop before the HTTP request.

## Como acompanhar novos CNPJs por cidade e CNAE

Use a aba **Empresas** e abra **Set search inputs**. Altere o estado, a cidade e os CNAEs. O exemplo busca até dez sociedades limitadas ativas em Campinas com data de abertura nos últimos 90 dias. O [Actor de consulta CNPJ](https://apify.com/enisbodlli/brazil-cnpj-company-search) usa uma base mensal. Veja a coluna `referencia` e confira `scanCapReached` no resumo da execução. A fonte não retorna os registros em ordem de abertura. O fluxo ordena apenas a amostra recebida. Uma busca vazia não comprova que nenhuma empresa abriu. A chave BR-CNPJ mantém uma linha por estabelecimento. Filtre por data para consultar o histórico.

Para testar, importe [o cabeçalho](cnpj-recent.csv) e escolha a aba **Empresas** no nó de gravação. Execute manualmente e confira se a coluna `cnpj_id` começa com `BR-`. Repita a consulta na próxima atualização da base. Se o mesmo CNPJ aparecer de novo, confira se a linha foi atualizada. Para comparar dois meses, guarde uma cópia da aba antes de cada execução. O agendamento vem desativado.

## How to turn a script queue into voiceovers and captions

[Listen to Heart](https://api.apify.com/v2/key-value-stores/Qw7KCVgXg6GFJOyG0/records/heart.mp3) and [read the matching SRT](https://api.apify.com/v2/key-value-stores/Qw7KCVgXg6GFJOyG0/records/heart.srt). Add a unique clip ID beginning with a letter and up to 1,000 English characters per row. Leave status empty. Each run processes one pending script using [Kokoro](https://apify.com/enisbodlli/kokoro-tts). A ready row contains MP3, SRT and VTT links. Inspect review rows in Apify and download files before storage expires. Some links require a signed-in account. Clear status only to request another rendering.

Import [the sample script](script-captions.csv) into **Scripts**. Run through **Choose one pending clip** to preview the text and voice before synthesis. After rendering, play the MP3 alongside the SRT and check the sentence breaks. Add a second row named `clip02` with different text. On the next run, confirm that the pending clip is `clip02` and that the files for `clip01` are unchanged. If a write fails after synthesis, recover the links from the completed run before retrying.

## Checks and limits

Tested with n8n 2.50.16 using local fixtures for remote nodes. The 100-board check used simulated company rows. Live Google access, large-board coverage and unattended scheduling depend on your configuration. Start with a private copy and verify the results before enabling a timer. The daily watch and weekly report are independent and each makes its own billable request.
