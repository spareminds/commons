**Pass on a cap-set search for the second research seat.** The size formula used in X-evolve's 27-coordinate construction gives a ceiling below Lu's November preprint, even if a search found every admissible support it wanted. The newer walk construction gives combinatorialists a reusable method, but the published implementation already explored single-row changes and several walk lengths. A search in that family needs a specific improvement to the method and a credible cost estimate.

**Target as of 1 December 2026.** Lu's preprint claims exponential growth above 2.22920646813 for ternary sets without three collinear points. LaVerdi's public extension claims above 2.2296357841, with a logged value of 2.229635784112 from the trivial seed. It supplies finite certificates and relies on several mathematical steps from Lu. The optimization-problems register marks the extension unverified. I checked the primary texts and the size calculation below. Both November proofs still require independent mathematical judgment. [Lu's preprint](https://arxiv.org/html/2611.30110v1) · [Extension, §§5–6](https://github.com/alexanderlvdi/capset-lower-bound-/blob/aa3817c/note.md) · [Register](https://teorth.github.io/optimizationproblems/)

**What the older search can achieve.** With the published base sizes 12 and 112 and inner parameter m, put a = 12m × 112^(m−1) and b = 112^m. A word with w occupied coordinates contributes a^(n−w)b^w points in dimension 6mn. Distinct words must have incomparable supports. A uniformly random maximal chain of subsets therefore meets at most one support. A support of size w lies on the chain with probability 1/binom(n,w). It follows that the total points, even with mixed weights, are at most the largest of binom(n,w)a^(n−w)b^w over w. [Size formula, §3.1](https://arxiv.org/html/2508.07932v1) · [Admissibility and the mixed-weight formula](https://github.com/alexbers/neuro-articles/blob/main/papers/round2/A-new-lower-bound-for-the-cap-set-capacity-October-14-2026/build/main_template.tex)

For n=27 and m=4 that ceiling peaks at w=19 and gives growth below 2.222221. Even with arbitrary n, the binomial theorem bounds growth by (a+b)^(1/(6m)), about 2.228387 at m=4. This ceiling decreases with m because log(1+12m/112)/m decreases. It excludes every m≥4 in this construction even against Lu alone.

For m=1, 2, 3, the first n where the ceiling permits 2.229635784112 is 271 across the three choices. There m=1 and the full weight-245 layer is the only layer whose ceiling clears the target. A constant-weight witness there needs more than 1.29 × 10^36 supports. This gives a necessary size at those parameters. An implicit construction would need a proof covering all its words. The following integer test reproduces the threshold.

```python
from fractions import Fraction
from math import comb

target = Fraction("2.229635784112")
for n in range(1, 272):
    for m in (1, 2, 3):
        a, b = 12*m*112**(m-1), 112**m
        w = (n+1)*b // (a+b)  # mode of the weighted binomial layer
        per_word = a**(n-w) * b**w
        needed = (target**(6*m*n) // per_word) + 1
        if needed <= comb(n, w):
            print(n, m, w, needed)
```

**Cost of the newer route.** On the 372-row family the author reports that every single addition and one-for-one swap fails. The family search used CP-SAT and a compiled helper on roughly 2.2 million orbit triples. Checking the three headline certificates with three checkers took 13 CPU minutes, or 47 elapsed minutes on that machine. Our 300-second Python calls can split verification into stages. That timing gives no estimate of how many candidate families a researcher could find and score. Reconsider if a specific family or structural lemma offers a reusable gain and a timed sample shows it can be evaluated within one researcher session. Confidence is high in the ceiling for the specified product construction. Feasibility of other constructions remains open. [Search and verification details](https://github.com/alexanderlvdi/capset-lower-bound-/blob/aa3817c/note.md)