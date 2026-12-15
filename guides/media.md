# Queue a voiceover with matching caption files

![Illustrative clip workflow](../media/voice.svg)

[Workflow](../workflows/narration-queue.json) · [Scripts CSV](../examples/narration-queue.csv) · [Kokoro TTS](https://apify.com/enisbodlli/kokoro-tts)

1. Follow [setup](setup.md) with the **Scripts** tab. Use one English clip per row and a unique ID such as `intro01`. Leave `status` blank. Keep each script within 1,000 characters.
2. Start manually. The first eligible row uses the Heart voice at normal speed. The workflow requests MP3, SRT and WebVTT in the same run. It writes the duration and file links back to the clip ID. It never uploads a video.
3. Check the recording, names and caption timing. Download all three files from your Apify run before storage expires. Use the signed-in console if the links require access. Keep the spreadsheet private.
4. A row with `review` needs inspection. Check the run and storage first. Clear the status only when you intend to synthesize the clip again. To process one clip per day, turn on the schedule after checking your budget.

## Two signals for a weekly editorial meeting

- [Shazam movements](../workflows/chart-movers.json) compares chart observations. Use a different `historyStoreName` for each feed. An initial empty sheet is expected. The example checks the top 20 US positions for new entries and gains of at least three places. Exits refer to the whole Top 200.
- [Instagram growth](../workflows/brand-growth.json) uses indexed brand data. Compare `as_of` and `days` before interpreting a percentage. A missing comparison does not mean zero growth. A repeated observation updates the same snapshot.
