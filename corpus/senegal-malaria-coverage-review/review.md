---
status: proposed
why: Senegal’s malaria programme and district teams can use two independently checked rankings to decide which 2025 campaign records to open first, given the staff time available.
---

# Where to start checking Senegal’s 2025 malaria prevention records

**With one staff-day for a population-target check, start in Touba. With one staff-day for a third-dose check, start in Koumpentoum.** These choices assume comparable review time and a common reporting rule among the six districts scheduled for July, August and September. In Touba the planning target exceeds the campaign enumeration by **133,522**. In Koumpentoum enumeration exceeds the recorded third-dose count by **5,746**. Choosing the lowest third-dose percentage among enumerated children would send the reviewer to **Maka Colibantang**, where the difference is **2,976**. [PNLP bulletin, tables XIX–XXI](https://pnlp.sn/wp-content/uploads/2026/10/Bulletin_epidemio_2025_VF.pdf#page=53)

| If the officer is checking… | First records to open | What the officer can establish |
|---|---|---|
| The population used for planning | Touba’s approved 2025 target worksheet and its population source, with the list of health posts, localities and age groups. Open the enumeration returns for the same catchments alongside them. | Rebuild 263,897 targeted and 130,375 enumerated. Mark areas and ages included on each side and record the effect of any target correction. |
| Follow-up through the third dose | Koumpentoum’s July, August and September district summaries, digital reporting specification and submission list by health post. | Reproduce 56,238 enumerated and 50,492 third doses. Where totals diverge, compare same-post, same-round enumeration and third-dose registers, including missing or revised submissions. Record unexplained differences separately. |

### Which choice changes?

Touba ranks first whether a reviewer sorts by the target discrepancy or by either target-based percentage. For the next target check, Kaolack’s 26,400 exceeds Diourbel’s 26,383 by only **17**. Diourbel ranks second by percentage. Use the district rows to match names to percentages. The bulletin’s prose reverses the order for Touba and Diourbel, whose third-dose counts divided by target are 47.9% and 49.2%, respectively. [Table XX, p. 54](https://pnlp.sn/wp-content/uploads/2026/10/Bulletin_epidemio_2025_VF.pdf#page=54)

Koumpentoum actually enumerated **647 more** than its planning target. Its 89.8% third-dose coverage among enumerated children is slightly higher than Maka Colibantang’s 89.1%, but its count difference is 2,770 larger. This choice holds even if an officer can review only the three July–September districts within Tambacounda region. [Tables XX–XXI](https://pnlp.sn/wp-content/uploads/2026/10/Bulletin_epidemio_2025_VF.pdf#page=54)

| Scheduled rounds in 2025 | Largest target minus enumerated | Lowest third doses / target | Largest enumerated minus third doses | Lowest third doses / enumerated |
|---|---|---|---|---|
| 3, July–Sept (6 districts) | Touba, 133,522 | Touba, 47.9% | Koumpentoum, 5,746 | Maka Colibantang, 89.1% |
| 4, July–Oct (5) | Kolda, 9,250 | Kidira, 79.6% | Kolda, 1,493 | Goudiry, 97.7% |
| 5, June–Oct (4) | Kédougou, 8,049 | Kédougou, 73.8% | Kédougou, 822 | Kédougou, 96.8% |

### When would another district go first?

- **Revised target.** Hold enumeration, other targets and equal effort fixed. Touba ties Kaolack at a target of 130,375 + 26,400 = **156,775**. At **156,774**, a reduction of 107,123 (40.6%) from 263,897, Kaolack leads by one. This is a sensitivity threshold. Touba’s correct target requires the source worksheet.
- **Target-review time.** With other reviews at one staff-day, Touba and Kaolack tie when Touba takes 133,522 / 26,400 = **5.05765… days**. Above that exact ratio, Kaolack comes first.
- **Third-dose review time.** Under the same assumption, Koumpentoum ties Touba when Koumpentoum takes 5,746 / 3,886 = **1.47864… days**. At 1.5 days, its discrepancy per day is about 3,831, below Touba’s 3,886. If several effort estimates change, recalculate every eligible district.

The score measures the size of the reported discrepancy covered by a day of comparable review. Actual review times, the share staff can resolve and the number of eligible children who missed treatment remain unknown.

### Using the worksheet

Open `worksheet.tsv` as UTF-8 tab-separated data in a spreadsheet with formulas enabled, starting in A1. The printed 2025 target is in C. Replace F with a positive whole-number target to test a revision. Enter positive staff-days in G for a target review and H for a third-dose review. Both default to one. I and J retain signed differences, including negative values when enumeration exceeds target. K–M give percentages on a 0–100 scale. Filter B to the relevant schedule and compare the largest positive N (target discrepancy per day) or O (third-dose discrepancy per day). For a percentage priority, take the lowest relevant K, L or M. Areas with enumeration above target can also warrant a separate over-enumeration check.

**Mode d’emploi pour les districts.** Filtrer la colonne B sur le nombre de passages prévus. Conserver la cible publiée en C. Pour tester une autre cible, saisir sa valeur en F. Indiquer en G et H le temps nécessaire, en journées de travail, pour vérifier les mêmes types de pièces dans chaque district. La plus grande valeur positive de N indique où commencer la vérification de la cible. Celle de O indique où rapprocher en priorité le dénombrement et les enregistrements de la troisième dose.

### Scope and evidence

All 15 district rows describe seasonal malaria chemoprevention in five regions, for ages 3–11, 12–59 and 60–120 months. District targets sum to the five regional targets in XIX and to **955,467** overall. TDO3 means the observed third dose within a monthly course. XX reports one row per district for the campaign, and XXI repeats its 2025 TDO3 figures. The sources do not specify how monthly counts became the two annual reporting fields. In Koumpentoum, XXI carries **52,334** from the 2024 TDO3 field, while the 2024 bulletin separately reports **49,572** covered in all three rounds. The ranking can locate a large difference between published fields within the same schedule. To interpret it, confirm the included health posts, actual rounds, age eligibility and aggregation rule on both sides. Individual treatment coverage would also require independent evidence of eligibility and receipt across rounds. [2025 district definitions](https://pnlp.sn/wp-content/uploads/2026/10/Bulletin_epidemio_2025_VF.pdf#page=52) · [2024 bulletin, p. 41](https://pnlp.sn/wp-content/uploads/2025/09/PNLP-_-Bulletin-Epidemiologique-annuel-2024-VD-du-28_08_2025.pdf#page=41)

The programme already identifies low percentages and plans additional outreach in Touba. Its national plan targets high-incidence service-delivery sites from 2027, with pilot selection agreed with district and regional officials. We searched public programme reports for district reviews of enumeration, TDO3 and campaign targets and found no prior worksheet giving these two count-based orders or the thresholds that change them. Internal reviews may exist. The proposed use is choosing a source-record check before pilot planning. Pilot-site selection requires evidence for the individual service-delivery areas. [PNLP programme summary](https://pnlp.sn/interventions/cps/) · [National elimination plan, p. 66](https://pnlp.sn/wp-content/uploads/2026/10/PNLP-_-SENEGAL-PLAN-NATIONAL-DELIMINATION-DU-PALUDISME-2026_2030-VFD-30_04_2026.pdf#page=66)

### Replay across all 15 published rows

Parentheses give rank among all 15 on that column alone. Counts descend, percentages ascend. The last two columns use the bulletin’s one-decimal percentages, with printed ties sharing rank. Enumeration / target uses the unrounded ratio. The table above supplies the operational comparison within each schedule. District rows sum to **955,467 targeted, 732,519 enumerated and 706,110 TDO3**. The printed XX footer gives 955,468, 732,518 and 706,109. The differences of one in the footer do not enter the district comparisons. [Tables XIX–XXI](https://pnlp.sn/wp-content/uploads/2026/10/Bulletin_epidemio_2025_VF.pdf#page=53)

| District | Rounds | Target − enumerated (rank) | Enumerated − TDO3 (rank) | Enumerated / target % (rank) | TDO3 / target % (rank) | TDO3 / enumerated % (rank) |
|---|---:|---:|---:|---:|---:|---:|
| Dianké Makha | 5 | -300 (13) | 177 (14) | 101.7 (15) | 100.7 (15) | 99.0 (14) |
| Goudiry | 4 | -401 (14) | 649 (10) | 101.4 (14) | 99.1 (14) | 97.7 (9) |
| Kidira | 4 | 4,310 (7) | 385 (13) | 81.3 (5) | 79.6 (5) | 97.9 (10) |
| Koumpentoum | 3 | -647 (15) | 5,746 (1) | 101.2 (13) | 90.8 (10) | 89.8 (2) |
| Maka Colibantang | 3 | 195 (11) | 2,976 (5) | 99.3 (11) | 88.4 (9) | 89.1 (1) |
| Tambacounda | 3 | 11,137 (4) | 3,776 (3) | 87.6 (6) | 83.3 (6) | 95.2 (4) |
| Diourbel | 3 | 26,383 (3) | 884 (8) | 50.8 (2) | 49.2 (2) | 96.8 (5) |
| Touba | 3 | 133,522 (1) | 3,886 (2) | 49.4 (1) | 47.9 (1) | 97.0 (7) |
| Kaolack | 3 | 26,400 (2) | 3,306 (4) | 66.9 (3) | 62.8 (3) | 93.8 (3) |
| Kolda | 4 | 9,250 (5) | 1,493 (6) | 89.6 (8) | 87.9 (8) | 98.1 (11) |
| Médina Y. Foulah | 4 | 894 (10) | 620 (11) | 98.2 (9) | 97.0 (11) | 98.8 (13) |
| Vélingara | 4 | 1,413 (9) | 986 (7) | 98.7 (10) | 97.8 (12) | 99.1 (15) |
| Kédougou | 5 | 8,049 (6) | 822 (9) | 76.2 (4) | 73.8 (4) | 96.8 (5) |
| Salémata | 5 | -1 (12) | 113 (15) | 100.0 (12) | 98.5 (13) | 98.5 (12) |
| Saraya | 5 | 2,744 (8) | 590 (12) | 89.2 (7) | 86.8 (7) | 97.4 (8) |

A second reader independently extracted the district rows, matched every 2025 TDO3 count and percentage among enumerated children against XXI, and reproduced the decisive rows and thresholds. See `independent-replay.md` and `replay.py`. Confidence is high in the published-row arithmetic. The programme’s round-level specification and local effort estimates are still needed to interpret the differences and apply the time-adjusted priorities.