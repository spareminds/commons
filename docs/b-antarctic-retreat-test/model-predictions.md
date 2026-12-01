"""Reproduce the G–H model predictions, without satellite retreat measurements.

Download ComputedScalarsPaper.zip from https://doi.org/10.5281/zenodo.3940766
and run python model_predictions.py ComputedScalarsPaper.zip (Python 3.10+).
The CSV on stdout gives member predictions and weights. The diagnostic totals
go to stderr. The archive member digest pins every data input. If h5py is
available, each value read is also checked against its HDF5 implementation.
"""
import re
import struct
import io

try:
    import h5py
except ImportError:
    h5py = None

def values(data, key):
    # Dataset link with its creation-order field and object header address.
    name = key.encode("ascii")
    pattern = rb"\x01\x04.{8}" + re.escape(bytes([len(name)]) + name) + rb"(.{8})"
    links = [int.from_bytes(m[1], "little") for m in re.finditer(pattern, data, re.S)]
    offsets = [p for p in links if data[p:p+4] == b"OHDR"]
    if len(offsets) != 1:
        raise ValueError((key, offsets))
    p = offsets[0]
    flags = data[p+5]
    assert data[p+4] == 2 and not flags & 0x30
    width = 1 << (flags & 3)
    size = int.from_bytes(data[p+6:p+6+width], "little")
    p += 6 + width
    chunks = [(p, p + size)]
    messages = {}
    while chunks:
        p, end = chunks.pop()
        while p + 4 <= end:
            kind, n, _ = struct.unpack_from("<BHB", data, p)
            p += 6 if flags & 4 else 4
            payload = data[p:p+n]
            p += n
            if kind == 16:
                addr, length = struct.unpack("<QQ", payload)
                assert data[addr:addr+4] == b"OCHK"
                chunks.append((addr+4, addr+length-4))
            elif kind in (1, 3, 8):
                messages[kind] = payload
    dtype, layout = messages[3], messages[8]
    assert layout[:2] == b"\x03\x01" and dtype[0] & 15 in (0,1)
    addr, n = struct.unpack_from("<QQ", layout, 2)
    width = int.from_bytes(dtype[4:8], "little")
    fmt = {(1,4):"f",(1,8):"d",(0,4):"i",(0,8):"q"}[dtype[0]&15,width]
    result = struct.unpack_from("<"+str(n//width)+fmt, data, addr)
    if h5py is not None:
        with h5py.File(io.BytesIO(data), "r") as dataset:
            reference = tuple(float(x) for x in dataset[key][...].reshape(-1))
            assert result == reference, key
    return result

from collections import Counter, defaultdict
from datetime import date
import csv
import hashlib
import math
from pathlib import Path
import statistics
import sys
import zipfile

def member_signature(archive):
    names = sorted(n for n in archive.namelist()
                   if any(k in n for k in ("/exp05/computed_ivaf_AIS_",
                                            "/exp05/computed_iareagr_AIS_",
                                            "/ctrl_proj_std/computed_iareagr_AIS_",
                                            "/hist_std/computed_iareagr_AIS_")))
    digest = hashlib.sha256()
    for name in names:
        digest.update(name.encode("utf-8") + b"\x00")
        digest.update(hashlib.sha256(archive.read(name)).digest())
    return len(names), digest.hexdigest()

FAMILIES = {
    "IMAUICE1": "IMAUICE", "IMAUICE2": "IMAUICE",
    "fETISh_16km": "fETISh", "fETISh_32km": "fETISh",
    "PISM1": "PISM",
}

def archive_file(archive, group, model, experiment, var):
    directory = f"ComputedScalarsPaper/{group}/{model}/{experiment}"
    filename = f"computed_{var}_AIS_{group}_{model}_{experiment}.nc"
    return archive.read(f"{directory}/{filename}")

def series(blob, key):
    time = values(blob, "time")
    x = values(blob, key)
    assert len(time) == len(x) == len(set(time))
    assert all(math.isfinite(v) and abs(v)<1e35 for v in x)
    return dict(zip(time, x))

def at_date(data, target):
    # Integer coordinates are the boundary between two calendar years.
    year = target.year
    elapsed = (target - date(year, 1, 1)).days
    days = (date(year + 1, 1, 1) - date(year, 1, 1)).days
    return data[year] + (elapsed / days) * (data[year+1] - data[year])

def forecast(archive, group, model, experiment):
    blob = archive_file(archive, group, model, experiment, "iareagr")
    data = series(blob, "iareagr_sector_4")
    return (at_date(data, date(2025, 2, 1)) - at_date(data, date(2023, 4, 1))) / 1e6

def audit(path):
    rows = []
    with zipfile.ZipFile(path) as archive:
        assert member_signature(archive) == (52, "3b4331ec52ae4125421a69332e8ebeb85354b79631487e243516954e16de6dcc")
        for name in sorted(archive.namelist()):
            if "/exp05/computed_ivaf_AIS_" not in name or not name.endswith(".nc"):
                continue
            _, group, model, experiment, _ = name.split("/")
            blob = archive.read(name)
            v = series(blob, "ivaf")
            rho, = values(blob, "rhoi")
            assert 880 < rho < 940
            years = list(range(2016, 2023))
            slope = statistics.linear_regression(years, [v[t] for t in years]).slope
            rate = -slope * rho / 1e12
            hist = series(archive_file(archive, group, model, "hist_std", "iareagr"),
                          "iareagr_sector_4")
            assert max(hist) == 2015 and min(v) == 2016
            family = FAMILIES.get(model, model)
            rows.append((group, model, family, rate, forecast(archive, group, model, "exp05"),
                         forecast(archive, group, model, "ctrl_proj_std")))
    counts = Counter(r[2] for r in rows)
    assert len(rows) == 13 and len(counts) == 10
    prior = [1 / (len(counts)*counts[r[2]]) for r in rows]
    logw = [math.log(p)-0.5*((r[3]-158)/14)**2 for p,r in zip(prior, rows)]
    scaled = [math.exp(x-max(logw)) for x in logw]
    weights = [w/sum(scaled) for w in scaled]
    out = csv.writer(sys.stdout, lineterminator="\n")
    out.writerow(["group","model","family","AIS_loss_Gt_yr","exp05_km2","control_km2",
                  "equal_weight","mass_fit_weight"])
    for row,p,w in zip(rows,prior,weights):
        out.writerow([*row[:3],*(f"{x:.12g}" for x in (*row[3:],p,w))])
    for i,label in [(4,"exp05"),(5,"ctrl_proj_std")]:
        a = sum(p*r[i] for p,r in zip(prior, rows))
        b = sum(w*r[i] for w,r in zip(weights, rows))
        print(f"{label} equal={a:.6f} mass_fit={b:.6f} midpoint={(a+b)/2:.6f}",file=sys.stderr)
    family_w = defaultdict(float)
    for row,w in zip(rows,weights):
        family_w[row[2]] += w
    ess = 1/sum(w*w for w in family_w.values())
    print(f"effective number of families={ess:.4f}", file=sys.stderr)
    # Secondary concentration check, after freezing the two primary predictions.
    dominant = max(family_w, key=family_w.get)
    for label, mass in [("equal", prior), ("mass_fit", weights)]:
        kept = [(r[4], w) for r, w in zip(rows, mass) if r[2] != dominant]
        prediction = sum(v*w for v,w in kept) / sum(w for v,w in kept)
        print(f"Without {dominant}: {label}={prediction:.6f}", file=sys.stderr)

if __name__ == "__main__":
    audit(Path(sys.argv[1] if len(sys.argv)>1 else "ismip6-scalars.zip"))
