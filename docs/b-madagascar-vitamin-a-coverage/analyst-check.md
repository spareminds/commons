"""Run python analyst_check.py encm.pdf > analyst_inputs.csv (requires pypdf).
CSV goes to stdout and check results to stderr. Page numbers count the cover.
"""
import csv
import re
import sys
from fractions import Fraction
from pypdf import PdfReader

pdf = PdfReader(sys.argv[1])
regions = ("Boeny", "Melaky", "Sofia", "Ihorombe", "Betsiboka", "Menabe", "Diana", "Sava")
pages = {page: pdf.pages[page - 1].extract_text(extraction_mode="layout").splitlines()
         for page in (103, 268, 271)}

def values(page, region):
    # Drop confidence intervals before reading the N and percentage columns.
    matches = [line.strip().split(maxsplit=1)[1] for line in pages[page]
               if line.strip().split()[:1] == [region]]
    assert len(matches) == 1, (page, region)
    fields = re.sub(r"\[[^\]]+\]", "", matches[0]).replace(",", ".").split()
    # Diana's second interval in T114 is printed as a bare zero.
    if (page, region) == (271, "Diana"):
        assert fields[-1] == "0"
        fields.pop()
    return fields

def share(token):
    return Fraction(token) / 100

rows = {}
writer = csv.writer(sys.stdout, lineterminator="\n")
writer.writerow(("region", "coverage_n", "received_pct", "all_assay_n", "all_def_pct",
                 "received_assay_n", "received_def_pct", "missed_assay_n", "missed_def_pct"))
for region in regions:
    total, receipt = values(268, region)
    tested, overall = values(103, region)
    yes, pos, no, neg = values(271, region)
    writer.writerow((region, total, receipt, tested, overall, yes, pos, no, neg))
    rows[region] = (1 - share(receipt), share(overall), share(pos), share(neg))

missed = {r: v[0] for r, v in rows.items()}
joint = {r: v[0] * v[3] for r, v in rows.items()}
for name, estimates in (("missed", missed), ("illustrative joint", joint)):
    print(name, [(r, round(float(100 * estimates[r]), 5))
                 for r in sorted(regions, key=estimates.get, reverse=True)], file=sys.stderr)

def witness(region, tested, missing_def):
    # Fractions of all eligible children. Split each dose group by assay response.
    m, overall, d_yes, d_no = rows[region]
    missed_tested = tested * (overall - d_yes) / (d_no - d_yes)
    yes_tested = tested - missed_tested
    missed_untested = m - missed_tested
    yes_untested = 1 - m - yes_tested
    masses = (missed_tested, yes_tested, missed_untested, yes_untested)
    assert min(masses) > 0 and sum(masses) == 1
    assert (missed_tested * d_no + yes_tested * d_yes) / tested == overall
    assert yes_tested + yes_untested == 1 - m
    return missed_tested * d_no + missed_untested * missing_def

# Constructive examples. Assay fractions are freely chosen for illustration.
ih = witness("Ihorombe", Fraction(9, 10), rows["Ihorombe"][3])
b0 = witness("Betsiboka", Fraction(1, 2), rows["Betsiboka"][3])
b1 = witness("Betsiboka", Fraction(1, 2), Fraction(22, 100))
assert ih == joint["Ihorombe"] and b0 == joint["Betsiboka"] and b0 < ih < b1
print("Per 100: Ihorombe in both, Betsiboka first, Betsiboka second",
      *(float(100 * v) for v in (ih, b0, b1)), file=sys.stderr)
# At the tie, threshold is a function of the assumed assay fraction in Betsiboka.
def threshold(tested):
    low = witness("Betsiboka", tested, 0)
    high = witness("Betsiboka", tested, 1)
    return (ih - low) / (high - low)

for tested in (Fraction(1, 2), Fraction(41, 76)):
    print("Betsiboka tested share", tested, "untested missed deficiency at tie (%)",
          float(100 * threshold(tested)), file=sys.stderr)
