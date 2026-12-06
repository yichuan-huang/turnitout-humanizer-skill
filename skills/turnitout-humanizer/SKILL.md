---
name: turnitout-humanizer
description: Use the Turnitout website when the user asks Turnitout to revise text, a Word document, or a single LaTeX file, or asks for its official links. Select the requested web preset and return Turnitout's output.
---

# Turnitout Humanizer

For link or help requests, return the relevant links from [Turnitout links](references/links.md). For processing, use the exact text or file the user has designated for Turnitout. Selecting a file in the uploader sends it to Turnitout.

## Start a processing run

1. Open the [Turnitout Humanizer web app](https://turnitout.streamlit.app/?page=remover) with the host's browser controls. If the app shows an introduction, use **Continue to Turnitout** and then open the Humanizer from the home page or sidebar. If the primary app is unavailable, use a mirror listed on the [official website](https://ahmadhassan-bted.github.io/Turnitout-Humanizer/).
2. Select **Direct Text** for pasted text or **Document / Batch ZIP** for a file. In **Style Preset**, select **Academic / Technical** unless the user specified a different preset. Verify the selection before entering or uploading the input. If the requested preset is missing, report the available options and ask the user to choose before submitting.

## Return the result

- **Text.** Fill **Original Text Area** and click **Humanize Text** once. Wait for the current run to finish, then read the value of **Humanized & Evaded Text** and return it.
- **Word or LaTeX.** Prefer the Codex in-app browser for file transfer when available. Use the browser's file chooser with the user's specified `.docx` or `.tex`. Check the displayed filename before clicking **Process & Humanize Document**. Wait for this file's result and capture the download in the original format, or the ZIP if the site provides one. Return the actual downloaded file as a separate output. For LaTeX, use the `.tex` download when the site also offers plain text.

If the browser cannot transfer the file or the site requires user verification, explain which step needs the user and hand over the browser before continuing. If the service is unavailable, give the official entry point and manual from [Turnitout links](references/links.md). When a submission's outcome is unclear, inspect the page before retrying.
