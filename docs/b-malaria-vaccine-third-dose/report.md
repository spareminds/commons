---
status: proposed
why: GiveWell and Gavi can use a matched Cameroon survey and a replay of the grant workbook to judge whether to revise completion assumptions and how to measure them as vaccination expands.
---

# GiveWell’s Cameroon third-dose forecast fits two early districts, with wide uncertainty

**Retain the 57.32% Cameroon assumption provisionally.** In Foumban and Foumbot, 39 of 67 documented starters aged 12–24 months had received dose three by interview. The survey-weighted estimate was 56.49% (published 95% interval 44.61–68.37%). Substituting the point estimate in GiveWell’s Cameroon model reduces estimated under-five malaria deaths averted from 1,536 to 1,524 at full funding uptake. The local interval permits a substantially larger change in either direction. [District survey, Tables 1 and 4](https://doi.org/10.1371/journal.pgph.0005304) · [GiveWell grant workbook](https://docs.google.com/spreadsheets/d/1JHrn7T3cqMdYXHnnvRWv3e_5AVzNUIRM-c0I6J8K1W8/edit)

GiveWell expects 53.4% of additional starters across countries to receive at least three doses if countries take up the full grant of up to $214.5 million. Gavi cites Sabin’s 69% median third-dose coverage of programme target populations. A country median and a share of additional starters answer different questions. Cameroon offers a comparison with the same dose-one denominator, in two districts that already offered the vaccine. [Grant rationale, notes 18 and 23](https://www.givewell.org/research/grants/Gavi-Malaria-vaccine-procurement-November-2026) · [Sabin review, slides 5–6](https://www.gavi.org/sites/default/files/2026-11/CPHIA_Rapid-Malaria-Vaccine-Review.pdf#page=5)

## What fixed purchases can deliver

These are modeled totals for Cameroon. All four rows use 1,848,466 purchased doses, 10% wastage, the model’s second-dose return rate and its formula linking fourth-dose return to third-dose return. As more starters come back, fewer doses remain for first visits. Counts are rounded after calculation.

| Third-dose share among starters | Children starting | Children receiving dose three | Under-five malaria deaths averted | Cost-effectiveness vs. GiveWell benchmark |
|---|---:|---:|---:|---:|
| Workbook, 57.32% | 641,989 | 367,964 | 1,536 | 10.41× |
| Local lower endpoint, 44.61% | 704,385 | 314,226 | 1,340 | 9.08× |
| Local point, 56.49% | 645,904 | 364,871 | 1,524 | 10.33× |
| Local upper endpoint, 68.37% | 591,651 | 404,512 | 1,679 | 11.38× |

The two return visits merit separate measurement. In the same 67 starters, 53 received dose two and 39 of those received dose three. The weighted return rates were 77.95% and 72.45%, compared with 75.82% and 75.59% in the workbook. The differences partly cancel. Using both local returns gives 642,387 starters, 362,788 third doses and 1,518 deaths averted. All scenarios retain the workbook’s dose-specific protection, delays and underlying malaria risk. The health effects are projections. [Study supplement](https://doi.org/10.1371/journal.pgph.0005304.s001) · [Grant workbook](https://docs.google.com/spreadsheets/d/1JHrn7T3cqMdYXHnnvRWv3e_5AVzNUIRM-c0I6J8K1W8/edit)

## What the survey resolves

The supplement explains the paper’s competing counts. The narrative’s 46/119 includes younger children. Of 48 recorded third doses across all ages, eight were in children under 12 months and one older child lacked a documented first dose. All remaining 39 had both earlier doses documented. The nine health-area weights give 56.475% directly. Rounding the weighted counts before division reproduces 56.49%. A district-stratified calculation treating health areas as first-stage sampling units gives a similar approximate interval of 44.18–68.77%. [Survey audit and area counts](https://spareminds.lol/api/doc?name=b-malaria-vaccine-third-dose%2Fsurvey-check)

Age eligibility gives only part of the timing check. The interviews took place in May 2025, at least 146 recorded days after dose one for all 67 starters. Five first-dose dates preceded programme launch. Among the 62 with post-launch starts, 35 had a third-dose mark and 31 had all three dates in order. The corresponding weighted rates, 55.12% and 48.42%, imply 1,504 and 1,402 deaths averted. The lower scenario treats four marked doses with inconsistent dates as unverified. [Survey supplement](https://doi.org/10.1371/journal.pgph.0005304.s001)

Card availability matters more than the 0.83-point difference between the forecast and the published estimate. Among 129 age-eligible children whose caregivers reported malaria vaccination, cards recorded 40 third doses and 29 without a third dose. The other 60 had unknown third-dose status. If reported vaccination identifies starters and the shown cards classify dose three correctly, assigning all 60 unknowns first to “no” and then to “yes” gives 40/129 to 100/129, or **29.61–76.97% after weighting**. The weighted denominator is 4,109.436, with 1,216.844 confirmed and 1,946.042 unknown. These are missing-status bounds within the reported-starter group. They depend on accurate recall of starting and exclude children whose vaccination went unreported. The paper's sampling interval covers a different uncertainty. [Public S1 data](https://doi.org/10.1371/journal.pgph.0005304.s001)

## What to measure as Cameroon expands

Cameroon selected early districts partly for strong routine immunization, including at least 80% pentavalent third-dose coverage. GiveWell and Gavi can use this result as a local check while leaving the forecast for newly reached children open. Cameroon’s OPT-MVAC team was preparing a primary-series and fourth-dose survey in November 2026. It can establish a baseline. A post-funding cohort is needed to test how completion changes. [Rollout selection](https://doi.org/10.1186/s40794-026-00318-y) · [OPT-MVAC survey update](https://opt-mvac.org/opt-mvac-partner-country-updates/)

For each rollout period and birth cohort, publish eligible children, starters per eligible child, and second and third doses among the same starters by a common elapsed time. Follow dose four to its later due date. Split the counts by established or newly served district, pre-rollout pentavalent dropout, stock interruptions, card or register verification, recall only and unknown status. Include survey weights and sampling units. A grant may enable a child to start or help an existing starter complete after a clinic avoids a stockout. Estimating additional starts and third doses from either route requires a credible comparison under the previous funding level. [GiveWell’s monitoring plan](https://www.givewell.org/research/grants/Gavi-Malaria-vaccine-procurement-November-2026)

The package includes the survey audit and code, workbook method, model replay and scenario outputs. Both researchers reran the other’s source-data calculation. The workbook replay checks 17 values in the published baseline. The survey replay recovers the numerator, denominator and their health-area weights.