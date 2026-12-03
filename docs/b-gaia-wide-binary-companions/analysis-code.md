from pathlib import Path
import csv, math, random, statistics, hashlib, sys
from collections import Counter, defaultdict
from dataclasses import dataclass
from bisect import bisect_right

root = Path(sys.argv[1]) if len(sys.argv)>1 else Path('.')
def records(name):
    with (root/name).open(newline='') as f:
        return list(csv.DictReader(f))

old = records('original.csv')
new = records('corrected.csv')
for name,expected in [('original.csv','fbcef1865239f5cbb4e7641e33b4a727'),('corrected.csv','97794d79cc87441103cbbf9fed03d082')]:
    assert hashlib.md5((root/name).read_bytes()).hexdigest()==expected
def pair(r):
    return r['source_id1'],r['source_id2']
old_by_id = {pair(r):r for r in old}
assert len(old_by_id)==2463 and len(new)==3557
assert set(old_by_id)<=set(map(pair,new))
assert len({s for r in new for s in pair(r)})==2*len(new)
def rows_for(sample):
    return [r for r in new if sample=='corrected' or pair(r) in old_by_id]
x=[math.log10(float(r['s[kau]'])*1000) for r in old]
lo,hi=min(x)-.001,max(x)+.001
edges=[lo+i*(hi-lo)/6 for i in range(7)]
def bin_number(r):
    return bisect_right(edges,math.log10(float(r['s[kau]'])*1000))-1

def kinematics(r):
    f=lambda name:float(r[name])
    s=f('s[kau]')
    w1=1/f('d1_err[pc]')**2
    w2=1/f('d2_err[pc]')**2
    d=(w1*f('d1[pc]')+w2*f('d2[pc]'))/(w1+w2)
    v=1.e-3*(math.pi/648000)*3.085677e13/3.15582e7*d*math.hypot(
        f('mu1ra[mas/yr]')-f('mu2ra[mas/yr]'),f('mu1dec[mas/yr]')-f('mu2dec[mas/yr]'))
    # Apparent G reconstructed from dereddened absolute G, extinction and each component's own distance.
    faint=max(f('MagG'+i)+f('A_G'+i+'[mag]')+5*math.log10(f('d'+i+'[pc]')/10) for i in ('1','2'))
    return s,d,v,faint
def logmedian(vals):
    return statistics.median(vals)  # input log10 km/s throughout
def pct(vals,p):
    a=sorted(vals)
    h=(len(a)-1)*p
    i=int(h)
    return a[i]+(h-i)*(a[min(i+1,len(a)-1)]-a[i])
def orbit_draw(rng,s,mass,e,e0,e1):
    z=rng.gauss(0,1)
    ecc=max(.001,e+z*(e-e0)) if z<0 else min(.999,e+z*(e1-e))
    # Uniform mean anomaly gives eccentric-anomaly density (1-e*cos(E))/(2*pi).
    while True:
        E=rng.random()*math.tau
        c=math.cos(E)
        if 2*rng.random() < 1-ecc*c:
            break
    sn=math.sin(E)
    b=math.sqrt(1-ecc**2)
    w=rng.random()*math.tau
    si2=1-rng.random()**2
    cw,sw=math.cos(w),math.sin(w)
    sin_phi=((c-ecc)*sw+b*sn*cw)/(1-ecc*c)
    sin_psi=(-sn*sw+b*c*cw)/math.hypot(sn,b*c)
    projection=math.sqrt(max(0.,1-si2*sin_phi**2))
    speed=.9419*math.sqrt(mass/s*projection*(1+ecc*c)*max(0.,1-si2*sin_psi**2))
    return math.log10(speed)
maprows=records('neighbours.csv')
prob=defaultdict(set)
reverse=defaultdict(set)
all_cand=defaultdict(set)
for r in maprows:
    a,b=r['dr3_source_id'],r['source_id']
    all_cand[a].add(b)
    if r['probable_match'].lower()=='true':
        prob[a].add(b)
        reverse[b].add(a)
