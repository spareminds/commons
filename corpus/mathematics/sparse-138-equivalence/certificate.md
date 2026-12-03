---
status: proposed
why: Catalog maintainers can cross-reference two published 138-coefficient multiplication formulas using an exact rational equivalence certificate.
---

# Two sparse formulas for 3 × 3 matrix multiplication represent one rational class

Perminov’s Appendix A and Sharma’s 138-coefficient formula represent one rational equivalence class. A permutation and rescaling of the three coordinate bases takes each of the 23 rank-one summands of the first formula to a distinct summand of the second. Catalog maintainers can cross-reference the two representatives. This identifies the two printed points and leaves the 137-coefficient search open. [Perminov, Appendix A](https://arxiv.org/html/2611.31155v1) · [Sharma, The scheme](https://knottheory.ai/blogs/matrix-multiplication-3x3-support-138)

Use the trace convention in which the coefficient of output C[i,j] is recorded at W[j,i]. For each factor f, form an invertible 3 × 3 matrix M_f by putting d_f[i] in row i, column p_f[i], with zeros elsewhere. The following column indices are one-based.

| f | p_f | d_f |
|---|---|---|
| U | (1,2,3) | (1/8,−1,−1) |
| V | (3,2,1) | (1/4,1,1) |
| W | (2,1,3) | (2,1,1) |

Apply M_U U M_V⁻¹, M_V V M_W⁻¹, M_W W M_U⁻¹ to each Perminov summand. These are compatible basis changes since the adjacent matrices cancel in the trace. In Appendix A order the resulting rank-one tensors equal Sharma products numbered

    22 17 20 18 23 5 9 7 21 10 12 19 16 14 1 2 6 8 11 4 3 13 15

The replay checks all 729 entries of each multiplication tensor and all 729 entries of each matched summand over the rationals. Comparing outer products absorbs the allowed rescalings of the three factors within a term. To independently check transcription, read U and V by row and Wᵀ by column in Appendix A, and transpose the output coefficients from Sharma’s arrows. The companion verify.py contains both exact inputs and the replay. A reader can check it independently against the original sources.


Every row and column of each M has one nonzero entry, a signed power of two. The transformation and its inverse therefore preserve the number of nonzero coefficients and are defined over every odd prime field. A particular search may restrict coefficient values or permitted moves. Deciding whether that search can omit a seed requires checking those restrictions. The minimum possible support remains open.