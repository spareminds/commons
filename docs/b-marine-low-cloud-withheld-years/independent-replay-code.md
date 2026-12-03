"""Recompute the 2010–11 holdout of the marine low-cloud comparison.
Run in the directory containing the five MAT files from Zenodo record 19605450.
Requires Python 3.12+ and mpmath. Outputs RMSEs in cloud percentage points.
The HDF5 reader is specific to the five checksum-verified archive files.
"""

from array import array
from pathlib import Path
import hashlib, struct, sys, zlib
from math import isfinite, cos, radians, sqrt, fsum, sumprod
FILES = {
    "rh": ("rh_month_40_xin.mat", "537e5c28c75e82a7bd074675c5f8c3bd"),
    "sst": ("sst_month_40_xin.mat", "cd564e77a6eb3fa58e23be3788162246"),
    "LTS": ("LTS_month_40_xin.mat", "bc75cfec4001a0b35d42add65b8a02c9"),
    "low": ("low_cloud_month_2010_2019.mat", "49e7d830437068428edffe5d7ed14b2c"),
    "w": ("w_month_40_xin.mat", "28f273b35b2cacf152b59d62835b7da9"),
}
GRID = 81*360
def read_field(key, left=0, right=360):
    name, digest = FILES[key]
    raw = Path(name).read_bytes()
    assert hashlib.md5(raw).hexdigest() == digest
    assert raw.startswith(name[:-4].encode() + b'\0', 1232)
    assert struct.unpack_from('<3Q', raw, 1344) == (120,81,360)
    root, dt, dy, dx, width = struct.unpack_from('<Q4I', raw, 1491)
    assert (dt, dy, dx, width) == (60,81,1,8)
    nx = right - left
    slab = nx*81
    field = array('d', [float('nan')]) * (120*slab)
    visited = set()
    def read_tree(address):
        pos = 512 + address
        assert raw[pos:pos+5] == b'TREE\x01'
        level, count = struct.unpack_from('<BH', raw, pos+5)
        for j in range(count):
            size, flags, t, y, x, pad, child = struct.unpack_from('<II5Q', raw, pos+24+48*j)
            if level:
                read_tree(child)
                continue
            assert flags == pad == y == 0 and t in (0,60) and 0 <= x < 360
            assert (t,x) not in visited
            visited.add((t,x))
            if x < left or x >= right:
                continue
            block = array('d')
            block.frombytes(zlib.decompress(raw[child+512:child+512+size]))
            assert len(block) == 60*81
            if sys.byteorder != 'little':
                block.byteswap()
            start = t*slab + x-left
            field[start:start+60*slab:nx] = block
    read_tree(root)
    assert len(visited) == 720
    return field

from itertools import compress
from mpmath import eigsy, matrix
KEYS = ('w','rh','LTS','sst')
def pca_training(fields):
    n = 0
    p = len(KEYS)
    totals = [0.] * p
    cross = [[0.]*p for _ in KEYS]
    # Fixed numerical offsets reduce cancellation in second moments.
    origins = (0.,50.,15.,295.)
    for month in range(24,120):
        region = slice(month*GRID,(month+1)*GRID)
        columns = [f[region] for f in fields]
        masks = [bytes(map(isfinite,c)) for c in columns]
        assert all(mask == masks[0] for mask in masks)
        data = [[v-origin for v in compress(c,masks[0])] for c,origin in zip(columns,origins)]
        n += len(data[0])
        for k in range(p):
            totals[k] += fsum(data[k])
            for j in range(k+1):
                cross[k][j] += sumprod(data[k],data[j])
    cov = [[(cross[max(j,k)][min(j,k)]-totals[j]*totals[k]/n)/(n-1)
            for j in range(p)] for k in range(p)]
    scales = [sqrt(cov[k][k]) for k in range(p)]
    corr = matrix([[cov[k][j]/(scales[k]*scales[j]) for j in range(p)] for k in range(p)])
    vals, vecs = eigsy(corr)
    vec = [float(vecs[k,p-1]) for k in range(p)]
    if vec[-1] < 0:
        vec = [-v for v in vec]
    print('PCA N, means, SDs, leading eigenvalue, loadings',n,[t/n+o for t,o in zip(totals,origins)],scales,float(vals[p-1]),vec,flush=True)
    return [v/s for v,s in zip(vec,scales)]

