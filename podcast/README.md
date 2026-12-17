# Audio Overview podcast from URLs

Full walkthrough: [How to Automate Gemini Notebook (NotebookLM) with the API](https://useapi.net/docs/articles/gemini-notebook-bash?utm_source=github.com&utm_medium=referral&utm_campaign=notebooklm-api)

For every entry in `prompts.json`, the script creates a notebook, adds the URLs as sources (web pages and YouTube videos), waits until Google has processed them, generates an Audio Overview with [POST /artifacts](https://useapi.net/docs/api-gemini-notebook-v1/post-gemini-notebook-artifacts?utm_source=github.com&utm_medium=referral&utm_campaign=notebooklm-api) (`type: "audio"`, async), polls [GET /jobs](https://useapi.net/docs/api-gemini-notebook-v1/get-gemini-notebook-jobs-jobid?utm_source=github.com&utm_medium=referral&utm_campaign=notebooklm-api), and downloads the `.m4a`.

```bash
node podcast.mjs <API_TOKEN> [EMAIL] [PROMPTS_FILE]
python3 podcast.py <API_TOKEN> [EMAIL] [PROMPTS_FILE]
```

`prompts.json` entries: `title`, `urls` (1–50), and optional `format` (`deep_dive` default, `brief`, `critique`, `debate`, `immersive`), `length` (`short`, `default`, `long`), `language` (`en`, `es`, `pt_BR`, `zh_Hans`, …) and `instructions` (what to focus on). A short brief takes about 5 minutes.

## Immersive audio: a show with voices, music and sound effects

`prompts-immersive.json` makes a 5-minute show with four voices. [Listen to the result](https://useapi.net/docs/articles/notebooklm-podcast-example?utm_source=github.com&utm_medium=referral&utm_campaign=notebooklm-api#the-same-two-sources-as-an-immersive-show).

```bash
node podcast.mjs <API_TOKEN> <EMAIL> prompts-immersive.json
python3 podcast.py <API_TOKEN> <EMAIL> prompts-immersive.json
```

Describe the hosts, the music and the sounds in `instructions`. With `format: "immersive"` the `length` is in minutes: `5`, `10`, `20`, `30` or `40`. A 5-minute show takes about 15 minutes to make. Google offers immersive audio on Pro and Ultra plans now and is bringing it to free accounts over the next weeks (as of December 2026).

[POST /artifacts](https://useapi.net/docs/api-gemini-notebook-v1/post-gemini-notebook-artifacts?utm_source=github.com&utm_medium=referral&utm_campaign=notebooklm-api) also makes comics (`type: "comic"`), slide decks, quizzes and more. [See a comic](https://useapi.net/docs/articles/notebooklm-podcast-example?utm_source=github.com&utm_medium=referral&utm_campaign=notebooklm-api#the-same-two-sources-as-a-comic) from the same two sources.
