# Actuarial BI Architecture & Analytical Methodology

> Technical documentation for the **Misr Life Insurance (`مصر لتأمينات الحياة — EST. 1900`)** Executive BI, Forecasting & Actuarial Audit Dashboard.  
> **Live Application:** [https://misrlife-dashboardd.ai.studio/](https://misrlife-dashboardd.ai.studio/)

---

## 1. Portfolio Data Scope

| Dimension | Coverage |
| :--- | :--- |
| **Total Underwriting Records** | `1,000` policy cohort records (`#1`–`#1000`, `15 / page` ledger) |
| **Policies Sold** | `95,621` active & historical policies |
| **Reporting Horizon** | `2024 – 2026 YTD` (`2024: 98.4M`, `2025: 97.5M`, `2026 YTD: 69.1M EGP`) |
| **Gross Written Premium (GWP)** | `265,077,353 EGP` (`265.08M EGP`, `+12.4%` YoY momentum) |
| **Total Claims Incurred** | `138,475,644 EGP` (`52.24%` Loss Ratio) |
| **Total Operating Costs** | `279.64M EGP` (Claims + Acquisition & Admin Expenses) |
| **Net Profit** | `1,952,193 EGP` (`0.74%` Profit Margin, `+2.4%`) |
| **Compliance Reference** | `REF: ACT-EG-2026-009` · `CERT-2026-009` (`SOLVENCY APPROVED`) |

---

## 2. Core Actuarial Formulas

- **Loss Ratio (%)**
  $$\text{Loss Ratio} = \frac{\text{Total Claims Incurred}}{\text{Gross Written Premium (GWP)}} \times 100 = \frac{138{,}475{,}644}{265{,}077{,}353} \times 100 = 52.24\%$$

- **Combined Ratio (%)**
  $$\text{Combined Ratio} = \frac{\text{Claims} + \text{Underwriting \& Admin Expenses}}{\text{Earned Premium}} \times 100 = 105.49\%$$
  A combined ratio above `100%` signals underwriting pressure before investment income — directly explained by the `Cairo` + `Giza` regional drag (`-953,638 EGP`).

- **Net Profit Margin (%)**
  $$\text{Profit Margin} = \frac{\text{Net Profit}}{\text{GWP}} \times 100 = \frac{1{,}952{,}193}{265{,}077{,}353} \times 100 = 0.74\%$$

- **IBNR Reserve (Incurred But Not Reported)**
  - Projected baseline reserve inside the 4Q Forecasting Lab: **`10.5M EGP`** to cushion late-reporting claims across `Auto`, `Health`, `Life`, `Home`, and `Travel`.

- **Stress & Sensitivity Testing**
  - **Premium Shift:** `-20%` to `+30%`
  - **Claims Shock:** `-15%` to `+25%`
  - **Confidence Interval:** `95% Bound` plotted across `2024-Q1` to `2027-Q2`

---

## 3. Dimensional Model

### Lines of Business (5 Policy Lines)
| Policy Line | Policies | GWP (EGP) | Claims (EGP) | Loss Ratio |
| :--- | :---: | :---: | :---: | :---: |
| **Life** | `19,241` | `71.12M` | `37.95M` | `53.4%` |
| **Health** | `19,303` | `58.54M` | `30.96M` | `52.9%` |
| **Auto** | `19,567` | `55.59M` | `29.43M` | `52.9%` |
| **Home** | `20,050` | `50.60M` | `24.44M` | `48.3%` |
| **Travel** | `17,460` | `29.23M` | `15.70M` | `53.7%` |

### Geographic Regions (5 Regions)
- **Profitable Core (`+2,905,832 EGP`):** `Upper Egypt` (`59.07M EGP` GWP, `22.29%` share, `51.72%` Loss Ratio, `+1,288,485 EGP` net profit / `+2.18%`), `Alexandria`, `Delta`
- **Loss-Making Divergence (`-953,638 EGP`):** `Cairo` & `Giza` combined net loss

### Distribution Channels (5 Channels)
- **Broker:** `54.8M EGP`
- **Branch:** `54.0M EGP`
- **Bancassurance:** `52.7M EGP`
- **Agent:** `52.2M EGP`
- **Online:** `51.5M EGP`

---

## 4. Analytical Modules

1. **Executive Overview:** Real-time underwriting KPIs, monthly GWP trajectory (`25-05`–`26-08`), and policy-line revenue vs. cost comparison.
2. **Regional, Claims & Channel Analytics:** Donut share, claims trendlines, net profit variance by policy, and omnichannel volume balance.
3. **Cost & Digital Productivity:** Stacked cost structure, loss-vs-expense parity, and digital efficiency tiering (`26–50%`, `51–75%`, `>75%`).
4. **AI Actuarial Assistant:** Natural-language diagnostic layer surfacing exact portfolio snapshots, regional loss drivers, and actionable underwriting guidance.
5. **Forecasting & Sensitivity Lab (`4Q / 8Q`):** Forward GWP (`111.2M EGP`), projected profit (`22.6M EGP`), combined ratio (`79.7%`), and interactive shock sliders.
6. **Risk Heatmap:** Cohort-level Combined Ratio matrix flagging outlier spikes (e.g., `Auto #800-751` at `157.9%`, `Travel #950-901` at `140.5%`, `Auto #200-151` at `137.3%`, `Health #300-251` at `132.8%`).
7. **3-Year YoY Comparison:** Multi-year underwriting performance (`2024–2026 YTD`) and ratio evolution.
8. **Underwriting Data Ledger:** Filterable, sortable `1,000`-record table with drill-down inspection.
9. **Executive Actuarial Audit Report:** FRA-compliant (`100% FRA Compliant`) solvency certification pack (`ACT-EG-2026-009`).

---

*Built and documented by [Youssef Elhoseny](https://github.com/yousef2792006-cpu) — Business Intelligence & Data Analytics Portfolio.*
