# Saddletowne YMCA Outreach/Youth Dashboard

An interactive, single-page dashboard summarizing volunteer shift reports for the **Volleyball (Gym 1)** and **Youth Room** outreach programs at YMCA Saddletowne, Northeast Calgary. Built for presentation to the Outreach and Youth Supervisors.

**Reporting period:** 26-Feb 2026 – 07-Dec 2026  
**Sessions:** 33 Volleyball, 19 Youth Room (52 total)

## Overview

This dashboard presents a one-year review of volunteer contributions across the Volleyball and Youth Room programs. It highlights attendance, youth participation, safety and incident notes, weekday patterns, and practical recommendations for program improvement.

The report is designed to be easy to explore on a phone, tablet, or desktop, while remaining suitable for printing or saving as a PDF for supervisor review.

## Features

- **Interactive filters:** Filter by program, month range, weekday, incidents only, and keywords in session notes.
- **Live KPI cards:** View sessions, total youth, average attendance, girls’ share, and the peak session.
- **Automatic insights:** Key findings update instantly as filters change.
- **Five interactive charts:**
  - Attendance per session
  - Boys versus girls by month
  - Girls’ participation percentage per session
  - Average youth attendance by weekday
  - Incidents and safety notes by month
- **Detailed session log:** Search notes, sort columns, and identify sessions with incident or safety notes.
- **CSV export:** Download the currently filtered session data for further analysis or reporting.
- **Print and PDF support:** Use the print button or browser print function to create a clean, shareable PDF.
- **Responsive design:** Optimized for phone, tablet, and desktop viewing.
- **Accessibility improvements:** Includes a skip link, semantic headings, labelled controls, keyboard-friendly sorting, descriptive chart labels, and reduced-motion support.
- **Robust rendering:** Search input is debounced, user-generated text is safely escaped, empty filter results are handled clearly, and charts resize responsively.

## Session log

The Session Log includes date, program, weekday, boys, girls, adults, total youth, girls’ percentage, and session notes.

The **Program** column is formatted to remain on one line, including longer labels such as **“Youth Room.”** The program badge uses `whitespace-nowrap`, while the table supports horizontal scrolling on smaller screens.

Incident or safety-related sessions are highlighted in amber for quick identification.

## Tech stack

| Tool | Use |
|------|-----|
| HTML5 + JavaScript (vanilla) | Structure, filtering, calculations, interactivity, CSV export |
| [Tailwind CSS](https://tailwindcss.com) (CDN) | Styling, responsive layout, accessibility-friendly components |
| [Chart.js 4](https://www.chartjs.org) (CDN) | Interactive and responsive charts |

No build step or installation is needed. An internet connection is required to load the CDN libraries.

## Run locally

1. Download or clone this repository.
2. Open `index.html` in any modern browser.

## Deploy with GitHub Pages

1. Ensure the dashboard file is named `index.html` and push it to the `main` branch.
2. In the repository, go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then select **Save**.
4. After deployment, the site will be available at:

```text
https://<username>.github.io/<repository>/
```

## Data

The data is embedded in the `<script>` block as two arrays:

- `V` — Volleyball sessions
- `Y` — Youth Room sessions

Each row uses this structure:

```js
[date, boys, girls, adults, incident(0/1), note]
```

To add a session, append a row to the matching array. Volleyball rows use `0` for adults. Set the incident flag to `1` if the note includes an injury, safety concern, behavioural issue, missing-child report, or filming/privacy concern.

### Calculations

- **Total youth** = boys + girls; adults are excluded from youth attendance totals.
- **Girls’ percentage per session** = `girls / (boys + girls)`, rounded to a whole number.
- **Girls’ share KPI** = total girls divided by total youth across all currently filtered sessions.
- **Average per session** = total youth divided by the number of sessions in the current filter.
- **Peak session** = the filtered session with the highest total youth attendance.

## Privacy and safeguarding

This repository contains notes about minors and incidents, including injuries, a missing-child report, and an unauthorized filming incident.

- Data is aggregated; **no names or photos** of children are included.
- Do not add names, photos, addresses, contact details, or other identifying information to the data.
- Treat all incident and safeguarding notes as confidential.
- Use the dashboard only for authorized YMCA reporting and program-improvement purposes.

## Project structure

```text
.
├── index.html     # Dashboard (HTML, JavaScript, Tailwind, Chart.js)
├── README.md      # Project documentation
└── data/
    └── Saddletowne_YMCA_Outreach_Report.xlsx   # Optional source workbook
```

## Key findings

- Volleyball averaged about 23 youth per session; girls represented about 30% of players.
- The highest Volleyball turnout was on 19 October, with 37 youth.
- Youth Room averaged about 28 youth per session.
- The busiest Youth Room session was on 30 April, with 55 youth and 17 adults.
- Approximately one in three sessions included an incident or safety note, most of which were minor.
- High-attendance Youth Room sessions may benefit from clearer capacity planning and additional volunteer support.
- Extended Volleyball sessions suggest that an additional 30–60 minutes may better accommodate participation and reduce rushed teardown.
- Mixed boys-versus-girls Volleyball formats were popular and may support stronger girls’ engagement.

## Recommendations

- Consider a Youth Room capacity limit or an additional volunteer during high-traffic periods, especially when Taekwondo is relocated.
- Consider formally extending Volleyball sessions by 30–60 minutes where attendance and activity levels justify it.
- Continue promoting mixed boys-versus-girls Volleyball formats to encourage girls’ participation.
- Maintain clear posted rules, first-aid supplies, and ice packs in both program areas.
- Reinforce photo and video policies, particularly during busy Youth Room sessions.
- Use a post-session headcount before closing the Youth Room to support child safety.

## Author

**Prince de Austria**  
Volunteer — Volleyball & Youth Room  
YMCA Saddletowne Outreach Program

## License

Internal use for YMCA Saddletowne.
