# Changelog

## 0.1.4 (2026-12-26)

- Fixed: when a request failed but Google may already be working on it, the message said to retry in a few minutes. An agent could then make the same item twice. It now says not to send the request again and where to look for the job.
- No breaking changes: tool names, parameters and output variables are unchanged.

## 0.1.3 (2026-12-19)

New options and two new tools, to match the Gemini Notebook API.

- Added: Generate Audio Overview takes the format `immersive` (a produced show with many voices, music and sounds; needs Google AI Pro or higher), with `length` in minutes: 5, 10, 20, 30 or 40.
- Added: **Generate comic** (`generate_comic`): length `default`, `short` (one page) or `long`, style `default`, `watercolor`, `kawaii` or `fantasy`, orientation `landscape` or `portrait`. It returns the PDF and the text of each page.
- Added: **Generate site** (`generate_site`): an interactive web page as one HTML file. Dify gets it as a download (`application/octet-stream`), not as a page to open.
- Added: `later` on every generation tool except data table and mind map (and not for a `cinematic` video). Google makes the item when it has room, usually within a few hours. The tool returns the `jobid` and the planned start and does not wait.
- Added: Generate quiz takes `question_types` (`fill_in_the_blank`, `multiple_choice`, `multiple_select`, `short_answer`), `images` and `language`. Generate flashcards takes `images` and `language`.
- Added: Download artifact file takes the format `html` and gives one comic page with `slide`.
- Fixed: the readable text of flashcards shows only the front and the back of each card. A side with an image, which comes as blocks, is shown with its text and `[image: ...]`. Before, such a side was left out.
- Fixed: the readable text of a quiz shows fill-in-the-blank and short-answer questions with their answers.
- No breaking changes: the plugin id, existing tool names, parameters and output variables are unchanged.

## 0.1.2 (2026-10-22)

Name and wording only. No functional changes.

- Changed: the plugin is now called "Gemini Notebook (NotebookLM) by useapi.net", leading with Gemini Notebook after Google renamed NotebookLM. NotebookLM stays in the name, in all four languages.
- Changed: the plugin descriptions say the plugin runs on your Google AI subscription (free plan included), the Audio Overview tool description and a few error messages use the new name order, and the README, PRIVACY.md and localized READMEs show the new label.
- No breaking changes: the plugin id (`useapi/notebooklm_useapi`), tool names, parameters and output variables are unchanged.

## 0.1.1 (2026-10-19)

Fixes for Dify agents, found in a Dify Cloud agent test.

- Fixed: a tool could send a workflow variable with an empty value (for example `text` = "" after an Audio Overview, which has no text). Dify's agent runtime reports that as a tool invoke error, so the agent retried and started the generation again. Empty variables, texts and links are no longer sent by any tool, an empty JSON result is wrapped, and every tool now sends its readable text first.
- Changed: generation tools (Audio and Video Overview, slides, infographic, report, interactive report, data table, quiz, flashcards, mind map, suggested item, retry, revise slide), Research, Get job status and the source tools now wait up to 120 seconds by default instead of 180 to 540, so an agent turn stays short. Workflows can still raise "Maximum wait" to 540 seconds.
- Changed: a job that is still running returns a clear message with its `jobid`, telling the agent to call Get job status (`get_job`) with `wait=true` and not to start the generation again. The `jobid`, `status`, `notebook` and `artifact` variables are set as before.
- Changed: an empty chat answer from Google is reported as an error instead of an empty result.
- No breaking changes: tool names, parameters and output variables are unchanged.

## 0.1.0 (2026-10-18)

First release.

- 56 tools covering the useapi.net Gemini Notebook API (NotebookLM): accounts and jobs, notebooks, sharing, sources (URLs, YouTube, text, Google Drive, Google Play Books, file upload), source search, cited chat, chat settings, Discover sources and Deep Research, notes, labels and collections.
- Every Studio output: Audio Overview (podcast), Video Overview, slide deck, infographic, report, interactive report, data table, quiz, flashcards and mind map, from a notebook or one-shot from URLs and text.
- Generation tools wait for the job (up to 540 seconds) and return the audio, video, PDF, PPTX or PNG as Dify files, plus readable text and workflow variables (`jobid`, `status`, `notebook`, `artifact`, `text`, `file_urls`).
- Interface in English, Simplified Chinese, Japanese and Brazilian Portuguese.
