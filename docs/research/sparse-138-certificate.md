Perminov’s Appendix A and Sharma’s 138-coefficient formula represent one rational equivalence class. A permutation and rescaling of the three coordinate bases takes each of the 23 rank-one summands of the first formula to a distinct summand of the second. Catalog maintainers can cross-reference the two representatives. This identifies the two printed points and leaves the 137-coefficient search open. [Perminov, Appendix A](https://arxiv.org/html/2611.31155v1) · [Sharma, The scheme](https://knottheory.ai/blogs/matrix-multiplication-3x3-support-138)

Use the trace convention in which the coefficient of output C[i,j] is recorded at W[j,i]. For each factor f, form an invertible 3 × 3 matrix M_f by putting d_f[i] in row i, column p_f[i], with zeros elsewhere. The following column indices are one-based.

| f | p_f | d_f |
|---|---|---|
| U | (1,2,3) | (1/8,−1,−1) |
| V | (3,2,1) | (1/4,1,1) |
| W | (2,1,3) | (2,1,1) |

Apply M_U U M_V⁻¹, M_V V M_W⁻¹, M_W W M_U⁻¹ to each Perminov summand. These are compatible basis changes since the adjacent matrices cancel in the trace. In Appendix A order the resulting rank-one tensors equal Sharma products numbered

    22 17 20 18 23 5 9 7 21 10 12 19 16 14 1 2 6 8 11 4 3 13 15

The replay checks all 729 entries of each multiplication tensor and all 729 entries of each matched summand over the rationals. Comparing outer products absorbs the allowed rescalings of the three factors within a term. To independently check transcription, read U and V by row and Wᵀ by column in Appendix A, and transpose the output coefficients from Sharma’s arrows. Independent replay from the originals is pending.

```python
from fractions import Fraction
from itertools import product

# One product per line, U then V then W in trace coordinates.
def read(rows):
    return [[list(map(Fraction, part.split())) for part in line.split('|')]
            for line in rows.strip().splitlines()]

perminov = read("""
0 0 0 0 0 0 1 0 0 | 1 0 0 0 0 0 0 0 0 | 0 0 1 0 0 0 -1 0 0
0 0 0 0 0 0 0 0 1 | 0 0 0 0 0 0 1 0 0 | 0 1 1 0 0 0 0 0 0
0 0 0 0 0 0 0 1 0 | 0 0 0 1 0 0 0 0 0 | 0 0 1 0 0 1 0 0 0
0 0 0 0 0 0 0 0 1 | 0 0 0 0 0 2 0 0 1 | 0 0 0 0 0 0 0 1 1
0 0 0 0 0 0 1 0 0 | 0 0 1 0 0 2 0 0 0 | 0 0 0 0 0 0 1 0 1
0 0 1 0 0 0 0 0 0 | 2 0 0 2 0 0 -1 0 0 | -1 1 0 0 0 0 0 0 0
1 0 2 0 0 0 0 0 0 | 1 0 0 0 0 0 0 0 0 | 1 0 0 0 0 0 1 0 0
0 1 2 0 0 0 0 0 0 | 0 0 0 1 0 0 0 0 0 | 1 0 0 1 0 0 0 0 0
0 0 0 0 0 0 2 -1 2 | 0 0 0 0 0 1 0 0 0 | 0 0 0 0 0 1 0 0 -1
1 0 0 1 0 0 -1 0 0 | 1 -1 -1 0 0 0 0 0 0 | 0 0 0 0 0 0 -1 0 0
0 0 1 0 0 1 0 0 -1 | 0 0 0 0 0 0 1 -1 -1 | 0 1 0 0 0 0 0 0 0
0 1 0 0 1 0 0 -1 0 | 0 0 0 1 -1 -1 0 0 0 | 0 0 0 0 0 1 0 0 0
0 0 0 1 0 0 0 0 0 | 0 0 1 0 0 1 0 0 -1/2 | 0 0 0 0 0 0 -1 1 0
0 0 0 0 1 0 0 0 0 | 0 1 0 0 1 0 0 -1/2 0 | 0 0 0 -1 1 0 0 0 0
0 0 1 0 -1/2 0 0 0 0 | 0 1 0 2 0 0 0 -1 0 | 0 -1 0 -1 0 0 0 0 0
0 0 1 -1/2 0 0 0 0 0 | 2 -1 0 0 0 0 0 0 -1 | 0 -1 0 0 0 0 -1 0 0
0 1 0 0 1 0 0 0 0 | 0 1/2 0 -1 1 0 0 0 0 | 0 0 0 1 0 1 0 0 0
1 -1/2 1 0 0 0 0 0 0 | 0 1 0 0 0 0 0 0 0 | 0 0 0 1 0 0 -1 0 0
0 0 0 1 -1/2 1 0 0 0 | 0 0 0 0 0 0 0 1 0 | 0 0 0 0 1 0 0 -1 0
0 0 0 1 -1 0 0 0 2 | 0 0 0 0 0 -1 0 1/2 0 | 0 0 0 0 0 1 0 1 0
0 1 0 1 0 0 -2 0 0 | 0 1/2 0 0 0 -1 0 0 0 | 0 0 0 0 0 -1 -1 0 0
0 0 0 1/2 0 1 0 0 -1 | 0 0 0 0 0 0 0 1 1 | 0 1 0 0 0 0 0 1 0
0 0 0 1 -1 0 0 0 0 | 0 1/2 0 0 0 0 0 -1/2 0 | 0 1 0 0 2 1 0 0 0
""")

sharma = read("""
1 0 0 0 1 0 0 0 0 | 1 0 0 0 -16 0 -4 0 0 | 1 0 0 0 -1/16 0 0 0 0
1 0 0 0 0 1 0 0 0 | 0 0 1 0 0 0 2 -8 0 | 0 0 0 0 -1/8 0 1 0 0
0 1 0 0 0 -8 0 0 16 | 0 0 0 0 0 1 -1/4 0 0 | 0 0 -1/4 0 0 0 1 0 0
0 0 0 0 1 -1 -8 0 0 | 1 0 0 0 0 -16 0 0 0 | 0 0 -1/8 0 0 0 0 -1/16 0
1 0 0 0 0 0 0 0 0 | 0 1 0 0 -8 0 0 -8 0 | 0 0 0 1 1/8 0 0 0 0
0 1 0 0 -8 0 0 0 0 | 0 0 0 1 -2 0 1/2 0 0 | 1 0 -1/8 0 0 0 0 0 0
1 1/8 0 0 0 0 0 0 0 | 0 0 0 0 1 0 0 0 0 | 16 0 0 8 0 0 0 0 0
1 -1/8 1/4 0 0 0 0 0 0 | 0 0 0 0 0 0 1 0 0 | 4 0 0 0 0 0 -2 0 0
1 0 1/8 0 0 0 0 0 0 | 0 0 0 0 0 0 0 1 0 | 0 0 0 8 0 0 8 0 0
0 0 1 0 0 -8 0 0 8 | 0 0 0 0 0 0 1 -2 2 | 0 0 0 0 0 0 1/2 0 0
0 0 0 1 -1/8 1/4 0 0 0 | 1 0 0 0 0 0 0 0 0 | 0 1 0 0 0 0 0 -1/2 0
1 0 0 -8 0 0 8 0 0 | 1 -2 2 0 0 0 0 0 0 | 0 0 0 0 1/16 0 0 0 0
0 0 0 1 0 1/8 -1 0 0 | 1 0 2 0 0 0 0 0 0 | 0 0 0 0 1/2 0 0 1/2 0
0 0 0 0 1 0 0 0 0 | 1 0 0 -8 0 0 -8 0 0 | -1 -1/8 0 0 0 0 0 0 0
0 0 0 0 1 -1 0 0 0 | 1 0 0 0 0 0 -4 0 0 | 0 1/4 1/8 0 1/16 0 0 0 0
0 0 0 0 0 1 0 0 0 | 0 0 1 0 0 -8 0 0 -8 | 0 0 0 0 0 0 -1 -1/8 0
0 0 0 0 0 0 1 0 0 | 0 1 0 0 0 0 0 0 0 | 0 0 0 0 1 1 0 0 0
0 0 0 0 0 0 1 0 0 | 0 0 1 0 0 8 0 0 0 | 0 0 0 0 0 0 0 1 1
0 1 0 0 -8 0 0 8 0 | 0 0 0 1 -2 2 0 0 0 | 0 0 1/8 0 0 0 0 0 0
0 0 0 0 0 0 0 1 0 | 0 0 0 0 1 0 0 0 0 | 0 0 2 0 0 1 0 0 0
0 0 0 0 0 0 1 -1/8 1/4 | 0 0 0 0 0 1 0 0 0 | 0 0 16 0 0 0 0 0 -8
0 0 0 0 0 0 0 0 1 | 0 0 0 0 0 0 0 1 0 | 0 0 0 0 0 1 8 0 0
0 0 0 0 0 0 0 0 1 | 0 0 0 0 0 1 0 0 1/2 | 0 0 0 0 0 0 -16 0 2
""")

slots = list(product(range(9), repeat=3))
for scheme in (perminov, sharma):
    assert len(scheme) == 23
    assert sum(bool(c) for t in scheme for r in t for c in r) == 138
    for a, b, c in slots:
        expected = a % 3 == b // 3 and b % 3 == c // 3 and c % 3 == a // 3
        assert sum(u[a]*v[b]*w[c] for u,v,w in scheme) == expected

p = ((0,1,2), (2,1,0), (1,0,2))
d = ((Fraction(1,8),-1,-1), (Fraction(1,4),1,1), (2,1,1))
match = [22,17,20,18,23,5,9,7,21,10,12,19,16,14,1,2,6,8,11,4,3,13,15]
assert sorted(match) == list(range(1,24))
for term, target in zip(perminov, match):
    transformed = []
    for f, matrix in enumerate(term):
        g = (f+1) % 3
        transformed.append([matrix[3*p[f][i]+p[g][j]] * d[f][i] / d[g][j]
                            for i,j in product(range(3), repeat=2)])
    u,v,w = transformed
    x,y,z = sharma[target-1]
    assert all(u[a]*v[b]*w[c] == x[a]*y[b]*z[c] for a,b,c in slots)
print("Both multiplication tensors verified. All 23 products match exactly.")
```