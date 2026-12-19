# StudySprint — Smart Study Planner

**Study smarter, not just longer.**

IAIB 2026 · Ignite Buildathon · BUILD — Education

**[Open the live application](https://hanspt28.github.io/StudySprint/)** · **[GitHub repository](https://github.com/hanspt28/StudySprint)**

## About the project

StudySprint is a free, browser-based study planner that helps students understand how they spend their study time, identify neglected subjects, build confidence and make progress toward a weekly study goal.

Students often know how much they studied but struggle to decide what to study next. StudySprint turns simple study logs into meaningful feedback and personalised, actionable recommendations. The interface works without login, a backend server or paid services.

## Features

### Six mandatory features

| Requirement | Implementation |
|---|---|
| F1 — Add an entry | Log the date, subject, optional topic, study minutes and confidence (1–5). Required fields, impossible or future dates, non-positive minutes and out-of-range confidence are rejected. |
| F2 — Saved history | View saved sessions, newest first. Records persist locally in the same browser using LocalStorage. |
| F3 — Edit and delete | Correct or remove entries. Dashboard totals, charts, goal progress, alerts and revision checkpoints recalculate immediately. |
| F4 — Filter or search | Search subjects or topics and combine filters by subject and inclusive date range. |
| F5 — Goal and dashboard | Set a weekly study-hours target. See the rolling seven-day total, subject-wise chart, weakest subject, daily activity and goal progress. |
| F6 — Smart alerts | Dynamic reminders for subjects not studied for three or more days and time remaining to reach the goal. Alerts change when logs or goals change. |

### Bonus features

- **Exam countdown:** Add, edit and remove exams; see days remaining.
- **Focus timer:** 25- and 50-minute presets, custom durations, pause/resume, reset and prefilled logging after completion.
- **Study streak:** Counts consecutive days with recorded study sessions.
- **Smart Study Coach:** An explainable, rule-based recommendation system that suggests a subject, topic and study plan using the student's own dashboard data.

### Signature feature — Revision Loop

StudySprint goes beyond recording study time. It helps students decide when to revisit individual topics and see whether their self-reported confidence has improved.

For each named topic, the next review date is determined by the latest confidence rating:

| Confidence | Next suggested review |
|---|---|
| 1–2 | After 1 day |
| 3 | After 3 days |
| 4 | After 5 days |
| 5 | After 7 days |

For example, a student logs Science — Atoms with confidence 2/5. The next review is recommended for the following day. If the student later revises the same topic and rates confidence 4/5, the next checkpoint moves five days from that revision date. The dashboard displays the change in confidence, and overdue checkpoints inform the coach.

This is an adaptive study-planning heuristic, not a scientifically validated measurement of learning or memory.

### Additional features

- Welcome-back reminder after 48 hours away, with an optional notification chime.
- Confidence trends comparing the latest seven days with the preceding seven days.
- Custom subjects.
- Fictional sample data for quick demonstrations.
- Data reset with confirmation.
- Responsive desktop and mobile layouts.

## Screenshots

### Desktop dashboard

![StudySprint desktop dashboard](desktop-dashboard.png)

### Mobile dashboard

![StudySprint mobile dashboard](mobile-dashboard.png)

## How to use StudySprint

1. Open the [live application](https://hanspt28.github.io/StudySprint/).
2. Choose **Try sample data** to explore fictional study records, or begin with a clean dashboard.
3. Set your weekly goal in Settings.
4. Select **Log session** and enter study details.
5. Use the dashboard to view progress, alerts and study distribution.
6. Consult the Smart Study Coach or choose a due topic in Revision Loop.
7. Use the Focus Timer and log the completed session.
8. Search, filter, edit or delete previous sessions in Study Log.

## How the calculations work

- **Weekly study time:** today and the six previous local calendar dates, inclusive. Older entries remain available in history.
- **Goal progress:** total weekly minutes divided by target minutes, multiplied by 100. Remaining time never becomes negative.
- **Weakest subject:** the subject with the lowest confidence ever recorded. Ties are resolved alphabetically. This reflects self-reported confidence, not actual academic ability.
- **Subject inactivity:** the difference between today's date and the date of the most recent recorded session. Unstudied subjects receive a separate suggestion instead of an invented inactivity duration.
- **Study streak:** consecutive logged days; today's pending session does not immediately break yesterday's streak.
- **Confidence trends:** average confidence this week versus the preceding seven days; missing data is not fabricated.

### Smart Study Coach

The recommendation engine calculates a priority score using:

- Latest subject confidence: `(5 - confidence) × 2`
- Inactivity: days since the latest session, capped at 7
- Exam urgency: `max(0, 8 - days until next exam)`, or zero when no upcoming exam exists
- Revision Loop: additional priority for a due topic, weighted by its confidence

Higher priority means the subject is recommended sooner. Ties favour less weekly study time, then alphabetical order. The suggested plan divides available time into recall, revision and practice. The recommendation explains its reasons and can be transferred to the focus timer. For subjects that have never been logged, neutral default values are used only for ranking.

The coach is a deterministic rule-based system, not an external generative AI or machine-learning model.

## Technology and architecture

The application is intentionally lightweight and self-contained.

| Technology | Purpose |
|---|---|
| HTML5 | Structure, forms and navigation |
| CSS3 | Responsive design, progress bars and charts |
| Vanilla JavaScript | Validation, calculations, alerts, timer, coach and other interactions |
| Browser LocalStorage | Persistent study logs, goals, exams, custom subjects and preferences |
| Web Audio API | Optional, locally generated reminder chime |
| GitHub Pages | Free static web hosting |

All application code is contained in `index.html`. There is no backend, database, account system, external runtime library or API key.

```text
StudySprint/
├── index.html
├── README.md
├── desktop-dashboard.png
└── mobile-dashboard.png
```

Application flow:

```text
Study session form → Validate input → Save locally
                                      ↓
               Dashboard, history, alerts and coach update
```

## Run locally

1. Download or clone this repository.
2. Open `index.html` in a browser, or use a local static server from VS Code.
3. Select **Try sample data**.

No dependency installation or build step is required. A local HTTP server or the hosted URL is recommended for consistent browser storage behaviour.

## Testing

During development, 11 automated tests of the embedded application logic passed, covering date validation, rolling weekly totals, weakest subject, goal progress, inactivity reminders, streaks, coach recommendations, return-alert timing and Revision Loop. Earlier storage mock tests also passed.

The hosted application has been opened on a phone. Complete functional and persistence checks should also be performed on a laptop, a small phone screen and an incognito/private browser window.

Suggested checks:

- Add a valid session and refresh the page.
- Reject zero, negative, fractional or invalid study minutes and invalid dates.
- Edit or delete a session and verify totals and charts update.
- Filter records by subject and date, and search by topic.
- Add a recent session to a neglected subject and confirm the alert changes.
- Modify the weekly goal and verify progress and remaining hours.
- Use the focus timer, exam countdown, custom subjects and Revision Loop.
- Check the return reminder preview and optional chime in Settings.
- Open the public link in incognito mode without signing in.

## AI tools and other tool disclosures

| Tool | How it was used |
|---|---|
| OpenAI ChatGPT | AI-assisted product planning, UI design, HTML/CSS/JavaScript generation and refinement, automated test creation, and README preparation. |
| VS Code | Intended local development and code editing environment. |
| Node.js | Automated JavaScript logic and simulated storage tests during development. |
| Playwright | Browser test script prepared during development; full automated browser execution was unavailable in the authoring environment. |
| Python | Development-time packaging and preparation of the single HTML file. Not a runtime dependency. |
| GitHub and GitHub Pages | Public source repository and live website deployment. |
| Web browser | Running and reviewing the application on desktop and mobile devices. |

No app builders, external runtime libraries, paid AI APIs, API keys or credentials are included. AI assistance is disclosed in accordance with competition rules. Any further tools actually used before submission should also be added to this list.

## Privacy and limitations

- Study records stay on the user's browser and device. There is no cloud synchronisation or server-side data collection.
- Clearing browser storage or switching devices can remove access to existing records.
- An active focus timer resets if the page is refreshed.
- Return alerts appear when the user returns to the site; no notifications are sent while the site is closed. Browsers may require a tap before the optional sound can play.
- Confidence is self-reported and the coach uses explainable rules; recommendations are not guaranteed measures of learning.
- Sample data is fictional and the application does not require personal details.

## Future improvements

- Optional export and backup of study records.
- More flexible revision intervals and study-plan personalisation.
- Better long-term progress visualisation and accessibility improvements.

---

StudySprint is designed to help students make better decisions about what to study, rather than simply encouraging them to study for longer.