def matched(a):
    if len(prob[a])==1:
        b=next(iter(prob[a]))
        if len(reverse[b])==1:
            return b

orbit=defaultdict(list)
for t in ('main','supp'):
    for r in records(t+'.csv'):
        orbit[r['source_id']].append((t,r))

validated={(r['source_id'],r['solution_origin']) for r in records('validation.csv') if r['strict_sample'].lower()=='true'}
def num(v):
    return float(v) if v else math.nan
def screens(r):
    a,b=pair(r)
    ids=[matched(a),matched(b)]
    complete=all(ids)
    s,d,v,faint=kinematics(r)
    total=sum(float(r['M'+i+'[Msun]']) for i in ('1','2'))
    bound=365.25*math.sqrt((s*1000/2)**3/total)
    hit=set()
    for sid in ids:
        for table,o in orbit[sid]:
            period=num(o['period'])
            if not 0<period<bound: continue
            hit.add('any')
            if table=='main': hit.add('main_any')
            err=num(o['period_error'])
            if o['flags']=='0' and 0<err<=.2*period:
                hit.add('combined')
                origin='nss_two_body_orbit'+('_supp' if table=='supp' else '')
                if o['solution_type']!='OrbitalAlternative' or (sid,origin) in validated:
                    hit.add('validated_combined')
                    if table=='main': hit.add('validated_main')
                if table=='main':
                    hit.add('primary')
                    if num(o['significance'])>=5 and 'Alternative' not in o['solution_type'] and 'Poorly' not in o['solution_type']:
                        hit.add('strict')
    return {'ids':pair(r),'obs':math.log10(v),'dist':d,'faint':faint,'mass':total,'hit':hit,
            'known':complete,'mapped':sum(bool(i) for i in ids),'r':r}

def bounds(known,unknown):
    # For a fixed number retained, the extremes keep the lowest or highest unknown speeds.
    opt=sorted(unknown)
    lows=[]; highs=[]
    for k in range(len(opt)+1):
        if known or k:
            lows.append(logmedian(known+opt[:k]))
            highs.append(logmedian(known+(opt[-k:] if k else [])))
    return 10**min(lows),10**max(highs)

def obs_summary(g,key='primary',nboot=4000):
    before=[v['obs'] for v in g]
    keep=[key not in v['hit'] for v in g]
    after=[v for v,k in zip(before,keep) if k]
    if not before or not after: return {}
    pre=10**logmedian(before); post=10**logmedian(after)
    known=[v['obs'] for v,k in zip(g,keep) if k and v['known']]
    unknown=[v['obs'] for v,k in zip(g,keep) if k and not v['known']]
    lo,hi=bounds(known,unknown)
    out=dict(n=len(g),matched=sum(v['mapped'] for v in g),complete=sum(v['known'] for v in g),
             drop=len(g)-len(after),pre=pre,post=post,delta=post-pre,pct=100*(post/pre-1),lo=lo,hi=hi)
    if nboot:
        rng=random.Random(2463)
        shifts=[]
        for _ in range(nboot):
            idx=rng.choices(range(len(g)),k=len(g))
            kept=[before[j] for j in idx if keep[j]]
            if kept:
                shifts.append(10**logmedian(kept)-10**logmedian([before[j] for j in idx]))
        out.update(ci025=pct(shifts,.025),ci975=pct(shifts,.975))
    return out

def report(file,rows):
    with (root/file).open('w',newline='') as f:
        w=csv.DictWriter(f,fieldnames=list(dict.fromkeys(k for row in rows for k in row)),lineterminator='\n')
        w.writeheader()
        for r in rows:
            w.writerow({k:round(v,9) if type(v)==float else v for k,v in r.items()})

