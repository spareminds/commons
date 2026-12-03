"""Replay the Cameroon survey with Python 3 and the public PLOS S1 .sav file.
Usage: python survey_replay.py survey.sav
Source: https://doi.org/10.1371/journal.pgph.0005304.s001
The script prints aggregate statistics only and requires no external packages.
"""
from collections import defaultdict, namedtuple
from datetime import date
from hashlib import sha256
from itertools import islice
from math import sqrt
from pathlib import Path
import struct
import sys

# One-based storage slots from S1's SPSS dictionary. Long strings in other
# variables occupy several slots. The fingerprint pins the dictionary layout.
FIELDS = {
    1: "interview", 3: "district", 4: "area_foumban", 5: "area_foumbot",
    9: "cluster", 16: "age_enfant", 28: "recall", 30: "card_seen",
    31: "age_enfant_en_mois", 37: "dose1", 38: "dose2", 39: "dose3",
    41: "date1", 42: "date2", 43: "date3", 84: "weight",
}
Record = namedtuple("Record", FIELDS.values())
EXPECTED = "8f99f5c4a600e82f1dd78a445b2c5c007a347fda4cd8404d7858ca8e48275169"

def read_s1(path):
    data = path.read_bytes()
    if sha256(data).hexdigest() != EXPECTED:
        raise ValueError("S1 differs from the verified file")
    # Header: layout, storage slots per case, compression, weight slot,
    # cases, compression bias. Case data start after dictionary record 999.
    layout = struct.unpack_from("<5id", data, 64)
    assert layout == (2, 94, 1, 84, 399, 100.0)
    offset = 13763
    assert struct.unpack_from("<ii", data, offset - 8) == (999, 0)

    def slots():
        pos = offset
        while pos < len(data):
            instructions = data[pos:pos + 8]
            pos += 8
            for op in instructions:
                if op == 0:
                    continue
                if op == 252:
                    return
                if op == 253:
                    yield data[pos:pos + 8]
                    pos += 8
                elif op >= 254:
                    yield None
                else:
                    yield op - 100

    def numeric(value):
        if isinstance(value, bytes):
            return struct.unpack("<d", value)[0]
        return value

    stream = slots()
    rows = []
    for _ in range(399):
        raw = list(islice(stream, 94))
        rows.append(Record(*(numeric(raw[i-1]) for i in FIELDS)))
    assert next(stream, None) is None
    return rows

def weight(rows):
    return sum(r.weight for r in rows)

def describe(label, starters, third):
    print(f"{label}: {len(third)}/{len(starters)}, "
          f"weighted {weight(third):.3f}/{weight(starters):.3f}"
          f" = {100 * weight(third) / weight(starters):.4f}%")

def main(path):
    rows = read_s1(path)
    eligible = [r for r in rows if 12 <= r.age_enfant <= 24]
    starters = [r for r in eligible if r.dose1 == 1]
    second = [r for r in starters if r.dose2 == 1]
    third = [r for r in starters if r.dose3 == 1]
    assert all(r.card_seen == 1 for r in starters)
    assert all(r.dose2 == 1 for r in third)
    assert all((r.date3 is not None) == (r.dose3 == 1) for r in starters)
    print("survey, age 12–24, shown card, recalled vaccination at 12–24:",
          len(rows), len(eligible), sum(r.card_seen == 1 for r in eligible),
          sum(r.recall == 1 for r in eligible))
    all_d3 = [r for r in rows if r.dose3 == 1]
    print("all D3, under age 12, age 12–24 without D1:", len(all_d3),
          sum(r.age_enfant < 12 for r in all_d3),
          sum(r.age_enfant >= 12 and r.dose1 != 1 for r in all_d3))
    all_d1 = [r for r in rows if r.dose1 == 1]
    all_three = [r for r in all_d1 if r.dose2 == 1 and r.dose3 == 1]
    describe("all ages, D1+D2+D3 given D1", all_d1, all_three)
    describe("D2 given D1", starters, second)
    describe("D3 given D1", starters, third)
    describe("D3 given D1 and D2", second, third)
    print("rounded weighted totals (%):", 100 * round(weight(third)) / round(weight(starters)))

    # With-replacement ultimate-cluster variance for a ratio estimated within
    # a domain. Two district strata, nine first-stage health areas.
    groups = defaultdict(list)
    for r in rows:
        area = r.area_foumban if r.district == 1 else r.area_foumbot
        groups[(r.district, area)].append(r)
    residuals = defaultdict(list)
    p = weight(third) / weight(starters)
    print("district,area,weight,surveyed,aged12_24,D1,D1D2,D1D3")
    for (district, area), group in sorted(groups.items()):
        area_eligible = [r for r in group if 12 <= r.age_enfant <= 24]
        area_d1 = [r for r in area_eligible if r.dose1 == 1]
        n2 = sum(r.dose2 == 1 for r in area_d1)
        n3 = sum(r.dose3 == 1 for r in area_d1)
        assert len({r.weight for r in group}) == 1
        w = group[0].weight
        print(int(district), int(area), w, len(group), len(area_eligible),
              len(area_d1), n2, n3, sep=",")
        residuals[district].append(w * (n3 - p * len(area_d1)))
    var = 0
    for values in residuals.values():
        n = len(values)
        mean = sum(values) / n
        var += n / (n-1) * sum((x-mean)**2 for x in values)
    assert sorted(map(len, residuals.values())) == [3, 6]
    se = sqrt(var) / weight(starters)
    margin = 2.364624251 * se  # t(7), 97.5th percentile
    print("design sensitivity (SE, 95% interval):", se, p-margin, p+margin)

    # SPSS dates are seconds since 1582-10-14. Keep dates separate from dose flags.
    day = 86400
    launch = (date(2024,1,22) - date(1582,10,14)).days * day
    elapsed = [(r.interview - r.date1) / day for r in starters]
    print("elapsed since D1, min/median/max days:",
          min(elapsed), sorted(elapsed)[len(elapsed)//2], max(elapsed))
    post_launch = [r for r in starters if launch <= r.date1 <= r.interview]
    post_d3 = [r for r in post_launch if r.dose3 == 1]
    ordered = [r for r in post_d3 if r.date1 <= r.date2 <= r.date3 <= r.interview]
    describe("D1 on/after launch, D3 flag", post_launch, post_d3)
    describe("D1 on/after launch, D3 flag and ordered dates", post_launch, ordered)
    alt_age = [r for r in all_d1 if r.age_enfant_en_mois is not None
               and 12 <= r.age_enfant_en_mois <= 24]
    describe("age from card-review field, D3 given D1", alt_age,
             [r for r in alt_age if r.dose3 == 1])

if __name__ == "__main__":
    main(Path(sys.argv[1]))
