"""Cross-check trusts.csv against the two detailed ERIC report workbooks (openpyxl)."""
import csv
from collections import Counter, defaultdict
from pathlib import Path
from openpyxl import load_workbook

HERE = Path(__file__).resolve().parent
LABEL = "Overheating occurrences triggering a risk assessment (No.)"


def workbook(year):
    book = load_workbook(HERE / f"report{year}.xlsx", read_only=True, data_only=True)
    site_rows = iter(book["Site Level Data"].values)
    header = next(r for r in site_rows if "Trust Code" in r and LABEL in r)
    trust_col, heat_col = header.index("Trust Code"), header.index(LABEL)
    by_trust = defaultdict(list)
    for row in site_rows:
        code = row[trust_col]
        if isinstance(code, str) and code.startswith("Copyright ©") and row[heat_col] is None:
            break
        if not code:
            continue
        heat = row[heat_col]
        assert heat == "Not Applicable" or (isinstance(heat, (float, int)) and heat == int(heat) and heat >= 0), (code, heat)
        by_trust[code].append(heat)
    national = next(r[2] for r in book["National Level Data"].values if r[1] == LABEL)
    book.close()
    assert sum(x for vals in by_trust.values() for x in vals if isinstance(x, (int, float))) == national
    return by_trust


def numeric_total(vals):
    numeric = [int(v) for v in vals if v != "Not Applicable"]
    return sum(numeric) if numeric else None


def optional_int(value):
    return int(value) if value else None


def main():
    a, b = workbook("24"), workbook("25")
    totals = [{k: numeric_total(v) for k, v in data.items()} for data in (a, b)]
    old, new = totals
    pairs = {k for k in a.keys() & b.keys() if old[k] is not None and new[k] is not None}

    with (HERE / "trusts.csv").open(encoding="utf-8", newline="") as f:
        table = list(csv.DictReader(f))
    assert Counter(row["code"] for row in table) == Counter({k: 1 for k in a.keys() | b.keys()})
    for row in table:
        code = row["code"]
        for year, data in [("24", a), ("25", b)]:
            vals = data.get(code)
            checked = (None,) * 4 if vals is None else (
                len(vals), len(vals) - vals.count("Not Applicable"), vals.count(0), numeric_total(vals))
            assert checked == tuple(optional_int(row[f"{c}_{year}"]) for c in ["rows", "numeric", "zeros", "occurrences"])
        if code in pairs:
            others = pairs - {code}
            remaining = sum(new[k] for k in others) - sum(old[k] for k in others)
            assert row["status"] == "matched"
            assert int(row["change"]) == new[code] - old[code]
            assert int(row["matched_change_without_trust"]) == remaining
        else:
            assert not row["change"] and not row["matched_change_without_trust"]
            assert row["status"] == ("all_NA" if code in a and code in b else "2024_only" if code in a else "2025_only")
    print(f"Workbook national totals, {len(table)} trust rows and {len(pairs)} deletions verified.")


if __name__ == "__main__":
    main()
