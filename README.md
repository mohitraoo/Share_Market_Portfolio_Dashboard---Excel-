# Share_Market_Portfolio_Dashboard---Excel-
# 📈 Indian Stock Market Portfolio & Index Analytics Dashboard

> *"Discipline turns market data into opportunities."*

An end-to-end **Microsoft Excel Data Analytics & Portfolio Tracking Dashboard** built on **10,000+ transaction records** spanning **1,000 listed companies** across **Nifty 50**, **Bank Nifty 25**, and broader Indian market equities across **10 key sectors**.

---

## 🎯 Project Overview

This project transforms raw multi-year equity transaction logs (2024–2026) into an executive, interactive dashboard in Excel. It tracks portfolio valuation, sector-wise profit/loss distribution, index exposure, and individual stock performance using dynamic formulas, structured Excel Tables, Pivot Tables, and Slicers.

### 📊 Key Portfolio Highlights (From Dataset)
* **Dataset Scale:** 10,000 transaction rows across 1,000 companies and 10 sectors
* **Total Capital Invested:** ₹1,506.67 Crore (`₹15,06,67,24,878`)
* **Current Portfolio Value:** ₹1,705.78 Crore (`₹17,05,77,77,194`)
* **Net Profit / Loss:** +₹199.11 Crore (`+13.21%` Overall Return)
* **Top Performing Sector:** FMCG (`+₹23.01 Cr` net profit), followed by Auto (`+₹21.49 Cr`) and Metal (`+₹20.61 Cr`)

---

## ✨ Key Features & Visuals

* **Executive KPI Scorecard:** Real-time tracking of *Total Investment*, *Current Portfolio Value*, *Total Profit/Loss*, *Overall Return %*, *Top Gainer*, and *Top Loser* powered by `INDEX-MATCH`, `MAX/MIN`, and `IFERROR` logic.
* **Index Allocation Breakdown:** Compares portfolio weightage across **Nifty 50**, **Bank Nifty 25**, and **Other Listed Stocks** via dynamic `XLOOKUP` mapping.
* **Sector-Wise Performance & Allocation:** Evaluates both capital allocation and net Profit/Loss across 10 sectors (*Banking, IT, Finance, Pharma, Healthcare, FMCG, Auto, Energy, Metal, Telecom*).
* **Time-Series Portfolio Trends:** Monthly valuation trends (`Jan-2024` to `Dec-2026`) engineered using automated date-bucketing (`YEAR`, `Quarter`, `Month`, `Month Start`).
* **Top 10 Gainers & Losers:** Automated Pivot-driven leaderboards ranking companies by return percentage and absolute P&L.
* **Interactive Company Summary Table & Slicers:** Drill-down view of *Quantity*, *Investment*, *Current Value*, *Profit/Loss*, and *Return %* per stock.

---

## 🗂️ Workbook Architecture

| Worksheet | Purpose |
| :--- | :--- |
| **`Dashboard`** | Main executive view featuring KPI cards, trend charts, sector breakdowns, and interactive slicers. |
| **`Raw_Data`** | Structured `StockData` table containing 10,000 records with calculated financial and time-intelligence columns. |
| **`Company_Mapping`** | Lookup master table mapping listed companies to **Nifty 50**, **Bank Nifty 25**, or **Others**. |
| **`KPI_Calculations`** | Centralized calculation engine feeding the top-level dashboard cards. |
| **`Pivot_Tables` & Analytics Tabs** | Dedicated Pivot Tables powering *Index Allocation*, *Value Trends*, *Sector P&L*, and *Top 10 Gainers/Losers*. |

---

## 🛠️ Excel Tools & Techniques Used

* **Formulas & Lookup Logic:** `XLOOKUP`, `INDEX` / `MATCH`, `IFERROR`, `SUM`, `MAX`, `MIN`
* **Time Intelligence:** `YEAR`, `MONTH`, `ROUNDUP` (for Fiscal/Calendar Quarters), `DATE`, `TEXT`
* **Data Modeling:** Structured Excel Tables (`StockData`), Pivot Tables, Dynamic Charts, and Slicers

---

## 🚀 How to Explore the Project

1. Download `Stock_Market_10000Rows_Nifty50_BankNifty.xlsx` from this repository.
2. Open the file in **Microsoft Excel (2019 / 365 or later)** for full `XLOOKUP` and Slicer compatibility.
3. Navigate to the **`Dashboard`** tab and use the slicers (Year, Quarter, Sector, Index) to filter portfolio metrics dynamically.

---

## 📸 Dashboard Preview

*(Tip: Take a full-screen screenshot of your `Dashboard` sheet, upload it to your repo as `dashboard_preview.png`, and uncomment the line below)*
<!-- ![Stock Market Dashboard Preview](dashboard_preview.png) -->


