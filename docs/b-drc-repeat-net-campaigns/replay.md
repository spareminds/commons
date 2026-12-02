"""Run alongside campaign-roster.csv and matched-zones.csv (Python 3)."""
import csv
from collections import Counter
from pathlib import Path

def read_rows(name):
    with (Path(__file__).parent / name).open(encoding="utf-8", newline="") as source:
        return list(csv.DictReader(source))

def month_index(month):
    year, number = map(int, month.split("-"))
    return year * 12 + number

campaigns = read_rows("campaign-roster.csv")
zones = read_rows("matched-zones.csv")
by_id = {r["amf_proposal_id"]: r for r in campaigns}
assert len(by_id) == len(campaigns)
by_role = Counter()
counts = Counter()
for r in campaigns:
    by_role[r["signed_roster_role"]] += int(r["listed_nets"])
    counts[r["signed_roster_role"]] += 1
assert counts["base"] == 26 and counts["project24_repeat"] == 5
assert len({r["province"] for r in campaigns if r["signed_roster_role"] == "base"}) == 26

seen = set()
zone_totals = Counter()
pairs = Counter()
intervals = Counter()
emergency = Counter()
survey_pairs = 0
for z in zones:
    key = (z["province"], z["health_zone"])
    assert key not in seen
    seen.add(key)
    earlier = by_id[z["earlier_proposal_id"]]
    later = by_id[z["later_proposal_id"]]
    assert earlier["province"] == later["province"] == z["province"]
    for side, campaign in (("earlier", earlier), ("later", later)):
        assert campaign["listed_start"] == z[side + "_month"]
        ident = campaign["amf_proposal_id"]
        zone_totals[ident] += int(z[side + "_nets"])
        pairs[ident] += 1
    months = month_index(z["later_month"]) - month_index(z["earlier_month"])
    assert months == int(z["months_between"])
    assert (z["project24"] == "yes") == (later["signed_roster_role"] == "project24_repeat")
    if z["project24"] == "yes":
        intervals[months] += 1
    if later["survey_top_five"] == "yes":
        survey_pairs += int(z["later_nets"])
    if z["oct_2026_ituri_emergency_zone"] == "yes":
        assert z["province"] == "Ituri"
        for side in ("earlier", "later"):
            emergency[side] += int(z[side + "_nets"])

for ident, total in zone_totals.items():
    assert total == int(by_id[ident]["listed_nets"]), ident
    assert pairs[ident] == int(by_id[ident]["zones_checked_or_reported"]), ident
assert all(r["amf_proposal_id"] in zone_totals for r in campaigns
           if r["signed_roster_role"] == "project24_repeat")
base = by_role["base"]
repeats = by_role["project24_repeat"]
print(f"Signed roster: {base:,} base + {repeats:,} repeats = {base + repeats:,}")
print(f"Planned repeats less May estimate: {repeats - 12_000_000:,}")
print("Signed zone counts by listed interval:", sorted(intervals.items()))
print(f"Emergency-zone overlap: {emergency['earlier']:,} early, {emergency['later']:,} late")
print(f"Signed sum setting aside those four later rows: {repeats - emergency['later']:,}")
print(f"Later nets in matched illustrative pairs: {survey_pairs:,}")
