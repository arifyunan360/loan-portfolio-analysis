## Data Dictionary

The dataset is a monthly snapshot of a company's microfinance loan portfolio. Each row represents one active loan in the portfolio at a specific observation date.

| Column | Type | Description |
|--------|------|-------------|
| `loan_id` | STRING (hashed) | Unique identifier of the loan, hashed for anonymisation |
| `branch_id` | STRING (hashed) | Identifier of the branch where the loan originated |
| `group_id` | STRING (hashed) | Identifier of the borrower group, if applicable (null for individual loans) |
| `agent_id` | STRING (hashed) | Identifier of the agent responsible for loan origination |
| `loan_kind` | INTEGER | Loan type indicator (1 = main product, 2 = alternative product) |
| `disbursed_date` | DATE | Date when the loan was disbursed to the customer |
| `tenor` | INTEGER | Loan tenor (duration) in weeks |
| `credit_grade` | STRING / INTEGER | Internal credit grade assigned at origination. Lower/higher values indicate different risk levels depending on grading scheme |
| `purpose` | STRING | Declared purpose of the loan |
| `sector` | STRING | Economic sector associated with the loan or borrower activity |
| `principal_amount` | NUMERIC | Original principal amount disbursed for the loan |
| `installment_amount` | NUMERIC | Scheduled installment amount per repayment period |
| `outstanding_amount` | NUMERIC | Remaining unpaid principal balance as of the cutoff date |
| `cutoff_date` | DATE | Observation date when loan performance is measured |
| `dpd` | INTEGER | Days Past Due as of the cutoff date. A value of 0 indicates no delinquency |

---

## Dataset Summary

| Property | Value |
|----------|-------|
| Observation period | January to December 2021 (12 monthly snapshots) |
| Disbursement period | January 2018 to December 2021 |
| Total rows | 675,395 |
| Unique loans | 76,048 |
| Reference snapshot | December 2021 (IDR 167.69 Bn total outstanding) |

---

## Using a Substitute Dataset

If you want to run this notebook with a different loan portfolio dataset, your CSV should include at minimum: `loan_id`, `disbursed_date`, `cutoff_date`, `dpd`, `outstanding_amount`, `principal_amount`, and `credit_grade`. The notebook's feature engineering cell will derive all other variables from these.
