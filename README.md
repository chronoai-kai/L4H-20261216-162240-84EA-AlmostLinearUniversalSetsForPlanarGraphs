# Almost linear universal sets for planar graphs

## Original statement

There is a real $C>0$ such that every integer $n\ge1$ has a universal set of size at most $n\exp(C\sqrt{\log n})$.

## Source or original work

Taylor Gordon proves this bound by representing ordered forests with layered intervals and applying the superpattern reduction.

## Definitions and assumptions

A universal set for order $n$ is a finite set in the real plane on which every simple planar graph on $n$ vertices admits an injective straight-line drawing. Edges meet only at common endpoints. No other vertex lies on an edge. The subset and labeling may depend on the graph.

[Portal preparation and Lean input](lean/preparation/portal-publication/README.md)

## Original paper

Smallest Universal Set of Points for Planar Graphs

https://raw.githubusercontent.com/edemaine/topp/f351b28cdf824f3863ab526ae230303789cee27f/Problems/P.000045

File SHA-256: edc30dc36e83a6cfaa69260e249ca7a4b78769e4ff2eec25470df2d986c676bb

Problem 45, Partial results, layered interval bound

Building on that reduction via layered interval representations of
ordered rooted forests, Gordon \cite[Theorem~1]{g-alups-26} constructed
universal point sets of size $n \cdot 2^{O(\sqrt{\log n})} = n^{1+o(1)}$.
