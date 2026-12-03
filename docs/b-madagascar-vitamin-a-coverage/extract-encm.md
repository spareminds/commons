"""Read PDF physical pages 103, 268 and 271 of ENCM 2024 (pypdf)."""
import csv
import re
import sys
from pypdf import PdfReader

regions = ["Boeny", "Melaky", "Sofia", "Ihorombe", "Betsiboka", "Menabe", "Diana", "Sava"]
reader = PdfReader(sys.argv[1])
def read_rows(page):
    rows = {}
    for line in reader.pages[page - 1].extract_text(extraction_mode="layout").splitlines():
        words = line.split()
        if words and words[0] in regions:
            rows[words[0]] = words[1:]
    assert set(rows) == set(regions)
    return rows

def decimal(s):
    return s.replace(",", ".")

def limits(s):
    if s == "0":  # DIANA has a bare zero in the interval column
        return ["", ""]
    low, high = re.fullmatch(r"\[([\d,]+);([\d,]+)\]", s).groups()
    return [decimal(low), decimal(high)]

all_rbp, coverage, strata = map(read_rows, [103, 268, 271])
writer = csv.writer(sys.stdout, lineterminator="\n")
writer.writerow("region n112 coverage cov_low cov_high n_receipt d_receipt n_missed d_missed d_low d_high n30 d_all".split())
for region in regions:
    n, c, ci = coverage[region]
    ny, qy, _, nn, qn, qi = strata[region]
    n30, d30, _ = all_rbp[region]
    writer.writerow([region, n, decimal(c), *limits(ci), ny, decimal(qy), nn, decimal(qn),
                     *limits(qi), n30, decimal(d30)])
