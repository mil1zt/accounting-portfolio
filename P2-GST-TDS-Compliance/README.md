# P1 — Quarter-End Close & Reconciliation Pack

A full quarter-end close (Q3 FY 2026-27) for a simulated Hyderabad trading company: from 768 ledger lines to Schedule III financial statements, with every reconciliation tying to zero.

![Bank reconciliation](images/bank-reconciliation.png)

## What I did

1. Built the trial balance from the general ledger and confirmed it balances.
2. Reconciled the bank account, separating timing items (no entry) from errors (entry needed).
3. Reconciled the largest supplier's statement to our ledger.
4. Posted 15 adjusting entries: payroll and expense accruals, day-based prepayments, depreciation, capitalising laptops that had been expensed, a vehicle disposal, inventory at lower of cost and NRV (Ind AS 2), and the tax provision.
5. Aged receivables and payables and tied both to the ledger.
6. Prepared the Statement of Profit & Loss and Balance Sheet in Schedule III format.

## What the reconciliations found

- A ₹5.74 lakh supplier payment recorded twice — confirmed by both the bank and the supplier's statement.
- A ₹3.54 lakh customer receipt the bank had credited but nobody had booked.
- December EMI and bank charges never recorded.
- Car-sale proceeds booked as income instead of a ₹87,671 gain on disposal.

## Results

| | ₹ |
|---|---|
| Revenue (Q3) | 2,40,61,300 |
| Gross margin | 33.6% |
| Profit before tax | 44,91,453 |
| Profit for the period | 33,60,954 |
| Checks passing | 10 of 10 |

![Financial statements](images/financial-statements.png)

## Files

- `Milind_P1_Quarter_End_Close_Working_Papers.pdf` — key working papers
- `Milind_P1_Quarter_End_Close.xlsx` — full workbook with source data and formulas

*Simulated data; the company is fictional.*
