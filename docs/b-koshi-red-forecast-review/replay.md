"""Replay the September 2024 Chatara timing and the DHM 2081 verification counts.
Usage: python replay.py gauge.csv  (included extract)
   or: python replay.py event.json [additional_event_pages.json ...]
Download the BIPAD event query in the accompanying decision note. Follow its
next link through an empty page. Supply all nonempty pages to this script.
Times are Nepal time. The crossing is bracketed without interpolation.
"""
import csv
import json
import sys
from collections import defaultdict
from datetime import date, datetime, timedelta, timezone
from itertools import product
from pathlib import Path

NPT = timezone(timedelta(hours=5, minutes=45))
danger = 7.0
# DHM Annex C, printed p.118. Rows = forecast, columns = observed.
# Both axes run green, yellow, orange, red.
matrices = [
    [(119, 0, 1, 0), (0, 1, 0, 1), (0, 0, 1, 0), (0, 0, 0, 2)],
    [(117, 1, 2, 0), (1, 0, 0, 3), (0, 0, 0, 0), (0, 0, 0, 0)],
    [(116, 1, 2, 3), (1, 0, 0, 0), (0, 0, 0, 0), (0, 0, 0, 0)],
]
for horizon, matrix in enumerate(matrices):
    total = sum(sum(row) for row in matrix)
    print(f"Day +{horizon}: {total} scored, {sum(matrix[3])} forecast red, "
          f"{sum(row[3] for row in matrix)} observed red, {125 - total} unscored")

readings = {}
for filename in sys.argv[1:] or ["gauge.csv"]:
    path = Path(filename)
    if path.suffix == ".csv":
        with path.open(newline="") as source:
            rows = list(csv.DictReader(source))
    else:
        rows = json.loads(path.read_text())["results"]
    for row in rows:
        if (int(row["station"]) != 58 or int(row["stationSeriesId"]) != 1508
                or float(row["dangerLevel"]) != danger):
            raise ValueError(f"Unexpected series or threshold at record {row['id']}")
        stamp = datetime.fromisoformat(row["waterLevelOn"]).astimezone(NPT)
        value = float(row["waterLevel"])
        if stamp in readings and readings[stamp] != value:
            raise ValueError(f"Conflicting heights at {stamp}")
        readings[stamp] = value

points = sorted(readings.items())
first = next(i for i, (_, value) in enumerate(points) if value >= danger)
if first == 0:
    raise ValueError("Include observations before the crossing")
below, above = points[first - 1:first + 1]
print("Last retained below and first retained at/above danger:", below, above)
for hour, minute in [(3, 10), (7, 0)]:
    issue = datetime(2024, 9, 28, hour, minute, tzinfo=NPT)
    bounds = [(t - issue).total_seconds() / 60 for t, _ in (below, above)]
    print(f"Crossing minus {issue:%H:%M}: ({bounds[0]:g}, {bounds[1]:g}] minutes")

windows = defaultdict(list)
for stamp, value in points:
    windows[(stamp - timedelta(hours=7)).date()].append((value, stamp))
red_windows = sorted(day for day, values in windows.items() if max(values)[0] >= danger)
for day in red_windows:
    print("Observed red window starting", day, "highest retained reading", max(windows[day]))
# Conditional on matching these bulletin windows and series to DHM's three red
# observed windows. The earlier of them is yellow in the reproduced 27 Sep issue.

# Given a run of red issues, the first eligible issue under the 2025 rule
# can be its first issue, a later issue, or absent throughout the run.
def episode_outcomes(length):
    outcomes = {(0, 0), (1, 0)}  # (added episodes, shared episodes called earlier)
    if length >= 2:
        outcomes.add((0, 1))
    return outcomes


def season_outcomes(known_pair, unknown_cells):
    # A season is an ordered list of lengths of consecutive red runs.
    # The reconstructed September pair must be in the same run.
    possible = set()
    for total_days in range(known_pair, known_pair + unknown_cells + 1):
        for breaks in product((False, True), repeat=total_days - 1):
            lengths = [1]
            for new_run in breaks:
                if new_run:
                    lengths.append(1)
                else:
                    lengths[-1] += 1
            if max(lengths) < known_pair:
                continue
            for cases in product(*(episode_outcomes(n) for n in lengths)):
                added = sum(case[0] for case in cases)
                earlier = sum(case[1] for case in cases)
                possible.add((added, earlier))
    return sorted(possible)

if len(red_windows) == sum(row[3] for row in matrices[0]) and date(2024, 9, 27) in red_windows:
    red_days = [d for d in red_windows if d != date(2024, 9, 27)]
    if len(red_days) == sum(matrices[0][3]):
        starts = [d for d in red_days if d - timedelta(days=1) not in red_days]
        print("Inferred same-day red issues:", red_days, "episode starts:", starts)
        if len(red_days) == 2 and len(starts) == 1:
            missing_cells = sum(125 - sum(map(sum, m)) for m in matrices)
            print("September (added, earlier) possibilities:", sorted(episode_outcomes(2)))
            print("Season (added, earlier) coverage bounds:",
                  season_outcomes(len(red_days), missing_cells))
