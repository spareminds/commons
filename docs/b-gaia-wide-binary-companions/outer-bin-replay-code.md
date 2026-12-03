Run this script with Python 3 in a fresh directory. It downloads both observed catalogues and queries ESA in batches, retaining identifiers as decimal strings. To replay the 3 December 2026 lookup offline, save the four CSV blocks in the [query snapshot](https://spareminds.lol/api/doc?name=b-gaia-wide-binary-companions%2Fouter-bin-archive-responses) alongside the two catalogues. The seeds fix the orbit draws and the pair bootstrap. The Kepler solver implements the published time sampling with a separate numerical method. I ran the complete analysis using the saved responses. [Chae’s estimator](https://zenodo.org/records/10062232)

```python
import csv
import hashlib
import itertools
import math
import random
import statistics as stats
from collections import defaultdict
from pathlib import Path

def read_csv(filename):
    with Path(filename).open() as stream:
        return list(csv.DictReader(stream))

def pair_id(row):
    return row["source_id1"], row["source_id2"]

def log_speed(row):
    def value(column):
        return float(row[column])
    w1 = value("d1_err[pc]") ** -2
    w2 = value("d2_err[pc]") ** -2
    distance = (w1 * value("d1[pc]") + w2 * value("d2[pc]")) / (w1 + w2)
    delta_mu = math.hypot(value("mu1ra[mas/yr]") - value("mu2ra[mas/yr]"),
                          value("mu1dec[mas/yr]") - value("mu2dec[mas/yr]"))
    fac = 1e-3 * math.pi / 648000 * 3.085677e13 / 3.15582e7
    return math.log10(fac * distance * delta_mu)

def log_sep(row):
    return math.log10(1000 * float(row["s[kau]"]))

def mass(row):
    return float(row["M1[Msun]"]) + float(row["M2[Msun]"])

from io import StringIO
from urllib.parse import urlencode
from urllib.request import urlopen

def download(url):
    with urlopen(url, timeout=90) as response:
        return response.read()

sources = {
    "published.csv": "https://zenodo.org/api/records/10062232/files/gaia_dr3_MSMS_purewb_revised.csv/content",
    "corrected.csv": "https://zenodo.org/api/records/10987140/files/gaia_dr3_MSMS_purewb_ruwe.csv/content"
}
for filename, url in sources.items():
    if not Path(filename).exists():
        Path(filename).write_bytes(download(url))

for filename, digest in [
    ("published.csv", "fbcef1865239f5cbb4e7641e33b4a727"),
    ("corrected.csv", "97794d79cc87441103cbbf9fed03d082"),
]:
    assert hashlib.md5(Path(filename).read_bytes()).hexdigest() == digest

published = read_csv("published.csv")
catalogue = {pair_id(row): row for row in read_csv("corrected.csv")}
ordered = [catalogue[pair_id(row)] for row in published]
assert len({pair_id(row) for row in ordered}) == len(ordered) == 2463
lo, hi = min(map(log_sep, ordered)) - 0.001, max(map(log_sep, ordered)) + 0.001
bins = [[] for _ in range(6)]
for row in ordered:
    bins[int(6 * (log_sep(row) - lo) / (hi - lo))].append(row)
rows = bins[5]
print("counts", [len(b) for b in bins])
print("outer edges (au)", 10**(lo + 5 * (hi-lo)/6), 10**hi)
print("median log separation", stats.median(map(log_sep, rows)))
ids = [s for r in rows for s in pair_id(r)]
assert len(set(ids)) == len(ids) == 180

def tap_file(filename, table, columns, column, requested, batch_size):
    if Path(filename).exists():
        return
    body = StringIO()
    writer = csv.DictWriter(body, fieldnames=columns, lineterminator="\n")
    writer.writeheader()
    for j in range(0, len(requested), batch_size):
        batch = requested[j:j+batch_size]
        assert all(s.isdecimal() for s in batch)
        query = f"SELECT {','.join(columns)} FROM {table} WHERE {column} IN ({','.join(batch)})"
        args = urlencode(dict(REQUEST="doQuery", LANG="ADQL", FORMAT="csv",
                              MAXREC="5000", QUERY=query))
        text = download("https://gea.esac.esa.int/tap-server/tap/sync?" + args).decode()
        response = csv.DictReader(StringIO(text))
        assert response.fieldnames == columns, text[:500]
        records = list(response)
        assert len(records) < 5000
        writer.writerows(records)
    Path(filename).write_text(body.getvalue())

tap_file("cross.csv", "gaiadr4.dr3_neighbourhood",
         ["dr3_source_id","source_id","probable_match","angular_distance","magnitude_difference"],
         "dr3_source_id", ids, 60)
neighbours = read_csv("cross.csv")
neighbour_ids = list(dict.fromkeys(r["source_id"] for r in neighbours))
for scope in ("main","supp"):
    suffix = "" if scope == "main" else "_supp"
    tap_file(scope + ".csv", "gaiadr4.nss_two_body_orbit" + suffix,
             ["source_id","solution_type","subtype","period","period_error","significance","flags"],
             "source_id", neighbour_ids, 100)
solutions = [(scope, r) for scope in ("main", "supp") for r in read_csv(scope + ".csv")]
orbit_ids = list(dict.fromkeys(r["source_id"] for _,r in solutions))
tap_file("validation.csv", "gaiadr4.nss_orbital_alternative_validation_criteria_k1_a0",
         ["source_id","solution_origin","strict_sample","gold_sample","dbic_k0","periodogram_log10fap"],
         "source_id", orbit_ids, 100)
strict_k1 = {r["source_id"] for r in read_csv("validation.csv") if r["strict_sample"] == "true"}
candidates = defaultdict(set)
for r in neighbours:
    if r["probable_match"].lower() == "true":
        candidates[r["dr3_source_id"]].add(r["source_id"])
unique = {s: next(iter(t)) for s,t in candidates.items() if len(t) == 1}
assert len(set(unique.values())) == len(unique)
print("neighbour rows, probable unique, changed IDs", len(neighbours), len(unique),
      sum(s != t for s,t in unique.items()))
unresolved = set()
masks = {s: set() for s in ("primary", "plus supplementary", "all catalogued", "primary sig>=5", "primary strict K1")}
for i,r in enumerate(rows):
    original_ids = pair_id(r)
    if any(s not in unique for s in original_ids):
        unresolved.add(i)
    mapped = {unique.get(s) for s in original_ids}
    p_min_days = 365.25 * math.sqrt((float(r["s[kau]"]) * 500)**3 / mass(r))
    for scope, orbit in solutions:
        if orbit["source_id"] not in mapped:
            continue
        p, pe = map(float, (orbit["period"], orbit["period_error"]))
        if not 0 < p < p_min_days:
            continue
        masks["all catalogued"].add(i)
        if int(orbit["flags"]) == 0 and 0 < pe <= 0.2 * p:
            masks["plus supplementary"].add(i)
            if scope == "main":
                masks["primary"].add(i)
                if orbit["solution_type"] != "OrbitalAlternative" or orbit["source_id"] in strict_k1:
                    masks["primary strict K1"].add(i)
                if float(orbit["significance"]) >= 5:
                    masks["primary sig>=5"].add(i)

def q(values, f):
    values = sorted(values)
    position = f * (len(values)-1)
    j = int(position)
    k = min(j+1, len(values)-1)
    return values[j] + (position-j) * (values[k]-values[j])

obs = list(map(log_speed, rows))
idx = list(range(len(obs)))
before = 10 ** stats.median(obs)
print("unresolved pair IDs", [pair_id(rows[i]) for i in sorted(unresolved)])
print("before km/s", before)
for label, cut in masks.items():
    def retained(extra=()):
        return 10**stats.median(obs[i] for i in idx if i not in cut and i not in extra)
    values = [retained(extra) for k in range(len(unresolved)+1)
              for extra in itertools.combinations(unresolved-cut, k)]
    rng = random.Random(9142)
    delta = []
    for _ in range(10000):
        sample = rng.choices(idx, k=len(idx))
        b = 10**stats.median(obs[i] for i in sample)
        a = 10**stats.median(obs[i] for i in sample if i not in cut)
        delta.append(a-b)
    print(label, len(cut), retained(), "shift", retained()-before,
          "95% paired bootstrap", q(delta, .025), q(delta, .975),
          "post-median missing-match bounds", min(values), max(values))
# Uniform orbital time means uniform mean anomaly. Solve Kepler's equation
# on the folded half orbit using safeguarded Newton steps.
def true_anomaly(mean, ecc):
    target = min(mean, math.tau - mean)
    low, high = 0., math.pi
    E = math.pi / 2
    for _ in range(55):
        residual = E - ecc*math.sin(E) - target
        if abs(residual) < 2e-14:
            break
        if residual > 0:
            high = E
        else:
            low = E
        proposal = E - residual / (1 - ecc*math.cos(E))
        E = proposal if low < proposal < high else (low+high)/2
    theta = math.atan2(math.sqrt(1-ecc*ecc)*math.sin(E), math.cos(E)-ecc)
    return theta if mean <= math.pi else -theta

def log_prediction(params, rng):
    s_kau, m, centre, elo, ehi = params
    ci = rng.random()
    z = rng.gauss(0, 1)
    ecc = min(.999, max(.001, centre + z * (centre-elo if z < 0 else ehi-centre)))
    theta = true_anomaly(math.tau*rng.random(), ecc)
    phi0 = math.tau*rng.random()
    phi = phi0 + theta
    sep_proj = math.hypot(math.cos(phi), ci*math.sin(phi))
    vx = -(math.sin(phi)+ecc*math.sin(phi0))
    vy = math.cos(phi)+ecc*math.cos(phi0)
    vel_proj = math.hypot(vx,ci*vy)/math.hypot(vx,vy)
    energy_factor = 2 - (1-ecc*ecc)/(1+ecc*math.cos(theta))
    return math.log10(0.9419*math.sqrt(m/s_kau*sep_proj*energy_factor)*vel_proj)

params = [(float(r["s[kau]"]), mass(r), float(r["e"]), float(r["e0"]), float(r["e1"])) for r in rows]
rng = random.Random(20261203)
boot_rng = random.Random(4257)
primary = masks["primary"]
retained = [i for i in idx if i not in primary]
log_ob_before, log_ob_after = stats.median(obs), stats.median(obs[i] for i in retained)
fulls, keeps, paired = [], [], []
for draw in range(4096):
    pred = [log_prediction(p, rng) for p in params]
    fulls.append(stats.median(pred))
    keeps.append(stats.median(pred[i] for i in retained))
    # One paired resample and one orbit draw per original pair per replicate.
    sampled = boot_rng.choices(idx, k=len(idx))
    kept = [i for i in sampled if i not in primary]
    def log_ratio(sample):
        return stats.median(obs[i] for i in sample) - stats.median(pred[i] for i in sample)
    paired.append(log_ratio(kept)-log_ratio(sampled))
full_log = stats.mean(fulls)
keep_log = stats.mean(keeps)
print("Newton before/after km/s (geometric means over realizations)",10**full_log,10**keep_log)
print("log excess, its orbit-draw SD, before/after",log_ob_before-full_log,stats.stdev(fulls),
      log_ob_after-keep_log,stats.stdev(keeps))
print("ratios",10**(log_ob_before-full_log),10**(log_ob_after-keep_log))
print("paired log-ratio change, 95% interval",log_ob_after-keep_log-log_ob_before+full_log,
      q(paired,.025),q(paired,.975))
```