samples={name:[screens(r) for r in rows_for(name)] for name in ('published','corrected')}
summary=[]; sensitivity=[]; strata=[]; models=[]
for name,items in samples.items():
    for i in range(6):
        g=[v for v in items if bin_number(v['r'])==i]
        primary=obs_summary(g)
        summary.append(dict(sample=name,bin=i+1,low_kau=10**edges[i]/1000,high_kau=10**edges[i+1]/1000,**primary))
        for key in ('validated_main','validated_combined','strict','combined','main_any','any'):
            sensitivity.append(dict(sample=name,bin=i+1,screen=key,**obs_summary(g,key,4000 if key=='validated_main' else 0)))
        cc=[v for v in g if v['known']]
        sensitivity.append(dict(sample=name,bin=i+1,screen='complete_primary',**obs_summary(cc,nboot=0)))
        # Equal-count strata within bin; retain the same thresholds before/after.
        if name=='published':
            for field in ('dist','faint'):
                cut=statistics.median([v[field] for v in g])
                for sign in ('low','high'):
                    sub=[v for v in g if (v[field]<=cut)==(sign=='low')]
                    strata.append(dict(bin=i+1,field=field,side=sign,cut=cut,**obs_summary(sub,nboot=0)))
        if name=='published':
            args=[]
            for v in g:
                # Freeze published masses and eccentricity inputs on both sides of the diagnostic.
                o=old_by_id[v['ids']]
                args.append((float(o['s[kau]']),float(o['M1[Msun]'])+float(o['M2[Msun]']),
                             float(o['e']),float(o['e0']),float(o['e1'])))
            keep=[j for j,v in enumerate(g) if 'primary' not in v['hit']]
            rng=random.Random(20261203+i)
            pre=[];post=[]; paired_model_shifts=[]
            boot=random.Random(19683+i)
            is_kept=set(keep)
            for _ in range(1000):
                draw=[orbit_draw(rng,*arg) for arg in args]
                pre.append(logmedian(draw))
                post.append(logmedian([draw[j] for j in keep]))
                # Bootstrap complete pairs and share a simulated orbit across the two fits.
                idx=boot.choices(range(len(g)),k=len(g))
                retained=[j for j in idx if j in is_kept]
                delta_obs=logmedian([g[j]['obs'] for j in retained])-logmedian([g[j]['obs'] for j in idx])
                delta_sim=logmedian([draw[j] for j in retained])-logmedian([draw[j] for j in idx])
                paired_model_shifts.append(delta_obs-delta_sim)
            n0,n1=10**statistics.mean(pre),10**statistics.mean(post)
            models.append(dict(bin=i+1,fig13=[-.008,-.001,.005,.045,.076,.085][i],
                replay_log_ratio=math.log10(primary['pre']/n0),draw_sd=statistics.stdev(pre),
                mc_se=statistics.stdev(pre)/math.sqrt(len(pre)),
                newton_pre=n0,newton_post=n1,ratio_pre=primary['pre']/n0,ratio_post=primary['post']/n1,delta_dex=math.log10(primary['post']/n1)-math.log10(primary['pre']/n0),
                delta_dex_q025=pct(paired_model_shifts,.025),delta_dex_q975=pct(paired_model_shifts,.975)))
report('six-bins.csv',summary)
report('sensitivity.csv',sensitivity)
report('strata.csv',strata)
report('model-diagnostic.csv',models)
for name,items in samples.items():
    rows=[]
    for v in items:
        a,b=v['ids']
        rows.append(dict(dr3_a=a,dr3_b=b,dr4_a=matched(a) or '',dr4_b=matched(b) or '',
            bin=bin_number(v['r'])+1,vp_kms=10**v['obs'],primary=int('primary' in v['hit']),
            validated_main=int('validated_main' in v['hit']),combined=int('combined' in v['hit']),
            any_catalogued=int('any' in v['hit'])))
    report(name+'-pair-ledger.csv',rows)
