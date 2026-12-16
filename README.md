<div align="center">
  <img src="branding/logo-full.png" alt="UK Business Intelligence" width="300">

  <h1>Turn new company data into your next opportunity.</h1>

  <p>A focused prospecting dashboard for discovering, understanding and prioritising newly incorporated UK businesses.</p>

  <p>
    <a href="https://uk-business-intelligence.onrender.com/"><strong>🚀 Open the live app</strong></a>
    &nbsp;·&nbsp;
    <a href="#getting-started">Get started locally</a>
    &nbsp;·&nbsp;
    <a href="#how-it-works">How it works</a>
  </p>

  <p>
    <img alt="Node.js" src="https://img.shields.io/badge/Node.js-Express-339933?logo=nodedotjs&logoColor=white">
    <img alt="Frontend" src="https://img.shields.io/badge/Frontend-Vite-646CFF?logo=vite&logoColor=white">
    <img alt="Database" src="https://img.shields.io/badge/Database-SQLite-003B57?logo=sqlite&logoColor=white">
    <img alt="License" src="https://img.shields.io/badge/License-MIT-blue.svg">
  </p>
</div>

<a href="https://uk-business-intelligence.onrender.com/">
  <img src="docs/dashboard-preview.png" alt="Preview of the UK Business Intelligence prospecting dashboard">
</a>

## Find the signal in newly incorporated companies

UK Business Intelligence brings public company information and prospecting tools together in one workspace. Discover newly incorporated businesses, enrich company profiles with publicly listed contact details, and use transparent lead scores to decide where to focus.

## How it works

| Discover | Enrich | Prioritise |
| --- | --- | --- |
| Search and sync newly incorporated companies from the official Companies House API. | Review company details, officers, owners, filings and contact information found on public business pages. | Compare explainable lead scores, update lead status, filter results and export your shortlist to CSV. |

## Built for practical prospecting

- **A clear view of your pipeline** — search and filter by company, industry and incorporation date; track lead status at a glance.
- **Useful company context** — view Companies House profiles, directors and officers, persons with significant control, filing history and outstanding charges.
- **Public contact discovery** — find visible email addresses on a company website and keep the source page alongside the result.
- **Explainable lead scoring** — see which signals add to or reduce each company's score; scoring is calculated on the server.
- **Easy handoff** — export matching companies as CSV for follow-up in your workflow.

### What goes into a lead score?

Scores range from **0–100**. Signals include website and public email availability, industry, incorporation recency, active officers, identified owners and overdue filings. Inactive companies score zero. The company panel shows the reasons behind each score.

## Responsible data discovery

Email addresses are **never guessed**. The app only records addresses found on publicly accessible business pages and saves the source URL. It does not bypass authentication, robots controls, paywalls or private areas. The Companies House API key is kept on the backend.

## Built with

| Layer | Technology |
| --- | --- |
| Server | Node.js, Express |
| Frontend | Vite, vanilla JavaScript |
| Database | SQLite with `better-sqlite3` |
| Company data | Official Companies House REST API |
| Website enrichment | Server-side HTML parsing |

## Getting started

### Requirements

- Node.js and npm
- A Companies House API key for live company searches

### Run locally

```bash
git clone https://github.com/PamodaW/uk-business-intelligence.git
cd uk-business-intelligence
npm install
cp .env.example .env
```

Add your API key to `.env`:

```dotenv
COMPANIES_HOUSE_API_KEY=your_api_key
```

Start the app:

```bash
npm run dev
```

For a production build, run `npm run build` followed by `npm start`. The Express server serves the built frontend. Set `COMPANIES_HOUSE_API_KEY` in your deployment environment.

## API

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `GET` | `/api/health` | Check server health |
| `GET` | `/api/companies` | List and filter companies |
| `GET` | `/api/companies/:number` | Get a company profile |
| `POST` | `/api/companies/sync` | Sync companies from Companies House |
| `POST` | `/api/companies/:number/enrich` | Find publicly listed contact details |
| `POST` | `/api/companies/:number/companies-house` | Fetch detailed Companies House records |
| `PATCH` | `/api/leads/:number` | Update a lead's status |
| `GET` | `/api/export.csv` | Export filtered results |

## Tests

Run the scoring tests with Node's built-in test runner:

```bash
npm test
```

---

<div align="center">
  <sub>Built by <a href="https://github.com/PamodaW">Pamoda Wijesinghe</a> · <a href="LICENSE">MIT License</a></sub>
</div>