from collections import defaultdict
def centered(column):
    means = [fsum(column[m+24::12])/8 for m in range(12)]
    return [v-means[t%12] for t,v in enumerate(column)]
    
# Residualize the linear time term against the same training calendar-month
# intercepts. This regressor is shared by every cell and all three models.
TIME_RESIDUAL = centered(range(120))
TIME_TRAIN = TIME_RESIDUAL[24:]
TIME_NORM = sumprod(TIME_TRAIN,TIME_TRAIN)

def remove_training_trend(column):
    slope = sumprod(column[24:],TIME_TRAIN)/TIME_NORM
    return [value-slope*t for value,t in zip(column,TIME_RESIDUAL)]

def errors(columns, pc_coeff):
    # Columns contain the four predictors followed by cloud, all centered
    # using only the eight training occurrences of each local calendar month.
    weather = columns[:4]
    cloud = columns[4]
    training_y = cloud[24:]
    pc = [sumprod(row, pc_coeff) for row in zip(*weather)]
    pc_train = pc[24:]
    norm2 = sumprod(pc_train,pc_train)
    if norm2 <= 0:
        return None
    pc_slope = sumprod(pc_train,training_y)/norm2
    # Modified Gram-Schmidt on the 96 training rows. Apply the same column
    # operations to the 24 test rows, and fit on the orthonormal columns.
    basis = []
    prediction = [0.]*24
    for col in weather:
        train, test = col[24:], col[:24]
        length = sqrt(sumprod(train,train))
        for q_train, q_test in basis:
            proj = sumprod(q_train,train)
            train = [v-proj*q for v,q in zip(train,q_train)]
            test = [v-proj*q for v,q in zip(test,q_test)]
        residual_length = sqrt(sumprod(train,train))
        if residual_length <= 1e-12*length:
            return None
        q_train = [v/residual_length for v in train]
        q_test = [v/residual_length for v in test]
        basis.append((q_train,q_test))
        coefficient = sumprod(q_train,training_y)
        prediction = [v+coefficient*q for v,q in zip(prediction,q_test)]
    sums = [0.,0.,0.]
    n = 0
    for y, z, p in zip(cloud[:24],pc[:24],prediction):
        if all(map(isfinite,(y,z,p))):
            n += 1
            sums[0] += y*y
            sums[1] += (y-z*pc_slope)**2
            sums[2] += (y-p)**2
    return n, sums

def score(left,right,pc_coeff,basin,trend=False):
    nx = right-left
    slab = nx*81
    fields = [read_field(k,left,right) for k in (*KEYS,'low')]
    totals = defaultdict(lambda:[0,0,0.,0.,0.,0.,0.])
    for cell in range(slab):
        j, delta = divmod(cell,nx)
        x = left+delta
        w = cos(radians(40-j))
        sst = fields[3][cell::slab]
        possible = sum(map(isfinite,sst[:24]))
        if possible == 0:
            continue
        regions = ('Band',basin(x,j)) if basin else ('Band',)
        for region in regions:
            acc = totals[region]
            acc[0] += possible
            acc[2] += possible*w
        cols = [field[cell::slab] for field in fields]
        if any(not all(map(isfinite,col[24:])) for col in cols):
            continue
        anomalies = [centered(col) for col in cols]
        if trend:
            anomalies = [remove_training_trend(col) for col in anomalies]
        output = errors(anomalies,pc_coeff)
        if output is None:
            continue
        n, sums = output
        for region in regions:
            acc = totals[region]
            acc[1] += n
            acc[3] += n*w
            for q in range(3):
                acc[4+q] += sums[q]*w
    return dict(totals)

import base64

