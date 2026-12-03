"""Independent arithmetic using only a public ENCM PDF and the Python standard
library plus pypdf. Usage: python replay.py ENCM.pdf. Tested on UNICEF's copy.
"""
from fractions import Fraction as F
import sys
from pypdf import PdfReader

report = PdfReader(sys.argv[1])
def row(page, region):
    matches = [line.split() for line in report.pages[page-1].extract_text().splitlines()
               if line.startswith(region + " ")]
    assert len(matches) == 1, (page, region, matches)
    return matches[0]

def rate(token):
    return F(token.replace(",", ".")) / 100

# Read the row text in plain extraction mode. Table 114 has a separate N
# and deficiency rate on each side of the first printed interval.
groups = {}
for region in ["Ihorombe", "Betsiboka"]:
    _, n, receipt, *_ = row(268, region)
    _, ny, dy, _, nn, dn, *_ = row(271, region)
    _, total, dt, *_ = row(103, region)
    assert int(ny) + int(nn) == int(total)
    dy, dn, dt = map(rate, (dy, dn, dt))

    # Hypothetical population masses on a common weight scale. Use the
    # raw overall linkage fraction as one admissible weighted fraction.
    tested = F(int(total), int(n))
    missed = 1 - rate(receipt)
    tested_missed = tested * (dt - dy) / (dn - dy)
    untested_missed = missed - tested_missed
    assert 0 <= untested_missed <= 1-tested
    assert 0 < tested_missed < tested
    # Verify that the weighted sufficient statistics exactly reconstruct
    # all three printed deficiency rates and the dose prevalence.
    tested_receipt = tested - tested_missed
    known_joint = tested_missed * dn
    assert (known_joint + tested_receipt*dy)/tested == dt
    assert tested_missed + untested_missed == missed
    groups[region] = known_joint, untested_missed, dn
    print(region, "per 100 eligible: observed joint, untested missed",
          float(100*known_joint), float(100*untested_missed))

def per_hundred(region, untested_deficiency):
    known, untested, _ = groups[region]
    return 100 * (known + untested * untested_deficiency)

i = per_hundred("Ihorombe",groups["Ihorombe"][2])
b_same = per_hundred("Betsiboka",groups["Betsiboka"][2])
b_22 = per_hundred("Betsiboka",F(22,100))
assert b_same < i < b_22
print("World 1: untested rates equal tested rates in each region", float(i), float(b_same))
print("World 2: only untested Betsiboka nonrecipients change to 22%", float(i), float(b_22))
