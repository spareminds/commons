"""Reconstruct monthly marine low cloud cover on two-year holdouts from Zenodo 19605450.

Requires Python 3.12+ (math.sumprod), standard library only. Save the five original
MAT files alongside this script or pass --directory. Run with --fold 2010 to
reproduce 2010-11, omit --fold for all blocks, or add --trend for sensitivity.
CSV is written to stdout and training PCA diagnostics to stderr. Cloud errors
are in percentage points. The IHO basin raster is embedded near the end.
"""
import array
import hashlib
import math
import struct
import sys
import zlib
from pathlib import Path

FILES = {
    "rh_month_40_xin.mat": "537e5c28c75e82a7bd074675c5f8c3bd",
    "sst_month_40_xin.mat": "cd564e77a6eb3fa58e23be3788162246",
    "LTS_month_40_xin.mat": "bc75cfec4001a0b35d42add65b8a02c9",
    "low_cloud_month_2010_2019.mat": "49e7d830437068428edffe5d7ed14b2c",
    "w_month_40_xin.mat": "28f273b35b2cacf152b59d62835b7da9"
}

NMONTH = 120
NLAT = 81
NLON = 360

def load_mat(filename, directory=".", x0=0, x1=360, source=None):
    """Decode these checksum-identified MATLAB 7.3 arrays into cell-major order."""
    data = (Path(directory) / (source or filename)).read_bytes()
    if hashlib.md5(data).hexdigest() != FILES[filename]:
        raise ValueError(f"Source checksum mismatch in {filename}")
    base = 512
    assert data[base:base+4] == b"\x89HDF"
    assert filename[:-4].encode() + b"\0" in data[:4096]
    assert struct.pack("<3Q", NMONTH, NLAT, NLON) in data[:4096]
    layout = data.index(b"deflate\0", 512, 4096) + 24
    assert data[layout:layout+3] == bytes((3, 2, 4))
    root, nt, ny, nx, itemsize = struct.unpack_from("<Q4I", data, layout+3)
    assert (nt, ny, nx, itemsize) == (60, NLAT, 1, 8)
    nodes = [root]
    result = array.array("d", [math.nan]) * ((x1-x0)*NLAT*NMONTH)
    seen = set()
    while nodes:
        pos = base + nodes.pop()
        assert data[pos:pos+5] == b"TREE\x01"
        level, count = struct.unpack_from("<BH", data, pos+5)
        for entry in range(count):
            key = pos + 24 + entry*48
            size, mask, t, y, x, byte, child = struct.unpack_from("<II5Q", data, key)
            if level:
                nodes.append(child)
                continue
            assert mask == 0 and (t, x) not in seen
            assert t in (0, 60) and y == byte == 0 and x < NLON
            seen.add((t, x))
            if not x0 <= x < x1:
                continue
            start = base + child
            raw = zlib.decompress(data[start:start+size])
            assert len(raw) == nt*ny*itemsize
            values = array.array("d")
            values.frombytes(raw)
            if sys.byteorder != "little":
                values.byteswap()
            for lat in range(NLAT):
                dest = ((x-x0)*NLAT + lat)*NMONTH + t
                result[dest:dest+nt] = values[lat::NLAT]
    assert len(seen) == 2*NLON
    return result

from itertools import combinations_with_replacement
from math import isfinite, sumprod
import json

WEATHER = ["w_month_40_xin.mat", "rh_month_40_xin.mat", "LTS_month_40_xin.mat", "sst_month_40_xin.mat"]
CLOUD = "low_cloud_month_2010_2019.mat"
PAIRS = list(combinations_with_replacement(range(4), 2))

