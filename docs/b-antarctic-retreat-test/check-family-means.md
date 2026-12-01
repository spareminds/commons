"""Reconstruct the family predictions from model-members CSV (Python 3).
Run: python check_family_means.py model-members.csv

Independent check of the means from the 13 published rows. The input rows
supply rates and signed area changes. Neither stored weight column is read.
The archive extraction and interpolation are upstream of the means check.
For the separate diagnostic of annual changes, supply the archive and the
team's model_predictions.py after the CSV path. This diagnostic reuses the
team's archive reader. The sector total alone cannot locate a moving cell.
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

def annual_changes(archive_path, reader_path):
    import runpy
    import zipfile

    reader = runpy.run_path(reader_path)
    with zipfile.ZipFile(archive_path) as archive:
        for experiment in ("exp05", "ctrl_proj_std"):
            for group, model in (("VUB", "AISMPALEO"), ("LSCE", "GRISLI")):
                blob = reader["archive_file"](archive, group, model, experiment, "iareagr")
                states = reader["series"](blob, "iareagr_sector_4")
                steps = [(int(y), (states[y] - states[y-1]) / 1e6)
                         for y in sorted(states) if y-1 in states]
                zero_steps = sum(step == 0 for _, step in steps)
                first_change = next((y for y, step in steps if step != 0), None)
                window = [(y, round(step, 5)) for y, step in steps if 2024 <= y <= 2026]
                print(experiment, model, "zero annual differences", zero_steps, "of", len(steps),
                      "first change ends at", first_change, "steps ending in 2024–26", window)

if __name__ == "__main__":
    replay(sys.argv[1])
    if len(sys.argv) == 4:
        annual_changes(sys.argv[2], sys.argv[3])