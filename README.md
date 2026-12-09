# Coating Inspection Portal

A full-stack mobile and web app that digitises quality-control inspection for an industrial coating (paint) shop. Inspectors work through a multi-stage workflow for each work order: surface prep, primer, intermediate coat, top coat and curing. The app captures readings at each stage, checks them against the paint system's limits, and generates the final inspection report as a PDF that can be emailed to the customer.

## The problem

Coating inspection was recorded on paper and in hand-filled Excel templates. Readings such as dry film thickness (DFT), wet film thickness (WFT), environmental conditions and surface temperature were easy to mis-enter, hard to audit, and slow to turn into customer reports.

## What it does

- **Configurable stage workflows.** Five coating "case types" (e.g. primer only, primer + intermediate + top). Each one is defined by a database template of stages and typed fields.
- **Template snapshotting.** When a work order is created, its stage definitions are copied onto that order, so later template changes never alter in-progress inspections.
- **Validation against paint-system limits.** Coat stages record cumulative DFT, and the backend works out per-coat values and the allowed window for each case type.
- **Typed dynamic forms.** Dropdowns, OK/Not-OK, pass/fail, numeric, date (strict DD/MM/YYYY), time and notes. Fields are tagged by phase: captured at stage start or at submission.
- **Automated report generation.** Fills an Excel report template from inspection data with `openpyxl`, converts it to PDF, and emails it to recipients.
- **Audit trail.** Every work order has an audit view.
- **Schema migrations and seed data.** Versioned SQL migrations, plus reference data such as RAL shades and paint mixing ratios.

## Tech stack

| Layer | Technology |
|---|---|
| Frontend | Expo (SDK 54) / React Native, expo-router, TypeScript |
| Backend | Python, FastAPI, asyncpg, Pydantic |
| Database | PostgreSQL (Supabase) |
| Reports | openpyxl, pandas, CloudConvert (XLSX → PDF), Resend (email) |
| Testing | pytest |
| Deployment | Render (backend, via `render.yaml` blueprint) |

## Project structure

```
backend/
  server.py              FastAPI app: auth, work orders, stages, validation
  reports.py             report endpoints
  report_generation/     template-filling logic for inspection reports
  migrations/            versioned SQL migrations + seed CSVs
  tests/                 pytest suite with schema/reference fixtures
frontend/
  app/                   expo-router screens (login, tabs, work-order flow, audit)
  src/api.ts             typed API client
scripts/
  dev-up.sh              one-command local dev stack
```

## Running locally

1. Create `backend/.env` with a `DATABASE_URL` pointing to a PostgreSQL database.
2. Start everything with one command:

```bash
./scripts/dev-up.sh
```

This creates a Python venv, installs the backend dependencies, checks the database connection, starts FastAPI on port `8001`, and launches Expo.

## Testing

```bash
cd backend
pytest
```

## Context

Built as a prototype for a multi-site industrial coating company, to replace paper and Excel-based quality-control records. The workflows, validation rules and report format were modelled on the company's real inspection process and report templates.

The company later decided to standardise on the Microsoft ecosystem, so I helped port the inspection workflow to Microsoft Power Apps on SharePoint. This repository is the original full-stack prototype.
