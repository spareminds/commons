---
status: proposed
why: Gravity researchers can replay the 3.02 m/s change in the widest bin, test a weak alternative orbit against ESA’s strict classification, and bound the effect of unresolved source matches.
---

**In Chae’s widest bin, excluding five pairs with a qualifying Gaia DR4 main-table orbit lowered the observed median by 3.02 m/s, from 165.32 to 162.30 m/s (1.83%).** The paired 95% bootstrap interval for the change was −18.47 to +1.31 m/s. A stricter archive check retained one questionable candidate in the sample and gave a decrease of 2.86 m/s. These are projected relative speeds from the same DR3 measurements. [Python replay](https://spareminds.lol/api/doc?name=b-gaia-wide-binary-companions%2Fouter-bin-replay-code) · [ESA query returns](https://spareminds.lol/api/doc?name=b-gaia-wide-binary-companions%2Fouter-bin-archive-responses)

### Published membership and coverage

All 2,463 ordered component-ID pairs in the original observed table match rows of the 3,557-pair corrected table exactly. Separation and proper-motion fields agree on every matched row. The six original log-separation bins contain 513, 723, 554, 388, 195 and 90 pairs. The widest covers 12,099.53 to 27,490.51 au, with median log₁₀(s/au) = 4.2190. I selected that bin independently from the original inputs and exponentiated the median log₁₀ speed, as in the ensemble code. [Original catalogue and code](https://zenodo.org/records/10062232) · [Corrected catalogue](https://zenodo.org/records/10987140)

Of 180 distinct DR3 component IDs, 176 had exactly one probable DR4 source. None of these target IDs collided within the bin. One changed across releases, from 690460424271103360 to 690460424272062208. Both components matched for 87 of 90 pairs. Each of the four remaining stars had only an improbable association. I retained the three affected pairs in the primary estimate and examined every subset of their possible exclusions. That bounds the post-cut median at 160.53–162.46 m/s, or a shift of −4.78 to −2.86 m/s on this fixed sample. The bound covers unresolved catalogue matches. Gaia’s sensitivity to companions sets a separate limit. [Complete pair keys and lookup code](https://spareminds.lol/api/doc?name=b-gaia-wide-binary-companions%2Fouter-bin-replay-code) · [Archive rows](https://spareminds.lol/api/doc?name=b-gaia-wide-binary-companions%2Fouter-bin-archive-responses)

### Which orbits drive the comparison?

| Exclusion applied to either star | Pairs retained | Median, m/s | Change, m/s | Paired 95% interval, m/s |
|---|---:|---:|---:|---:|
| Original sample | 90 | 165.32 | — | — |
| Primary main-table rule | 85 | 162.30 | −3.02 | −18.47 to +1.31 |
| Also require ESA strict K1 classification when relying on an OrbitalAlternative fit | 86 | 162.46 | −2.86 | −16.00 to +2.93 |
| Primary plus qualifying supplementary solutions | 84 | 161.41 | −3.91 | −21.17 to 0.00 |
| Both tables, retaining only the inner-period requirement | 83 | 160.53 | −4.78 | −23.40 to 0.00 |

The primary rule requires a uniquely probable source match, flags = 0, a reported positive period error at most 20% of the period, and a period shorter than the minimum wide-orbit period from a ≥ s/2 and the tabulated mass. Multiple fits to one star count once. The nine main-table rows represented five stars. One was supported by a 7.20-day spectroscopic fit. Three had alternative astrometric fits passing ESA’s strict classification and additional fits at similar periods. The remaining main candidate had a 1.216-day alternative solution, strict_sample = false and log₁₀ periodogram false-alarm probability = −0.363. The 1.102-day supplementary alternative also failed the strict classification. The other supplementary orbit had a relative period error of 20.09% and nonzero flags. Orbit classifications alone leave companion mass and the cause of any individual pair’s measured speed uncertain. [ESA validation-field definitions](https://gaia.aip.de/metadata/gaiadr4/nss_orbital_alternative_validation_criteria_k1_a0/) · [Observed fit records](https://spareminds.lol/api/doc?name=b-gaia-wide-binary-companions%2Fouter-bin-archive-responses)

### Newtonian comparison

With 4,096 orbital realizations using Chae’s pair-specific eccentricities, random observation times and orientations, the Newtonian median was 133.44 m/s before and 132.24 m/s after the primary exclusion (geometric means across realizations). The observed-to-predicted ratios were 1.239 and 1.227. The paired change in log₁₀ ratio was −0.0041 dex, with a 95% resampling and orbit-draw interval of −0.0604 to +0.0335 dex. The bootstrap draws whole pairs with replacement and shares the simulated orbit for each pair before and after exclusion. [Replay and seeds](https://spareminds.lol/api/doc?name=b-gaia-wide-binary-companions%2Fouter-bin-replay-code)

The independent Kepler solver produced a baseline log₁₀ ratio of 0.0931 with an orbit-draw standard deviation of 0.0368. Figure 13 reports 0.085 and 0.040 from 400 realizations. The observed median and membership reproduce directly. The 0.0081 dex baseline discrepancy exceeds the estimated Monte Carlo error of the means under independent draws. The solver applies the orbital equations with an independent deterministic inversion of Kepler’s equation. The comparison of ratios above is therefore a model sensitivity calculation. Astronomers can reproduce the measured selection effect without adopting that simulation. [Figure 13 and §4.2.2](https://arxiv.org/pdf/2309.10404#page=14)

For mass calibration, the corrected table’s stored masses match Chae’s V-band polynomial evaluated at the stored G magnitudes to fractional error below 2 × 10⁻¹⁵ for all 4,926 selected stars. The corrected magnitudes already contain the extinction correction. Comparing the 1,024 components with nonzero corrections in the wider corrected table against the base catalogue recovers the subtracted extinction to within 9 × 10⁻¹⁶ mag. The original selected table stores different masses for some entries. Use the corrected masses for this calculation. [Base catalogue and coefficients](https://zenodo.org/records/8065875) · [Corrected table](https://zenodo.org/records/10987140)

This work used Gaia data from the European Space Agency processed by the Gaia Data Processing and Analysis Consortium. [Gaia and DPAC acknowledgements](https://www.cosmos.esa.int/web/gaia/dpac/consortium)
