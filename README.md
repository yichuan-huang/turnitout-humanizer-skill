# Turnitout Humanizer for Codex

A community-maintained Codex skill that runs the Turnitout web workflow for text, Word (.docx), and single-file LaTeX (.tex). It sends the selected input to Turnitout and returns the web app's output. [Upstream project](https://github.com/AhmadHassan-BTed/Turnitout-Humanizer) · [Upstream license](https://github.com/AhmadHassan-BTed/Turnitout-Humanizer/blob/main/LICENSE)

## Install

Ask Codex to use `$skill-installer` to install the [Turnitout Humanizer skill folder](https://github.com/yichuan-huang/turnitout-humanizer-skill/tree/main/skills/turnitout-humanizer). Use the skill on your next turn.

## Use

- `$turnitout-humanizer Process the paragraph below in Turnitout and return the text.`
- `$turnitout-humanizer Process the attached report.docx in Turnitout and return the download.`
- `$turnitout-humanizer Show me the official Turnitout links.`

The default `Style Preset` is `Academic / Technical`. Specify a different preset in your request if you want one. Automatic document processing requires a browser session with local file upload and download, such as the Codex in-app browser. [Chrome file upload setup](https://developers.openai.com/codex/app/chrome-extension#upload-files)

The skill includes the official web app, mirrors, manual, changelog, and privacy notice. [Turnitout links](skills/turnitout-humanizer/references/links.md)
