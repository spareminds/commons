"""Read Figures 4-5 and 4-8(b) from the November 2026 IPA/IEPA draft.
Run: python chart.py draft.pdf   (Python 3 and pypdf)
Coordinates are zero-based in the embedded RGB rasters, origin at top left.
"""
from hashlib import sha256
from pathlib import Path
from statistics import mean
import sys
from pypdf import PdfReader

pdf = Path(sys.argv[1])
assert sha256(pdf.read_bytes()).hexdigest() == "1c0055ed9da1dfc86878af25ea96c760e0791f61af63d080153b70788d59b24a"
reader = PdfReader(pdf)

def raster(page, size):
    images = reader.pages[page-1]["/Resources"]["/XObject"]
    obj, = [ref.get_object() for ref in images.values()]
    width, height = size
    assert (obj["/Width"], obj["/Height"], obj["/ColorSpace"]) == (width, height, "/DeviceRGB")
    data = obj.get_data()
    def rgb(x, y):
        idx = 3 * (width*y + x)
        return tuple(data[idx:idx+3])
    return rgb

def center(pixel, x, y0, y1, limit=0):
    rows = [y for y in range(y0,y1+1) if max(pixel(x,y)) <= limit]
    assert rows and len(rows) == rows[-1] - rows[0] + 1, (x,rows)
    return mean(rows)

r = raster(120,(885,750))
# Grid lines at 180 and 160 GW. Zero axis is at 697.5.
for y in (22,23,97,98):
    assert r(110,y) == (242,242,242)
scale = 20/75
total_y = center(r,400,82,88)
phase12_y = center(r,400,89,92)
base_y = center(r,400,143,148)
# Fit the left and right straight segments separately outside the bar.
xmid = (391+448)/2
# Average line-center over many pixels in each gap to reduce pixel rounding.
def line_at_center(xs):
    ys = [center(r,x,65,116) for x in xs]
    xbar, ybar = mean(xs), mean(ys)
    slope = sum((x-xbar)*(y-ybar) for x,y in zip(xs,ys))/sum((x-xbar)**2 for x in xs)
    return ybar+slope*(xmid-xbar)

left, right = (line_at_center(range(365,389)), line_at_center(range(452,478)))
req_y = mean([left,right])
margin = (req_y-total_y)*scale
print("Regional y: stack, phase 1+2 top, base, requirement left/right",total_y,phase12_y,base_y,left,right)
print("Regional GW: supply, requirement, margin",*(round((697.5-y)*scale,3) for y in (total_y,req_y)),round(margin,3))
print("Phase GW: 1+2, 3, remaining margin without 3",*(round(v*scale,3) for v in (base_y-phase12_y,phase12_y-total_y,req_y-phase12_y)))
# +/- one pixel on each boundary is a reading tolerance, not forecast uncertainty.
print("Regional margin reading range GW",round(margin-2*scale,3),round(margin+2*scale,3))
z = raster(125,(1170,493))
# Right panel: 25 GW grid at y~48, zero at y~466.5.
zscale = 25/(466.5-48)
inzone_y = center(z,872,326,331)
zreq_y = center(z,872,267,274)
zia_top_y = center(z,872,183,187,128)
need = (inzone_y-zreq_y)*zscale
print("Zone 4 GW: in-zone supply, requirement, need, white import block",*(round(v*zscale,3) for v in (466.5-inzone_y,466.5-zreq_y,inzone_y-zreq_y,inzone_y-zia_top_y)))
print("Outside residual GW, assuming additive allocated requirements",round(need+margin,3))
print("2030 Zone 4 local deficit check vs text 3.91 GW",round((center(z,929,320,325)-center(z,929,254,260))*zscale,3))
