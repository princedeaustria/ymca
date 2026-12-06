# Saddletowne YMCA Outreach Dashboard

An interactive, single-page dashboard summarizing volunteer shift reports for the **Volleyball (Gym 1)** and **Youth Room** outreach programs at YMCA Saddletowne, Northeast Calgary. Built for presentation to the Outreach and Youth Supervisors.

**Reporting period:** 26-Feb 2026 – 07-Dec 2026
**Sessions:** 33 Volleyball, 19 Youth Room (52 total)


## Features

- **Filters:** program, month range, day of week, incidents only, and notes search.
- **KPI cards:** sessions, total youth, average per session, girls share, peak session.
- **Auto-generated insights** that update with the filters.
- **Charts:** attendance per session, boys vs girls by month, girls % trend, weekday averages, incidents by month, and average attendance by season.
- **Sortable session log** with incident rows highlighted.
- **Responsive layout** for phone, tablet and desktop.

## Tech stack

| Tool | Use |
|------|-----|
| HTML5 + JavaScript (vanilla) | Structure, filtering, calculations |
| [Tailwind CSS](https://tailwindcss.com) (CDN) | Styling and responsive layout |
| [Chart.js 4](https://www.chartjs.org) (CDN) | Charts |

No build step or installation is needed. An internet connection is required to load the CDN libraries.

## Run locally

1. Download or clone this repository.
2. Open `index.html` in any modern browser.

## Deploy with GitHub Pages

1. Rename the dashboard file to `index.html` and push it to the `main` branch.
2. In the repository, go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then **Save**.
4. After a minute, the site is available at `https://<username>.github.io/<repository>/`.

## Data

The data is embedded in the `<script>` block as two arrays, `V` (Volleyball) and `Y` (Youth Room). Each row is:

```
[date, boys, girls, adults, incident(0/1), note]
```

To add a session, append a row to the matching array. Volleyball rows use `0` for adults. Set the incident flag to `1` if the note includes an injury, safety issue or behaviour concern.

### Calculations

- **Total youth** = boys + girls (adults excluded).
- **Girls %** = `girls / (boys + girls)`, rounded to a whole number per session. The Girls share KPI uses the filtered totals.
- **Average per session** = total youth / number of sessions in the current filter.

## Privacy and safeguarding

This repository contains notes about minors and incidents (injuries, a missing-child report, an unauthorized filming incident).

- Data is aggregated; **no names or photos** of children are included.
- Do not add names, photos, or identifying details to the data.

## Project structure

```
.
├── index.html     # Dashboard (HTML, JS, Tailwind)
├── README.md      # This file
└── data/
    └── Saddletowne_YMCA_Outreach_Report.xlsx   # Optional: source workbook
```

## Key findings (summary)

- Volleyball averaged about 23 youth per session; girls were about 30% of players. The highest turnout was 19-Oct (37 youth).
- Youth Room averaged about 28 youth per session; the busiest day was 30-Apr (55 youth and 17 adults).
- Roughly one in three sessions logged an incident or safety note, mostly minor.


## Author

Volunteer, YMCA Saddletowne Outreach Program (Volleyball and Youth Room).

## License

Internal use for YMCA Saddletowne.
