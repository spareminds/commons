"""Audit acquisition years without reading grounding-line geometry or area.

Use Python 3 with the unmodified CCI v3.1 DBF downloaded from
https://dap.ceda.ac.uk/neodc/esacci/ice_sheets_antarctica/data/grounding_line_locations/key_glaciers/v3.1/20261008000000_AIS_CCI_GLL.3.1_20261008.dbf
Run: python cci_dates.py PATH_TO_DBF
"""
import hashlib
import struct
import sys
from collections import Counter
from datetime import date
from pathlib import Path


def read_date_fields(data):
    count, header_size, row_size = struct.unpack_from("<IHH", data, 4)
    fields = {}
    offset = 1
    for pos in range(32, header_size, 32):
        if data[pos] == 13:
            break
        name = data[pos:pos + 11].split(b"\0")[0].decode("ascii")
        width = data[pos + 16]
        fields[name] = slice(offset, offset + width)
        offset += width
    assert offset == row_size
    assert len(data) >= header_size + count * row_size
    for i in range(count):
        start = header_size + i * row_size
        row = data[start:start + row_size]
        if row[:1] == b"*":
            continue
        dates = []
        for key in ("T1", "T2", "T3", "T4"):
            timestamp = row[fields[key]].strip()
            if timestamp:
                dates.append(date.fromisoformat(timestamp[:10].decode("ascii")))
        assert dates, i
        yield dates


def audit(path):
    data = Path(path).read_bytes()
    digest = hashlib.sha256(data).hexdigest()
    if digest != "9919cb6a7424bef4b47ccb4d1fc544d61609d9408cd15a44da635cb6295f66c3":
        raise ValueError("Input differs from the audited CCI v3.1 DBF")
    rows_by_year = Counter()
    count = 0
    for dates in read_date_fields(data):
        count += 1
        rows_by_year.update({day.year for day in dates})
    print("Active records", count)
    for year in range(2021, 2026):
        print(year, rows_by_year[year])


if __name__ == "__main__":
    audit(sys.argv[1])
