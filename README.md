# Intrinsic Valuation of Agthia Group PJSC (ADX: AGTHIA)

[![Valuation](https://img.shields.io/badge/Call-HOLD-amber)]()
[![Weighted Value](https://img.shields.io/badge/Weighted%20Value-AED%203.61-1B365D)]()
[![Market Price](https://img.shields.io/badge/ADX%20Price%20(15%20Oct%202026)-AED%203.17-DC2626)]()
[![Model](https://img.shields.io/badge/Excel%20Model-14%20Tabs%20%7C%20716%20Formulas-0D9488)]()

Fundamental, multi-method equity valuation of **Agthia Group PJSC** (`ADX: AGTHIA`), a leading Abu Dhabi–listed food and beverage group, built from audited **FY2023–FY2025** financial statements and UAE/global market inputs.

> **Disclaimer:** This repository is an independent **educational portfolio project** prepared for analytical demonstration only. It does **not** constitute investment, financial, or legal advice.

---

## Executive Summary

Using three independent intrinsic valuation models with equal weights (**1/3 each**), I estimate a weighted intrinsic value of **AED 3.61 per share**, representing **+13.9%** upside versus the **AED 3.17** delayed ADX closing price (15 October 2026). Because this sits inside the **±15% hold band (AED 2.69 – AED 3.65)**—and a +1 percentage-point rise in WACC eliminates the upside—the recommendation is **HOLD**.

| Valuation Method | Value per Share (AED) | vs. Market Price (AED 3.17) | Weight | Key Driver |
| :--- | :---: | :---: | :---: | :--- |
| **Two-Stage DDM** | 3.53 | +11.2% | 33.3% | Caps DPS growth at 5.0% given FY2025 payout of 215% of EPS |
| **FCFF / DCF** | 4.07 | +28.4% | 33.3% | Assumes EBITDA margin recovers from 9.5% to 12.5% (78% of EV in TV) |
| **Residual Operating Income (ROPI)** | 3.23 | +2.0% | 33.3% | Anchored on goodwill-heavy book NOA (AED 4.21bn); cautious on growth |
| **Weighted Intrinsic Value** | **3.61** | **+13.9%** | **100%** | **Inside ±15% hold band → HOLD** |

![Valuation Summary](assets/agthia_valuation_summary.png)

### Thesis in Three Points
1. **Not optically expensive:** Trailing dividend yield is **7.0%** (22.1 fils DPS at AED 3.17), and EV/FY2025 EBITDA of **9.1x** trades below GCC peers **Almarai (10.1x)** and **Savola (12.4x)**.
2. **FY2025 earnings broke:** Group net profit fell from **AED 321.8m** to **AED 100.6m** (−69%); EPS was **10.3 fils** versus a **22.1 fils** dividend (**215%** payout). Receivable allowances jumped to **AED 124.1m**, and goodwill equals **AED 1,913.4m (30.3% of total assets)**.
3. **Upside hinges on margin recovery:** If steady-state EBITDA margin stalls at **11.0%** instead of **12.5%**, implied DCF drops to **AED 2.98** (below market price). Wait for two quarters of margin recovery (≥12%) before upgrading to Buy.

---

## Sensitivity Analysis

![DCF Sensitivity Heatmaps](assets/agthia_sensitivity_heatmap.png)

* **WACC ±1% (g = 2.5%):** DCF swings from **AED 5.48** (6.72%) down to **AED 3.11** (8.72%) — a **−23.6%** drop on +1% WACC alone.
* **EBITDA margin vs. RONIC:** At a **10.0%** margin and **12.0%** RONIC, DCF drops to **AED 2.26**; at **13.5%**, it rises to **AED 4.79**.

---

## Key Cost of Capital & Data Inputs

| Input | Value | Source |
| :--- | :---: | :--- |
| Shares Outstanding | 831.156 million | Agthia Integrated Report 2025 (Note 19) |
| Risk-Free Rate ($R_f$) | 5.05% | UAE Federal T-Bond (Jan 2031), Oct 2026 auction (MoF / WAM) |
| Equity Risk Premium (ERP) | 4.87% | Damodaran (Jan 2026): 4.23% mature + 0.64% UAE CRP |
| Re-levered Beta ($\beta_L$) | 0.944 | Damodaran global Food Processing ($\beta_U$ = 0.56, 1,450 firms) |
| Cost of Equity ($K_e$, CAPM) | 9.64% | $5.05\% + 0.944 \times 4.87\%$ |
| After-Tax Cost of Debt ($K_d$) | 5.17% | 5.68% pre-tax × (1 − 9% UAE corporate tax) |
| **WACC (Market Weights)** | **7.72%** | 57.1% Equity (AED 2,634.8m) / 42.9% Debt (AED 1,982.8m) |
| Effective EBIT Tax Rate (DCF) | 21.0% | 3-year average group effective tax rate incl. foreign subsidiaries |
| Terminal Growth ($g$) | 2.5% | Conservative long-run rate below ~3% UAE GDP ceiling and $R_f$ |

*Note: Agthia's raw regression betas (0.14–0.28) were excluded as unreliable due to thin ADX trading and ADQ controlling ownership—they would imply a $K_e$ below the 7.0% dividend yield.*

---

## Repository Structure

```text
agthia-group-intrinsic-valuation/
├── README.md
├── Agthia_Group_Valuation_Model.xlsx     # 14-tab dynamic Excel workbook (716 formulas, 0 errors)
├── Agthia_Group_Valuation_Report.pdf     # Full written valuation report (exported from .docx)
└── assets/
    ├── agthia_valuation_summary.png      # Valuation range comparison vs. ADX price & HOLD band
    └── agthia_sensitivity_heatmap.png    # WACC/g and Margin/RONIC sensitivity heatmaps
```

---

## Excel Model Architecture (`Agthia_Group_Valuation_Model.xlsx`)

14 linked tabs, **716 live Excel formulas**, **0 formula errors**, and **2 embedded charts**:

1. **`Cover`** — Executive snapshot of results, recommendation, and key inputs.
2. **`RequiredData`** — Summary input table linked directly to official disclosures.
3. **`Data`** — Audited FY2023–FY2025 income statement, balance sheet, and cash flow data (`AED '000`).
4. **`Reformulated`** — Operating vs. financing reformulation (associates separated as non-operating).
5. **`Assumptions`** — Centralized forecast drivers (revenue growth, EBITDA margin, NWC, capex, leases, tax, RONIC).
6. **`WACC`** — CAPM cost of equity, after-tax cost of debt, and market-weighted WACC.
7. **`DDM`** — Two-stage Dividend Discount Model with embedded chart.
8. **`DCF`** — Two-stage unlevered FCFF valuation with value-driver terminal value & EV-to-equity bridge.
9. **`ROPI`** — Residual Operating Income model anchored on opening NOA (ex-associates).
10. **`Reconcile`** — Composite weighting, implied multiples, recommendation rule, and comparison chart.
11. **`Bridge`** — Decomposition explaining the AED 0.84 gap between DCF and ROPI.
12. **`Sensitivity`** — Four dynamic two-way sensitivity tables (WACC/g, Ke/g, WACC/RNOA, Margin/RONIC).
13. **`Peers`** — GCC food-sector trading multiples cross-check (Almarai `2280`, Savola `2050`).
14. **`Sources`** — Full APA 7th reference list with official investor-relations and market-data links.

---

## Key Limitations

* **Terminal-value concentration:** 78% of DCF enterprise value sits in the terminal value.
* **Unaudited "underlying" profit:** Management reports AED 239.8m underlying profit vs. AED 100.6m audited group profit without a full line-by-line reconciliation; this model uses strictly **audited figures**.
* **Multi-country exposure & data timing:** Operating exposure spans Egypt, Jordan, Saudi Arabia, Turkey, Kuwait, and Oman while ERP uses the UAE baseline (adding +1% ERP raises $K_e$ to 10.59%). Balance sheet date is 31 Dec 2025 vs. delayed ADX quote of 15 Oct 2026.

---

## Author

**Abdulla Alshehhi** — Business Analytics (BSBA)  
GitHub: [@abh14a](https://github.com/abh14a)
