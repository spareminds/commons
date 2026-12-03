"""Reproduce the SPOT-TB monthly audit. Python 3 and openpyxl.
Usage: python audit.py workbook.xlsx output_directory
Input: Figshare v1, file 64732035. Outputs: months.csv and team-months.csv.
"""
import argparse
import csv
import hashlib
import itertools
import math
import random
import statistics
from collections import defaultdict
from datetime import date
from pathlib import Path

from openpyxl import load_workbook

parser = argparse.ArgumentParser(description=__doc__)
parser.add_argument("source", type=Path)
parser.add_argument("output", type=Path)
parser.add_argument("--literal-ids", action="store_true", help="Treat the two case variants as separate teams")
args = parser.parse_args()
source, output = args.source, args.output
output.mkdir(parents=True, exist_ok=True)
# Figshare raw MD5 b8642e1011aa80d631db6aabf5af3164. Some sandboxes repack XLSX.
# Check parsed source columns below so compression has no effect.
sheet = load_workbook(source, read_only=True, data_only=True).worksheets[0]
records = sheet.values
header = [str(value).strip() for value in next(records)]
fields = ("Complete Date (MM/DD/YY)", "Date (MM/YYYY)", "Van Num", "ITT / Control",
          "Bac+ve/MTB Detected (B+ve)", "Num of People attended camp", "District")
indexes = [header.index(name) for name in fields]
rows = [tuple(row[i] for i in indexes) for row in records]
assert len(rows) == 6826
canonical = "\n".join("\t".join(map(str, r)) for r in rows).encode("utf-8")
assert hashlib.sha256(canonical).hexdigest() == "4328f1529b22b8480d80bf2c2d9c5196d44a9dc7ef482124a541e61f99e86686"

# Stata's encode uses the original case-sensitive strings across the full file.
codes = {i: van for i, van in enumerate(sorted({r[2] for r in rows}), start=1)}
excluded = {codes[i] for i in (6, 7, 8, 26, 27)}
window = [r for r in rows if date(2023, 8, 1) <= r[0].date() <= date(2024, 9, 28)]
assert all(d.strftime("%m/%Y") == mon for d, mon, *_ in rows)
print("Dropped Stata codes", sorted(excluded))
for v in sorted(excluded):
    rejected = [r for r in window if r[2] == v]
    print(v, "excluded camps, B+, attendance", len(rejected),
          sum(r[4] for r in rejected), sum(r[5] for r in rejected))
included = [r for r in window if r[2] not in excluded]
print("Workbook label: camps, B+, attendance")
for arm in ("Control", "ITT"):
    group = [r for r in included if r[3] == arm]
    print(arm, len(group), sum(r[4] for r in group), sum(r[5] for r in group))
assert len(included) == 3936
assert len({r[6].strip().casefold() for r in included}) == 68
assert len({r[2] for r in included}) == 30
def team_id(raw):
    return raw if args.literal_ids else raw.upper()

teams = sorted({team_id(r[2]) for r in included})
if args.literal_ids:
    extra_position = "jv-4803"
else:
    assert len(teams) == 29
    extra_position = "UNLINKED"
    teams.append(extra_position)

calendar = sorted({f"2023-{m:02}" for m in range(8, 13)} |
                  {f"2024-{m:02}" for m in range(1, 10)})
pause = {"2023-12", "2024-01"}
active = [m for m in calendar if m not in pause]
mixed = list(range(2, 11))
cells = defaultdict(list)
for d, _, team, label, cases, attendees, district in included:
    month = d.strftime("%Y-%m")
    assert month in active and label in ("Control", "ITT") and isinstance(cases, int)
    cells[team_id(team), month].append((label, cases))
assert sum(bool(g) for g in cells.values()) == (334 if args.literal_ids else 332)

def records_at(team, i):
    return cells.get((team, active[i]), ())

def labels_at(team, i):
    return {label for label, cases in records_at(team, i)}

# A pure cell constrains the assigned crossover. The mixed October cell supplies
# no constraint. No rows supply no constraint. Each step must have three teams.
assert [(v, active[i]) for v in teams for i in range(12) if len(labels_at(v, i)) > 1] == [
    ("RIS-1685", "2023-10")]
allowed = {}
for v in teams:
    allowed[v] = []
    for step in range(2, 12):
        fits = True
        for i in range(12):
            labels = labels_at(v, i)
            expected = "ITT" if i >= step else "Control"
            if len(labels) == 1 and expected not in labels:
                fits = False
                break
        if fits:
            allowed[v].append(step)
order = sorted(teams, key=lambda v: len(allowed[v]))

def allocate(assigned, capacity):
    if len(assigned) == len(order):
        yield assigned.copy()
        return
    v = order[len(assigned)]
    for step in allowed[v]:
        if capacity[step] == 0:
            continue
        assigned[v] = step
        capacity[step] -= 1
        yield from allocate(assigned, capacity)
        capacity[step] += 1
        del assigned[v]

schedules = list(allocate({}, [0, 0] + [3] * 10))
assert len(schedules) == 3
for schedule in schedules:
    print("Possible crossovers", {v: active[schedule[v]] for v in
          ("JV-3896", "JV-4803", extra_position, "RIS-1685")})

def outcomes(group):
    return (len(group), sum(cases for label, cases in group))

