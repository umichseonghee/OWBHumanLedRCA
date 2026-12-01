# Human-Led Session 2 Individual Worksheet

A static, privacy-conscious web app adapted from the Human-Led Session 2 Group Worksheet.

## Run locally

Open `index.html` in a modern browser. No installation or server is required.

## Host on GitHub Pages

1. Create a GitHub repository.
2. Upload `index.html`, `styles.css`, and `app.js` to the repository root.
3. In **Settings > Pages**, choose **Deploy from a branch**.
4. Select the `main` branch and `/ (root)`, then save.

## Data behavior

- Responses autosave to `localStorage` in the current browser.
- No responses are transmitted by this app.
- Users can export/import a JSON response file.
- Printing can produce a paper copy or PDF summary.
- Clearing site data or using another browser/device will not carry responses over unless a JSON export is imported.

## Important privacy note

GitHub Pages is public by default. The application code may be public, but responses remain local unless a user deliberately exports and shares them. Do not place exported response JSON files in the repository. Avoid entering names, patient information, or other identifiers.
