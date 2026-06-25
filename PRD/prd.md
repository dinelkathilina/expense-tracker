# Product Requirements Document (PRD) - Student Expense Tracker (Phase 1: Rashmi's Flow)

## Problem Statement

Rashmi is a 20-year-old university student living in Colombo and commuting daily. She receives a monthly allowance of LKR 15,000 but struggles to keep track of her daily expenses (food, transport, books, social activities). As a result, she frequently runs out of money before the end of the month, leading to financial stress and the need to request emergency funds from her parents. She lacks a simple, friction-free way to monitor her daily spending, set visual budgeting limits, assess her financial health, stay motivated to save, and manage money during a crisis (survival mode).

## Solution

A clean, light-mode-focused, minimalist client-side Personal Finance web dashboard built in Next.js 16 + Tailwind CSS v4. The application stores all data locally in the browser's `localStorage` and is seeded with 2.5 months of realistic historical student transactions (representing daily meals, bus fares, coffee, books, and monthly allowance) to ensure the system is immediately active and meaningful.

The dashboard uses a single-page application (SPA) layout with a sidebar/navigation to switch between:
1. **Dashboard & Quick Entry**: A manual quick entry form to record expenses, a visual daily limit tracker (LKR 500/day), current balance, and recent transaction list.
2. **Budgets & Alerts**: Category progress bars, active warnings if category budgets are >80% spent, burn-rate predictions, and a pie chart breakdown of monthly spending.
3. **Health Score & Insights**: A circular health score gauge (out of 100) calculated from savings rate, budget adherence, and consistency, accompanied by interactive financial literacy articles and quizzes.
4. **Gamification (Challenges & Badges)**: Active challenges (e.g., "No-Spend Weekend") and a gallery of earned/unearned badges to encourage good financial habits.
5. **Crisis Management**: Automatic crisis detection when funds run dangerously low, a manually toggleable "Survival Mode" which enforces a strict daily limit and blocks non-essential spending categories, and a month-end recovery advisor.

## User Stories

1. As a student, I want to quickly enter a daily expense manually with an amount, category, and description, so that I can keep an accurate record of my daily spending.
2. As a student, I want my dashboard to display my current remaining balance, so that I know exactly how much of my allowance is left at any time.
3. As a student, I want to see a visual indicator of my daily spending relative to a daily limit (e.g., LKR 500), so that I know if I'm on track for the day.
4. As a student, I want to view my recent transactions in a list and be able to delete or edit them, so that I can correct any entry mistakes.
5. As a student, I want the application to automatically suggest initial category budgets based on my historical spending, so that I don't have to guess or manually calculate them.
6. As a student, I want to see category-specific progress bars (e.g., Food, Transport, Books) showing how much I've spent vs. my limit, so that I can manage my spending by category.
7. As a student, I want to receive a high-visibility warning alert when a category budget exceeds 80% of its limit, so that I can adjust my spending before it's too late.
8. As a student, I want to see predictive warnings showing how many days my remaining money will last at my current burn rate, so that I can proactively cut back.
9. As a student, I want to view my monthly spending breakdown chart, so that I can easily identify which categories consume the largest portion of my allowance.
10. As a student, I want to view my overall financial health score as a visual gauge, so that I have a clear benchmark of my financial habits.
11. As a student, I want to read short educational articles and take quizzes to earn points, so that I can learn essential financial concepts like emergency funds and compound interest.
12. As a student, I want to earn points and unlock achievements/badges for good budgeting behaviors (e.g., "Budget Keeper" for staying under budget), so that I stay motivated.
13. As a student, I want to view a gallery of my earned and locked badges, so that I feel a sense of progression and achievement.
14. As a student, I want the system to detect when my remaining allowance is insufficient for the remaining days of the month, so that I am alerted to a potential financial crisis.
15. As a student, I want to activate "Survival Mode" to lock myself out of non-essential spending categories (like Entertainment or Shopping) during a crisis, so that I can stretch my remaining funds.
16. As a student, I want to set a customized, strict daily limit while in Survival Mode, so that I can strictly regulate my essential spending (food and bus fares).
17. As a student, I want to receive a month-end recovery analysis after a crisis, highlighting what went wrong and proposing a more conservative budget for the next month.

## Implementation Decisions

- **Framework and Styling**: The application will be a single-page application built on Next.js 16 (React 19) and styled with Tailwind CSS v4 using its default light-mode aesthetic.
- **Client-Side State and Persistence**: All application state (transactions, budgets, challenges, badges, user stats) will be stored in and synced with `localStorage`. A data module (`lib/db.ts`) will handle data serialization, recovery, and initial data seeding.
- **Data Visualization**: Recharts will be used to render the monthly spending breakdown (Pie Chart). To prevent hydration mismatch in Next.js SSR, the chart rendering will be conditionally mounted only after client-side hydration is complete.
- **Iconography**: Lucide React icons will be used for dashboard indicators, navigation menus, and the badge gallery.
- **Seeding Content**: A pre-seed database script will auto-populate `localStorage` on first visit with a 2.5-month history of transactions from April 1, 2026 to June 25, 2026. This data will place Rashmi in a "near-crisis" state with LKR 1,500 remaining out of her LKR 15,000 June allowance, enabling immediate warning alerts and crisis options.
- **Crisis Rules**: In "Survival Mode", the add-transaction form will programmatically disable or reject non-essential categories (Entertainment, Shopping, Dining out) and force the daily allowance limit logic.

## Testing Decisions

- **Seam**: The primary testing seam will be **UI Component Interaction Tests** (testing the main page wrapper/tabs and the quick entry form). This tests external user behavior (submitting an expense, switching tabs) rather than internal component lifecycle or utility implementation details.
- **Modules Tested**: `app/page.tsx`, `app/components/DashboardTab.tsx`, and the `lib/db.ts` helper methods (to ensure calculations return correct health scores and alert flags).
- **Prior Art**: Since this is a newly initialized codebase, there are no existing tests. We will introduce a standard testing setup (e.g., using Vitest and React Testing Library) matching standard Next.js conventions.

## Out of Scope

- Multi-user support, parent transparency portals, and shared friend expense splitting (Amal's and Mr. Perera's flows are deferred to Phase 2).
- Hardware integrations (Geolocation/GPS, Voice-to-text descriptions, OCR receipt scanning).
- Real-time cloud sync, backend servers, or third-party authentication services.

## Further Notes

- The default initial state will be seeded automatically, but a "Reset Data" button will be added in the settings/dashboard to let users clear `localStorage` and restart with either a clean slate or a fresh seed.
