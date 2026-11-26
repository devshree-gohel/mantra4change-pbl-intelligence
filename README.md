# Mantra4Change — PBL Program Intelligence & Grant Reporting Assistant

A Next.js (App Router, TypeScript, Tailwind CSS) application for analyzing Project-Based Learning (PBL) school data and generating fact-grounded donor grant reports.

## Project Structure

- `app/` — Next.js web application (`src/lib/`, `src/app/api/`, `src/components/`, `public/evidence-images/`)
- `01_Assignment_Brief/` — Assignment brief and requirements
- `02_Primary_PBL_Data/` — Monthly school response CSVs (July–September 2025)
- `03_Grant_Reporting_Evidence/` — Grant profile, finance, performance, and media evidence CSVs + images
- `PROJECT_GUIDE.md` — Architecture and step-by-step build guide

## Features

1. **Program Review Tab**
   - Multi-dimensional filters: Reporting Month, District, Block, Grade (Classes 6–8), and Subject (Science / Math).
   - 6 KPI cards with Month-over-Month (MoM) percentage-point deltas.
   - 4 interactive Recharts visualizations (MoM Trends, District Comparison, Risk Distribution, Grade-wise Enrollment vs. Attendance).
   - Deterministic Risk Classification (`On Track`, `Behind`, `At Risk`, `Critical`), gap explanations, copyable Monthly Review Summary, and Recommended Next Actions.

2. **Grant Reporting Assistant Tab**
   - Grant and Reporting Month selector with Fact Panel.
   - Budget Line Utilization bar chart and Linked Evidence & Media gallery.
   - Fact-grounded report generator with AI / Deterministic Fallback toggle and Source Facts Traceability.

## Getting Started

```bash
cd app
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.
