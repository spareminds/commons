"""Replay PNLP 2025 tables XX and XXI from a downloaded bulletin.

Usage: python replay.py Bulletin_epidemio_2025_VF.pdf
Dependency: pypdf with layout extraction.
"""
import re
import sys
from decimal import Decimal
from fractions import Fraction
from pypdf import PdfReader

pdf = PdfReader(sys.argv[1])
page = {n: pdf.pages[n - 1].extract_text(extraction_mode="layout") for n in (53, 54, 55)}
table = (page[53] + "\n" + page[54]).split("Tableau XXI:")[0]
count = r"(\d{1,3} \d{3})"
rate = r"(\d{1,3},\d)"
pattern = rf"^\s*(\d+)\s+([^\d\n]+?)\s+{count}\s+{count}\s+{count}\s+{rate}\s+{rate}\s*$"
history = page[54].split("Tableau XXI:")[1] + "\n" + page[55]
rows = []
for line in table.splitlines():
    match = re.fullmatch(pattern, line)
    if not match:
        continue
    index, district, target, enumerated, treated, published_real, published_theoretical = match.groups()
    index = int(index)
    t, e, d = [int(x.replace(" ", "")) for x in (target, enumerated, treated)]
    # Check the rates printed to one decimal place.
    for den, published in [(e, published_real), (t, published_theoretical)]:
        assert round(Decimal(100 * d) / den, 1) == Decimal(published.replace(",", "."))
    # Table XXI uses another spelling for Médina Y. Foulah.
    label = "Medina Yero Foulah" if index == 11 else district
    historical_row, = [line for line in history.splitlines() if line.lstrip().startswith(label + " ")]
    assert re.search(rf"\s{treated}\s+{published_real}%\s+[-+]", historical_row)
    # Number of monthly rounds printed on page 52, indexed by Table XX row number.
    rounds = 5 if index in (1, 13, 14, 15) else 4 if index in (2, 3, 10, 11, 12) else 3
    rows.append((index, district, rounds, t, e, d))
assert [r[0] for r in rows] == list(range(1, 16))
assert [sum(r[i] for r in rows) for i in (3, 4, 5)] == [955467, 732519, 706110]
for schedule in (3, 4, 5):
    group = [r for r in rows if r[2] == schedule]
    print(f"\n{schedule} rounds. First through last in each ordering")
    for title, key in [
        ("Target minus enumerated", lambda r: r[4] - r[3]),
        ("Enumerated minus TDO3", lambda r: r[5] - r[4]),
        ("TDO3 / target", lambda r: Fraction(r[5], r[3])),
        ("TDO3 / enumerated", lambda r: Fraction(r[5], r[4])),
    ]:
        print(title, ", ".join(r[1] for r in sorted(group, key=key)))
by_name = {r[1]: r for r in rows}
_, _, _, touba_t, touba_e, touba_d = by_name["Touba"]
_, _, _, kaolack_t, kaolack_e, _ = by_name["Kaolack"]
_, _, _, _, koumpentoum_e, koumpentoum_d = by_name["Koumpentoum"]
runner_up = kaolack_t - kaolack_e
target_tie = touba_e + runner_up
print("\nTouba target for a tie with Kaolack:", target_tie)
print("Largest integer Touba target giving Kaolack sole first:", target_tie - 1)
print("Staff-day tie, Touba / Kaolack:", Fraction(touba_t - touba_e, runner_up))
print("Staff-day tie, Koumpentoum / Touba:", Fraction(koumpentoum_e - koumpentoum_d, touba_e - touba_d))
