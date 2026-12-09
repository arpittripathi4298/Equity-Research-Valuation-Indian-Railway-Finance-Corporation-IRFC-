# Indian Railway Finance Corporation Ltd (IRFC) — Financial Valuation Model

## 📌 Project Overview
This repository contains a comprehensive equity valuation model for **Indian Railway Finance Corporation Ltd (IRFC)** built in Microsoft Excel (`I R F C.xlsx`). The valuation assesses IRFC's intrinsic and relative value using two primary methodologies suited for financial institutions and NBFCs:
1. **Comparable Company Analysis (CCM)** — Relative valuation using P/B and P/E multiples.
2. **Dividend Discount Model (DDM)** — Intrinsic valuation using both Normal Year and Mid-Year discounting conventions, complete with sensitivity analysis.

---

## 📊 Valuation Summary

*All monetary values are in ₹ Crores (except per-share data).*

| Valuation Methodology | Metric / Convention | Implied Equity Value | Implied Share Price | Current Share Price | Status |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **Comparable Company Model (CCM)** | P/B Multiple (`1.49x` Avg) | ₹84,804 | **₹65** | ₹80 | *Premium* |
| **Comparable Company Model (CCM)** | P/E Multiple (`9.06x` Avg) | ₹63,525 | **₹49** | ₹80 | *Premium* |
| **Dividend Discount Model (DDM)** | Normal Year Convention | ₹92,800 | **₹71** | ₹80 | *Premium* |
| **Dividend Discount Model (DDM)** | Mid-Year Convention | ₹94,416 | **₹72** | ₹80 | *Premium* |

> **Key Takeaway:** Across both relative (CCM) and intrinsic (DDM) valuation frameworks, IRFC's current market price of **₹80** is trading at a **premium** to its estimated fair value range of **₹49 – ₹72**.

---

## 🔍 Methodology & Visuals

### 1. Comparable Company Analysis (CCM)
IRFC is benchmarked against key listed PSU infrastructure financing peers: **PFC, REC, HUDCO, and IREDA**.
* **IRFC Baseline:** Market Cap of ₹1,03,986 Cr | Net Debt of ₹4,35,493 Cr | Shareholders' Equity of ₹56,749 Cr | Net Profit of ₹7,009 Cr | Outstanding Shares: 1,307 Cr.
* **Peer Multiples (Average):** P/B of `1.49x` (Median: `1.25x`) and P/E of `9.06x` (Median: `6.40x`).

---

### 2. Dividend Discount Model (DDM)
A 10-year multi-stage Dividend Discount Model is used to project future dividend cash flows (growing from ₹2,783 Cr in Year 1 to ₹8,830 Cr in Year 10) and discount them back to present value.

* **Cost of Equity ($K_e$) Assumptions (CAPM):**
  * Risk-Free Rate ($R_f$): `7.3%`
  * Market Return ($R_m$): `10.0%`
  * Beta ($\beta$): `1.36`
  * **Cost of Equity ($K_e$):** `11.0%`
* **Terminal Growth Rate:** `6.00%`
* **Sensitivity Analysis:** Evaluates implied share prices across varying Cost of Equity rates and Terminal Growth Rates (`5.00%` to `8.00%`) for both Normal Year and Mid-Year conventions.

## ⚠️ Disclaimer
*This financial model and analysis are created strictly for educational and informational purposes. They do not constitute financial, investment, or trading advice. Always conduct your own research or consult a certified financial advisor before making investment decisions.*
