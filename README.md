# CivicConnect — Smart Public Complaint System

**Your Voice. Your Community. Our Responsibility.**

🌐 **Live demo:** <https://YOUR-USERNAME.github.io/YOUR-REPO/>

CivicConnect is a transparent public complaint and accountability platform for students, residents and local communities, aligned with **UN Sustainable Development Goal 16: Peace, Justice and Strong Institutions**. Citizens file a complaint, receive a Tracking ID, and follow a timestamped public audit trail until the responsible department uploads verified proof of resolution.

> **Note:** This is a demonstration project. All complaints, names, officers and statistics are sample data. Sign-in is simulated and is not real authentication. Please do not enter real personal information.

## Features

- **Register a complaint** by choosing a reporter role, category and urgency, adding a description, an optional photo, and a map pin, with an option to submit anonymously
- **Smart routing preview** that shows the responsible department and SLA target, and suggests similar active issues to avoid duplicates
- **Track a complaint** with a 5-stage timeline, public audit trail, SLA status, map location and follow-up discussion
- **Public transparency dashboard** with KPIs, charts, a cluster map, a filterable complaint ledger and a PII-free CSV export
- **Community Voices**, where users can filter, sort and endorse issues
- **SDG 16 charter** that maps the platform to SDG targets 16.3, 16.5, 16.6, 16.7 and 16.10, with the SLA charter
- **Help center** with a searchable FAQ and a helpline directory
- **Role-based demo consoles** for citizens, department officers and administrators

## Pages

| Page | What it does |
|---|---|
| Home | Overview, live snapshot, 4-step resolution flow, service directory |
| Register | File a new complaint and get a Tracking ID |
| Track Status | Follow a complaint through its 5 stages |
| Public Dashboard | Open metrics, charts, map and ledger |
| Community | Endorse shared problems |
| SDG 16 | How the platform supports SDG 16 |
| Help | FAQ, helplines and contact form |
| Sign In | Demo login for citizen, officer and admin roles |
| Officer Console | Update case stage, add remarks, attach proof |
| Admin Oversight | Escalations, department SLA scorecard, reports |

## Try it

**Sample tracking IDs:** `CC-2026-100142`, `CC-2026-100205`, `CC-2026-100251`, `CC-2026-100304`

**Demo accounts** (any password works):

| Role | Email |
|---|---|
| Citizen | `citizen@civicconnect.gov.in` |
| Officer | `officer@civicconnect.gov.in` |
| Admin | `admin@civicconnect.gov.in` |

## How it works

The whole site is a single `index.html` file built with HTML, CSS and vanilla JavaScript, with no build step and no backend. Data you enter is stored only in your own browser (`localStorage`), so it never leaves your device and can be cleared by clearing site data. The Admin page also has a **Reset Demo Data** button.

## Tech stack

- HTML, CSS and JavaScript
- [Leaflet](https://leafletjs.com/) with OpenStreetMap for maps
- [Chart.js](https://www.chartjs.org/) for dashboard charts
- Google Fonts (Plus Jakarta Sans)

Maps, charts and fonts load from public CDNs, so an internet connection is required.

## Run locally

Download `index.html` and open it in any modern browser. No installation is needed.

## Deployment

Hosted with GitHub Pages: **Settings → Pages → Deploy from a branch → `main` / `(root)`**.

## Future improvements

- Real authentication and a database backend
- Server-side photo storage
- Email and SMS status notifications
- Multi-language support
- Department-level analytics

## SDG alignment

| Target | How CivicConnect supports it |
|---|---|
| 16.3 Access to justice | Free, zero-barrier filing with anonymous reporting |
| 16.5 Reduce corruption | Public audit trails and an anti-corruption reporting channel |
| 16.6 Accountable institutions | SLA tracking and proof-of-work for every case |
| 16.7 Inclusive decision-making | Community endorsements to prioritise issues |
| 16.10 Access to information | Open dashboard and downloadable public ledger |

## Author

**<Your Name>**, <Your College / Department>
<Your email or LinkedIn link>

## License

Released under the [MIT License](LICENSE). To add it, click **Add file → Create new file** in your repo, name it `LICENSE`, then click **Choose a license template** and select **MIT**.
