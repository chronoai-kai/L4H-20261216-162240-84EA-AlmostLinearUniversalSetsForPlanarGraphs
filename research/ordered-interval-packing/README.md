# Ordered packing on integer grids

For each interval, round the first admissible center up to a multiple of its grid spacing. The rounding loss is at most the spacing minus one. Advance to one beyond the new interval's right endpoint. For the list of radii and spacings, the total advance is at most the sum of twice each radius plus its spacing.

The same integer bound gives the left envelope by traversing the layers in reverse order and negating the resulting centers. The original subtrees translate to those centers. Translation preserves a descendant grid whenever its spacing divides the root spacing.

For radii and spacings $(2,4),(1,2),(3,8)$ and anchor $-11$, the right intervals are $[-10,-6],[-5,-3],[5,11]$. At anchor $11$ the left intervals are $[-14,-10],[-7,-5],[-3,3]$. The centers are multiples of their assigned spacings and the intervals have positive gaps.

Run `lean --trust=0 -DwarningAsError=true research/ordered-interval-packing/OrderedPacking.lean` in the pinned topic environment. Lean 4.35.0 verifies the rounding bound, the ordered packing, both envelopes and the descendant-grid preservation lemma.

The argument formalizes Lemma 3 of Gordon's paper. The remaining tree and forest construction and the geometric embedding are separate steps of the source proof. [Gordon's fixed edition](https://arxiv.org/pdf/2609.10916v1)

The original Lean proof and explanation are offered under CC BY 4.0.
