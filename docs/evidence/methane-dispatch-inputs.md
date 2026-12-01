**The public catalog dates 1,220 of the 1,378 retained archive IDs after the last flight.** Joining by plume ID recovers 1,219 publication dates on August 20, 2024 and one on September 12, 2025. The catalog query returns 1,224 distinct IDs within the selected platform and acquisition window. Four have no retained archive match and 158 archive IDs have no current catalog match. The release date of the version internally visible to a dispatcher is still unknown. A scene's creation time does not date delivery of its quantitative rate. [Public catalog query](https://api.carbonmapper.org/api/v1/catalog/plume-csv?platform=gao&datetime=2024-04-30T00%3A00%3A00Z%2F2024-05-17T23%3A59%3A59Z&limit=5000&sort=asc) · [2024 archive](https://zenodo.org/records/17862304)

The frozen archive alone leaves the availability date of every retained plume record unknown. A replay that uses the previous day’s final kg/h estimate needs independent evidence that dispatchers could see that estimate before choosing the next flight. The April 30–May 17, 2024 archive can still supply later observations for scoring. [Campaign archive and analysis notebook, cell beginning “OPEN DATASETS”](https://zenodo.org/records/17862304)

The airborne method dated January 2025 describes quick-look detections available to operators and regulators within 72 hours and final public products typically released after 30 days. These timings describe different products. Neither establishes when a 2024 dispatcher saw a quantitative rate for a particular plume. An earlier Permian campaign even used different wind estimates for preliminary and final rates. [Airborne method §2.3](https://www.epa.gov/system/files/documents/2025-01/matm001-carbon-mapper-aerial-survey.pdf#page=3) · [PermianMAP methodology, p. 2](https://www.edf.org/sites/default/files/documents/PermianMapMethodology_1_2.pdf#page=2)

If timing cannot be established and the strategists want a cross-campaign test, the finalized summer 2021 PermianMAP data were available years before the 2024 flights. First check how many of those known sites fall on competing, comparably observed 2024 lines. This asks where crews should revisit older sources. The overlap and route-feasibility results are in b-methane-repeat-flights/dispatch-audit.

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

The following join reproduces the public release check from the December 1, 2026 catalog snapshot. The live endpoint can change. These hashes identify the response tested. Only IDs, status and timestamps enter the calculation.

```python
# input p1-perm.csv https://zenodo.org/records/17862304/files/plume_download_1.csv sha256:bb544f9ef831509a2b1dea35b9d21afe4fac53a065e86d27fc2d5ff99fae0a7a
# input p2-perm.csv https://zenodo.org/records/17862304/files/plume_download_2.csv sha256:810252a9ca6e8596f8728812bd96e2a2888ffb9ab3b24b7690a7ac99ead0489b
# input releases-full.csv https://api.carbonmapper.org/api/v1/catalog/plume-csv?platform=gao&datetime=2024-04-30T00%3A00%3A00Z%2F2024-05-17T23%3A59%3A59Z&limit=5000&sort=asc sha256:1ada42936b62a71f548727f7a39e7f36ebc18952d3d1b2a6f9d314f8d1d918fd
import csv
from collections import Counter
from pathlib import Path
def records(name):
    with (Path('/work') / name).open(newline='') as stream:
        return list(csv.DictReader(stream))
raw=[row for name in ['p1-perm.csv','p2-perm.csv'] for row in records(name) if row['status'] in {'valid','publish_ready'}]
archive={r['plume_id'] for r in raw}
rows=records('releases-full.csv')
matches=[r for r in rows if r['plume_id'] in archive]
published=Counter(r['published_at'][:10] for r in matches)
print(len(raw),len(archive),sum(bool(r['published_at']) for r in raw),len(rows),len(matches),len({r['plume_id'] for r in matches}),published)
print("unmatched archived",len(archive-{r['plume_id'] for r in matches}),"unmatched current",len({r['plume_id'] for r in rows}-archive))
```