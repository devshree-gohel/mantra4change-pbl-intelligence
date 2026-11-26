# Mantra4Change — PBL Program Intelligence & Grant Reporting Assistant

A complete guide to **running this project** and **building it from scratch** on your own.

---

## Part 1: How to Run This Project

### Prerequisites
- **Node.js 20+** and **npm** installed (`node -v`, `npm -v`)
- The `02_Primary_PBL_Data/` and `03_Grant_Reporting_Evidence/` folders in the repository root alongside `app/`.

### Steps to Run Locally
1. Navigate into the Next.js application folder:
   ```bash
   cd app
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Start the development server:
   ```bash
   npm run dev
   ```
4. Open **[http://localhost:3000](http://localhost:3000)** in your browser.

### Production Build
```bash
cd app
npm run build
npm start
```

---

## Part 2: How to Create This Project on Your Own (Step-by-Step)

### Step 1: Scaffold the App & Install Dependencies
```bash
npx create-next-app@latest app --typescript --tailwind --eslint --app --src-dir --import-alias "@/*" --no-turbopack --yes
cd app
npm install csv-parse lucide-react recharts
```
Copy the synthetic grant evidence images into `app/public/evidence-images/` so Next.js serves them as static assets.

### Step 2: Define Domain Types (`src/lib/types.ts`)
Create TypeScript interfaces for:
- `RiskStatus`: `'On Track' | 'Behind' | 'At Risk' | 'Critical'`
- `SchoolResponse`: Normalized fields from the 3 monthly PBL CSVs (6,900 rows total).
- `GrantFinanceRow`, `GrantPerformanceRow`, `EvidenceMediaRow`: Normalized fields from the 3 grant reporting CSVs.
- `DashboardFilters`, `KPIMetrics`, `GeoPerformance`, `RecommendedAction`.

### Step 3: Build the CSV Ingestion Layer (`src/lib/dataLoader.ts`)
- Use `csv-parse/sync` to read all 3 monthly PBL CSVs (`July`, `August`, `September 2025`) and 3 grant CSVs.
- Normalize boolean flags (`Yes/No` → `boolean`), numbers, and semicolon-separated `covered_districts`.
- Cache the parsed `DataStore` in memory for fast server-side queries (or swap for PostgreSQL/SQLite in production).

### Step 4: Build the Deterministic Intelligence Engine (`src/lib/intelligenceEngine.ts`)
Keep all business logic **100% deterministic (no AI)**:
- **Filtering:** Filter by `Reporting Month`, `District`, `Block`, `Grade (6/7/8)`, and `Subject (Science/Math)`.
- **KPIs & MoM Deltas:** Compute Total Schools, Participating Schools (%), Evidence Submission (%), Total Enrollment, Total Attendance, Attendance (%), and Month-over-Month percentage-point changes.
- **Risk Classification (`classifyRisk`):**
  - `>= 75%` → **On Track**
  - `60% to <75%` → **Behind**
  - `35% to <60%` → **At Risk**
  - `< 35%` → **Critical**
- **Gap Explanations & Actions:** Generate human-readable explanations for why a district/block is flagged, plus structured Monthly Review Summaries and Recommended Next Actions.

### Step 5: Create API Routes
- **`GET /api/dashboard` (`src/app/api/dashboard/route.ts`):** Accepts filter query params and returns filter options, KPIs, district/block performance, MoM trends, chart breakdowns, review summary, and recommended actions.
- **`GET /api/grants` & `POST /api/grants` (`src/app/api/grants/route.ts`):**
  - `GET` returns grant options, finance utilization, performance metrics, milestones, and linked media.
  - `POST` generates a fact-grounded grant report section with an **AI Enabled / Deterministic Fallback** toggle and returns `sourceFacts` for full traceability.

### Step 6: Build the Frontend UI (`src/components/` & `src/app/page.tsx`)
- **`ProgramReviewTab.tsx`:** Filter bar, 6 KPI cards with MoM deltas, 4 Recharts visualizations (MoM Line Chart, District Comparison Bar Chart, Risk Distribution Donut Chart, Grade-wise Enrollment vs. Attendance Bar Chart), District/Block tables with `RiskBadge`, copyable Monthly Review Summary, and Recommended Actions.
- **`GrantReportingTab.tsx`:** Grant & Month selector, Fact Panel, Budget Line Utilization Bar Chart, Linked Evidence & Media gallery, AI/Deterministic toggle, and Source Facts Traceability panel.
- **`page.tsx`:** Top-level navigation switching between **Program Review** and **Grant Reporting Assistant**.
