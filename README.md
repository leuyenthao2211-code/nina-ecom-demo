# Nina Ecom Center Executive Demo

## Overview

Nina Ecom Center Executive Demo is a single-file static web application designed for CEO/CMO review, partner demonstrations, and internal product discussions.

The demo presents a premium executive dashboard for managing e-commerce growth across brands, creators, livestream sessions, SKUs, platform fees, advertising spend, profitability, and AI-generated action recommendations. It uses realistic Vietnam-localized mock data and is built to run locally without a backend, external APIs, or third-party assets.

## Key Modules

- **Executive dashboard**
  High-level business performance view covering GMV, orders, conversion rate, ROI, platform mix, brand performance, and brand-level ad spend efficiency.

- **Brand advertising cost & on-platform effectiveness**
  Ad spend management broken down by channel (Shop Ads, Affiliate/Creator, External Video Ads, Brand Search), including total spend, ROAS, CIR (Ad-to-GMV ratio), CAC, CTR, and month-over-month delta. Visualized as stacked bars per brand, ROAS comparison chart, and a detailed sortable breakdown table.

- **Creator/KOL/KOC management**
  Creator performance tracking with views, followers, GMV contribution, conversion rate, ROI, ranking, and action signals.

- **Brand-to-KOL/KOC booking workflow**
  Product module scope for managing the collaboration flow between brands and creators, from brief intake to campaign execution and content approval. This is recommended as the next major workflow module after the current executive dashboard and profitability simulator. See `CODEX_GUIDE.md` for ready-to-use implementation prompts.

- **Livestream performance**
  Performance view for daily and mega livestream sessions, including GMV, views, orders, conversion rate, ROI, and live session quality indicators.

- **SKU performance**
  SKU-level commercial tracking with price, units sold, GMV, conversion rate, ROI, and stock-risk indicators.

- **Profitability and platform fee simulator**
  Interactive P&L simulator for TikTok Shop and Shopee assumptions, including payment fee, commission fee, voucher cost, ads cost, return/refund cost, packaging/operation cost, net margin, and ROI.

- **AI action recommendations**
  Prioritized executive action board with recommended next moves for budget allocation, SKU strategy, creator expansion, platform mix, and operational risk control.

## Tech Stack

- Single-file HTML
- Embedded CSS
- Embedded JavaScript
- No backend
- No external APIs
- No external scripts or external assets

## How To Run Locally

From the project folder:

```bash
python3 -m http.server 5173
```

## How To Open

Open this URL in your browser:

```text
http://localhost:5173/index.html
```

You can also open `index.html` directly in a browser, but using a local server is recommended for a cleaner review flow.

## How To Test

Use the following checklist when reviewing the demo:

1. **Tabs**
   Switch through all main modules: Tổng quan, Creator/KOL/KOC, Livestream, Sản phẩm/SKU, Lợi nhuận & phí sàn, and AI đề xuất hành động.

2. **Search**
   Search for sample terms such as `Cocoon`, `Hà Linh`, `Shopee`, or `SUN-AIRFRY`.

3. **Filters**
   Filter by platform and category, then confirm KPI cards, tables, charts, and cards update consistently across both the GMV section and the new Ad Spend section.

4. **Sorting**
   Click sortable table headers in the dashboard and creator views to verify ascending and descending sorting. In particular, the Brand Performance table has new sortable columns for Ad Spend, ROAS, and CAC; the Ad cost breakdown table has sortable columns for each ad channel and efficiency metric.

5. **Ad spend section**
   In the dashboard, scroll to "Chi phí quảng cáo theo kênh". Verify the stacked bars render four colored segments per brand, hovering each segment shows the channel name and amount, the ROAS comparison bar chart ranks brands by efficiency, and the detailed breakdown table sorts correctly by every column.

6. **Profitability calculator**
   Open `Lợi nhuận & phí sàn` and adjust assumptions such as ads cost, voucher cost, platform commission, payment fee, COGS, refund rate, and operation cost. Confirm KPI cards, fee breakdown, charts, and P&L table update immediately.

7. **Booking workflow**
   Review the product scope for Brand-to-KOL/KOC booking as the next workflow module. In the next implementation phase, this should be tested as a Kanban-style flow from brief intake to quotation, creator confirmation, content production, approval, and completion. Ready-to-use Codex prompts for this module are provided in `CODEX_GUIDE.md`.

8. **Mobile responsiveness**
   Resize the browser to mobile width, around 375px, and verify that the navigation scrolls cleanly, cards stack correctly, tables remain usable, the stacked ad bars adapt, and no horizontal page overflow appears.

## Recommended Next Development Roadmap

1. **Add Booking System module**
   Build a Kanban workflow for Brand-to-KOL/KOC booking, covering brief intake, pricing, creator matching, sample shipping, content production, review, approval, and completion. Implementation guidance: `CODEX_GUIDE.md` sections 4.3, 4.4, 4.5.

2. **Add brand drilldown modal**
   Click any brand in the performance table to open a modal showing 6-month GMV trend, ad-channel breakdown, top contributing SKUs and creators. Prompt: `CODEX_GUIDE.md` section 4.1.

3. **Auto-alert badges on at-risk brands**
   Show inline warning badges for ROAS &lt; 5x, CIR &gt; 13%, slow growth, or thin margin. Prompt: `CODEX_GUIDE.md` section 4.2.

4. **Add campaign-level drilldown**
   Allow executives to inspect performance by campaign, brand, platform, creator, livestream, and SKU.

5. **Expand profitability logic**
   Add scenario comparison, platform-specific fee presets, shipping subsidy assumptions, creator commission, tax assumptions, and contribution margin by SKU. Wire the brand-level ad spend (already in `data.brands`) into the P&L simulator instead of the current single shared assumption.

6. **Add AI recommendation scoring**
   Introduce priority scoring based on impact, confidence, urgency, owner, estimated uplift, and risk level. Replace the current hard-coded action list with rule-based generation from live data. Prompt: `CODEX_GUIDE.md` section 4.7.

7. **Improve operational alerts**
   Add alert logic for low stock, high refund rate, weak conversion, high platform fee, poor ROI, and livestream underperformance.

8. **Prepare for real data integration**
   Define a future data model for brands, creators, campaigns, SKUs, livestream sessions, booking records, sample inventory, and platform fee rules.

9. **Build authenticated multi-user version**
   Move from static demo to a real application with user roles for CEO, CMO, E-commerce Lead, Creator Manager, Operations, Finance, and external Creator portal.

## Working With AI Coding Agents

This repository is set up to work with OpenAI Codex (and any other agentic coding tool that reads `AGENTS.md` such as Cursor or Claude Code).

- `AGENTS.md` — system instructions for the AI agent (tech stack, mock data rules, design tokens, exit conditions).
- `CODEX_GUIDE.md` — workflow guide and a curated library of ready-to-paste prompts for each planned feature on the roadmap above.

Start any session by asking the agent to read those three files (`AGENTS.md`, `README.md`, `index.html`) first — see `CODEX_GUIDE.md` section 2 for the recommended context-setting opener.

## Demo Positioning

This demo is intended to communicate the business value of Nina Ecom Center: a centralized operating layer for e-commerce growth, creator commerce, livestream performance, SKU-level execution, advertising spend control, profitability management, and AI-assisted decision-making.
