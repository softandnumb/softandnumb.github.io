# Supply Chain Health Dashboard

This is an interactive, browser-based dashboard that tracks supplier delivery performance, lead times, and inventory stockout risk—with a demand stress-test slider (`0.8x–1.5x`).

**Live demo:** https://github.com/softandnumb/softandnumb.github.io 

## What It Does
- **Tracks core KPIs:** OTIF rate, average actual lead time, stockout risk SKUs, and total inventory value.
- **Compares shipping speed:** Bar chart showing Planned vs. Actual lead time for each SKU.
- **Tests demand spikes:** Move the slider (`0.8x–1.5x`) to see how stock cover and risk badges (`Healthy`, `Watch`, `At risk`) react.
- **Supports custom data:** Starts with a bundled 6-SKU sample dataset (`sample-data.csv`), lets you upload your own CSV, and includes a **Reset to sample** button.

## How the Math Works
- **Historical & snapshot metrics stay locked:** OTIF rate, Average lead time (`actual_lead_days` weighted equally by SKU), and Total inventory value (`on_hand × unit_cost`) do not change when you move the demand slider.
- **Scenario metrics update live:** Stock cover (days) and Stockout risk SKUs recalculate as demand moves up or down.

## CSV Format
To upload your own file, use a CSV with these exact 9 column headers:
`sku,region,supplier,planned_lead_days,actual_lead_days,on_time_in_full,on_hand,daily_demand,unit_cost`

## Built With
- HTML, CSS, JavaScript
- Chart.js
- GitHub Pages
- GitHub Copilot
- Google Gemini
