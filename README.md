# Minimum total height of a self-consistent skyline

**Evyavan Choudhary** · Electrical engineering student, Georgia Institute of Technology

[OEIS A401614](https://oeis.org/A401614) · [Research paper](FINDINGS.md) · [Formal statement](lean/OMAStatements/S_oeis_a401614.lean) · [Restricted Lean proof](lean/SkylineRestricted.lean) · [Reproduction notes](lean/README.md)

## Conjecture

A skyline is a sequence of nonnegative integer heights $h_1,\ldots,h_n$. Two roofs $i<j$ see each other if the line segment between them passes on or above every intermediate roof:

$$
(j-i)h_k\le (j-k)h_i+(k-i)h_j\qquad(i<k<j).
$$

A skyline is **self-consistent** if each roof sees exactly as many other roofs as its height. Let $a(n)$ be the least total height of such a skyline on $n$ roofs. Sudharsan Rajendiran’s conjecture asks whether

$$
a(n+1)\ge a(n)+2\qquad(n\ge1).
$$

Every visible pair contributes two to the total height, so this is equivalent to strict growth.

## Partial results

**Bounds.** The [paper](FINDINGS.md) proves that the minimum grows linearly. A noncrossing set of visible edges gives the lower bound, and a construction with adjustable blocks gives an upper bound at every integer length:

$$
4+\frac{1}{156}\le \liminf_{n\to\infty}\frac{a(n)}n
\le \limsup_{n\to\infty}\frac{a(n)}n<\infty.
$$

**Restricted shortening.** Let $H$ be the maximum height and $p$ the number of roofs attaining it. The [Lean proof](lean/SkylineRestricted.lean) establishes the conjectured shortening for every input with $H\le p$. In this case each highest roof sees at most one lower roof.

**Relaxation.** If heights may exceed visibility degrees, a weighted minimum increases by at least one at each step. The [proof and counterexamples](FINDINGS.md#3-a-weighted-relaxation-that-does-grow-strictly) show why converting the shorter relaxed word back to an exact skyline is the difficult step.

## What remains open

The bounds do not compare consecutive optima. The general shortening argument for $H>p$ remains unresolved here. The [Lean sources](lean/) certify partial results only; the two asymptotic bounds are paper proofs.
