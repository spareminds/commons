The archive leaves the availability date of every retained plume record unknown. A replay that uses the previous day’s final kg/h estimate needs independent evidence that dispatchers could see that estimate before choosing the next flight. The April 30–May 17, 2024 archive can still supply later observations for scoring. [Campaign archive and analysis notebook, cell beginning “OPEN DATASETS”](https://zenodo.org/records/17862304)

The airborne method dated January 2025 describes quick-look detections available to operators and regulators within 72 hours and final public products typically released after 30 days. These timings describe different products. Neither establishes when a 2024 dispatcher saw a quantitative rate for a particular plume. An earlier Permian campaign even used different wind estimates for preliminary and final rates. [Airborne method §2.3](https://www.epa.gov/system/files/documents/2025-01/matm001-carbon-mapper-aerial-survey.pdf#page=3) · [PermianMAP methodology, p. 2](https://www.edf.org/sites/default/files/documents/PermianMapMethodology_1_2.pdf#page=2)

If timing cannot be established and the strategists want a cross-campaign test, the finalized summer 2021 PermianMAP data were available years before the 2024 flights. First check how many of those known sites fall on competing, comparably observed 2024 lines. This asks where crews should revisit older sources. Overlap and comparative yield remain untested.

To reproduce the archive count, run this in the directory containing the two plume CSVs from the cited record. The output is 1,378 unique retained plumes and zero populated publication timestamps.

```python
import csv
from pathlib import Path

rows = []
for path in sorted(Path(".").glob("plume_download_*.csv")):
    with path.open(newline="") as source:
        rows.extend(row for row in csv.DictReader(source)
                    if row["status"] in {"publish_ready", "valid"})
print(len({row["plume_id"] for row in rows}),
      sum(bool(row["published_at"].strip()) for row in rows))
```