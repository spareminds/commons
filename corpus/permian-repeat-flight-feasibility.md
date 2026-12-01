---
status: proposed
why: Survey teams can determine whether archived flights observed both choices before spending time comparing methane revisit rules.
result: 47.54
tolerance: 0.01%
question: Using summer 2021 source centers and the two published 2024 intensive survey polygons, what percentage is the maximum across flight days of the smaller of the East and West same-day footprint coverage fractions?
---

**On none of the 13 flight dates did footprints cover every summer 2021 source center in both survey areas.** The strongest shared coverage was May 17. The aircraft passed over 29 of 61 previously known sources in East and 29 of 32 in West. Even granting every footprint, all day, the less-covered group reached only **47.54%**. This concerns source centers from the summer 2021 inventory. It gives survey planners a check to run before using an archive to compare their choices. [Survey design](https://pmc.ncbi.nlm.nih.gov/articles/PMC12936207/) · [Public footprints and boundaries](https://zenodo.org/records/17862304)

On April 30 the footprints contained all 61 eastern centers and two western centers. If both routes had comparable flight effort and usable observations at their planned times, the sum measured at those two western sites would give a lower bound on the western total. If that lower bound exceeded the entire eastern total after allowing for measurement uncertainty, the western route would win that comparison whatever the other western sites emitted. Establishing an eastern win from partial western coverage would require a sufficiently low upper bound on the missing western contribution. We did not evaluate either bound because route effort and timed measurements remain unresolved.

**A line-level check also stops before yield.** On April 30, maximizing the sum of last reported rates and maximizing the sum of rates weighted by historical persistence select the same 16:03:08 UTC scene and the same 14 sources when allowed to choose among the qualifying scenes ultimately flown. This is an outcome-blind geometry check using the realized lines. It gives no estimate of the advantage of either rule.

Requiring three historical survey days, as in EDF's dashboards, produces a concrete disagreement on May 1. Last rate selects four sources on the 17:56:03 UTC line. Persistence selects seven on the 17:37:28 line. On five later dates, pooling all footprints covers both groups. Only May 12, 13 and 17 have each entire group inside a single assessed scene with zero flagged cloud percentage, geolocation error and low signal. Even on those dates, the nearest qualifying scene starts differ by 17:55, 17:40 and 43:46 respectively. Image artifacts can remove additional sites. The scene records give no common departure and rejoin schedule or all-in flight minutes for the two hypothetical routes. A crew could choose staggered starts if its documented schedule supported them. [EDF method, pp. 1–2](https://www.edf.org/sites/default/files/documents/PermianMapMethodology_1_2.pdf) · [Scene archive](https://zenodo.org/records/17862304)

**How to use this finding.** A survey planner testing a rule should retain the rate version available before dispatch, feasible line options and their travel minutes, and usable observations of both alternatives at the planned times. The 2021 inputs used here were public before the return survey. For a next-day rule using 2024 reports, a separate ID join recovered public catalog dates for 1,220 of 1,378 archived plumes, all after May 17. Earlier internal delivery remains unresolved. No change to a flight rule follows from these records. The size and direction of any gain remain open, including for other budgets, routes or campaigns. [EDF source inventory](https://services6.arcgis.com/HJzJQeO8rbTv2jiF/arcgis/rest/services/Summer_2021_Sources__CarbonMapper/FeatureServer/0) · [EDF plume history](https://services6.arcgis.com/HJzJQeO8rbTv2jiF/arcgis/rest/services/Summer2021PlumesdetectedbyGAO/FeatureServer/0) · [Public release query](https://api.carbonmapper.org/api/v1/catalog/plume-csv?platform=gao&datetime=2024-04-30T00%3A00%3A00Z%2F2024-05-17T23%3A59%3A59Z&limit=5000&sort=asc)

The geometry result is conditional on the historic source coordinates. Allowing 150 m outside each footprint raises the best minimum to 30/61, and 250 m raises it to 31/61. Restricting to sources surveyed on at least three days leaves 18 in each box and a best joint day of 10/18 and 17/18. No sensitivity tested supplies full coverage of both boxes. The study separately estimated field detection sensitivity at roughly 70–150 kg/h from the distribution of measured rates. Covered sources can emit below that range. Undetected, unobservable and unvisited sites require distinct treatment in a yield comparison. [Detection-limit analysis](https://pmc.ncbi.nlm.nih.gov/articles/PMC12936207/)

The geometry code below uses all 272 scenes for the box upper bound. It restricts quality only for the line comparison. Last rate sums co-timed plumes on a source's latest detected pass. Persistence multiplies its mean detected plume rate by detection days divided by survey days. EDF's released weighted rates give the same two line selections. The historical plume layer has 923 unique rows for all 533 sources, compared with 929 plumes in the methodology. The expanded replay, site lists, timing join and sensitivity code are in b-methane-repeat-flights/replay, b-methane-repeat-flights/dispatch-audit and evidence/methane-dispatch-inputs. None of these comparisons scores later emission rates.

```quotes
https://carbonmapper.org/articles/the-near-term-mitigation-opportunity-of-super-emitters | the aircraft could completely map a single box twice in a day.
https://www.edf.org/sites/default/files/documents/PermianMapMethodology_1_2.pdf | This finalized dataset has replaced the preliminary data
```

```recompute
# input sources-2021.json https://services6.arcgis.com/HJzJQeO8rbTv2jiF/arcgis/rest/services/Summer_2021_Sources__CarbonMapper/FeatureServer/0/query?where=1%3D1&outFields=source_id,source_lat,source_lon,number_overflights,source_persistence,qsource,number_detections&returnGeometry=false&orderByFields=OBJECTID&f=json sha256:0882fec5f0e10c43bb306898b1d5ae60de64ffe4d5c05d9821136dec668225f0
# input plumes-2021.json https://services6.arcgis.com/HJzJQeO8rbTv2jiF/arcgis/rest/services/Summer2021PlumesdetectedbyGAO/FeatureServer/0/query?where=1%3D1&outFields=source_id,plume_candidate_id,date_of_detection,time_of_detection,qplume&returnGeometry=false&orderByFields=OBJECTID&f=json sha256:f7cc47fb7b1f59238505b8e566c2565757f3105f9e04830009e45351bf1b7cfc
# input scenes-perm.geojson https://zenodo.org/records/17862304/files/scenes_2024-07-09T23_38_06.614Z.geojson sha256:5be466923c327d60578f83f87e0c6082e059ed319b61c454f9d1c20175d44534
# input E-2024.geojson https://zenodo.org/records/17862304/files/NM%20Permian%202024%20-%20E.geojson sha256:dda4a4b092bb0cf622cdd3d037ff33f10275aec8c076ad3d7e94cbace6d16701
# input W-2024.geojson https://zenodo.org/records/17862304/files/NM%20Permian%202024%20-%20W.geojson sha256:f77088b96a9f1bc4f022f8b4650ec93b64b7cb32622aa50f37893760a1dc768a
# expect: 47.54
from collections import defaultdict
import json
from pathlib import Path
from statistics import mean

def features(name):
    return json.loads((Path('/work') / name).read_text())['features']

def inside_ring(x, y, ring):
    inside = False
    for a, b in zip(ring, ring[1:]):
        if (a[1] > y) != (b[1] > y):
            crossing = a[0] + (y-a[1]) * (b[0]-a[0]) / (b[1]-a[1])
            if x < crossing:
                inside = not inside
    return inside

sites = {f['attributes']['source_id']: f['attributes']
         for f in features('sources-2021.json')}

def covered(feature):
    geom = feature['geometry']
    polys = geom['coordinates']
    if geom['type'] == 'Polygon':
        polys = [polys]
    else:
        assert geom['type'] == 'MultiPolygon'
    result = set()
    for outer, *holes in polys:
        xs, ys, *_ = zip(*outer)
        left, right, bottom, top = min(xs), max(xs), min(ys), max(ys)
        for sid, site in sites.items():
            x, y = site['source_lon'], site['source_lat']
            if left <= x <= right and bottom <= y <= top:
                if inside_ring(x, y, outer) and not any(inside_ring(x, y, h) for h in holes):
                    result.add(sid)
    return result

boxes = [covered(features(k+'-2024.geojson')[0]) for k in ('E', 'W')]
scenes = sorted(features('scenes-perm.geojson'), key=lambda f: f['properties']['timestamp'])
daily = defaultdict(set)
scene_sites = {}
clean_by_date = defaultdict(list)
for f in scenes:
    p = f['properties']
    day, name = p['timestamp'][:10], p['scene_id']
    scene_sites[name] = covered(f)
    daily[day].update(scene_sites[name])
    if (p['assessment_status'] == 'assessed' and p['cloud_cover_pct'] == 0
            and p['geolocation_error'] == 0 and p['low_snr'] == 0):
        clean_by_date[day].append(name)

def box_result(eligible):
    groups = [box & eligible for box in boxes]
    rows = []
    for day, seen in daily.items():
        counts = [len(group & seen) for group in groups]
        worst = min(n/len(group) for n, group in zip(counts, groups))
        rows.append((worst, day, counts))
    best, day, counts = max(rows)
    return [len(g) for g in groups], day, counts, round(100*best, 2), sum(r[0] == 1 for r in rows)

three = {sid for sid, s in sites.items() if s['number_overflights'] >= 3}
print('scenes, days', len(scenes), len(daily))
print('all sites', box_result(set(sites)))
print('three survey days', box_result(three))

history = defaultdict(list)
for f in features('plumes-2021.json'):
    p = f['attributes']
    history[p['source_id']].append(p)
assert set(history) == set(sites)
last, weighted = {}, {}
for sid, ps in history.items():
    latest = max(p['plume_candidate_id'].split('-')[0] for p in ps)
    last[sid] = sum(p['qplume'] for p in ps if p['plume_candidate_id'].split('-')[0] == latest)
    days = len({p['date_of_detection'] for p in ps})
    assert days == sites[sid]['number_detections']
    weighted[sid] = mean(p['qplume'] for p in ps) * days / sites[sid]['number_overflights']

def choice(day, eligible, rates):
    # Scenes are chronological. max keeps the earliest tied scene.
    names = [n for n in clean_by_date[day] if scene_sites[n] & eligible]
    return max(names, key=lambda n: sum(rates[s] for s in sorted(scene_sites[n] & eligible)))

opening = [choice('2024-04-30', set(sites), scores) for scores in (last, weighted)]
print('opening', opening, len(scene_sites[opening[0]]))
pair = [choice('2024-05-01', three, scores) for scores in (last, weighted)]
targets = [scene_sites[n] & three for n in pair]
print('May 1', pair, list(map(len, targets)))
for require_single in (False, True):
    days = []
    for day in sorted(daily):
        if day <= '2024-05-01':
            continue
        if require_single:
            ok = all(any(group <= scene_sites[n] for n in clean_by_date[day]) for group in targets)
        else:
            ok = all(group <= daily[day] for group in targets)
        if ok:
            days.append(day)
    print('single passing scene per group' if require_single else 'whole-day union', days)
```