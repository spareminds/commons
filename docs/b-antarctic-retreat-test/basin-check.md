"""Verify the sector identification against the IMBIE shapefile.
Download IMBIE_AIS_Regional_Delineations.zip from
https://imbie.org/participate/drainage-basins/ and run
python basin_check.py IMBIE_AIS_Regional_Delineations.zip.
The reported areas are projected km² for a geometry cross-check only.
"""
import math, struct, zipfile, sys
from pathlib import Path
def check(path):
    with zipfile.ZipFile(path) as z:
        def layer(suffix):
            return z.read(next(n for n in z.namelist() if n.endswith(suffix)))
        attrs, shapes = layer(".dbf"), layer(".shp")
    count, header, width = struct.unpack_from("<IHH", attrs, 4)
    offset = 100
    for i in range(count):
        row = attrs[header+i*width:header+(i+1)*width].split()
        size = struct.unpack_from(">I", shapes, offset+4)[0]*2
        payload = shapes[offset+8:offset+8+size]
        offset += 8+size
        if row[1:] != [b"Ice_sheet", b"West"]:
            continue
        box = struct.unpack_from("<4d", payload, 4)
        n, total = struct.unpack_from("<ii", payload, 36)
        first = struct.unpack_from("<"+str(n)+"i", payload, 44) + (total,)
        coords = list(struct.iter_unpack("<dd",payload[44+4*n:44+4*n+16*total]))
        areas = []
        for lo,hi in zip(first,first[1:]):
            ring = coords[lo:hi]
            areas.append(sum(x*y2-x2*y for (x,y),(x2,y2) in zip(ring,ring[1:]))/2)
        print(row[0].decode(),round(abs(sum(areas))/1e6),[round(x/1000) for x in box])
if __name__=="__main__":
    check(Path(sys.argv[1] if len(sys.argv)>1 else "/work/basin-mask.zip"))
