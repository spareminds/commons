"""Reconstruct the family predictions from model-members CSV (Python 3).
Run: python check_family_means.py model-members.csv

Independent check of the means from the 13 published rows. The input rows
supply rates and signed area changes. Neither stored weight column is read.
The archive extraction and interpolation are upstream of this check.
Observed output (equal, fitted, midpoint), in square kilometres:
exp05     35.351967772    7.505086138   21.428526955
control    3.892609473   ~0.000000000    1.946304736
"""
import csv
import sys
from collections import defaultdict
from decimal import Decimal, getcontext
from pathlib import Path

getcontext().prec = 50
D = Decimal
pool = {
    "ISSM": "ISSM", "IMAUICE1": "IMAUICE", "IMAUICE2": "IMAUICE",
    "fETISh_16km": "fETISh", "fETISh_32km": "fETISh", "PISM1": "PISM",
}

def replay(path):
    by_family = defaultdict(list)
    with Path(path).open(newline="") as stream:
        for row in csv.DictReader(stream):
            family = pool.get(row["model"], row["model"])
            assert family == row["family"]
            by_family[family].append(row)
    print("Configurations per family", {k: len(v) for k, v in sorted(by_family.items())})
    for field in ("exp05_km2", "control_km2"):
        family_means = []
        numerator = denominator = D(0)
        family_likelihood = {}
        for family, members in by_family.items():
            changes = [D(row[field]) for row in members]
            likelihoods = [(-((D(row["AIS_loss_Gt_yr"]) - 158) / 14)**2 / 2).exp()
                           for row in members]
            size = len(members)
            family_means.append(sum(changes) / size)
            numerator += sum(v*w for v, w in zip(changes, likelihoods)) / size
            family_likelihood[family] = sum(likelihoods) / size
            denominator += family_likelihood[family]
        equal = sum(family_means) / len(family_means)
        fitted = numerator / denominator
        print(field, "equal", f"{equal:.9f}", "fitted", f"{fitted:.9f}",
              "midpoint", f"{(equal+fitted)/2:.9f}")
    print("Largest fitted family shares",
          [(k, f"{v/denominator:.9f}") for k,v in sorted(
              family_likelihood.items(), key=lambda item: -item[1])[:2]])

if __name__ == "__main__":
    replay(sys.argv[1])
