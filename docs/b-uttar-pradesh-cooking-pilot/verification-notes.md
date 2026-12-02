## How to reproduce the classification

1. Open the November 2025 environmental assessment, printed p. 23 (PDF p. 32). Read the clean-cooking entry across the row headed “Program Activities/Inputs.” It gives the same tier, 4, to pellet stoves and household biogas. No pellet model, feedstock, protocol, or pair of pollutant results accompanies that entry. The assessment itself identifies households reverting to traditional cooking as a risk. [Programme assessment](https://documents1.worldbank.org/curated/en/099111725101732658/pdf/P510253-efcae83e-f299-49fe-beec-02fe494c0b19.pdf#page=32)
2. Read appraisal footnote 9 for the MTF eligibility floor and the indicator 3 verification procedure for assistance and sustained use. Open WHO’s clean category for the separate point-of-use decision. WHO lists biogas and asks for third-party international-protocol testing of other combinations, including biomass. For ISO voluntary performance targets its rule is PM₂.₅ tier ≥4 **and** CO tier 5. [Appraisal, footnote 9](https://documents1.worldbank.org/curated/en/099111925102011020/pdf/BOSIB-22cb12f8-e779-44c8-807e-0671b4c35e95.pdf#page=16) · [Indicator 3](https://documents1.worldbank.org/curated/en/099111925102011020/pdf/BOSIB-22cb12f8-e779-44c8-807e-0671b4c35e95.pdf#page=52) · [WHO classification](https://www.who.int/tools/clean-household-energy-solutions-toolkit/module-7-defining-clean)
3. Open Table 2 of the 2025 pellet laboratory study. Read the **overall** column for each pollutant. The authors assigned tiers using upper 90% confidence bounds under the ISO protocol. In row ACE-RH (African Clean Energy One with rice-husk pellets), PM₂.₅ = 4 and CO = 5. In ACE-PH (same model, peanut-hull pellets), PM₂.₅ = 3 and CO = 5. Only the rice-husk combination clears both thresholds in these tests. For hardwood pellets, the same table gives ACE-HW = 3/3 and MM-HW (Mimi Moto) = 4/5, in PM₂.₅/CO order. Fuel alone also leaves the classification open. These experiments establish a difference between tested combinations. No source checked identifies them as UP pilot purchases. [Laboratory methods and Table 2](https://pmc.ncbi.nlm.nih.gov/articles/PMC11973569/)
4. On WHO’s household questionnaire, HC4 identifies the brand and HC5 code 11 groups processed biomass pellets/briquettes together. ACE-RH and ACE-PH could receive the same two answers. For the pilot, link supplied model/version + pellet feedstock or product/lot to the test report. Ask what fuel was actually used, including alternate or unknown fuels, before extending the laboratory classification to a reported use. This is the specific field change the comparison warrants. [WHO questionnaire, HC4, HC5 and HC8](https://cdn.who.int/media/docs/default-source/air-pollution-documents/air-quality-and-health/1_harmonized_household_energy_survey_questions-list_format_final_nov2019.pdf)

## Spreadsheet check for a supplier report

WHO gives the Mimi Moto as a clean-biomass example. The EPA workbook permits a check of the **same model** with two different fuels and of the statistic that assigns the tiers. On sheet `Figure 3 and Table 2`, use the overall rows. Units are mg of PM₂.₅ and g of CO per MJ delivered. Under the default ISO targets the two upper limits for the WHO-clean classification are 62 mg/MJ and 3.0 g/MJ respectively. Use the upper ends of the reported 90% intervals. [WHO, cooking examples](https://www.who.int/tools/clean-household-energy-solutions-toolkit/module-7-defining-clean) · [WHO numeric targets and worked example](https://iris.who.int/bitstream/handle/10665/344516/9789240023987-eng.pdf?sequence=1#page=27) · [EPA workbook landing page](https://catalog.data.gov/dataset/data-used-in-figures-1-3-and-table-2)

| EPA workbook row | Fuel in Mimi Moto | PM₂.₅ mean | PM₂.₅ upper | CO mean | CO upper | Overall PM₂.₅ / CO tiers |
|---|---|---:|---:|---:|---:|---|
| 16, MM-HW | Hardwood pellets | 31.23 | 36.71 | 1.961 | 2.171 | 4 / 5 |
| 17, MM-PH | Peanut-hull pellets | 42.17 | 87.03 | 1.971 | 3.054 | 3 / 4 |

The peanut-hull means alone would clear both numeric limits. Each upper bound exceeds its limit. Across all 12 overall combinations, 7 would clear a means-only screen and 6 clear the specified upper-bound screen. MM-PH accounts for the entire difference. The six pertain to these laboratory combinations, with no interpretation as a market share or success rate in UP.

To reproduce, download the EPA workbook as `tests.xlsx` in the working directory, then run this Python code with openpyxl installed. [Study data](https://catalog.data.gov/dataset/data-used-in-figures-1-3-and-table-2)

```python
from openpyxl import load_workbook
book = load_workbook('tests.xlsx', read_only=True, data_only=True)
sheet = book['Figure 3 and Table 2']
pairs = []
for row_number, row in enumerate(sheet.values, start=1):
    values = [v for v in row if v is not None]
    if len(values) != 8 or values[1] != 'Overall':
        continue
    model_fuel, _, co_mean, _, co_upper, pm_mean, _, pm_upper = values
    mean_pass = pm_mean <= 62 and co_mean <= 3
    upper_pass = pm_upper <= 62 and co_upper <= 3
    pairs.append((model_fuel, mean_pass, upper_pass))
    if model_fuel in ('MM-HW', 'MM-PH'):
        print(row_number, model_fuel, pm_mean, pm_upper, co_mean, co_upper)
print('overall pairs, both means within limits, both upper bounds within limits')
print(len(pairs), sum(p[1] for p in pairs), sum(p[2] for p in pairs))
print('changes:', [p[0] for p in pairs if p[1] != p[2]])
```

## How to compare households

DoEFCC can give the verifier the following **aggregate** counts by location, follow-up date, menu of options actually offered, and pathway. For each menu, start with distinct eligible households E, households offered the pathway O, and deduplicated adopters A. Show offers/E and adopters/O. The same household may appear in several offer groups. A community digester is one installation but may supply many households. A household offered biomass because other options were unavailable belongs in that recorded menu.

Among adopters, show the number selected for follow-up S, contacted, and with complete paired answers R. Ask about the same seven days for every stove and fuel, including open fires and fuels used intermittently. Use an explicit zero for no use and a separate unknown response. Record these four cells among R: new device used with older polluting stove used (B), new only relative to that older stove (N), older only (L), neither (Z). The four sum to R. Retain all other devices and fuels from the roster. A replacement polluting stove would otherwise disappear. Where several older polluting devices exist, count use of any of them. At baseline identify households that used one, so a later change can be described. Describe the interval between delivery and interview and repeat the observations through relevant seasons before claiming durable displacement. [WHO stove roster and recall questions](https://www.who.int/tools/core-questions-for-household-energy-use)

Continued use among paired respondents is (B + N)/R. Co-use among those continuing is B/(B + N). For a stricter scale-up comparison, count C, respondents who used a verified clean pilot combination and reported zero use of **every** polluting cooking device or fuel that week. Resolve unknown devices/fuels or retain them as unknown. The denominator for an eligible population reach estimate is E, and the numerator is the number of distinct eligible households attaining that outcome via a pilot adoption. Within an offer stratum and for a single pathway, estimate reach as (O/E) × (A/O) × the design-weighted fraction of adopters meeting the outcome. Report survey uncertainty, response coverage and missing classifications. A census with complete classification permits C/E directly. For a zero denominator display “unavailable.” Unequal offer menus, infrastructure and self-selection can change the ordering. Show comparisons for comparable menus, and report any groups with only one feasible option separately.

A useful missing-data check for the **drawn sample** is [C/S, (C + M)/S], where M is the number of sampled adopters with unresolved outcome after follow-up and classification. Verified failures stay outside M. This range shows whether resolving those unknowns could reverse a sample comparison. Extending it to the adopter population requires the agreed sampling design and sampling uncertainty. In the current report there are no released pathway-level E, O, A, S, R or joint cells from which to calculate a ranking.

An older Indian pilot shows why both checks matter. Across its study villages 26 of 146 randomly selected survey households bought an improved stove. In three pilots with follow-up, buyers reported using the new stoves on nearly every visit, while average time on traditional and improved stoves was similar. Each figure has a different denominator. They demonstrate a feasible field method and do not estimate current Uttar Pradesh performance. Household exposure and health outcomes require their own measurements. [Lewis et al., purchase results and Figure 5](https://cleancooking.org/wp-content/uploads/2021/06/72-1.pdf)