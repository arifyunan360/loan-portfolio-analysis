# Loan Portfolio Delinquency Analysis

A end-to-end data science project analysing a microfinance loan portfolio to identify credit risk concentration, prioritise the most critical business issue, and quantify the financial cost of inaction over a 12-month horizon.

---

## Project Overview

This project works through four analytical questions on a real-world loan portfolio dataset:

| Question | Focus |
|----------|-------|
| **Q1 — Identify Issues** | Explore portfolio performance, customer behaviour, and operational patterns to surface business issues and opportunities |
| **Q2 — Prioritise** | Apply a weighted scoring framework to select the single most important issue |
| **Q3 — Justify the Priority** | Quantify financial exposure, assess urgency, and articulate what is at risk |
| **Q4 — Do-Nothing Projection** | Build a 12-month forward model to estimate the cost of inaction |

### Key Findings

- **26.2% of the portfolio (IDR 43.96 Bn)** was more than 90 days overdue as of December 2021
- PAR90 worsened every single month of 2021, rising **+8.5 percentage points** with no reversal
- Group loans carry **twice the delinquency rate** of individual loans (52.8% vs 26.9%)
- Branch-level delinquency ranges from **0% to 96.8%**, indicating severe network inconsistencies
- Under a do-nothing scenario, the portfolio is projected to generate a **net loss every month of 2022**, totalling IDR -12.4 Bn over 12 months

---

## Repository Structure

```
loan-portfolio-analysis/
│
├── Loan_Portfolio_Analysis.ipynb   # Main analysis notebook
├── requirements.txt                # Python dependencies
├── README.md                       # This file
│
└── data/
    └── README.md                   # Data dictionary and sourcing instructions
```

---

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/your-username/loan-portfolio-analysis.git
cd loan-portfolio-analysis
```

### 2. Create a virtual environment (recommended)

```bash
python -m venv venv
source venv/bin/activate        # macOS / Linux
venv\Scripts\activate           # Windows
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Add the dataset

Place the file `loan_data.csv` inside the `data/` folder, then update the data loading cell in the notebook:

```python
# Change this line in the Setup cell
df = pd.read_csv('loan_data.csv')

# To this
df = pd.read_csv('data/loan_data.csv')
```

See `data/README.md` for the full data dictionary.

### 5. Run the notebook

```bash
jupyter notebook Loan_Portfolio_Analysis.ipynb
```

Or open it directly in JupyterLab, VS Code, or any compatible environment.

---

## Dependencies

| Library | Purpose |
|---------|---------|
| `pandas` | Data loading, manipulation, and aggregation |
| `numpy` | Numerical operations and array handling |
| `matplotlib` | All data visualisations |

See `requirements.txt` for pinned versions.

---

## Notebook Structure

```
1. Setup and Data Loading
   └── Imports, global plot theme, data ingestion

2. Feature Engineering
   └── DPD bucket labels, derived ratios, snapshot references

3. Identify Business Issues and Opportunities
   ├── Portfolio overview dashboard (6-panel)
   ├── Risk concentration deep-dive (6-panel)
   ├── Growth and operational patterns (6-panel)
   └── Summary: ranked issues and opportunities

4. Prioritisation and Business Impact
   ├── Weighted scoring scorecard
   ├── Financial exposure quantification
   ├── PAR trend and provisioning waterfall
   └── Competitive exposure comparison

5. Do-Nothing Scenario Model
   ├── OLS trend extrapolation (Dec 2021 base)
   ├── 12-month projections by DPD bucket
   ├── Net income impact waterfall
   └── Assumptions, limitations, and conclusion
```

---

## Methodology Notes

**Provisioning schedule** used: 10% (1-30 DPD) / 30% (31-90 DPD) / 50% (91-180 DPD) / 100% (>180 DPD) — standard microfinance benchmark. Replace with company-specific loss rates for production use.

**Do-nothing projection** uses OLS linear regression on 12 months of observed 2021 data per DPD bucket. All financial figures reference the **December 2021 snapshot** as a single point-in-time basis (total outstanding: IDR 167.69 Bn).

---

## Disclaimer

This analysis was conducted on anonymised portfolio data as part of a data science case study. All figures are point-in-time estimates based on available data. They do not constitute financial advice or regulatory guidance.