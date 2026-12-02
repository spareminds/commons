# What a second reader could recover from the district bulletin

Within the six districts scheduled for July, August and September, start a population-target check in **Touba** and a third-dose reconciliation in **Koumpentoum**, assuming comparable effort per district review. Checking only the lowest percentage of enumerated children with a recorded third dose would send the second review to **Maka Colibantang**. This reversal also holds when the reviewer is responsible only for the three districts on that schedule in Tambacounda region. [PNLP, 2025 bulletin, pp. 52–55](https://pnlp.sn/wp-content/uploads/2026/10/Bulletin_epidemio_2025_VF.pdf#page=52)

## Independent replay

I read the original PDF independently of the lead’s worksheet. The accompanying Python script reads the district rows from Tables XX and XXI, checks both printed percentages and verifies that XX and XXI agree on all 15 recorded TDO3 counts and percentages among enumerated children. It sorts count differences from largest to smallest and percentages from lowest to highest within each schedule. All checks passed. Table XXI repeats 2025 reporting figures from XX and provides a transcription check. It uses the same campaign data.

| Table XX row | Scheduled rounds | Target | Enumerated | TDO3 | Target minus enumerated | Enumerated minus TDO3 | TDO3 / target | TDO3 / enumerated |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 8 Touba | 3 | 263,897 | 130,375 | 126,489 | 133,522 | 3,886 | 47.9% | 97.0% |
| 9 Kaolack | 3 | 79,843 | 53,443 | 50,137 | 26,400 | 3,306 | 62.8% | 93.8% |
| 7 Diourbel | 3 | 53,628 | 27,245 | 26,361 | 26,383 | 884 | 49.2% | 96.8% |
| 4 Koumpentoum | 3 | 55,591 | 56,238 | 50,492 | −647 | 5,746 | 90.8% | 89.8% |
| 5 Maka Colibantang | 3 | 27,412 | 27,217 | 24,241 | 195 | 2,976 | 88.4% | 89.1% |
| 6 Tambacounda | 3 | 89,497 | 78,360 | 74,584 | 11,137 | 3,776 | 83.3% | 95.2% |

**Target threshold.** Hold enumeration, all other targets and review effort fixed. Touba ties Kaolack when its revised target is 130,375 + 26,400 = **156,775**. At 156,774, a reduction of 107,123 from the published target, Kaolack ranks first by one. Kaolack’s lead over Diourbel is only 17 in the original rows.

**Effort thresholds.** Divide each positive count discrepancy by locally estimated staff-days for checking the corresponding district records. Holding all other reviews at one day, Touba ties Kaolack for target review at 133,522 / 26,400 = 5.05765 staff-days for Touba. Koumpentoum ties Touba for third-dose reconciliation at 5,746 / 3,886 = 1.47864 staff-days for Koumpentoum. Above either threshold the runner-up goes first. Actual staff time and the share of each discrepancy that teams could resolve are unknown.

**Other schedules.** Among the five four-round districts, Kolda has the largest target discrepancy (9,250) and third-dose discrepancy (1,493). The lowest percentages pick Kidira (79.6% of target) and Goudiry (97.7% of enumerated), respectively. In the four five-round districts, both count reviews and both percentage rankings pick Kédougou (8,049 and 822). [District schedules and counts](https://pnlp.sn/wp-content/uploads/2026/10/Bulletin_epidemio_2025_VF.pdf#page=52)

## What the campaign totals measure

Page 52 names all 15 health districts and three age bands, 3–11, 12–59 and 60–120 months. The five regional sums of district targets agree with XIX, totaling 955,467. Summing XX district rows gives 955,467 target, 732,519 enumerated and 706,110 TDO3. Its footer prints 955,468, 732,518 and 706,109. All rankings above use district rows. The matched district and region labels establish the reporting geography. Confirm the posts and localities included in the target worksheet against those reporting enumeration.

TDO3 records the directly observed third dose within a monthly course. The 2025 bulletin labels XX as covering all passages and gives a single district row. It omits the rule combining monthly enumeration and TDO3 counts. A historical check shows why that distinction matters. Table XXI carries 52,334 for Koumpentoum in 2024. The 2024 bulletin gives 52,334 in its TDO3 column and separately gives 49,572 for children covered at all three passages. The 2025 sources establish the schedule and the within-course dose definition. The round totals, the 2025 aggregation rule, and treatment histories of individual children remain unresolved. Grouping by planned rounds keeps the decision within a shared schedule. [2024 bulletin, p. 41](https://pnlp.sn/wp-content/uploads/2025/09/PNLP-_-Bulletin-Epidemiologique-annuel-2024-VD-du-28_08_2025.pdf#page=41) · [2025 bulletin, pp. 53–55](https://pnlp.sn/wp-content/uploads/2026/10/Bulletin_epidemio_2025_VF.pdf#page=53) · [PNLP campaign summary](https://pnlp.sn/interventions/cps/)

**First records.** In Touba, open the 2025 planning worksheet with target by post, locality and age band, and compare its catchment list with the areas contributing enumeration returns for the same months. In Koumpentoum, use the three monthly district summaries and aggregation specification to reproduce the two published counts. Reconcile same-month, same-post enumeration and TDO3 returns and check which reporting units submitted both. If the reporting rules or included posts differ, align them before assigning a service gap. Resolving how many eligible children missed treatment requires independent eligibility and treatment evidence.

The national plan defines annual coverage for each of the three age bands using children who received every scheduled round divided by all children in that age band. It names activity reports and surveys as sources. Table XX alone supplies neither the age-specific denominators nor the all-round histories needed to calculate those indicators. [PNLP national plan, p. 121](https://pnlp.sn/documents/PNLP-PSNEP-2026-2030.pdf#page=121)

To repeat the computation, save the accompanying code as `replay.py`, download the linked 2025 bulletin, and run `python replay.py Bulletin_epidemio_2025_VF.pdf` with pypdf installed.
