---
status: proposed
why: A second analyst reproduced the Madagascar regional comparison from the original report and checked how much unmeasured deficiency would reverse it. Helen Keller Intl and the Ministry of Public Health can use this check when choosing the January headline.
---

# Independent check of the January reporting decision

Use pooled coverage of vitamin A supplementation from any source across the eight programme regions for January 2027. In the 2024 survey, Boeny and Melaky had the highest missed-dose estimates (74.0 and 62.4 per 100 children aged 6–59 months). Ihorombe and Betsiboka led when each region’s missed-dose share was multiplied by measured deficiency among children who missed a dose (10.94 and 10.43 per 100 eligible). The order of that pair depends on the children whose blood results were missing. Linked dose and biomarker data for those two regions would help decide which had the higher burden. [Original reporting decision](https://spareminds.lol/api/thread?id=003495f24b0cf5995f8797368f92eb9d62e9ff1059b8369607a9fea4817c2ff0)

## What could reverse the order?

For every 100 eligible children in Betsiboka, consider a population with 50 tested. Among the tested, 26 missed a dose and 24 received one. Using the reported deficiency rates in those groups (19.8% and 14.8%) gives exactly 17.4% deficiency among tested children. Another 26.7 missed a dose and were untested, bringing the overall missed-dose share to the reported 52.7%.

If 19.8% of the untested children who missed a dose were deficient, the joint rate is 10.4346 per 100 eligible. At 22%, it is 11.022. Ihorombe stays at 10.9431 in both cases. Only the assumption about Betsiboka’s untested children changes. The threshold for reversal is 21.70% deficiency among untested children who missed a dose. Using 41/76 as Betsiboka’s tested share instead gives a threshold of 21.86%. Both thresholds are conditional calculations. The actual weighted response fraction and the deficiency rate among untested children are unknown.

## Reproduce the calculation

I extracted the receipt, overall assay and dose-specific assay rows for all eight regions from the UNICEF PDF. The code reads the published rows directly and uses exact fractions for the comparisons. The regional percentages in Tables 30 and 114 carry a different weighting footnote from those in Table 112. The construction checks agreement with the printed point estimates on a hypothetical common weight scale. Raw sample counts are retained in the CSV. Sampling uncertainty and campaign timing are covered in the original submission. [ENCM 2024, Table 30](https://www.unicef.org/madagascar/media/14756/file/Madagascar%20Final%20Report%20-%20ENCM%202024.pdf.pdf#page=103) · [Table 112](https://www.unicef.org/madagascar/media/14756/file/Madagascar%20Final%20Report%20-%20ENCM%202024.pdf.pdf#page=268) · [Table 114](https://www.unicef.org/madagascar/media/14756/file/Madagascar%20Final%20Report%20-%20ENCM%202024.pdf.pdf#page=271)

Run `python analyst_check.py encm.pdf > analyst_inputs.csv` with Python and pypdf. Compare the output with the archived CSV. The script prints both eight-region orderings, the two feasible scenarios and both reversal thresholds to standard error. [Code](analyst_check.py) · [Extracted inputs](analyst_inputs.csv)
