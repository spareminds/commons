"""Check the transcribed order ledger. Run: python replay.py order-lines.csv"""

import csv
import sys
from collections import defaultdict
from decimal import Decimal
from pathlib import Path


def replay(path):
    with path.open(encoding="utf-8", newline="") as source:
        rows = list(csv.DictReader(source))

    orders = defaultdict(list)
    for row in rows:
        orders[int(row["pdf_page"])].append(row)
    assert set(orders) == set(range(263, 269))
    totals = defaultdict(lambda: [0, Decimal(0), Decimal(0)])
    supplier_total = Decimal(0)
    print("PDF page | target order Tk | target study Tk | difference Tk")
    for page, lines in sorted(orders.items()):
        assert [int(row["line"]) for row in lines] == list(range(1, len(lines) + 1))
        printed_totals = {Decimal(row["printed_order_bdt"]) for row in lines}
        assert len(printed_totals) == 1
        printed = printed_totals.pop()
        full_cost = target_cost = study_cost = Decimal(0)
        for row in lines:
            units = int(row["quantity"])
            ordered = units * Decimal(row["order_unit_bdt"])
            assert ordered == Decimal(row["printed_line_bdt"]), (page, row["line"])
            full_cost += ordered
            if row["study_unit_bdt"]:
                estimated = units * Decimal(row["study_unit_bdt"])
                target_cost += ordered
                study_cost += estimated
                item = totals[row["product"]]
                item[0] += units
                item[1] += ordered
                item[2] += estimated
        assert full_cost == printed, page
        supplier_total += printed
        print(page, target_cost, study_cost, target_cost - study_cost, sep=" | ")

    assert round(supplier_total / 100000, 2) == Decimal("4886.88")
    gap = Decimal(0)
    for name, (quantity, ordered, estimate) in totals.items():
        print(f"{name}: {quantity} units, Tk {ordered} ordered, Tk {estimate} at study prices")
        gap += ordered - estimate
    print(f"EDCL all goods Tk {supplier_total:.2f}; target difference Tk {gap:.2f}")
    assert gap == 5212605


if __name__ == "__main__":
    replay(Path(sys.argv[1]) if len(sys.argv) > 1 else Path(__file__).with_name("order-lines.csv"))
