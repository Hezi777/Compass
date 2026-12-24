<p align="center">
  <img src="src/assets/logo.png" width="128" alt="Compass logo">
</p>

<h1 align="center">Compass</h1>

<p align="center">
  A delivery dashboard for engineering managers, from work items to retrospectives.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/React_18-61DAFB?style=for-the-badge&logo=react&logoColor=black" alt="React 18">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white" alt="Vite">
  <img src="https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="Tailwind CSS">
  <img src="https://img.shields.io/badge/Qlik_Sense-009848?style=for-the-badge&logo=qlik&logoColor=white" alt="Qlik Sense">
</p>

<p align="center">
  <a href="#getting-started">Getting started</a> ·
  <a href="spec/compass-data-model.md">Data model</a> ·
  <a href="spec/design-system.md">Design system</a>
</p>

![The Compass overview screen with work item KPIs, open and closed PBIs, and closure times](docs/screenshots/01-overview.png)

Compass follows software delivery through Azure DevOps: work items, pull requests, builds, releases, bugs and sprint retrospectives. I first built it in Qlik Sense on a nightly PostgreSQL snapshot. This repo is a React rebuild of the same six screens, running on mock data at a realistic scale.

## Screens

| Screen | What it answers |
|---|---|
| **Overview** | What is open, what is aging, and how long does work take to close? |
| **Pull Requests** | How many are waiting, and for how long? |
| **Builds** | Which pipelines are slow or failing? |
| **Releases** | How long do deployments and approvals take? |
| **Bugs** | How severe and how old is the backlog? |
| **Retrospect** | How did capacity compare with actual hours? |

| | |
|---|---|
| ![Pull requests](docs/screenshots/02-prs.png) | ![Builds](docs/screenshots/03-builds.png) |
| ![Releases](docs/screenshots/04-releases.png) | ![Bugs](docs/screenshots/05-bugs.png) |

![Retrospect](docs/screenshots/06-retrospect.png)

## Getting started

You need Node.js 18 or later.

```bash
git clone https://github.com/Hezi777/Compass.git
cd Compass
npm install
npm run dev
```

Open <http://localhost:5173>.

## The data model

The modeling behind the charts is in [`spec/`](spec/): the [schema and measures](spec/compass-data-model.md), the [Qlik load script](spec/compass-load-script.qvs) and a spec for each screen.

**A constellation, not a star.** Six fact tables share one project hub and one user dimension, but each has its own grain and its own dates. A constellation keeps those grains intact while one project filter still works across all six screens.

**A calendar per fact.** Each calendar prefixes its fields, such as `wi_Year` and `build_Year`. With a shared `Year`, Qlik would link the tables by name and could return wrong dates that look right.

## Tech stack

| Layer | Technology |
|---|---|
| Framework | React 18, TypeScript |
| Build | Vite 5 |
| Routing | React Router 6 |
| Charts | Recharts |
| Styling | Tailwind CSS 3 |
| Original version | Qlik Sense, PostgreSQL, Trino |
