# KSSC 2027 Calendar Exporter

A free, browser-based calendar export tool for the **Kraaifontein Sport Shooting Club (KSSC) 2027 calendar**. Choose the shooting disciplines and events that interest you, preview the dates, and download a calendar file for import into your preferred calendar app.

**[Open the calendar exporter](https://Filtrate4693.github.io/)**  

## Features

- Browse all event categories and their individual events immediately when the page loads.
- Select or hide event categories using the category checkboxes.
- **Select individual events** using a checkbox beside each event, grouped by event type.
- Individual events start **unchecked**, allowing visitors to build a personal attendance calendar.
- Use **Select all visible events** or **Clear individual events** to adjust events within enabled categories.
- Preview only individually selected events, including dates, clubs and ranges.
- Search the preview by event name, category, club, province or range.
- Export **ICS**, **Google Calendar CSV**, or **Outlook CSV**, individually or together.
- Supports single-day and multi-day events.
- Mobile-friendly interface with no account, installation or backend required.
- All **80 event and calendar-notice records** are embedded in `index.html`.
- Files are generated locally in your browser; event selections are not sent to a server.

## Event categories

The categories are derived from the embedded 2027 calendar data. They include SADPA, Steel Challenge, Mini-Rifle, Cowboy Shoot, Clay Pigeon, Air Rifle HFT, Handgun, Shotgun & Rifle, Rifle, 3 GunNation, AGM and Range Notice.

Each event has one primary category. For example, **SADPA Handgun** events are selected using **SADPA**, while **PCC/Mini-Rifle** events are selected using **Mini-Rifle**.

## How to use

1. Open the published web app. All event types and their grouped event lists are visible initially.
2. In **1. Select event types**, leave the categories you want enabled and untick categories you want to hide. Selecting a category checkbox also selects all events in that category; unticking it clears them.
3. In **2. Choose individual events**, tick the specific matches you intend to attend. Each row shows the event title, date or date range, club and range. Individual events start unchecked on initial load.
4. Optionally use **Select all visible events** or **Clear individual events** to bulk-adjust the enabled categories.
5. Review **4. Selected event preview**. The search box filters the preview only, **not** the exported event selection.
6. In **3. Select calendar formats**, tick one or more formats:
   - **ICS (recommended):** Google Calendar, Apple Calendar, Samsung Calendar and Microsoft Outlook.
   - **Google CSV:** CSV formatted for Google Calendar import.
   - **Outlook CSV:** CSV formatted for Outlook import.
7. Click **Generate and download**. Only individually checked events are included.
8. Import the downloaded file into your calendar application. Your browser may ask permission if you selected multiple download formats.

### Importing into Google Calendar

On a computer, open Google Calendar, then go to **Settings → Import & export → Select file from your computer**. Choose the downloaded `.ics` or Google `.csv` file, select the destination calendar and import.

Official guide: [Google Calendar import help](https://support.google.com/calendar/answer/37118).

For Apple Calendar, Samsung Calendar or Outlook, use the calendar application's import/open-file feature for the downloaded `.ics` file. Import options can differ by application and device.

## Host on GitHub Pages

This is a static web app. **Only `index.html` is required to run the site.**

1. Create a GitHub repository, such as `kssc-calendar`.
2. Add `index.html` and this `README.md` to the repository root.
3. Commit the files to the `main` branch.
4. Open the repository's **Settings → Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**.
6. Select **`main`** and **`/(root)`**, then click **Save**.
7. After deployment, visit `https://YOUR-USERNAME.github.io/kssc-calendar/` (replace placeholders with your actual details).

Official guide: [GitHub Pages publishing-source documentation](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site).

## Project files

```text
kssc-calendar/
├── index.html    # Complete web app, styles, JavaScript and embedded event records
└── README.md     # Project documentation
```

No Node.js installation, build step, API keys or external libraries are required.

### Run locally

Download `index.html` and open it in a modern web browser. The app does not need a web server to generate calendar files.

## Updating the calendar

The event data is currently embedded in the JavaScript `EVENTS` array inside `index.html`. To change events, edit that array and commit the updated HTML file. The category checkboxes and event counts are generated from the data automatically.

Each event record contains:

- `Id`, `StartDate`, `EndDate`, `Title`, `Category`
- `Province`, `Club`, `Level`, `Range`, `Notes`, `Source`

Dates are stored as **`YYYY-MM-DD`**. The exporter converts them to the appropriate format for each download.

> Changes to the original CSV do **not** automatically update the published web app. The embedded `EVENTS` data must be updated separately.

## Important limitations

- **Selection behaviour:** Category checkboxes control which groups are enabled. Individual checkboxes determine exactly which events are exported. The search box only filters the preview, not the export.
- **All-day events:** The source calendar does not specify start and end times for most events. All exports therefore use all-day events. The AGM's printed **09h00** is retained in its title, not applied as a timed appointment.
- **Multi-day events:** ICS uses an exclusive end date internally, so the exporter adds one day to the stored final date. This is intentional and preserves the correct inclusive calendar display.
- **Date formats:** The embedded data uses ISO dates (`YYYY-MM-DD`); CSV exports use `MM/DD/YYYY`. ICS uses the iCalendar date representation.
- **One-time import:** Downloading and importing a file does not create a live subscription or automatically sync future calendar changes.
- **Duplicate imports:** Importing the same events again may create duplicates. Consider importing into a separate test calendar first.
- **Accuracy:** The data was derived from the KSSC 2027 PDF calendar and subsequently edited. Confirm important events with the club or organiser before making plans.
- **No direct calendar access:** The app generates downloadable files; it does not sign in to or modify your calendar account.

## Technology

- HTML5
- CSS3
- Vanilla JavaScript
- GitHub Pages static hosting

## Disclaimer

This is a convenience tool for exporting calendar information. Event dates, venues, descriptions and availability may change. Verify event details with the relevant organisers. The project is not presented as an official live calendar feed it runs from the publish event data as of 29/12/2026.
