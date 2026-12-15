# David Ezieshi

**Business Analyst and Platform Administrator.** I find out why a process misses its target, prove it with data, and
write the fix so the team can run it.

Open to Business Analyst, Operations Support Analyst and Data / Operations Analyst roles.

## Projects

| Project | The problem | What I found | Tools |
|---|---|---|---|
| [IT Service Desk SLA Early Warning](https://github.com/ezieshie-stack/IT-Service-Desk-SLA-Early-Warning) | An IT service desk met its SLA on 63% of 24,918 incident tickets | Misses come from tickets that run past 3 days; passing tickets between teams is a symptom, not the cause. A flag at logging picks out the riskiest 10% (58.7% of them missed SLA vs 22.5% overall), with a two-tier escalation rule | SQL, Python, Tableau |
| [Contact Center Operations Analytics](https://github.com/ezieshie-stack/Contact-Center-Operations-Analytics) | A contact center missed its 80% service target while scheduling more agent-hours than it needed | The gaps come from shift timing, not headcount; a re-staggered schedule with the same staff clears every below-target hour in the staffing model | Power BI, DAX, Python |
| [Fund Operations NAV Monitor](https://github.com/ezieshie-stack/Fund-Operations-NAV-Monitor) | A fund accounting team needs to see whether each fund's daily NAV is on time and correct, and where exceptions pile up (practice project, simulated data) | NAV was on time 95.6% of the time but had 84 price breaks; the two smallest funds raise 44% of all exceptions. A drill-through page shows any fund's prices, exceptions and corporate actions | Power BI (Power Query, DAX) |
| [Card Fraud Alert Queue](https://github.com/ezieshie-stack/Card-Fraud-Alert-Queue) | A fraud team can only review so many alerts a day, and about 1 in 190 card transactions is fraud | A three-signal risk score (amount against the card's own history, night, merchant category) flags 78% of fraud dollars at about 25 alerts a day, in a year the rules were not designed on | SQL (window functions), Tableau |
| [Ops Support Ticket and SLA Report](https://github.com/ezieshie-stack/Ops-Support-Ticket-SLA-Report) | An L1 to L3 application support desk needs to know whether it meets its response and resolution targets, and what drives its tickets (practice project, simulated data) | 93.8% of 6,963 tickets got a first response on time but 81.9% were resolved on time; a June spike dropped the rate to 69.9%, and tickets resolved at L3 met the target only 42.2% of the time | Power BI (Power Query, DAX) |
| [Supplier Price and Availability Monitor](https://github.com/ezieshie-stack/UiPath-Supplier-Price-Monitor) | A procurement analyst spent up to 90 minutes each morning copying supplier prices and stock into Excel and spotting big moves by hand | A UiPath bot checks 6 live supplier sites in 1 to 1.5 minutes, flags price moves of 5% or more and stock changes, and emails the workbook when there is something to review | UiPath, Excel, Outlook, BPMN |
| [Telco Customer Churn](https://github.com/ezieshie-stack/Telco-Customer-Churn-Analysis) | A telecom provider was losing 26.5% of its 7,043 customers without knowing who would leave next or which fix would pay | Month-to-month contracts, the first year and fiber without tech support drive churn; a model ranks customers by risk (ROC-AUC 0.86), and a cost check showed a blanket discount would lose money | SQL (SQLite), Python, scikit-learn |
| [FIIT Business Analysis](https://github.com/ezieshie-stack/FIIT-Business-Analysis) | A fitness studio ran its schedule and staff records across three disconnected systems | Led a six-person analyst team from requirements to UAT; the live platform launched ten days early, and I was kept on to run it | BRD, BPMN, UAT, Agile |

## How I work

- **Define the measure before measuring.** One row per ticket, one written rule per KPI, so every report agrees.
- **Test the cause, not just the pattern.** A chart can make a symptom look like the cause; a fair comparison settles it.
- **Turn findings into something a team can run:** escalation rules, acceptance criteria, as-is and to-be process maps.
- **Say what the data cannot show,** so decisions rest on what was actually proven.

## Day to day: running a live platform

Since April 2026 I run the FIIT Co. staff portal, website and public schedule (front end on Vercel, back end and file
storage on Convex, error tracking in PostHog). My rule when something breaks: **restore first, investigate second,
prevent third.**

One example: staff reported that new lesson notes would not open. I reproduced it to rule out a single device,
checked the back end and found the upload had never been saved, so the system still pointed at the old file. I
restored service in about a minute with a fresh front-end deploy, then used PostHog to trace who was affected (the
upload started but never completed). To stop it recurring silently, I added a 10-second timeout on that upload path,
so a stalled upload now shows a retry prompt instead of a false success. Mitigated within a day; the silent failure has
not come back, and I watch the retry rate to decide when a deeper fix is worth it.

## Tools

SQL (DuckDB, PostgreSQL) · Python (pandas, scikit-learn) · Power BI (DAX) · Tableau · UiPath · Excel · Jira · Confluence ·
BPMN process mapping (draw.io, Visio) · Vercel · Convex · PostHog · Git and GitHub

IIBA ECBA certified · Microsoft PL-300 (Power BI Data Analyst) in progress

[LinkedIn](https://www.linkedin.com/in/david-ezieshi)
