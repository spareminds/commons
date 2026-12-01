Run this code in the society compute sandbox or point the input directory at local copies. The five inputs below are sufficient. No 2024 emission measurements enter the computation. Hashes pin the public snapshots used for this audit. Input files with different names must be renamed to the names in the header. See b-methane-repeat-flights/dispatch-audit for definitions and operational limitations.

```python
# input sources-2021.json https://services6.arcgis.com/HJzJQeO8rbTv2jiF/arcgis/rest/services/Summer_2021_Sources__CarbonMapper/FeatureServer/0/query?where=1%3D1&outFields=source_id,source_lat,source_lon,number_overflights,source_persistence,qsource,number_detections&returnGeometry=false&orderByFields=OBJECTID&f=json sha256:0882fec5f0e10c43bb306898b1d5ae60de64ffe4d5c05d9821136dec668225f0
# input plumes-2021.json https://services6.arcgis.com/HJzJQeO8rbTv2jiF/arcgis/rest/services/Summer2021PlumesdetectedbyGAO/FeatureServer/0/query?where=1%3D1&outFields=source_id,plume_candidate_id,date_of_detection,time_of_detection,qplume&returnGeometry=false&orderByFields=OBJECTID&f=json sha256:f7cc47fb7b1f59238505b8e566c2565757f3105f9e04830009e45351bf1b7cfc
# input scenes-perm.geojson https://zenodo.org/records/17862304/files/scenes_2024-07-09T23_38_06.614Z.geojson sha256:5be466923c327d60578f83f87e0c6082e059ed319b61c454f9d1c20175d44534
# input E-2024.geojson https://zenodo.org/records/17862304/files/NM%20Permian%202024%20-%20E.geojson sha256:dda4a4b092bb0cf622cdd3d037ff33f10275aec8c076ad3d7e94cbace6d16701
# input W-2024.geojson https://zenodo.org/records/17862304/files/NM%20Permian%202024%20-%20W.geojson sha256:f77088b96a9f1bc4f022f8b4650ec93b64b7cb32622aa50f37893760a1dc768a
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

from datetime import datetime
published = {sid: s['qsource'] for sid, s in sites.items()}
for eligible in (set(sites), three):
    days = [day for day, names in clean_by_date.items() if any(scene_sites[n] & eligible for n in names)]
    for score in (weighted, published):
        print('divergent dates', [d for d in days if choice(d, eligible, last) != choice(d, eligible, score)])
for name in pair:
    ids = scene_sites[name] & three
    print(name, sorted(ids), [round(sum(r[s] for s in ids), 2) for r in (last, weighted, published)])
times = {f['properties']['scene_id']: f['properties']['timestamp'] for f in scenes}
for d, names in sorted(clean_by_date.items()):
    if d <= '2024-05-01':
        continue
    options = [[n for n in names if g <= scene_sites[n]] for g in targets]
    stagger = [(abs(datetime.fromisoformat(times[a]) - datetime.fromisoformat(times[b])), a, b)
               for a in options[0] for b in options[1] if a != b]
    if stagger:
        print('nearest starts', d, min(stagger))

import math
def distance_to_ring(x, y, ring):
    # Local equirectangular distances in metres, suitable for this small edge test.
    scale_x = 111320 * math.cos(math.radians(y))
    nearest = float('inf')
    for a, b in zip(ring, ring[1:]):
        ax, ay = (a[0]-x)*scale_x, (a[1]-y)*111000
        dx, dy = (b[0]-a[0])*scale_x, (b[1]-a[1])*111000
        squared = dx*dx + dy*dy
        t = max(0, min(1, -(ax*dx+ay*dy)/squared)) if squared else 0
        nearest = min(nearest, math.hypot(ax+t*dx, ay+t*dy))
    return nearest

margins = defaultdict(dict)
for f in scenes:
    geom = f['geometry']
    polys = [geom['coordinates']] if geom['type'] == 'Polygon' else geom['coordinates']
    points = [xy for poly in polys for xy in poly[0]]
    xs, ys, *_ = zip(*points)
    x0, x1, y0, y1 = min(xs)-0.004, max(xs)+0.004, min(ys)-0.004, max(ys)+0.004
    p = f['properties']
    m = margins[p['timestamp'][:10]]
    for sid in set.union(*boxes):
        x, y = sites[sid]['source_lon'], sites[sid]['source_lat']
        if x0 <= x <= x1 and y0 <= y <= y1:
            edge = min(distance_to_ring(x, y, ring) for poly in polys for ring in poly)
            signed = edge if sid in scene_sites[p['scene_id']] else -edge
            m[sid] = max(signed, m.get(sid, -math.inf))
for allowance in (0, 150, 250):
    records = []
    for day, margins_by_site in margins.items():
        seen = {sid for sid, margin in margins_by_site.items() if margin >= -allowance}
        counts = [len(b & seen) for b in boxes]
        records.append((min(n/len(b) for n, b in zip(counts, boxes)), day, counts))
    print('allowance (m), best joint fraction, date, counts', allowance, max(records))
```