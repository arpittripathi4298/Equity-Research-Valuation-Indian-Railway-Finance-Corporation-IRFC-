# 📊 Equity Research & Valuation: Indian Railway Finance Corporation (IRFC)
## 📌 Executive Summary
This repository contains a comprehensive intrinsic and relative valuation model for **Indian Railway Finance Corporation Ltd. (IRFC)**, the dedicated financing arm of Indian Railways. Utilizing a multi-stage **Dividend Discount Model (DDM)**, **Comparable Companies Analysis (CCM)**, and **CAPM-based Beta estimation**, this project evaluates IRFC’s fair value against its Current Market Price (CMP) of **₹80**.

---

## 🎯 Valuation Football Field & Key Takeaways

| Methodology | Basis / Assumptions | Implied Share Price | Valuation Verdict |
| :--- | :--- | :---: | :---: |
| **DDM (Base Case)** | $K_e = 11.0\%$, Terminal Growth ($g$) = $6.0\%$ | **₹99** | 🟢 **Undervalued** (+23.8% Upside) |
| **DDM (Bear Case)** | $K_e = 11.0\%$, Terminal Growth ($g$) = $5.0\%$ | **₹84** | 🟢 **Undervalued** (+5.0% Upside) |
| **DDM (Bull Case)** | $K_e = 11.0\%$, Terminal Growth ($g$) = $7.0\%$ | **₹120** | 🟢 **Undervalued** (+50.0% Upside) |
| **Comparable (P/B)** | Peer Median P/B Multiple ($1.25\text{x}$) | **₹65** | 🔴 **Trading at Premium** |
| **Comparable (P/E)** | Peer Median P/E Multiple ($6.40\text{x}$) | **₹49** | 🔴 **Trading at Premium** |

> **Investment Thesis:** While IRFC trades at a relative premium to PSU NBFC peers (PFC, REC, HUDCO, IREDA) due to its sovereign-backed, zero-NPA business model, intrinsic valuation via DDM indicates the stock is **undervalued at ₹80** with a base-case target of **₹99**.

---

## ⚙️ Financial Modeling Architecture

### 1. Systematic Risk & Cost of Equity ($\beta$ & CAPM)
* **Benchmark:** NIFTY 500 (5-Year Weekly Historical Returns).
* **Raw Beta ($\beta$):** $1.55$ | **Adjusted Levered Beta:** $1.36$ | **Unlevered Beta:** $0.26$
* **Cost of Equity ($K_e$):** **$11.0\%$** (derived using Risk-Free Rate $R_f = 7.3\%$ and Expected Market Return $R_m = 10.0\%$).

### 2. Dividend Discount Model (DDM)
* Built a 10-year explicit dividend forecast discounted at $K_e = 11.0\%$.
* **PV of Explicit Dividends:** ₹86,134 Cr | **Intrinsic Equity Value:** ₹1,28,918 Cr.
* Performed sensitivity/scenario analysis across terminal growth rates ($5.0\% - 7.0\%$).

### 3. Comparable Companies Analysis (CCM)
* Benchmarked against key Indian PSU financial institutions: **PFC, REC, HUDCO, and IREDA**.
* Evaluated Enterprise Value and Equity Value using peer median multiples ($1.25\text{x}$ P/B and $6.40\text{x}$ P/E).
---

## ⚠️ Disclaimer
*This financial model is developed strictly for educational and equity research portfolio purposes. It does not constitute investment advice.*
