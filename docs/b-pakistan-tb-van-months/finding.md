---
status: proposed
why: Pakistan’s National TB Control Program and Mercy Corps Pakistan can use a reconstruction of monthly fleet output and a list of unresolved returns before extending software-guided routing.
---

# Did software-guided TB screening find more people per van-team month in Pakistan?

**Pakistan’s TB programme should check the fleet returns before using an expected increase in monthly diagnoses to justify expanding software-guided routing.** Across the nine months with teams in both arms, software-guided teams had 10.53 recorded bacteriologically confirmed diagnoses per planned team-month versus 7.84 under usual routing. The estimated gain of 2.69 has an approximate team-level 95% interval spanning −1.99 to +7.36. This calculation assumes every planned team was scheduled, each linked return was complete and every blank contributed zero. The camp records leave 28 planned team-months unresolved. They support checking the fleet records before attributing a monthly gain to routing.

| Per planned team-month, equal weight to each concurrent month | Usual routing | Software assignment | Difference | Conditional 95% interval* |
|---|---:|---:|---:|---:|
| Confirmed TB diagnoses | 7.84 | 10.53 | +2.69 | −1.99 to +7.36 |
| Camps | 10.23 | 10.58 | +0.35 | −3.34 to +4.03 |

\*Outer endpoints of three approximate delete-one-team intervals, one for each admissible reconstruction. These quantify team variability conditional on the assumptions above. Missing-return uncertainty is evaluated separately below. The contrast concerns assignment to use MATCH-AI, including camps where teams chose sites manually.

## What reconciles

