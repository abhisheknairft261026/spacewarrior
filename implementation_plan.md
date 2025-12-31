# Implementation Plan - FinForensic AI Replatforming

This plan outlines the recreation and enhancement of the FinForensic AI application. We will transition from a simple landing page to a fully functional React Dashboard with mocked backend services and advanced AI simulation features.

## Goal Description
Replicate the existing "FinForensic AI" brand and core premise (Transaction Analysis) into a premium, interactive web application. Add three major AI capabilities: Predictive Fraud Scoring, Merchant Risk Profiling, and AI-Generated Investigation Reports.

## User Review Required
> [!IMPORTANT]
> **Tech Stack Selection**: We are proceeding with **Vite + React + Tailwind CSS**.
> **Mocking Strategy**: All "backend" logic will be simulated in the browser using a service layer with artificial delays. No actual server will be deployed.
> **Design**: We will target a "Premium Dark Mode" aesthetic with glassmorphism effects.

## Proposed Changes

### Project Initialization
#### [NEW] [Project Structure]
- Initialize Vite React project: `fintech-ai-platform`
- Install dependencies: `tailwindcss, framer-motion, recharts, lucide-react, react-router-dom, clsx, tailwind-merge`

### Core Architecture
#### [NEW] [Layout System]
- `src/layouts/DashboardLayout.tsx`: Sidebar navigation, Header with user profile.
- `src/components/ui`: Reusable premium components (GlassCard, GradientButton, StatusBadge).

### Features
#### [NEW] [Dashboard Module] (`src/pages/Dashboard.tsx`)
- High-level metrics: Total Flagged, Risk Exposure, Active Alerts.
- Recent Activity Feed.

#### [NEW] [Transaction Analysis] (`src/pages/Transactions.tsx`)
- **Legacy Feature**: File Upload simulation.
- **New Feature**: Data Grid with "Fraud Score" column.
- **AI Feature**: Hovering over a score shows a "Predictive Explanation" tooltip.

#### [NEW] [Merchant Risk Profiling] (`src/pages/MerchantRisk.tsx`)
- **AI Feature**: Visual graphs (Line/Bar charts) showing transaction volume vs. fraud rate per merchant.
- Merchant risk tiering (Low/Medium/High).

#### [NEW] [Investigation Reports] (`src/pages/Reports.tsx`)
- **AI Feature**: A "Generate Report" interface that streams text (simulated LLM output) summarizing investigations.
- Export to PDF (mock button).

### Mock Backend
#### [NEW] [Mock Services] (`src/services/mockApi.ts`)
- `getTransactions()`: Returns 50+ generated transactions with varied risk scores.
- `getMerchantProfile(id)`: Returns historical data for charts.
- `generateAIReport(caseId)`: Returns markdown text for the report view.

## Verification Plan

### Automated Tests
- Build verification: `npm run build` to ensure type safety and asset compilation.

### Manual Verification
1. **Navigation Flow**:
    - Login (use 'admin'/'admin') -> Dashboard -> Navigate to all tabs.
2. **Transaction Analysis**:
    - Click "Upload CSV" (simulate) -> Verify table populates.
    - Check that high-risk transactions are visually distinct (Red).
3. **AI Features**:
    - **Fraud Score**: Hover over a score of >80. Verify tooltip explains *why* (e.g., "High velocity from unknown IP").
    - **Merchant Risk**: Open Merchant view. Verify charts render with animation.
    - **Reports**: Click "Generate Report". Verify typing animation simulates AI generation.
