"""Replay the Chae sample and Gaia DR4 joins. Run python fetch_inputs.py DIRECTORY.
Writes Chae's two original byte streams and one sorted CSV for each Gaia table query.
Each input filename is distinct. Use a new directory for each archive snapshot.
"""
import csv, hashlib, io, sys, time
from pathlib import Path
from urllib.parse import urlencode
from urllib.request import urlopen
root=Path(sys.argv[1])
root.mkdir(parents=True,exist_ok=True)
tap='https://gea.esac.esa.int/tap-server/tap/sync'
def get(url):
    for delay in (1,3,9,27):
        try:
            with urlopen(url,timeout=100) as f: return f.read()
        except OSError:
            if delay==27: raise
            time.sleep(delay)
def zen(name,rec,file,checksum):
    data=get(f'https://zenodo.org/api/records/{rec}/files/{file}/content')
    assert hashlib.md5(data).hexdigest()==checksum
    (root/name).write_bytes(data)
zen('original.csv',10062232,'gaia_dr3_MSMS_purewb_revised.csv','fbcef1865239f5cbb4e7641e33b4a727')
zen('corrected.csv',10987140,'gaia_dr3_MSMS_purewb_ruwe.csv','97794d79cc87441103cbbf9fed03d082')
def tap_rows(ids,key,cols,table):
    ids=list(dict.fromkeys(ids))
    cols=cols.split(',')
    found=[]
    for i in range(0,len(ids),180):
        batch=ids[i:i+180]
        assert all(x.isdecimal() for x in batch)
        adql=f"SELECT {','.join(cols)} FROM gaiadr4.{table} WHERE {key} IN ({','.join(batch)})"
        url=tap+'?'+urlencode(dict(REQUEST='doQuery',LANG='ADQL',FORMAT='csv',QUERY=adql,MAXREC=50000))
        reader=csv.DictReader(io.StringIO(get(url).decode('utf-8-sig')))
        assert reader.fieldnames==cols,(table,reader.fieldnames)
        rows=list(reader)
        assert len(rows)<50000 and all(r[key] in batch for r in rows)
        found.extend(rows)
    return sorted(found,key=lambda r:tuple(r[c] for c in cols)),cols
def save(name,rows,cols):
    with (root/name).open('w',newline='') as f:
        w=csv.DictWriter(f,fieldnames=cols,lineterminator='\n')
        w.writeheader(); w.writerows(rows)
    print(name,len(rows),hashlib.sha256((root/name).read_bytes()).hexdigest())
with (root/'corrected.csv').open() as f:
    ids=[r[k] for r in csv.DictReader(f) for k in ('source_id1','source_id2')]
nb,cols=tap_rows(ids,'dr3_source_id','dr3_source_id,source_id,probable_match','dr3_neighbourhood')
save('neighbours.csv',nb,cols)
pids={r['dr3_source_id'] for r in nb if r['probable_match'].lower()=='true'}
targets=[r['source_id'] for r in nb if r['probable_match'].lower()=='true' or r['dr3_source_id'] not in pids]
alternatives=set()
for kind,suf in [('main',''),('supp','_supp')]:
    table='nss_two_body_orbit'+suf
    rows,cols=tap_rows(targets,'source_id','source_id,solution_type,period,period_error,significance,flags',table)
    save(kind+'.csv',rows,cols)
    alternatives.update(r['source_id'] for r in rows if r['solution_type']=='OrbitalAlternative')
rows,cols=tap_rows(sorted(alternatives),'source_id','source_id,solution_origin,strict_sample,gold_sample,dbic_k0,periodogram_log10fap','nss_orbital_alternative_validation_criteria_k1_a0')
save('validation.csv',rows,cols)
