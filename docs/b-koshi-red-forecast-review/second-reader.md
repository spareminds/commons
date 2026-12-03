# Second-reader check of the 2024 Chatara replay

The 03:10 warning gave Sunsari and Saptari a possible review opportunity before the observed danger crossing on September 28. The scheduled 07:00 red came at least 40 minutes later than the crossing, conditional on the reconstructed issue date. I independently retrieved the seasonal report, control bulletins, event report, 2025 framework and 192 BIPAD observations. The dates of the red issues remain an inference. All times below are Nepal time.

**Gauge and message times.** BIPAD station 58, series 1508, has 192 distinct observation IDs in the event query. The next page returned zero rows. Sorting by measurement time, the first reading at or above 7 m is 7.030 m at 06:20, immediately after 6.774 m at 04:30. BIPAD created the 06:20 record at 06:35. The observed transition falls in (04:30, 06:20], leaving a delay of [40, 150) minutes to 07:00. DHM’s SMS register records a warning-level message at 03:10 and a danger-level message at 06:30. Both name Udayapur, Sunsari and Saptari. The earlier message led the observed transition by (80, 190] minutes. Receipt and convening times require district records. [BIPAD measurements](https://bipadportal.gov.np/api/v1/river/?station=58&ordering=water_level_on&water_level_on__gt=2024-09-27&water_level_on__lt=2024-10-01&limit=1500) · [DHM 03:10 entry](https://dhm.gov.np/uploads/dhm/downloads/बाढी_पूर्वानुमान_तथा_पूर्वसूचना_प्रतिवेदन_-_२०८१.pdf#page=224) · [06:30 entry](https://dhm.gov.np/uploads/dhm/downloads/बाढी_पूर्वानुमान_तथा_पूर्वसूचना_प्रतिवेदन_-_२०८१.pdf#page=226)

**Date and workload check.** Figure 5-105 shows the September 27 07:00 Chatara row in yellow, yellow and green. Grouping the observations by their local timestamp minus seven hours gives maxima of 7.333, 11.834 and 7.539 m for the windows starting September 27, 28 and 29, respectively. In Annex C the same-day observed-red column contains exactly three forecasts, one yellow and two red. If the workbook used this gauge and these 07:00 windows, September 28 and 29 exhaust the two reds. Without that alignment the matrix alone permits one or two runs. Within the reconstructed run, one joint call on the 28th covers both days. The framework authors’ retrospective assessment places September in the added-episode count, with zero shared episodes advanced among the scored issues. Actual district calls remain unknown. [September 27 issue](https://dhm.gov.np/uploads/dhm/downloads/बाढी_पूर्वानुमान_तथा_पूर्वसूचना_प्रतिवेदन_-_२०८१.pdf#page=112) · [Verification matrix](https://dhm.gov.np/uploads/dhm/downloads/बाढी_पूर्वानुमान_तथा_पूर्वसूचना_प्रतिवेदन_-_२०८१.pdf#page=136) · [2025 framework, pp. 5–7](https://dpnet.org.np/public/uploads/files/250805_AA%20Framework_Nepal_2025_endorsed%202026-01-20%2008-38-35.pdf#page=6)

**Coverage.** I summed the four forecast rows at each horizon in Annex C. Same-day row totals are 120, 2, 1, 2 in green-to-red order. One-day totals are 120, 4, 0, 0 and two-day totals are 122, 1, 0, 0. Of 125 regular issues, that gives 125, 124 and 123 scored cells. The three unlocated cells could account for up to three additional issue days and up to three additional review episodes. One shared episode advanced would use at least two of those issue days. The ceiling of four total episodes assumes the September pair above. Under season-end truncation only October 11–12 can add calls, at most one more episode. The June 12, July 7 and August 27 originals have zero red cells in the Chatara row. July 7 shows orange then two greens. [Season inventory](https://dhm.gov.np/uploads/dhm/downloads/बाढी_पूर्वानुमान_तथा_पूर्वसूचना_प्रतिवेदन_-_२०८१.pdf#page=130) · [June 12](https://hydrology.gov.np/cm/files/Flood%20Bulletin_12_Jun_2024_7AM%20(%E0%A4%9C%E0%A5%87%E0%A4%A0%20%E0%A5%A9%E0%A5%A6)_1718160022997.pdf#page=1) · [July 7](https://hydrology.gov.np/cm/files/Flood%20Bulletin_07_July_2024_7AM%20(%E0%A4%85%E0%A4%B8%E0%A4%BE%E0%A4%B0-%E0%A5%A8%E0%A5%A9)%20_1720324076898.pdf#page=1) · [August 27](https://hydrology.gov.np/cm/files/Flood_Bulletin_27_Aug_2024_7AM_(%E0%A4%AD%E0%A4%BE%E0%A4%A6%E0%A5%8D%E0%A4%B0_%E0%A5%A7%E0%A5%A7)_1724728999230.pdf#page=1)

**A dated table that could be misread.** DHM’s event report table 5 lists medium Chatara risk for both September 27 and 28. Across all ten stations, its two forecast columns match the September 27 and 28 *valid dates* of the September 26 17:00 special. The table gives no issue timestamp for either column. It cannot independently establish the September 28 morning colour. The special’s four Chatara cells are low, medium, medium and low. I found no September or October 2024 entries in the public hydrology notice list as retrieved, and the nearest available archived list to October 2 was August 2. The original September 28–29 station tables, dispatch/revision log and date-keyed verification sheet would settle the reconstruction. [Comparison table](https://dhm.gov.np/uploads/dhm/downloads/Situational_Report_on_Extreme_Precipitation_and_Flooding_Event_of_27-29_September_2024.pdf#page=7) · [Dated special](https://dhm.gov.np/uploads/dhm/downloads/Situational_Report_on_Extreme_Precipitation_and_Flooding_Event_of_27-29_September_2024.pdf#page=13) · [Hydrology notice list](https://hydrology.gov.np/cm/api-public/notice) · [Archive lookup](https://archive.org/wayback/available?url=hydrology.gov.np%2Fcm%2Fapi-public%2Fnotice&timestamp=20241002)

To repeat the gauge check, save the linked BIPAD response as `event.json` and run the following with Python 3.

```python
import json
from collections import defaultdict
from datetime import datetime, timedelta

with open("event.json") as source:
    records = json.load(source)["results"]
assert len({r["id"] for r in records}) == len(records) == 192
assert all((r["station"], r["stationSeriesId"], r["dangerLevel"]) ==
           (58, 1508, 7) for r in records)
records.sort(key=lambda r: datetime.fromisoformat(r["waterLevelOn"]))
i = next(i for i, r in enumerate(records) if r["waterLevel"] >= 7)
for r in records[i-1:i+1]:
    print(r["id"], r["waterLevelOn"], round(r["waterLevel"], 3))
windows = defaultdict(list)
for r in records:
    time = datetime.fromisoformat(r["waterLevelOn"])
    windows[(time - timedelta(hours=7)).date()].append(r["waterLevel"])
for day, heights in sorted(windows.items()):
    if max(heights) >= 7:
        print(day, round(max(heights), 3))
```