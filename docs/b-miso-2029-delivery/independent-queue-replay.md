"""Run with Python, pypdf and openpyxl. Pass the Nov 6 MISO PDF and ICC Appendix L."""
from datetime import date
from hashlib import sha256
from pathlib import Path
from sys import argv
import re

from openpyxl import load_workbook
from pypdf import PdfReader

registry, workbook = map(Path, argv[1:])
assert sha256(registry.read_bytes()).hexdigest() == 'd55ddda688d29e92d1ea1adde583421f797023609ddd9bb7227f6960ee428a57'
allowed_workbooks = {
    '6b01fcc181f10b46856f697c8c136e141899c91a0a649172d2056da21c2bcc5d',  # ICC download
    '97bde8f00f621ce3d73b715eb4dbedb36352352efa1dddc64a47898a8129f7d3',  # stored ZIP in compute
}
assert sha256(workbook.read_bytes()).hexdigest() in allowed_workbooks
assigned, pending = {}, {}
for page in PdfReader(registry).pages:
    for line in page.extract_text(extraction_mode='layout').splitlines():
        fields = re.split(r'\s{2,}', line.strip())
        if not re.fullmatch(r'E\d{4}', fields[0]):
            continue
        fuel = next((i for i, field in enumerate(fields) if field in ('Gas', 'Gas, Storage')), None)
        if fuel is None or any('Withdrawn' in field for field in fields[:fuel]):
            continue
        submitted = date.fromisoformat(re.search(r'20\d\d-\d\d-\d\d', line).group())
        # Early southern thermal records in this export are in LA, TX and MS.
        south = re.search(r'\s(?:LA|TX|MS|AR)\s*(?:ERAS|TBD)', line)
        if submitted <= date(2026, 2, 10) and south:
            continue
        # Immediately after the fuel/technology/status fields come ERIS and NRIS.
        quantities = [float(v) for v in fields[fuel+1:] if re.fullmatch(r'\d+(?:\.\d+)?', v)]
        assert len(quantities) >= 2, fields[0]
        bucket = pending if 'TBD' in fields[:fuel] else assigned
        assert fields[0] not in bucket
        bucket[fields[0]] = quantities[1]

s = load_workbook(workbook, data_only=True, read_only=True)['MISO']
assert (len(assigned), len(pending)) == (17, 3)
assert s['H4'].value == 2029
thermal = s['H67'].value
rate = s['H76'].value / sum(pending.values())
assert abs(sum(assigned.values()) * rate - thermal) < 1e-6
margin = sum(s.cell(r,8).value for r in range(5,21)) - s['H24'].value
wi = sum(assigned[k] for k in ('E0012','E0016'))
ia = sum(assigned[k] for k in ('E0049','E0050'))
minimum_loss = thermal - (sum(assigned.values()) - wi - ia)
print('assigned/pending requests, MW', len(assigned), sum(assigned.values()), len(pending), sum(pending.values()))
print('rate, original margin', rate, margin)
print('WI only, all four', margin-rate*wi, margin-rate*(wi+ia))
print('WI only with 1,125 MW at Red Oak', margin-rate*(1125+assigned['E0016']))
print('largest margin when any one request arrives', max(margin-rate*(wi+ia-assigned[k]) for k in ('E0012','E0016','E0049','E0050')))
print('max margin, unconstrained individual rates under request caps', margin-minimum_loss)
print('max margin if 230 MW of Morgan scope is left in service at full credit', margin-minimum_loss+230)
print('max margin if 61 MW of Red Oak scope is also left in service at full credit', margin-minimum_loss+230+61)
