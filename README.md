# Nina Ecom Center Executive Demo

## Overview

Nina Ecom Center Executive Demo is a single-file static web application designed for CEO/CMO review, partner demonstrations, and internal product discussions.

The demo presents a premium executive dashboard for managing e-commerce growth across brands, creators, livestream sessions, SKUs, platform fees, profitability, and AI-generated action recommendations. It uses realistic Vietnam-localized mock data and is built to run locally without a backend, external APIs, or third-party assets.

## Key Modules

- **Executive dashboard**  
  High-level business performance view covering GMV, orders, conversion rate, ROI, platform mix, and brand performance.

- **Creator/KOL/KOC management**  
  Creator performance tracking with views, followers, GMV contribution, conversion rate, ROI, ranking, and action signals.

- **Brand-to-KOL/KOC booking workflow**  
  Product module scope for managing the collaboration flow between brands and creators, from brief intake to campaign execution and content approval. This is recommended as the next major workflow module after the current executive dashboard and profitability simulator.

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
   Filter by platform and category, then confirm KPI cards, tables, charts, and cards update consistently.

4. **Sorting**  
   Click sortable table headers in the dashboard and creator views to verify ascending and descending sorting.

5. **Profitability calculator**  
   Open `Lợi nhuận & phí sàn` and adjust assumptions such as ads cost, voucher cost, platform commission, payment fee, COGS, refund rate, and operation cost. Confirm KPI cards, fee breakdown, charts, and P&L table update immediately.

6. **Booking workflow**  
   Review the product scope for Brand-to-KOL/KOC booking as the next workflow module. In the next implementation phase, this should be tested as a Kanban-style flow from brief intake to quotation, creator confirmation, content production, approval, and completion.

7. **Mobile responsiveness**  
   Resize the browser to mobile width, around 375px, and verify that the navigation scrolls cleanly, cards stack correctly, tables remain usable, and no horizontal page overflow appears.

## Recommended Next Development Roadmap

1. **Add Booking System module**  
   Build a Kanban workflow for Brand-to-KOL/KOC booking, covering brief intake, pricing, creator matching, content production, review, approval, and completion.

2. **Add campaign-level drilldown**  
   Allow executives to inspect performance by campaign, brand, platform, creator, livestream, and SKU.

3. **Expand profitability logic**  
   Add scenario comparison, platform-specific fee presets, shipping subsidy assumptions, creator commission, tax assumptions, and contribution margin by SKU.

4. **Add AI recommendation scoring**  
   Introduce priority scoring based on impact, confidence, urgency, owner, estimated uplift, and risk level.

5. **Improve operational alerts**  
   Add alert logic for low stock, high refund rate, weak conversion, high platform fee, poor ROI, and livestream underperformance.

6. **Prepare for real data integration**  
   Define a future data model for brands, creators, campaigns, SKUs, livestream sessions, booking records, and platform fee rules.

7. **Build authenticated multi-user version**  
   Move from static demo to a real application with user roles for CEO, CMO, E-commerce Lead, Creator Manager, Operations, and Finance.

## Demo Positioning

This demo is intended to communicate the business value of Nina Ecom Center: a centralized operating layer for e-commerce growth, creator commerce, livestream performance, SKU-level execution, profitability control, and AI-assisted decision-making.
