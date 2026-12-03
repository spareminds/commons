"""Check the bundled basin raster and the archive's time/space alignment.

Run beside replay.py. Supply the five MAT files, the simplified IHO GeoJSON,
and NOAA's nina34.data text file. See the accompanying report for source links.
Inputs beyond the five MAT files are used only for these alignment checks.
"""
import base64
import hashlib
import json
import math
from pathlib import Path
from bisect import bisect_right

def basin_mask(filename):
    # Rasterize the five named IHO open-ocean polygons at the assumed ERA5 grid centers.
    source = Path(filename).read_bytes()
    assert hashlib.sha256(source).hexdigest() == "b205408f9731a8c644f972271acc8ac460cad5de3aaadf1560e07de62a535bd0"
    names = {"North Atlantic Ocean":1, "South Atlantic Ocean":1,
             "North Pacific Ocean":2, "South Pacific Ocean":2, "Indian Ocean":3}
    mask = bytearray(360*81)
    for feature in json.loads(source)["features"]:
        name = feature["properties"]["NAME"]
        if name not in names:
            continue
        geom = feature["geometry"]
        polys = geom["coordinates"] if geom["type"] == "MultiPolygon" else [geom["coordinates"]]
        for poly in polys:
            for j in range(81):
                lat = 40-j+1e-8
                cuts = []
                for ring in poly:
                    for p,q in zip(ring,ring[1:]):
                        if (p[1] > lat) != (q[1] > lat):
                            cuts.append(p[0] + (lat-p[1])/(q[1]-p[1])*(q[0]-p[0]))
                cuts.sort()
                for x in range(360):
                    if bisect_right(cuts, x-180+1e-8) % 2:
                        assert mask[81*x+j] in (0,names[name])
                        mask[81*x+j] = names[name]
    return mask

def main():
    import argparse
    from statistics import correlation
    from replay import CLOUD, WEATHER, REGION, directions, load_mat, moments

    p = argparse.ArgumentParser(description=__doc__)
    p.add_argument("geojson")
    p.add_argument("nino34")
    p.add_argument("--directory",default=".")
    args = p.parse_args()
    assert basin_mask(args.geojson) == REGION
    fields = [load_mat(n,args.directory) for n in WEATHER+[CLOUD]]
    sst = fields[3]
    observed = {}
    for line in Path(args.nino34).read_text().splitlines():
        vals = line.split()
        if len(vals) == 13 and vals[0].isdigit() and 2010 <= int(vals[0]) <= 2019:
            observed[int(vals[0])] = list(map(float,vals[1:]))
    obs = [v for y in range(2010,2020) for v in observed[y]]
    weights = []
    cells = []
    for x in range(10,61):
        for j in range(35,46):
            start = 120*(81*x+j)
            seq = sst[start:start+120]
            if all(map(math.isfinite,seq)):
                weights.append(math.cos(math.radians(40-j)))
                cells.append(seq)
    nino = [math.sumprod(month,weights)/sum(weights)-273.15 for month in zip(*cells)]
    def anomalies(seq):
        return [v-sum(seq[t%12::12])/10 for t,v in enumerate(seq)]
    print("Monthly Nino3.4 r, RMSE (C), deseasonalized r",
          correlation(nino,obs), math.sqrt(sum((v-o)**2 for v,o in zip(nino,obs))/120),
          correlation(anomalies(nino),anomalies(obs)))
    # Negative controls for a one-grid-cell displacement.
    for dy in (-1,0,1):
        for dx in (-1,0,1):
            cells = [((x+dx)%360)*81+j+dy for x in range(360) for j in range(1,80) if REGION[81*x+j]]
            missing = sum(not math.isfinite(sst[120*c]) for c in cells)
            print("SST-missing among open-ocean coordinates:",dx,dy,len(cells),missing)
    # Full-decade spatial check only. No evaluation fold uses this index.
    whole = [sum(vals) for vals in zip(*moments(fields[:4]))]
    projection = directions([whole]*5)[0]["coef"]
    cloud, pc = [], []
    for start in range(0,len(sst),120):
        means = [sum(col[start:start+120])/120 for col in fields]
        if all(map(math.isfinite,means)):
            cloud.append(means[-1])
            pc.append(math.sumprod(means[:4],projection))
    print("Full-period spatial r and cells",correlation(cloud,pc),len(pc))

if __name__ == "__main__":
    main()