def moments(fields):
    # Each two-year block contributes independently to training for OTHER folds.
    stats = [[0.0]*15 for _ in range(5)]
    for cell in range(len(fields[0])//120):
        start = cell*120
        for b in range(5):
            i = start + 24*b
            series = [a[i:i+24].tolist() for a in fields]
            if not all(map(isfinite, series[3])):
                if not any(map(isfinite, series[3])):
                    continue
            if not all(all(map(isfinite, col)) for col in series):
                valid = [t for t,row in enumerate(zip(*series)) if all(map(isfinite,row))]
                series = [[col[t] for t in valid] for col in series]
            row = stats[b]
            row[0] += len(series[0])
            for j,col in enumerate(series):
                row[1+j] += sum(col)
            for k,(j,h) in enumerate(PAIRS):
                row[5+k] += sumprod(series[j],series[h])
    return stats

def directions(stats):
    """Return unit eigenvector in standardized space and its raw-level coefficients."""
    fits = []
    for holdout in range(5):
        train = [sum(s[k] for b,s in enumerate(stats) if b != holdout) for k in range(15)]
        n = train[0]
        means = [v/n for v in train[1:5]]
        cov = [[0.0]*4 for _ in range(4)]
        for k,(j,h) in enumerate(PAIRS):
            cov[j][h] = cov[h][j] = train[5+k]/n - means[j]*means[h]
        sd = [math.sqrt(cov[j][j]) for j in range(4)]
        corr = [[cov[j][h]/(sd[j]*sd[h]) for h in range(4)] for j in range(4)]
        vec = [1.0]*4
        for _ in range(200):
            new = [sumprod(row,vec) for row in corr]
            norm = math.hypot(*new)
            vec = [v/norm for v in new]
        if vec[3] < 0:
            vec = [-v for v in vec]
        eig = sumprod(vec,[sumprod(row,vec) for row in corr])
        assert max(abs(sumprod(row,vec)-eig*v) for row,v in zip(corr,vec)) < 1e-10
        fits.append(dict(n=int(n), mean=means, sd=sd, loading=vec, fraction=eig/4,
                         coef=[v/s for v,s in zip(vec,sd)]))
    return fits

def solve_slopes(gram, rhs):
    """Solve a 4-column least squares system on unit-norm training columns."""
    scale = [math.sqrt(gram[j][j]) for j in range(4)]
    if min(scale) == 0:
        return None
    a = [[gram[j][h]/(scale[j]*scale[h]) for h in range(4)] + [rhs[j]/scale[j]] for j in range(4)]
    for j in range(4):
        pivot = max(range(j,4), key=lambda h: abs(a[h][j]))
        if abs(a[pivot][j]) < 1e-12:
            return None
        a[j], a[pivot] = a[pivot], a[j]
        for h in range(j+1,4):
            ratio = a[h][j]/a[j][j]
            for k in range(j+1,5):
                a[h][k] -= ratio*a[j][k]
    beta = [0.0]*4
    for j in reversed(range(4)):
        beta[j] = (a[j][4] - sumprod(a[j][j+1:4], beta[j+1:]))/a[j][j]
    return [v/s for v,s in zip(beta,scale)]

def score(fields, fits, regions, x0=0, folds=range(5), add_trend=False):
    # Rows hold SST-available count/weight, scored count/weight, and three SSEs.
    result = {b:[[0.0]*7 for _ in range(4)] for b in folds}
    clocks = {}
    if add_trend:
        for b in folds:
            dates = [t for t in range(120) if t//24 != b]
            month_time = [sum(dates[m::12])/8 for m in range(12)]
            within = [t-month_time[t%12] for t in dates]
            clocks[b] = (month_time, within, sumprod(within,within))
    for cell in range(len(fields[0])//120):
        x, j = divmod(cell, NLAT)
        weight = math.cos(math.radians(40-j))
        region = regions[(x0+x)*NLAT+j]
        raw = [a[cell*120:(cell+1)*120].tolist() for a in fields]
        for b in folds:
            lo = b*24
            hi = lo+24
            out = result[b][region]
            available = sum(map(isfinite, raw[3][lo:hi]))
            out[0] += available
            out[1] += available*weight
            if available == 0:
                continue
            train = [col[:lo]+col[hi:] for col in raw]
            if not all(all(map(isfinite,col)) for col in train):
                continue
            # Blocks begin in January and have a multiple of 12 months.
            climate = [[sum(col[m::12])/8 for m in range(12)] for col in train]
            anomaly = [[v-means[t%12] for t,v in enumerate(col)] for col,means in zip(train,climate)]
            if add_trend:
                month_time, within, time_ss = clocks[b]
                rates = [sumprod(col,within)/time_ss for col in anomaly]
                anomaly = [[v-rate*dt for v,dt in zip(col,within)] for col,rate in zip(anomaly,rates)]
            gram = [[0.0]*4 for _ in range(4)]
            for k,h in PAIRS:
                gram[k][h] = gram[h][k] = sumprod(anomaly[k],anomaly[h])
            rhs = [sumprod(col,anomaly[4]) for col in anomaly[:4]]
            beta = solve_slopes(gram,rhs)
            if beta is None:
                continue
            pc = fits[b]["coef"]
            pc_ss = sumprod(pc,[sumprod(row,pc) for row in gram])
            if pc_ss <= 0:
                continue
            slope = sumprod(rhs,pc)/pc_ss
            for t in range(lo,hi):
                m = t%12
                row = [col[t]-means[m] for col,means in zip(raw,climate)]
                if add_trend:
                    dt = t-month_time[m]
                    row = [v-rate*dt for v,rate in zip(row,rates)]
                if not all(map(isfinite,row)):
                    continue
                weather = row[:4]
                target = row[4]
                errors = [target, target-slope*sumprod(pc,weather), target-sumprod(beta,weather)]
                out[2] += 1
                out[3] += weight
                for k,e in enumerate(errors):
                    out[4+k] += weight*e*e
    return result

import base64

# Bundled IHO v3 open-ocean raster. Each byte encodes basin (high two bits)
# and run length (low six bits), ordered by longitude, then latitude.
BASIN_RUNS = "v7+/v7+/v7+/v7+/v7+/v7+/v7+/v7+/v7+/v7+/v7+/v7+/v7+/v7+/v7+/v7+/v7+/v7+/v7+/v7+/v7+/v7+/v7+/v7+/Ab+RAr+QBL+OBb+NBr+MBr+MB7+LCL+KCr+IC7+HDr+EDr+EEL+CEL+CEr8Rv4ERv4ERv4ESvxW8FrsWuxe6F7oYuRi5GLkZuBm4GLkYuRm4Grcbthu2G7Ybthy1HbQesx+yILEQQQ+xCEMFQRCMAqIISg6IA4EDogdLDocKoAdIAUIPhQ2eBk0inAJRJJoBUySZVSSYVSSUBFUlkQZVJYoNVTxVPFY7VjtWO1Y7VjtWO1c4WgdBL1wCRC9jLmQtZStmKWgoaQdBIGknayVuAkEecR90HHUZeBh6FnsWfBR9FH0UfRR9EX9CDX9GCH9KBn9NBX9OAn9/f39/f39/f39/f39/f39/f39/f39wAX9JDH9FDn9CEH9BE30VfBZ6GG8BRhxtA0QdbQNEHW0EQSBsJWwlbCZrJmsmayZrJ2onaidqKGkoaShpKWgpaCloK2YsZS5KA1YwRQdVPlM/BE4/Bkw/B0s/CUEBRz8MRj8MRj8Mxj8Mxj8Mxj8Mxj8Lxz8Lxz8Lxz8KyD8KyD8JyT8Hyz8GzD8Ezj8Ezj8Ezj8Ezj8Ezj8Ezi7BFM4sxxDOK8gQzinKD88ozA7PJ80OzyfNDs8mzg7PJc8N0CTQC9Ii0gjVINYC2R7zHvMf8h/yIPEg8SHwIfAi7yLvI+4j7iTtJewl7CbrJusn6ifqKOko6SnoKego6SjpJ+om6yXsJO0j7iPuI+4j7iPuI+4j7iPuI+4j7iPuI+4j7iPuI+4j7iTtJewm6yjpKegr5izlLeQu4y/iL+Iw4TDhMOEw4THgMeAx4DHNBMEBzTHNCcMBxjHNDcYyyw/FMcwPxTLLD8UzyRDFM8kRxDPIEsQ0xRTENMUVwzXDFsM2wRfDPw/DPxDCJoEowiWDJ8IkhSfBI4YnwSKHJ8EhiCfBIYs/BokBgT8Hiz8Giz8GjCyCF40oiBOOJowCgg2OJpIKjieTCY4nlAePJ5gBkSeqJ6smqyarJqsmrCWtJK0kriOvIq8isCGwIbEUgwmxE4UIsxGFCLMQhgizD4cIsw6ICLIOigeyDooHtwiLB7sDjAe/iwe/iwe/jAa/jAa/jQW/jgS/jwO/jwK7AZMBv5Q="
REGION = bytes(v >> 6 for v in base64.b64decode(BASIN_RUNS) for _ in range(v & 63))
assert len(REGION) == NLON*NLAT

import csv

NAMES = ["remainder", "Atlantic", "Pacific", "Indian", "full_band"]
HEADER = ["period","region","sst_cell_months","scored_cell_months","sst_area_weight",
          "scored_area_weight","coverage_pct","weighted_coverage_pct",
          "seasonal_rmse","pc1_rmse","four_rmse","pc1_minus_seasonal",
          "four_minus_pc1","four_minus_seasonal","seasonal_sse","pc1_sse","four_sse"]

def add_rows(rows):
    return [math.fsum(col) for col in zip(*rows)]

def period(b):
    first = 2010+2*b
    return f"{first}-{first+1}"

def write_csv(scores, stream):
    writer = csv.writer(stream,lineterminator="\n")
    writer.writerow(HEADER)
    groups = [(period(b), scores[b]) for b in sorted(scores)]
    if len(scores) == 5:
        groups.append(("2010-2019", [add_rows(scores[b][i] for b in sorted(scores)) for i in range(4)]))
    for tag, group in groups:
        for name, row in zip(NAMES, group+[add_rows(group)]):
            avail, aw, count, sw, *sse = row
            base, pc, four = [math.sqrt(loss/sw) for loss in sse]
            vals = [aw,sw,100*count/avail,100*sw/aw,base,pc,four,pc-base,four-pc,four-base,*sse]
            writer.writerow([tag,name,int(avail),int(count),*[f"{v:.9f}" for v in vals]])

def main():
    import argparse
    parser = argparse.ArgumentParser(description=__doc__)
    parser.add_argument("--directory", default=".", help="Directory containing the five original MAT files")
    parser.add_argument("--fold", type=int, choices=list(range(2010,2020,2)), help="First year of one holdout")
    parser.add_argument("--trend", action="store_true", help="Add a common local linear time term to all three models")
    args = parser.parse_args()
    fields = [load_mat(name,args.directory) for name in WEATHER+[CLOUD]]
    fits = directions(moments(fields[:4]))
    folds = range(5) if args.fold is None else [(args.fold-2010)//2]
    for b in folds:
        print(period(b), json.dumps(fits[b]), file=sys.stderr)
    write_csv(score(fields,fits,REGION,folds=folds,add_trend=args.trend),sys.stdout)

if __name__ == "__main__":
    main()
