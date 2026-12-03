# P2 — GST & TDS Compliance Workings

Three months of GST returns and a TDS review for the same company, with every purchase invoice checked against GSTR-2B before any credit is claimed.

![ITC reconciliation](images/itc-reconciliation.png)

## What I did

1. Prepared GSTR-1 workings: B2B invoices, credit notes and the HSN summary.
2. Matched all 70 purchase invoices against GSTR-2B and the goods-received register, and decided the eligible credit and claim month for each (Sec 16(2), 17(5)).
3. Prepared GSTR-3B for each month with the head-wise set-off, compared it with GST paid in the books, and computed Sec 50 interest on the shortfall.
4. Reviewed every expense bill for TDS section, rate and threshold; checked deposit dates; computed Sec 201(1A) interest.
5. Prepared the Form 26Q working and reconciled 194Q TDS credits with Form 26AS.

## What the checks found

| Finding | Effect |
|---|---|
| 7 of 70 invoices fail: blocked catering credit, a supplier that never filed, a value mismatch, a GSTIN typo, a January invoice | Credit held or reversed |
| Credit claimed a month before it appeared in 2B | ₹58,264 GST short paid; Sec 50 interest ₹910 |
| Goods received in December but the purchase never booked | Purchase and ₹38,232 credit recorded |
| Consultant and electrical contractor paid without TDS | ₹8,470 borne by the company |
| November TDS deposited late | Sec 201(1A) interest; total ₹2,092 |
| Customer TDS reported wrongly in Form 26AS | Revision requested |

![GSTR-3B working](images/gstr-3b.png)

## Files

- `Milind_P2_GST_TDS_Compliance_Working_Papers.pdf` — key working papers
- `Milind_P2_GST_TDS_Compliance.xlsx` — full workbook with registers, portal data and formulas

*Simulated data; the company is fictional. Rates and thresholds are as assumed for the exercise.*
