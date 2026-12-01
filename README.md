# Human-Led Session 2 | Individual worksheet

A standalone web app based on the Michigan Medicine Office of Well-Being Human-Led Session 2 group worksheet. It guides participants through a theme and problem, Fishbone analysis, Five Whys, suspected causes, process mapping, and findings. Allow approximately 45 minutes, or complete it across multiple visits.

## Open locally

1. Extract this ZIP archive to a folder on your device.
2. Open `index.html` in a modern browser such as Chrome, Edge, Firefox or Safari.
3. Choose **Begin worksheet**. Use the sidebar or the buttons below each section to navigate.

No installation, server, account, API key, internet connection, or build command is required to run the local copy. Local file storage behavior varies across browsers. Check the save status and use the JSON backup option to preserve work if storage is unavailable.

## Publish on GitHub Pages

1. Create a new GitHub repository for the worksheet. Use visibility appropriate to your organization's policy and GitHub plan. Confirm that you have permission to publish the worksheet content before sharing it publicly.
2. Upload the extracted `index.html`, `README.md`, and `.nojekyll` to the repository root (the directory containing the repository's files). Only `index.html` is needed for the app itself.
3. Commit the files to the `main` branch.
4. In the repository, open **Settings > Pages**.
5. Under **Build and deployment**, select **Deploy from a branch**, select `main` and `/(root)`, then click **Save**.
6. When GitHub Pages reports the site is live, copy its displayed URL and share it with participants.

Official instructions: https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site

The same file can be distributed directly and worked on offline. Participants do not need to create a GitHub account to access a public GitHub Pages site.

## Participant data

- Responses are stored using browser local storage, scoped to the site/origin and browser profile. Nothing in the worksheet sends responses, logs, or analytics to a server. A GitHub Pages host may still record normal site access traffic.
- Saving is best effort. Private browsing, storage restrictions, clearing site data, a different browser profile, a different URL or device may prevent recovery. Local storage is not encrypted by this app.
- Download Markdown for a readable record; use Print / save PDF for a formatted worksheet and map; save a JSON backup to restore responses in this app. Exports are initiated by the participant and are not automatically submitted to anyone.
- Do not enter confidential, patient-identifying, employee-identifying, or other sensitive information. Participants can skip prompts and choose what to share. Keep exports in an approved location.
- Clear worksheet removes the saved worksheet from the current browser; it does not remove downloaded copies.

## Editing the app

`index.html` contains all styling, content and JavaScript. No third-party libraries or external assets are loaded. Edit `THEMES`, `BONES`, `EXAMPLES`, the page functions, or CSS variables to customize the activity. Preserve the storage key and schema if you want existing participants' responses to remain compatible. The original deck's group examples are offered as prompts rather than prefilled answers.

The workflow map starts with six editable steps. Add, delete or reorder steps; choose actions or decisions; enter labeled paths or loops; attach C1, C2 and uncertainty tags; and describe friction at each step. A step with custom paths replaces the implicit next step, and the preview labels path destinations. Keep the map focused on current work rather than a future solution.

For development testing, `verify.cjs` is optional and requires Node.js, Playwright and Chromium. The app itself has no dependencies. Set `PLAYWRIGHT_MODULE` and `CHROME_PATH` if Playwright or Chrome are installed outside the normal locations.

Source: Human Led Session 2 Group Worksheet (1).pptx, based on Human-Led Session 2 Root Cause Worksheet, November 4, 2026.