# Preserve missing outcomes in the public audit. A reported zero B+ is numeric.
with (output / "team-months.csv").open("w", newline="") as stream:
    table = csv.writer(stream, lineterminator="\n")
    table.writerow(["team", "month", "possible_assigned_arm", "workbook_arm",
                    "recorded_camps", "recorded_Bplus", "return_status"])
    for v in teams:
        for i, month in enumerate(active):
            group = records_at(v, i)
            possibilities = sorted({"I" if i >= s[v] else "C" for s in schedules})
            labels = "/".join(sorted("I" if a == "ITT" else "C" for a in labels_at(v, i)))
            values = outcomes(group) if group else ("", "")
            table.writerow([v, month, "/".join(possibilities), labels, *values,
                            "camp present" if group else "no linked camp"])

def month_record(schedule, i, arm):
    members = [v for v in teams if (i >= schedule[v]) == (arm == "I")]
    groups = [records_at(v, i) for v in members]
    records = list(itertools.chain.from_iterable(groups))
    label = "ITT" if arm == "I" else "Control"
    as_filed = [r for v in teams for r in records_at(v, i) if r[0] == label]
    return [len(members), sum(bool(g) for g in groups), *outcomes(records), *outcomes(as_filed)]

with (output / "months.csv").open("w", newline="") as stream:
    table = csv.writer(stream, lineterminator="\n")
    table.writerow(["month", "status", "arm", "design_team_months", "teams_with_camp",
                    "reconstructed_camps", "reconstructed_Bplus", "workbook_camps", "workbook_Bplus"])
    for month in calendar:
        for arm in ("C", "I"):
            if month in pause:
                table.writerow([month, "pause", arm, 0, 0, "", "", 0, 0])
                continue
            i = active.index(month)
            variants = [month_record(s, i, arm) for s in schedules]
            assert all(rec == variants[0] for rec in variants)
            table.writerow([month, "trial", arm, *variants[0]])

def rates(schedule, metric, omit=None, present_only=False, periods=mixed):
    result = []
    for arm in (False, True):
        monthly_rates = []
        for i in periods:
            members = [v for v in teams if v != omit and (i >= schedule[v]) == arm]
            if present_only:
                members = [v for v in members if records_at(v, i)]
            monthly_rates.append(statistics.mean(outcomes(records_at(v, i))[metric] for v in members))
        result.append(statistics.mean(monthly_rates))
    return result

def difference(pair):
    return pair[1] - pair[0]

def jackknife_interval(delta, estimates):
    center = statistics.mean(estimates)
    se = math.sqrt(29 / 30 * sum((x - center)**2 for x in estimates))
    return delta - 2.045229642 * se, delta + 2.045229642 * se

def jackknife(schedule, metric):
    estimates = [difference(rates(schedule, metric, omit=v)) for v in teams]
    return jackknife_interval(difference(rates(schedule, metric)), estimates)

# Conditional sharp-null randomization check under uniformly randomized triples.
# The statistic is a sum of team contributions. The entire trajectory moves
# with its team when the crossover times are permuted.
def permutation_test(metric, observed):
    scores = {}
    for v in teams:
        for step in range(2, 12):
            contributions = []
            for i in mixed:
                n_intervention = (i - 1) * 3
                weight = 1 / n_intervention if i >= step else -1 / (30 - n_intervention)
                contributions.append(weight * outcomes(records_at(v, i))[metric])
            scores[v, step] = sum(contributions) / len(mixed)
    draws = 19999
    rng = random.Random(20261203)
    steps = [i for i in range(2, 12) for _ in range(3)]
    tail = 0
    for _ in range(draws):
        rng.shuffle(steps)
        estimate = sum(scores[v, k] for v, k in zip(teams, steps))
        tail += abs(estimate) >= abs(observed) - 1e-12
    return (tail + 1) / (draws + 1)

s = schedules[0]
for metric, name in enumerate(("camps", "B+")):
    pair = rates(s, metric)
    delta = difference(pair)
    print(name, "rates C,I", pair, "delta", delta, "jackknife 95% by completion",
          [jackknife(sched, metric) for sched in schedules])
    print("Present only", rates(s, metric, present_only=True),
          "omitting October", rates(s, metric, periods=mixed[1:]))
    print("Monte Carlo two-sided sharp-null p", permutation_test(metric, delta))
    coefficients = []
    for arm in ("C", "I"):
        missing_fraction = []
        for i in mixed:
            n, reporting, *_ = month_record(s, i, arm)
            missing_fraction.append((n - reporting) / n)
        coefficients.append(statistics.mean(missing_fraction))
    print("Missing-return coefficients C,I", coefficients)
    cap = max(outcomes(g)[metric] for g in cells.values())
    print("If each absent month is capped at observed max", cap, "bounds",
          delta - coefficients[0] * cap, delta + coefficients[1] * cap)

# First and later active months after assignment. In November and February-August
# all three groups exist contemporaneously. Use the same eight calendar months.
def stage_effect(schedule, first_month, omit=None):
    contrasts = []
    for i in mixed[1:]:
        current = [v for v in teams if v != omit]
        controls = [v for v in current if schedule[v] > i]
        if first_month:
            exposed = [v for v in current if schedule[v] == i]
        else:
            exposed = [v for v in current if schedule[v] < i]
        ref = statistics.mean(outcomes(records_at(v, i))[1] for v in controls)
        new = statistics.mean(outcomes(records_at(v, i))[1] for v in exposed)
        contrasts.append(new - ref)
    return statistics.mean(contrasts)

for stage in (True, False):
    for sched in schedules:
        delta = stage_effect(sched, stage)
        deleted = [stage_effect(sched, stage, omit=v) for v in teams]
        print("First month" if stage else "Later months", delta, jackknife_interval(delta, deleted))
