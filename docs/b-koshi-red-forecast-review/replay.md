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
if len(red_windows) == sum(row[3] for row in matrices[0]) and date(2024, 9, 27) in red_windows:
    red_days = [d for d in red_windows if d != date(2024, 9, 27)]
    if len(red_days) == sum(matrices[0][3]):
        starts = [d for d in red_days if d - timedelta(days=1) not in red_days]
        print("Inferred same-day red issues:", red_days, "episode starts:", starts)