The first sheet of the public release contains 6,826 camp rows across a longer period. Filtering by the published dates, 1 August 2023 through 28 September 2024, gives 3,944. In the full file the authors encode van strings before excluding codes 6, 7, 8, 26 and 27. The only in-window rows removed are eight control camps of JV-9953 in Khushab and Sargodha during 6–25 June 2024. They account for exactly 593 attendees and 15 confirmed diagnoses. Apply the exclusion before normalizing ID case. The result has 68 distinct district names after case normalization. [Trial flow diagram](https://ars.els-cdn.com/content/image/1-s2.0-S2214109X26002561-gr2.jpg) · [Authors’ code, including the phase restriction](https://github.com/smazaidi87/SPOT-TB-Trial-Analysis-Code/blob/eece86daffc9dba6a22ff92f7ff89b9fd8b449e8/spot_tb_trial.do#L355-L374) · [Workbook v1](https://doi.org/10.6084/m9.figshare.32333712.v1)

| Published arms reproduced from workbook labels | Camps | Attendees | Confirmed diagnoses |
|---|---:|---:|---:|
| Control | 2,046 | 142,359 | 1,923 |
| Intervention | 1,890 | 126,895 | 1,599 |
| Total | 3,936 | 269,254 | 3,522 |

The flow diagram reports 30 enrolled teams. The retained rows contain 30 distinct raw strings. Two control rows use lower-case `jv-4803` in April and May 2024 in Tando Muhammad Khan, a district also served by `JV-4803`. Treating these strings as one van leaves 29 linked IDs. The audit reserves one unidentified roster position. Its identity and deployment are unknown. As a sensitivity check, treating the two spellings as distinct teams gives 334 months with camp records and 26 gaps. Both lower-case rows report zero diagnoses. Both monthly point estimates and all three diagnosis intervals agree with the normalized-ID analysis. JV-9953 was dropped by the trial code and cannot simply be added back as team 30. [Published figure 2](https://ars.els-cdn.com/content/image/1-s2.0-S2214109X26002561-gr2.jpg)

## Assignment and reporting

The design has 30 control teams in August and September 2023. Three switch at each active month from October 2023 onward. The reported programme pause in December 2023 and January 2024 removes 60 potential team-months from exposure. Both months have zero workbook rows. September 2024 has only intervention teams. This yields 360 planned active team-months, 195 control and 165 intervention. For the nine concurrent months alone there are 135 per arm. Only those nine identify the same-month contrast. [Protocol, randomization and figure 1](https://pmc.ncbi.nlm.nih.gov/articles/PMC11243128/) · [Trial timeline, p. 9](https://www.medrxiv.org/content/10.64898/2026.05.20.26348577v1.full.pdf#page=9)

RIS-1685 has eight intervention-labelled camps in Mardan and six control-labelled camps in Nowshera in October 2023. The two labels alternate across dates. Three other teams have only intervention labels that month. Enforcing one switch per team, three switches per step, and every single-arm observed cell gives exactly three compatible schedules when the mixed cell is left unconstrained. All three place RIS-1685’s switch in November, and therefore provisionally move eight camps and three diagnoses to October control. Across the trial this yields 2,054 camps and 1,926 diagnoses under reconstructed control assignment and 1,882 camps and 1,596 diagnoses under reconstructed intervention assignment. All three schedules produce identical monthly totals. Documentary confirmation is still needed. Excluding October altogether gives +2.94 diagnoses and +0.70 camps per planned team-month under the same completeness assumptions.

| Possible switch month in 2024 | JV-3896 | JV-4803 | Unlinked team |
|---|---|---|---|
| Schedule 1 | July | June | September |
| Schedule 2 | September | June | July |
| Schedule 3 | September | July | June |

Of 360 planned team-months, 332 have at least one linked camp and 28 have none. Twelve blanks are the unidentified position across all active months. Sixteen are gaps among the 29 linked vans. **No active zero-camp month could be verified from a filed nil return.** Three months with camp records do report zero confirmed diagnoses, and are included. In the nine months compared, 17 of 135 control slots and 5 of 135 intervention slots have no linked camp. At least one camp establishes activity but does not certify a complete month. The study describes nine implementing partners submitting at monthly, quarterly or half-yearly intervals. [Collection methods, pp. 9–10](https://www.medrxiv.org/content/10.64898/2026.05.20.26348577v1.full.pdf#page=10)

## How much could the gaps matter?

For each concurrent month, divide each arm’s recorded diagnoses (or camps) by its assigned team count, subtract control from intervention, and average the nine differences equally. This targets a typical rollout month. For uncertainty, delete one entire team trajectory at a time, recompute the arm means, use the jackknife standard error and a t critical value with 29 degrees of freedom. Only three teams are in the smaller arm in October 2023 and August 2024. As a check conditional on complete returns and unrestricted random triples, 19,999 permutations of whole-team crossover times give two-sided sharp-null p-values of 0.177 for diagnoses and 0.788 for camps.

An exploratory timing check compares newly assigned teams and previously assigned teams with usual routing in the same eight months (November 2023 and February–August 2024). Depending on the feasible schedule, newly assigned teams have +3.34 to +3.84 diagnoses per planned team-month and previously assigned teams have +2.29 to +2.36. Approximate 95% interval envelopes are −3.58 to +10.71 and −1.97 to +6.69, respectively. These short follow-ups leave a sustained gain uncertain.

Restricting the denominators to teams with a linked camp gives +1.71 diagnoses but **−1.21 camps** per reporting team-month. This describes a selected subset. Whether a team held or reported a camp is itself relevant to the fleet decision.

For a transparent sensitivity bound, suppose only blank months can contain additional activity, their assignment and planned exposure are as reconstructed, and each blank contains between zero and K additional diagnoses. The difference is bounded by **2.687 − 0.14738 K to 2.687 + 0.03101 K**. The two coefficients are the nine-month averages of the missing fractions in control and intervention. If every missing control return had 19 diagnoses and every missing intervention return had zero, the estimated advantage would reverse. For context, 44 of 332 reporting months recorded at least 19. Using the observed maximum of 54 as a hypothetical cap gives −5.27 to +4.36 diagnoses. The corresponding bounds for camps using the observed maximum of 27 are −3.63 to +1.18. These are bounds on the point contrast under explicit caps, separate from sampling intervals. A cap, complete partial-month returns, and universal scheduling cannot be established from the workbook.

## Which records settle the decision?

1. **Trial data manager and Mercy Corps’ fleet lead.** Compare the original randomization list, dated switch notices, monthly duty roster and any vehicle substitutions against the 29 linked IDs. Resolve the two spellings of JV-4803, the unidentified position, the eight JV-9953 exclusions and the October RIS-1685 split. The three ambiguous switch dates above specify the remaining roster checks.
2. **Mercy Corps and its implementing partners.** Match approved monthly camp plans and dispatch, cancellation, nil-activity and completed-camp returns to the 28 entries marked `no linked camp` in the team-month file. Start in February 2024, where seven positions lack a record, and August 2024, where one of only three planned control teams lacks a record. The audit counts confirmations on the originating camp row and dates them by screening. The workbook has no laboratory finalization date. Verify partial submissions and later laboratory confirmations against aggregate final results by originating camp, especially across crossover and month-end. Record separately a scheduled team with zero camps, an unscheduled team and a missing return. Retain scheduled cancellations in the operational denominator.
3. **National TB Control Program.** Recalculate the same-month contrasts using the verified roster and returns before raising targets or extending routing on grounds of higher monthly detection. A confirmed monthly gain with uncertainty narrow enough for the programme’s decision would change this conclusion. The trial’s per-camp intention-to-treat ratio was 1.07 (95% CI 0.94–1.22). Its GPS-validated subset answers a different question about selected camps. [Published trial](https://pubmed.ncbi.nlm.nih.gov/43020100/)

## Reproduce

Download the Figshare v1 workbook, install Python 3 and openpyxl, then run `python audit.py workbook.xlsx output`. For the alternative roster interpretation run the same command with a different output directory and append `--literal-ids`. The program verifies the seven input columns by hash, regenerates both accompanying CSVs and prints the estimates, all three team-level intervals and the sensitivity bounds. In `months.csv`, C and I denote control and intervention. Workbook columns retain the filed assignment, and reconstructed columns use the feasible team schedules. In `team-months.csv`, blank counts preserve missing returns and C/I denotes assignment ambiguity. The CSVs contain aggregate counts only. [Figshare file 64732035](https://ndownloader.figshare.com/files/64732035)

The registered outcomes, published trial, protocol, journal results appendix and authors’ Stata file report outcomes per camp or person screened. A search for SPOT-TB with van-month, throughput and monthly productivity terms found no prior scheduled-team-month estimate. This is a secondary reconstruction from the public release. [Registration](https://clinicaltrials.gov/study/NCT06017843) · [Results appendix](https://ars.els-cdn.com/content/image/1-s2.0-S2214109X26002561-mmc1.pdf) · [Published analysis code](https://github.com/smazaidi87/SPOT-TB-Trial-Analysis-Code)
