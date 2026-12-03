"""Usage: python analyze.py regional-inputs.csv (Python 3, mpmath).
All rates are percentages unless a variable is called a fraction or a share.
The joint rate is a sensitivity calculation from two published tables.
"""
import csv
from itertools import combinations, product
from math import hypot, log
import sys
from mpmath import betainc

def logit(percent):
    return log(percent / (100 - percent))

def t_pvalue(statistic, degrees):
    x = degrees / (degrees + statistic**2)
    return float(betainc(degrees / 2, 0.5, 0, x, regularized=True))

with open(sys.argv[1], newline="") as source:
    rows = {}
    for row in csv.DictReader(source):
        name = row.pop("region")
        rows[name] = {k: float(v) if v else None for k, v in row.items()}

print("region   missed   proxy   linked%   item-limits   response-scenario")
for name, row in rows.items():
    missed = 100 - row["coverage"]
    q = row["d_missed"]
    proxy = missed * q / 100
    linked = (row["n_receipt"] + row["n_missed"]) / row["n112"]
    # For this scenario only, assign the observed overall linkage fraction
    # as the weighted response fraction among missed children.
    lower = linked * proxy
    upper = lower + (1 - linked) * missed
    # DIANA has no informative conditional interval. Allow the whole range.
    qlo = 0 if row["d_low"] is None else row["d_low"]
    qhi = 100 if row["d_high"] is None else row["d_high"]
    low = (100 - row["cov_high"]) * qlo / 100
    high = (100 - row["cov_low"]) * qhi / 100
    row.update(missed=missed, proxy=proxy, linked=linked, lower=lower, upper=upper,
               se_logit=(logit(row["cov_high"])-logit(row["cov_low"]))/3.92)
    print(f"{name:10} {missed:5.1f} {proxy:7.3f} {100*linked:6.1f}"
          f"   {low:5.2f}..{high:5.2f}   {lower:5.2f}..{upper:5.2f}")
    assert low <= 8 <= high

print("\nOrdering retained only in the response scenario, point components fixed")
for a, b in combinations(rows, 2):
    for hi, lo in [(a, b), (b, a)]:
        if rows[hi]["lower"] > rows[lo]["upper"]:
            print(hi, ">", lo)

# ENCM regions were separate sampling strata. Recover the logit SE from
# the published rounded 95% limits. t(15) reflects 16 primary units per
# region and is conservative relative to larger design degrees of freedom.
tests = []
for a, b in combinations(rows, 2):
    x, y = rows[a], rows[b]
    statistic = abs(logit(x["coverage"]) - logit(y["coverage"])) / hypot(x["se_logit"], y["se_logit"])
    tests.append((t_pvalue(statistic, 15), a, b))
print("\nCoverage comparisons (approximate Holm-adjusted p, 28 comparisons)")
previous = 0
for index, (p, a, b) in enumerate(sorted(tests)):
    adjusted = min(1, max(previous, p * (len(tests)-index)))
    previous = adjusted
    print(a, b, round(adjusted, 5))

print("\nAssay-subset algebra, separate from the eligible-child proxy")
for name in ["Ihorombe", "Betsiboka"]:
    row = rows[name]
    assert row["n30"] == row["n_receipt"] + row["n_missed"]
    yes, no, all_tests = row["d_receipt"], row["d_missed"], row["d_all"]
    def from_mixture(d_yes, d_no, d_total):
        return d_no * (d_total - d_yes) / (d_no - d_yes)
    central = from_mixture(yes, no, all_tests)
    # In these two rows d_yes < d_total < d_no for all corner values.
    # The ratio is monotone in each argument on this box.
    corners = [from_mixture(yes + i, no + j, all_tests + k)
               for i, j, k in product([-.05, .05], repeat=3)]
    n = int(row["n_missed"])
    # Exact half-open nearest-tenth rounding for percentages, using integers.
    tenth = round(10 * no)
    compatible = [(k,d) for d in range(1, n+1) for k in range(d+1)
                  if (2*tenth-1)*d <= 2000*k < (2*tenth+1)*d]
    print(name, "joint at central and rounded extremes",
          *(round(z, 4) for z in [central, min(corners), max(corners)]),
          "compatible fractions", compatible)

i, b, bo = (rows[name] for name in ["Ihorombe","Betsiboka","Boeny"])
gap = i["proxy"]-b["proxy"]
q_tie = 100*i["proxy"]/b["missed"]
relative_weight = (q_tie/(100-q_tie)) / (b["d_missed"]/(100-b["d_missed"]))
print("\nIhorombe minus Betsiboka (per 100)", gap)
print("Betsiboka conditional rate at tie (%) and relative odds multiplier", q_tie, relative_weight)
print("Ihorombe non-confirmations reclassified as recipients to tie (per 100)",
      100*gap/i["d_missed"])
for name, row in [("Betsiboka", b), ("Boeny", bo)]:
    # Hold everyone else at the published proxy. Find the deficiency
    # among unassayed missed children needed to tie Ihorombe.
    rate = (100*i["proxy"]/row["missed"] - row["linked"]*row["d_missed"])/(1-row["linked"])
    print(name, "untested deficiency at tie (%)", rate)
print("Excess post-campaign interview fraction in Betsiboka at a 5/100 period change", gap/5)
print("Difference in post-campaign shares at a 20-point coverage change, I vs B",
      (i["missed"]-b["missed"])/20)

# Sensitivity for the January design. One analyzed child per household,
# 16 households per cluster, equal weights and 5% intracluster correlation.
from math import sqrt
for clusters in [5, 10]:
    halfwidth = 1.96 * sqrt(2 * .5 * .5 * (1 + 15 * .05) / (16 * clusters))
    print("January coverage difference: clusters per region, illustrative 95% half-width in points",
          clusters, 100 * halfwidth)