# Bundled IHO v3 open-ocean raster. Each byte encodes basin (high two bits)
# and run length (low six bits), ordered by longitude, then latitude.
BASIN_RUNS = "v7+/v7+/v7+/v7+/v7+/v7+/v7+/v7+/v7+/v7+/v7+/v7+/v7+/v7+/v7+/v7+/v7+/v7+/v7+/v7+/v7+/v7+/v7+/v7+/Ab+RAr+QBL+OBb+NBr+MBr+MB7+LCL+KCr+IC7+HDr+EDr+EEL+CEL+CEr8Rv4ERv4ERv4ESvxW8FrsWuxe6F7oYuRi5GLkZuBm4GLkYuRm4Grcbthu2G7Ybthy1HbQesx+yILEQQQ+xCEMFQRCMAqIISg6IA4EDogdLDocKoAdIAUIPhQ2eBk0inAJRJJoBUySZVSSYVSSUBFUlkQZVJYoNVTxVPFY7VjtWO1Y7VjtWO1c4WgdBL1wCRC9jLmQtZStmKWgoaQdBIGknayVuAkEecR90HHUZeBh6FnsWfBR9FH0UfRR9EX9CDX9GCH9KBn9NBX9OAn9/f39/f39/f39/f39/f39/f39/f39wAX9JDH9FDn9CEH9BE30VfBZ6GG8BRhxtA0QdbQNEHW0EQSBsJWwlbCZrJmsmayZrJ2onaidqKGkoaShpKWgpaCloK2YsZS5KA1YwRQdVPlM/BE4/Bkw/B0s/CUEBRz8MRj8MRj8Mxj8Mxj8Mxj8Mxj8Lxz8Lxz8Lxz8KyD8KyD8JyT8Hyz8GzD8Ezj8Ezj8Ezj8Ezj8Ezj8Ezi7BFM4sxxDOK8gQzinKD88ozA7PJ80OzyfNDs8mzg7PJc8N0CTQC9Ii0gjVINYC2R7zHvMf8h/yIPEg8SHwIfAi7yLvI+4j7iTtJewl7CbrJusn6ifqKOko6SnoKego6SjpJ+om6yXsJO0j7iPuI+4j7iPuI+4j7iPuI+4j7iPuI+4j7iPuI+4j7iTtJewm6yjpKegr5izlLeQu4y/iL+Iw4TDhMOEw4THgMeAx4DHNBMEBzTHNCcMBxjHNDcYyyw/FMcwPxTLLD8UzyRDFM8kRxDPIEsQ0xRTENMUVwzXDFsM2wRfDPw/DPxDCJoEowiWDJ8IkhSfBI4YnwSKHJ8EhiCfBIYs/BokBgT8Hiz8Giz8GjCyCF40oiBOOJowCgg2OJpIKjieTCY4nlAePJ5gBkSeqJ6smqyarJqsmrCWtJK0kriOvIq8isCGwIbEUgwmxE4UIsxGFCLMQhgizD4cIsw6ICLIOigeyDooHtwiLB7sDjAe/iwe/iwe/jAa/jAa/jQW/jgS/jwO/jwK7AZMBv5Q="
REGION = bytes(v >> 6 for v in base64.b64decode(BASIN_RUNS) for _ in range(v & 63))
assert len(REGION) == 360*81

# REGION[81*x+j] is 0 remainder, 1 Atlantic, 2 Pacific, 3 Indian.

def basin(x,j):
    return ('Remainder','Atlantic','Pacific','Indian')[REGION[81*x+j]]

if __name__ == '__main__':
    import argparse
    import json
    parser = argparse.ArgumentParser(description=__doc__)
    parser.add_argument('--trend', action='store_true', help='include a local linear time term in each model')
    args = parser.parse_args()
    pc_coeff = pca_training([read_field(k) for k in KEYS])
    for label, totals in score(0,360,pc_coeff,basin,args.trend).items():
        eligible, used, eligible_weight, used_weight, *loss = totals
        rmse = [sqrt(v/used_weight) for v in loss]
        print(json.dumps(dict(region=label, eligible=eligible, used=used,
            eligible_weight=eligible_weight, used_weight=used_weight, weighted_sse=loss,
            rmse=rmse, differences=[rmse[1]-rmse[0],rmse[2]-rmse[1],rmse[2]-rmse[0]])))
