# Quick-commerce growth automation

Blinkit and Zepto: ads API automation, campaign scheduler, budget watch, ROI and inventory boards

> Case study. The work was done at Sundrop Brands; code and data belong to the company, so this repo covers the problem, the design and the results.

**Stack:** Python, Blinkit Ads API, PostgreSQL, Next.js, cron workers, OneDrive ingestion

## The problem
Quick-commerce ads were run by hand: KAMs switched campaigns on in the morning and off at night, budgets ran dry unseen, and the campaign dashboard was two months stale. I connected the Blinkit Ads API and turned the routine into a scheduled, audited system on Pulse.

## How it works
```mermaid
flowchart LR
  API[Blinkit Ads API] -->|daily report| D[(Campaign data)]
  OD[OneDrive drops<br/>Blinkit + Zepto] -->|within 15 min| D
  D --> B1[Ad ROI board<br/>ROAS, spend]
  D --> B2[Inventory board]
  K[KAM schedule<br/>days and hours] --> W[5-min worker]
  W -->|stop / restart| API
  W --> BW[Budget watch<br/>top-up + read-back + revert]
  W --> M[Step timeline<br/>failure mails]
```

<!--AUTO-->
## Results
- Ported Performance Marketing's **Blinkit campaign dashboard** from Streamlit into Pulse with an **upload-and-review page** (47 tests); then automated its main input via the **Blinkit Ads API** (whitelisted VM, daily Search Report pull + auto-rebuild), moving ACT II/Sundrop data from **2 months stale (29 Sep) to next-day (30 Nov)** with no manual upload; then built a **Blinkit campaign scheduler** on Pulse (KAMs set days/hours per campaign; Blinkit time blocks or exact on/off via API stop/restart, 5-min VM worker) covering **524 campaigns (76 live)**, went live 2 Dec 2026 (first live test stopped and restarted a campaign on time) with a per-campaign step timeline and failure mails to whoever set the schedule, replacing the KAMs' manual open-by-day/close-at-night routine; on 7 Dec 2026 added a **5-min budget watch** across **54 active campaigns** (first run surfaced **17 campaigns held and not serving**, 16 that used their whole daily budget the day before), a **budget top-up from Pulse** (every change read back from Blinkit before it counts, a mail on each step, revert at midnight or on demand; first live +₹1,000 top-up and revert verified on Blinkit the same day, 7 edge cases regression-tested), and a **placement tracker** (Blinkit most-viewed position, **32k keyword + category rows**, daily/average view, Excel download)
- Built **Ad Campaign ROI** (₹6.2 Cr spend, 3.0x ROAS) and **Inventory** boards for Blinkit + Zepto on Pulse, auto-refreshed within **15 min** of a OneDrive drop or in ~1 min via an in-card **Update data** button (Blinkit ads daily via API), after fixing a **22x stock overcount** (hub stock repeated per city: 2.35 Cr -> 10.56 L units); then made the loader pick inputs by **column headers, not file names** (new portal export layouts accepted as-is), taking inventory from **1 month stale (17 Nov) to current (16 Dec)** across **11,700 city/hub x SKU rows** with stock matching raw files to the unit; on 28 Dec 2026 rebuilt the ROI board as a **self-contained HTML app** (daily run rate, 7-day trend, month-end projection, Brand/Product filters; 345 KB, builds in <1 s), checked against source on **110 filter selections with 0 mismatches**, surfacing **₹58 L of ad spend** hidden by unmapped campaigns; same day rebuilt the **Inventory board** the same way (days of cover, availability, daily sales trend, out-of-stock and under-7-days lists across **136 SKUs x 129 cities**), **96 filter selections, 0 mismatches**; on 29 Dec 2026 made attribution transparent by flagging the **38% of December Blinkit ad spend (₹25.0 L, 44 of 125 campaigns)** that is split across products by estimate rather than reported by the platform
<!--/AUTO-->
