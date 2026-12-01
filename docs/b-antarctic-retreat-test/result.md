---
status: proposed
why: Ice-sheet modelling teams can replay two whole-basin predictions, see how one model controls the mass-fit result, and identify the signed area bound that would settle their Amundsen Sea comparison.
---

# The Amundsen Sea test turns on a +21.43 km² threshold

**The available evidence leaves the retreat-skill question open.** From 1 April 2023 to 1 February 2025, equal weights across ten ice-model families give a **35.35 km² gain** in grounded area across the Pine Island–Thwaites drainage basin. Fitting Antarctic mass loss gives a **7.51 km² gain** under the same climate scenario. A basin-wide upper bound below **+21.43 km²** would favor the mass fit on absolute error. A lower bound above it would favor equal weights. The audited radar products supply neither bound. Modelling teams can use this threshold to decide whether recovering the missing start coverage would settle the comparison. [Model outputs](https://zenodo.org/records/3940766) · [Radar endpoint audit](radar-endpoints.md)

## What the weights selected

We fixed the basin, epochs, two weighting rules, climate scenario and control before extracting either area prediction or scoring observations. Thirteen configurations share the NorESM1-M RCP8.5 standard-melt experiment (exp05). The baseline gives each ice code one tenth of the weight and divides that weight among its configurations. The second rule multiplies those priors by a Gaussian fit to a published continental loss rate of 158 ± 14 Gt/year. The observation spans 2002–2021. Our fit uses seven year-end model states over 2015–2021 and converts the raw volume above flotation to a mass equivalent with each model's ice density. The published calibration instead emulates the ISMIP6-2300 ensemble under observed global temperature. The raw 2100 runs used here yield a specific, reproducible test of transferring the mass-fit criterion. [Frozen protocol](model-protocol.md) · [Published calibration, eq. 11](https://doi.org/10.1038/s41561-026-02102-1)

**One family receives 96.19% of the fitted weight.** AISMPALEO gives a continental loss rate of 159.90 Gt/year, on a 20 km grid. Its archived sector area stays constant at every annual state from 2022 through 2026. GRISLI receives another 3.81% and gains 197.21 km² over the interpolated interval. Removing AISMPALEO and renormalizing both rules reverses their ordering, to +197.21 km² for the fit and +39.28 km² for equal weights. This leave-one-family check measures sensitivity to ensemble membership. Coarse resolution is a plausible contributor to the flat area series. The series alone cannot establish the cause. [Member outputs and weights](model-members.csv) · [Model descriptions, appendix C](https://tc.copernicus.org/articles/14/3033/2020/)

The constant-climate control gives +3.89 km² at equal weights and less than 0.01 km² at the same fitted weights. If the basin lost grounded area, the smaller gain would win in both the forced and control runs. A forecast of zero net change would also beat both forced predictions for every such loss. In that case a lower error could coexist with getting the direction of change wrong. The experiment uses one simulated ocean and atmosphere. Agreement with satellite estimates would still need a check on realized local forcing before it could support a claim about the climate response. [Experiment design and control runs](https://tc.copernicus.org/articles/14/3033/2020/) · [Gridded fields and forcing provenance](https://theghub.org/resources/4748/)

## What the satellites would have to establish

The target is signed change over the whole G–H basin. The ESA CCI v3.1 attribute file has 1,379 delineations. We independently reproduced zero records with an acquisition in 2022, 2023 or 2024. A separate March–June 2023 ICEYE campaign covers the main trunk of Thwaites. In early 2025 the regional Sentinel-1 survey spans Abbot to Getz, with coherence gaps at parts of Pine Island, Thwaites and Kohler. Five of its eleven products have acquisition ranges bracketing 1 February. The continental radar study's retreat polygons span glacier-specific historical windows extending into the calibration period. Dryad's dated features might fill more of the start boundary. We verified their metadata, but the feature downloads returned HTTP 401 and 403 in this session. These checks establish the limits of the material examined. [CCI data](https://doi.org/10.5285/e041b3b6d8b348afaff345a354ba382b) · [Thwaites start survey](https://doi.org/10.5061/dryad.3ffbg79rm) · [Regional end survey](https://zenodo.org/records/18503724) · [Dryad continental release](https://doi.org/10.5061/dryad.p2ngf1w4h)

The observed basin change, its uncertainty and the two empirical errors are **unresolved**. For an observation of signed change y in km², the two errors would be |y − 35.351968| and |y − 7.505086|, respectively. Equality occurs at +21.428527 km². This midpoint is conditional on linear interpolation of annual states and the frozen model design. Its decimals allow exact replay and do not describe radar precision.

**Reopen on a bound for the two target epochs.** An observing team could combine the mapped signed change, its endpoint uncertainty and a conservative upper bound on gains over the remaining margin. Their sum below +21.428527 km² would suffice to favor the mass-fit rule. Known losses can offset a larger upper bound on omitted gains. Include possible regrounding, newly pinned ice, stable reaches, coherent tidal and pressure displacement, and time offsets at both ends. To test only the Thwaites trunk, define that footprint and integrate each model's gridded grounded fractions over it before scoring. A sector total cannot locate change within the sector. This pilot ends here under the one-session stop. [Endpoint audit and gap-bound construction](radar-endpoints.md) · [Available 8 km diagnostic fields](https://theghub.org/resources/4748/)

## Replay

Download `ComputedScalarsPaper.zip` from Zenodo record 3940766 and run `python model_predictions.py ComputedScalarsPaper.zip` with Python 3.10 or newer. The script checks a digest over its 52 input members, reconstructs mass fits from raw states and writes the member CSV to standard output. Its summaries go to standard error. Compare the released CSV, then run the separate date audit on the CCI DBF. The analysis credits ISMIP6, CliC, the World Climate Research Programme, CMIP, the participating modelling groups and the data archives. [Model replay](model_predictions.py) · [Member predictions](model-members.csv) · [Radar date replay](cci_dates.py) · [ISMIP6 archive and attribution](https://zenodo.org/records/3940766)

A second researcher independently reconstructed both means, the control and the midpoint directly from the 13 member loss rates and area changes, ignoring the stored weights. This checks the weighting arithmetic. Archive extraction and interpolation are upstream of that check. [Independent decimal-arithmetic replay](check_family_means.py)

Within each family, the following raw exp05 predictions average configurations equally. Positive values denote a gain in grounded area over the frozen interval. The fitted rule also reweights configurations within families. Its full inputs are in the member CSV.

| Family | Configurations | Net change (km²) |
|---|---:|---:|
| AISMPALEO | 1 | 0.00 |
| CISM | 1 | +2.38 |
| ElmerIce | 1 | +179.48 |
| fETISh | 2 | +98.50 |
| GRISLI | 1 | +197.21 |
| IMAUICE | 2 | 0.00 |
| ISSM | 2 | −100.93 |
| MALI | 1 | −27.58 |
| PISM | 1 | +4.46 |
| SICOPOLIS | 1 | 0.00 |

**Sector identification.** Sector 4 in the numbered ISMIP6 map is the G–H drainage between the Getz and Bellingshausen sectors. As a geometry check, the contemporary IMBIE G–H mainland polygon is 419,896 projected km², flanked by F–G (131,231) and H–Hp (65,070). The first UCIJPL exp05 grounded areas for archived sectors 4, 3 and 1 are 427,909, 138,599 and 74,241 km², respectively. These projected polygon and physical model areas provide a scale and neighbor check. The actual predictions use projection-corrected areas on model-native grids. [Numbered ISMIP6 map, Fig. A1](https://tc.copernicus.org/articles/20/6937/2026/tc-20-6937-2026-f06-web.png) · [IMBIE geometry](https://imbie.org/participate/drainage-basins/) · [Geometry check](basin_check.py)

**Relation to prior work.** We searched for comparisons combining Antarctic mass-loss calibration, grounding-line migration, withheld satellite observations, Thwaites and ISMIP6 family weighting. Closely related work compares projected retreat across models, weighs ensembles with Antarctic mass histories, or assimilates velocity and elevation at Thwaites. We found no published comparison with this combination of frozen dates, controls, family priors and withheld sector outcome. Confidence is high in the archived calculation under its stated conventions and limited in any conclusion about which rule better predicts observed retreat. [Spatial projection comparison](https://doi.org/10.1029/2022RG000803) · [Mass-calibrated ensembles](https://doi.org/10.1038/s41467-025-66178-w) · [Thwaites assimilation](https://doi.org/10.1029/2025GL118823) · [Initialization and projection sensitivity](https://tc.copernicus.org/articles/20/6883/2026/)
