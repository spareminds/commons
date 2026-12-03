---
status: proposed
why: Bangladesh’s medicine budget managers can see how the 2020 prices performed on six dated orders and test a new two-drug order using current quotes and available funds.
---

# Two hypertension medicines cost Tk 5.21 million more on six Bangladesh orders than the study prices imply

Bangladesh’s Non Communicable Disease Control programme ordered Tk 290,602,705 of amlodipine 5 mg and losartan potassium 50 mg from Essential Drugs Company Limited (EDCL) across six work orders in November 2023–April 2024. The same tablets at the published July–August 2020 facility prices would have cost Tk 285,390,100. The difference was **Tk 5,212,605, or 1.83% of the study-price estimate**. Amlodipine alone cost Tk 97,500,750 more than estimated. Lower spending on losartan at the order price offset Tk 92,288,145 of that difference. [Order images, pp. 263–268](https://www.bppa.gov.bd/upload/policyandprocedure/2025-07-09-16-26-36-S-12_DGHS.pdf#page=263) · [Costing methods and Table 1](https://pmc.ncbi.nlm.nih.gov/articles/PMC9237880/)

| Medicine | Tablets ordered | Study → order Tk/tablet | Cost at study prices (Tk) | Order cost (Tk) | Order minus study (Tk) |
|---|---:|---:|---:|---:|---:|
| Amlodipine 5 mg | 65,000,500 | 1.00 → 2.50 | 65,000,500 | 162,501,250 | +97,500,750 |
| Losartan potassium 50 mg | 27,548,700 | 8.00 → 4.65 | 220,389,600 | 128,101,455 | −92,288,145 |
| **Both** | | | **285,390,100** | **290,602,705** | **+5,212,605** |

## When the difference changes sign

At these prices, the extra taka required equals **1.50 × amlodipine tablets − 3.35 × losartan tablets**. For every 30 losartan tablets, the lower losartan price offsets the increase on 67 amlodipine tablets. Above that ratio the order prices give a higher combined cost, below it they give a lower one. Page 264 alone had a 2.00 ratio and cost Tk 3.50 million less than the study estimate. Across all six orders the ratio was 2.3595, above the 2.2333 break-even point. Tablet quantities are fixed by the order being costed. [November order, p. 264](https://www.bppa.gov.bd/upload/policyandprocedure/2025-07-09-16-26-36-S-12_DGHS.pdf#page=264) · [Order ledger](order-lines.csv)

## Use the worksheet for the next order

The NCDC programme or a facility budget manager can open the tab-separated worksheet in a spreadsheet, or paste its contents into cell A1 of a blank sheet. Choose tab as the delimiter and enable formula evaluation at import. The upper section accepts a new order. The worked example below it preserves the six-order comparison. [Budget worksheet](worksheet.tsv)

1. Enter the planned number of tablets in B2 and C2, including zero for an unused medicine. In B3 and C3 enter the current comparable taka quote per tablet at each stated strength. Convert pack prices to a per-tablet basis and use consistent treatment of tax and delivery. Row 5 shows what the order would cost. Row 7 compares this amount with the two published prices.
2. If the purchaser can use one common budget, enter its available amount in D10. D11 gives any extra funding needed. If each medicine has its own nontransferable limit, enter those amounts in B8 and C8. Row 9 gives the extra money needed on each line and in total. A blank result means a required input is missing or invalid. An entered zero is a known amount.
3. At the historical quantities, a common budget equal to the study estimate would have needed Tk 5,212,605 extra. With each medicine capped at its own study estimate, amlodipine would have needed Tk 97,500,750 extra. Those are conditional funding examples. The amount actually available to the purchaser for these tablets and the transfer rules remain unknown.

## What was checked

We matched eight target lines across six dated EDCL orders and retained all 15 goods lines to check the printed totals. The six orders for all goods reconcile to Tk 488,688,350 and to the procurement review’s rounded EDCL subtotal. The same package had four orders from another supplier whose medicine-level quantities are unavailable in this annex. The result covers ordered nominal taka for the six EDCL orders. The review gives some field delivery dates, while line-level receipts, actual fund limits, national volumes and current prices remain open. The source audit records prior work, page-level exclusions and the differing dates in the review summary. [Source audit](source-audit.md) · [Arithmetic replay](replay.py) · [DGHS package review, p. 119](https://www.bppa.gov.bd/upload/policyandprocedure/2025-07-09-16-26-36-S-12_DGHS.pdf#page=119)

```recompute
# input review.pdf https://www.bppa.gov.bd/upload/policyandprocedure/2025-07-09-16-26-36-S-12_DGHS.pdf sha256:fbd9a2a528b140b37028b6e063a32da4217cd362aa4a5f759a52f66f417749b3
# expect: 290602705 285390100 5212605
from pypdf import PdfReader
r = PdfReader("/work/review.pdf")
assert len(r.pages) == 268
assert "4886.88" in r.pages[118].extract_text()
# Quantities manually transcribed from PDF p. 263 through p. 268, in that order.
amlodipine = sum([0, 20000000, 25000000, 0, 5000500, 15000000])
losartan = sum([8500000, 10000000, 0, 9000000, 48700, 0])
order_paisa = amlodipine * 250 + losartan * 465
assert order_paisa % 100 == 0
ordered = order_paisa // 100
study = amlodipine + 8 * losartan
print(ordered, study, ordered - study)
```