# PRD: BTP AI Core FinOps Dashboard

**Status: approved**

## Overview
A full-stack SAP CAP (Node.js) application with a React UI that monitors and visualizes SAP AI Core capacity unit consumption. It provides a rich analytics dashboard, configuration management, threshold-based alerting, and historical consumption tracking — deployed as a single MTA on SAP BTP Cloud Foundry.

## Key Features
1. **Consumption Dashboard** — Real-time view of AI Core capacity unit usage with progress bars, gauges, and projections
2. **Historical Analytics** — Daily and monthly consumption views with trend charts, model-wise breakdown
3. **Token Tracking** — Track input/output tokens per model (if available from UAS API)
4. **Configuration Management** — Admin UI to manage spending limits, thresholds, notification settings, SMTP config
5. **Alerting** — SMTP email and SAP ANS notifications when thresholds are breached
6. **Scheduled Monitoring** — BTP Job Scheduler triggers daily usage collection
7. **Role-Based Access** — Admin (full config + view) and Viewer (view only)

## Tech Stack
| Layer | Technology |
|-------|-----------|
| Backend | SAP CAP (Node.js) |
| Database | SAP HANA Cloud (HDI container) |
| UI | React (Vite + Tailwind CSS) |
| Scheduling | SAP BTP Job Scheduling Service |
| Auth | XSUAA (Admin + Viewer roles) |
| Notifications | SMTP (nodemailer) + SAP ANS |
| Deployment | MTA (Cloud Foundry) |
| Data Source | UAS Reporting API (OAuth2) |

## Implementation Steps

```
[x] Step 1: Project Setup
    [x] 1.1 Create new directory and initialize CAP project (cds init)
    [x] 1.2 Configure package.json with dependencies
    [x] 1.3 Set up xs-security.json with Admin and Viewer roles
    [x] 1.4 Create .env.example and .gitignore

[x] Step 2: Data Model (db/schema.cds)
    [x] 2.1 Define MonitoringConfigs entity (cuid, managed)
    [x] 2.2 Define NotificationConfigs entity (cuid, managed)
    [x] 2.3 Define ConsumptionRecords entity (cuid, managed)
    [x] 2.4 Define ModelUsages entity (composition of ConsumptionRecords)
    [x] 2.5 Define AlertLogs entity (cuid, managed)
    [x] 2.6 Define lookup entities (AlertLevels, NotificationChannels)
    [x] 2.7 Create initial CSV data for lookup tables and default config

[x] Step 3: Service Layer (srv/)
    [x] 3.1 Define CDS service with projections on all entities
    [x] 3.2 Implement UAS API client (OAuth2 token + fetch usage)
    [x] 3.3 Implement monitoring job logic (fetch, aggregate, store, check thresholds)
    [x] 3.4 Implement SMTP notification sender (nodemailer)
    [x] 3.5 Implement ANS notification sender (REST API)
    [x] 3.6 Implement server.js with Job Scheduler integration
    [x] 3.7 Add custom actions: triggerCheck, testNotification
    [x] 3.8 Implement role-based authorization (@requires annotations)

[x] Step 4: React UI Setup
    [x] 4.1 Create React app with Vite in app/dashboard/
    [x] 4.2 Configure Tailwind CSS, PostCSS
    [x] 4.3 Set up routing (React Router)
    [x] 4.4 Configure API proxy for local development
    [x] 4.5 Set up xs-app.json and manifest.json for BTP deployment
    [x] 4.6 Set up build scripts (build-zip.js, Component.js)

[x] Step 5: React UI — Dashboard Page
    [x] 5.1 Build main dashboard layout with consumption summary cards
    [x] 5.2 Add progress bar for current usage %
    [x] 5.3 Add projected month-end indicator
    [x] 5.4 Add top models table with distribution bars
    [x] 5.5 Add alert level indicator (color-coded banner)
    [x] 5.6 Add trigger/dry-run buttons

[x] Step 6: React UI — Monthly & Daily Views
    [x] 6.1 Build monthly consumption view with bar chart
    [x] 6.2 Build daily consumption view with trend chart
    [x] 6.3 Add monthly/daily detail tables
    [x] 6.4 Add month navigation (prev/next)

[x] Step 7: React UI — Configuration Pages
    [x] 7.1 Build monitoring config form (spending limit, thresholds, subaccount, schedule)
    [x] 7.2 Build notification config form (SMTP settings, ANS settings, recipients)
    [x] 7.3 Add enable/disable toggles for notification channels
    [x] 7.4 Add "Test Notification" button
    [x] 7.5 Implement Admin-only access

[x] Step 8: React UI — Alert History
    [x] 8.1 Build alert history table (timestamp, level, message, notification status)
    [x] 8.2 Add color-coded alert level badges
    [x] 8.3 Add filtering by level

[x] Step 9: MTA Configuration & Deployment
    [x] 9.1 Create mta.yaml with all modules and resources

[x] Step 10: Job Scheduler Integration
    [x] 10.1 Register jobs on app startup (server.js cds.on('served'))
    [x] 10.2 Daily cron schedule + initial load

[x] Step 11: Testing & Verification
    [x] 11.1 npm install — dependencies installed
    [x] 11.2 cds build — compiled successfully, OData service generated
```

## Directory Structure
```
btp-ai-core-finops/
├── package.json
├── mta.yaml
├── xs-security.json
├── .env.example
├── .gitignore
├── prd.md
├── db/
│   ├── schema.cds
│   └── data/
│       ├── aicorefin-AlertLevels.csv
│       ├── aicorefin-NotificationChannels.csv
│       ├── aicorefin-MonitoringConfigs.csv
│       └── aicorefin-NotificationConfigs.csv
├── srv/
│   ├── service.cds
│   ├── service.js
│   ├── server.js
│   └── lib/
│       ├── uas-client.js
│       ├── monitoring.js
│       ├── smtp-notifier.js
│       └── ans-notifier.js
└── app/
    └── dashboard/
        ├── package.json
        ├── vite.app.config.js
        ├── tailwind.config.js
        ├── postcss.config.js
        ├── index.html
        ├── xs-app.json
        ├── manifest.json
        ├── Component.js
        ├── build-zip.js
        └── src/
            ├── main.jsx
            ├── index.css
            ├── App.jsx
            ├── services/
            │   └── api.js
            └── pages/
                ├── DashboardPage.jsx
                ├── MonthlyPage.jsx
                ├── DailyPage.jsx
                ├── ConfigPage.jsx
                └── AlertsPage.jsx
```

## Local Development
```bash
# Install dependencies
npm install
cd app/dashboard && npm install && cd ../..

# Copy and fill in environment variables
cp .env.example .env

# Run locally
cds watch

# Run React UI (separate terminal)
cd app/dashboard && npm run dev
```

## Deployment
```bash
# Build MTA
npm run build

# Deploy to CF
cf deploy mta_archives/ai-core-finops.mtar