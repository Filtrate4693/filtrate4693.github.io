# KSSC Calendar Exporter

A mobile-friendly GitHub Pages web app for selecting individual KSSC shooting events and downloading calendar import files.

## Files

- `index.html`: Interface, event selection and calendar export code.
- `events.csv`: Editable event records loaded automatically whenever the website opens.
- `README.md`: These instructions.

## Publish to GitHub Pages

1. Upload `index.html`, `events.csv` and `README.md` to the same repository folder (normally the root).
2. Under **Settings > Pages**, choose **Deploy from a branch**, `main`, and `/(root)`.
3. Open the published website after deployment completes.

## Use

1. All event categories are shown initially, but **individual events start unchecked**.
2. Use category checkboxes to show/hide disciplines.
3. Tick individual matches in their category groups, or use **Select all visible events**.
4. Select ICS (recommended for Google, Apple, Samsung and Outlook), Google CSV, or Outlook CSV.
5. Click **Generate and download**. Only individually checked events in visible categories are exported.

## Update the calendar

Edit `events.csv` directly on GitHub or in a spreadsheet editor, then commit the change. No HTML rebuild is needed. Refresh the website after GitHub Pages deploys the new CSV.

Keep the header columns exactly:

```csv
Id,StartDate,EndDate,Title,Category,Province,Club,Level,Range,Notes,Source
```

- Each event must have a **unique `Id`**. Do not reuse an ID for a different event.
- Dates must use `YYYY-MM-DD` (for example `2027-06-26`).
- `EndDate` is the **last included day** of a multi-day event.
- `Category` determines the group automatically. New category names create new groups.
- Quote CSV values containing commas, double quotes or line breaks. Save the file as UTF-8 CSV.
- Fields such as `Club`, `Range` and `Notes` may be blank.

## Local testing

Because the app loads `events.csv` using browser `fetch()`, do not open `index.html` using `file://`. Serve the directory over HTTP, for example:

```sh
python -m http.server 8000
```

Then open `http://localhost:8000/` in a browser.

## Notes

- Exports are all-day events; the source calendar does not provide times for most events.
- Calendar import is a one-time action, not an automatically synchronised subscription.
- Re-importing files can create duplicate calendar entries.
- Import into a test calendar and verify important dates before relying on them.
- The web app does not require logins, APIs or a backend. The CSV is publicly accessible alongside the website.
