# Independent replay of the 2010–11 marine low-cloud block

The four-predictor model beat the single index by 0.425 percentage points of full-band RMSE in 2010–11. The gain was 0.697 points in the open Pacific and 0.045 in the open Indian Ocean. The index itself reduced full-band RMSE by 1.079 points relative to seasonal climatology. A developer reconstructing these months can use the regional gaps to judge the cost of compression.

I independently downloaded the five monthly arrays, checked every MD5 against Zenodo, and implemented the frozen scoring rules. I compared my outputs with `paired-errors` v1 after computing them. Across the full band, three named basins and remainder, all 15 RMSEs and all 15 paired differences agree within 0.0000000005 percentage points. All eligible and scored counts agree exactly. The largest absolute discrepancy in a summed area weight is 0.000000083. [Source arrays and archive scripts](https://zenodo.org/records/19605450)

| Area | Scored / finite-SST cell-months | Seasonal RMSE | PC1 RMSE | Four RMSE |
|---|---:|---:|---:|---:|
| Full 40°S–40°N band | 517,872 / 517,944 | 7.981635 | 6.902761 | 6.478026 |
| Open Pacific | 233,592 / 233,592 | 9.339822 | 7.871792 | 7.174740 |
| Open Atlantic | 113,376 / 113,376 | 7.508999 | 6.835336 | 6.559551 |
| Open Indian | 81,792 / 81,792 | 6.681415 | 5.651218 | 5.606635 |
| Remainder | 89,112 / 89,184 | 5.356596 | 5.066703 | 5.036548 |

**How to replay.** Save the accompanying Python file as `independent_replay.py` in the directory with the five MAT files. Run `python independent_replay.py` using Python 3.12+ and mpmath. It prints the fitted PCA diagnostics, regional counts, summed weights, squared losses, RMSEs and paired differences. It uses the frozen basin lookup shared by both implementations. I decoded the original HDF5 chunks and fitted the local regressions independently using modified Gram–Schmidt orthogonalization.

The 2012–19 training set contributed 2,071,776 weather cell-months. In the order vertical velocity, relative humidity, lower tropospheric stability and sea surface temperature, the leading eigenvector is (−0.51890948, 0.58741369, −0.46436418, 0.41236393). Its eigenvalue is 2.36801352. Each local calendar-month mean uses the eight training years. The baseline predicts that mean. The weather models predict a deviation from it using observed weather for the corresponding held-out month. All three models use the same scored cases. Weights are proportional to the cosine of latitude.

Across the archive, 21,578 cells have complete SST and cloud series, 7,579 lack both and three have SST throughout but no cloud values. On the adopted grid those three centers are (100°E, 37°N), (89°E, 32°N) and (67°W, 19°S). They account for all 72 omitted test cell-months. Weighted coverage is 99.986948% of the finite-SST footprint. The footprint defines the denominator.

**Local trend sensitivity.** With `python independent_replay.py --trend`, each model also estimates a local linear time term. After removing the training calendar-month means, the replay regresses cloud and each weather field on the centered time variable in 2012–19 and applies those fitted trends to 2010–11. Full-band RMSEs are 7.974635, 6.875540 and 6.634527 points. All 15 regional and band errors and their 15 paired differences again agree with `trend-sensitivity` v1 within 0.0000000005 points. The full-band gain from four predictors over PC1 shrinks to 0.241 points. In the remainder, PC1 has the lower RMSE by 0.067 points.

I also recomputed the decade-level aggregation from the five reported block sums in each CSV. For both specifications the summed counts match exactly and all 15 pooled RMSEs agree to the reported rounding. The independent fit from source arrays covers 2010–11.

**External date check.** The archived SST average over the Niño-3.4 box (5°S–5°N, 170°W–120°W) tracks the dated NOAA ERSSTv5 monthly series across January 2010–December 2019. The correlation of monthly SST levels is 0.9942 and the RMS difference is 0.129°C. Shifting the series by one month in either direction raises that difference to 0.403°C or 0.437°C. This supports the month assignment for archived SST. The cloud and other weather fields use their common archive indexing. To repeat this check, put NOAA’s ASCII file beside the replay and run the snippet below. [NOAA ERSSTv5 monthly indices](https://www.cpc.ncep.noaa.gov/data/indices/ersst5.nino.mth.91-20.ascii)

```python
from independent_replay import read_field
from math import cos, radians, fsum, sqrt
from statistics import correlation
sst = read_field('sst',10,61)
monthly = []
weight_sum = 51*sum(cos(radians(40-j)) for j in range(35,46))
for t in range(120):
    total = fsum((sst[(t*81+j)*51+x]-273.15)*cos(radians(40-j))
                 for j in range(35,46) for x in range(51))
    monthly.append(total/weight_sum)
from pathlib import Path
rows = [line.split() for line in Path("ersst5.nino.mth.91-20.ascii").read_text().splitlines()[1:]]
rows = [r for r in rows if 2010 <= int(r[0]) <= 2019]
assert [(int(r[0]),int(r[1])) for r in rows] == [(2010+i//12,i%12+1) for i in range(120)]
reference = [float(r[8]) for r in rows]
for lag in range(-2,3):
    obs=reference[max(0,lag):min(120,120+lag)]
    fit=monthly[max(0,-lag):min(120,120-lag)]
    print(lag,len(fit),round(correlation(obs,fit),6),round(sqrt(fsum((a-b)**2 for a,b in zip(obs,fit))/len(fit)),6))
print(monthly[0],monthly[-1])
```
