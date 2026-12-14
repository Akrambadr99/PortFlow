# PortFlow

Terminal planning with persistent selection across filters and explicit bulk-action scope.

**React · TypeScript · Vite** · [Open the independent demo](https://akrambadr99.github.io/PortFlow/) · Sample data only

![See what a bulk action affects, desktop](docs/frontend/1360.png)

[Tablet capture](docs/frontend/820.png) · [Mobile capture](docs/frontend/390.png)

## See what a bulk action affects

Open Plan berths. Select calls, narrow the filter and compare the total with visible rows. Clear only this page, then clear the full selection.

## My earlier contribution

I implemented shared UI controls and distinguished the current page from the complete selection. The collection view keeps checked berth calls separate from the visible subset. See 7deb843 · 5d0fc67 in the repository history.

## Interface improvements

The dashboard leads with berth planning. A live total now describes the claim button directly. Repeating that count near the action takes space but makes hidden selections harder to miss.

The dashboard uses shared page titles, statistics and cards backed by a read model. Native links and a disclosure preserve keyboard behavior. Two-column mobile statistics keep related totals together.
Changed files: src/terminal-planning/berth-board/TerminalCollectionPage.tsx, src/features/dashboard/DashboardPage.tsx, src/design-system.css, src/app/router.tsx.

## Reproduce the browser checks

Use the setup instructions below and run the development server at the repository root. Install Chromium with `npx playwright install chromium`. Run `node portfolio-check.cjs http://localhost:5173` with your development origin. The hosted build uses a separate Vite base path. The keyboard checks cover 390, 820 and 1360 px in Chromium. They do not certify screen reader support. Portfolio changes were developed with AI assistance.

---

<p align="center">
  <img src="docs/media/project-banner.svg" alt="PortFlow — Maritime port and container terminal operations" width="100%">
</p>

<p align="center"><strong>Maritime port and container terminal operations</strong></p>

<p align="center"><a href="#overview">Overview</a> · <a href="#explore">Explore</a> · <a href="#getting-started">Getting started</a></p>

<p align="center"><code>React</code> · <code>TypeScript</code> · <code>Vite</code></p>

## Overview

**PortFlow** is a React and TypeScript application for maritime port and container terminal operations. Explore its records, workflows, and operational views from the local workspace.

This project belongs to a related operations-application portfolio and shares foundation code and conventions with sibling repositories.

![PortFlow: actual local application overview with fixture data](docs/media/overview.png)

*Actual application capture using local fixture data.*

## Explore

- Berth window allocation
- Vessel arrival clearance
- Quay crane capacity
- Container customs holds
- Reefer telemetry monitoring
- Yard stack limits
- Truck gate sequence
- Dangerous goods segregation

## Getting started

Node.js requirement: `>=20.19 <21`. Use the package manager specified in [package.json](package.json).

```bash
git clone https://github.com/Akrambadr99/PortFlow.git
cd PortFlow
npm ci
npm run dev
```

Open the URL printed by the development server.

### Development commands

| Command | Script defined by this project |
| --- | --- |
| `npm run dev` | `vite` |
| `npm run typecheck` | `tsc -b` |
| `npm run lint` | `eslint . --max-warnings 0` |
| `npm run test` | `vitest run` |
| `npm run test:e2e` | `playwright test` |
| `npm run build` | `npm run typecheck && vite build && node scripts/check-entry-budget.mjs` |

See the project guide below for browser installation and any service-specific setup.

## Project notes

The preview uses local fixture data. Workflow and role controls demonstrate application behavior; this page does not imply a certified, hosted, or production-integrated service.

<details>
<summary><strong>Project guide, technical details, and existing documentation</strong></summary>

# PortFlow

Maritime port and container terminal operations. A local-first React 19 operations platform with typed records, versioned commands, role-separated workflow transitions, cross-record validation, retry-safe receipts, immutable audit evidence, analytics, and direct Chromium journeys.

## Runtime

- Node 20.19.x
- npm 10.8.2
- npm ci
- npm run check
- npm run test:e2e

No external service is required. All deterministic fixtures and persistence adapters are local.

</details>

---

<p align="center"><a href="https://github.com/Akrambadr99?tab=repositories">Explore the portfolio</a></p>
