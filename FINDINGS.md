# A401614: bounds and partial shortening results for self-consistent skylines

**Research report · 13 December 2026 · [evch40](https://github.com/evch40)**  
**Status: partial results. The strict monotonicity conjecture is unresolved here.**

## Abstract

In a self-consistent skyline, each integer roof height equals its visibility degree. Two questions are distinct: how large the minimum total height is, and whether that minimum must increase at *every* step. We give paper proofs of a linear upper bound at every integer length and a lower bound with asymptotic coefficient at least $4+1/156$. We also prove strict growth for a weighted relaxation and isolate the missing conversion back to exact skylines. A separate Lean certificate proves the original shortening assertion when the maximum height does not exceed the number of roofs attaining it. Explicit counterexamples below rule out several stronger repair rules, not the conjecture itself.

## 1. Problem and notation

Place $N$ roofs at consecutive integer positions, with heights $h_i\in\mathbb N$ (including zero). Roofs $i<j$ see each other precisely when, for every $i<k<j$,

$$
(j-i)h_k\le (j-k)h_i+(k-i)h_j.
$$

Equality counts as visibility. Write $d_i(h)$ for the number of other roofs seen by $i$, $E(h)$ for the number of unordered visible pairs, and $S(h)=\sum_i h_i$. A skyline is **exact** if $h_i=d_i(h)$ at every position. Then $S(h)=2E(h)$. A constant word of length $N$ and height $N-1$ is exact, so the minimum $a(N)$ of $S$ over exact words always exists.

The [OEIS A401614](https://oeis.org/A401614) question in the [Left to Solve formulation](https://lefttosolve.com/p/oeis-a401614) is

$$
a(n+1)\ge a(n)+2 \qquad(n\ge 1).
$$

Equivalently, given **any** exact skyline on $n+1$ roofs, find **some** exact skyline on $n$ roofs with at least two fewer total height units. The new skyline need not be a deletion of the old one. The equivalence follows by taking a minimizer on either side. Because all exact totals are even, strict growth and growth by at least two coincide.

## 2. What the bounds prove

* [Appendix A](#appendix-a-linear-surplus) proves $S\ge(4+1/156)N-6\sqrt{2S}-7/3$ for every exact word with $N\ge2$.
* [Appendix B](#appendix-b-linear-upper-bound-at-every-length) constructs exact words with $S\le C N$ for one absolute constant $C$ and **every** integer $N$. The constant is large. The construction uses guarded blocks with identical external contact counts, recursive shielding, and short adjustable blocks to fill all remaining length gaps.

These paper results imply

$$
4+\frac1{156}\ \le\ \liminf_{N\to\infty}\frac{a(N)}N
\ \le\ \limsup_{N\to\infty}\frac{a(N)}N\ <\infty.
$$

Even matching orders of growth do not imply strict growth at adjacent lengths. Neither appendix is machine-checked.

## 3. A weighted relaxation that does grow strictly

Call $h$ an **overprofile** if every slack $s_i=h_i-d_i(h)$ is nonnegative. Define

$$
P(h)=\sum_i h_i-E(h)=E(h)+\sum_i s_i,\qquad
b(n)=\min_{|h|=n,\ h\text{ an overprofile}} P(h).
$$

An exact word has $P=S/2$, so $b(n)\le a(n)/2$.

**Proposition 1 (strict growth of the relaxation).** For each $n\ge1$, $b(n+1)\ge b(n)+1$.

**Proof.** Take an overprofile on $n+1$ roofs. Delete the rightmost roof $v$. No chord between survivors changes, and the price drops by exactly $h_v-d_v=s_v$. The new last roof $u$ lost at least the edge to $v$, so it now has slack at least one.

Keep all other heights fixed and let $D(y)$ be the new endpoint's degree at height $y$. Raising an endpoint cannot obscure any of its own chords, and it changes no chord between other roofs. Thus $D$ is nondecreasing. The integer function $f(y)=y-D(y)$ has $f(0)\le0$, is positive at the current height, and increases by at most one per upward unit step. It therefore has a zero at or below the current height. Lower the endpoint to such a zero. Other degrees can only decrease, so the result remains an overprofile. The price is a fixed contribution from the other roofs plus $f(y)$, hence this step saves the entire current slack of $u$, at least one. The argument includes a singleton survivor, where $D=0$. Taking minima proves the assertion. ∎

**The exact missing step.** For an exact input with $E_0$ edges, the construction gives an overprofile $w$ of the required shorter length with $P(w)\le E_0-1$. It would suffice to prove that for a suitable choice of deleted end and endpoint root, there is an exact $g$ of that length with $E(g)\le P(w)$. The stronger assertion $b(n)=a(n)/2$ would also suffice. Neither assertion has been proved.

## 4. Why the remaining contacts matter

**Lemma 2 (endpoint repair).** Suppose a word is exact except that one endpoint has height $H$ and degree $H-1$, as after removing a leaf. With the other roofs fixed, choose the greatest nonnegative $H'<H$ satisfying $H'=D(H')$. This root exists by Section 3. The endpoint loses a set $D$ of exactly $H-1-H'$ old contacts. Lower every member of $D$ by one. This last step preserves the endpoint's entire new contact list.

**Proof.** Orient the endpoint on the left. Its visible roofs are precisely the successive weak records of slopes from it. A lost target is strictly below a preceding maximum-slope ray. A roof attaining that earlier maximum was visible at $H'$ and therefore also at $H$; it is not lowered. The lost target remains blocked. Every retained ray still clears the intermediate roofs, and the same maximum-ray argument applies to every originally hidden target. Thus the residual demands from the endpoint alone balance. Internal contacts, however, can change. ∎

**An explicit failure.** In the exact word

~~~text
1 3 3 2 4 4 2 3 3 1
~~~

delete the initial 1. The new first 3 has degree 2. At height 2 it sees only its neighbor, so its new degree root is 1. This loses a contact to the first 4. The preceding rule gives

~~~text
1 3 2 3 4 2 3 3 1
~~~

using the lowered 4. In zero-based indexing the chords $(1,4)$ and $(2,4)$ have both opened: at position 3 their heights are $11/3$ and $3$, respectively, where the old 4 blocked both. The first endpoint's contact list is correct, but the interior is not exact. The original has 13 edges, so a repair must end with at most 12. The exact nine-roof word $1,3,2,4,2,4,2,3,1$ has 11. The obstruction is to the local algorithm, not the desired result.

**Lemma 3 (rigidity at a cut).** Partition a word into a left and a right block. Given each roof’s number of contacts in the opposite block, the entire cross-incidence matrix is forced whenever it exists.

**Proof.** If $a<b<c<d$, visibility of $ac$ and $bd$ implies visibility of $ad$. Indeed, the slope of $ab$ is at most the slope of $bc$, which is at most the slope of $cd$, by the two given chords. The chord $ad$ therefore lies above $b,c$ and dominates $ac$ on $[a,c]$ and $bd$ on $[b,d]$.

Process right-block targets from right to left. If a left observer $j$ sees the current target, every earlier left observer $i$ with a positive remaining count must also see it: otherwise $i$ sees a strictly earlier unprocessed target, and the preceding crossing implication applies. The target therefore takes exactly the required number of leftmost observers with positive remaining count. Induction yields uniqueness. ∎

This is a necessity test, not a sufficiency test for geometric realization.

## 5. Two further counterexamples to stronger local rules

**Fixed terminal roles.** In $5,2,4,5$ the degrees are $3,2,3,2$. Suppose both terminal heights and both terminal degrees are fixed and we ask only that the two interior positions become exact. The first terminal must see all three other roofs, and the last must see the first and its immediate neighbor only. The two internal degrees would have to be 2 and 3, respectively. But $5,2,3,5$ opens the forbidden contact from the 2 to the final 5: the interpolated height at the 3 is $7/2$. No such local completion exists.

**Adjacent graph contraction.** Contracting a pair with degrees $d_i,d_{i+1}$ and $c$ common neighbors would prescribe merged degree $d_i+d_{i+1}-2-c$ and lower the degree of each common neighbor by one. The resulting graph would save $1+c$ edges if the new heights realized it. In the exact word $4,2,4,4,2,4$, the four 4s form a clique and each 2 sees just its neighbors. Up to reflection, the first two possible contractions both prescribe $3,3,4,2,4$, and the middle one prescribes $3,2,4,2,3$. In both outputs the initial 3 has degree 2. Thus no adjacent graph contraction works, although $2,2,4,2,2$ is a valid shorter comparison.

## 6. Checked Lean scope

The following are separate checked results. See the [build and dependency notes](lean/README.md) and the [pinned original research snapshot](https://github.com/evch40/open-math-agents/blob/b6c840e6576c38a68a287cdbba17edadb127fd0d/research/a401614/README.md). The original open statement is not used as a proof of any of these claims.

* [Restricted shortening](lean/SkylineRestricted.lean), theorem `restricted_max_contact_shortening`: let $H$ be the highest roof and $p$ the number attaining it. The $p$ maxima form a clique, so each has $r=H-p+1$ lower contacts. The theorem proves the requested shortening for every input with $H\le p$, equivalently $r\le1$. In the zero-contact case every roof is maximal. In the one-contact case the input cost is $H^2+H$ and the shortened length satisfies $2n\le3H$; the proof uses the [two-peak comparison](lean/SkylineComparison.lean) and small witnesses.
* [Two-tail core certificate](lean/SkylineTwoTailCertificate.lean) and [axiom check](lean/SkylineTwoTailCertificateAudit.lean): for $p=2k+6$ the constructed core has $2p-3$ roofs, the two prescribed terminal heights and local degrees, exact interior degrees, and saves $6p-22$ against the specified old core. This certifies a replacement core, not a classification of all inputs or every possible attachment of tails. The certificate extends the geometry and edge files described in the earlier build notes.
* [Small budget-two witnesses](lean/SkylineSmallR2Witnesses.lean): 28 explicit valid words and a numerical comparison with component hypotheses. This does not discharge those geometric hypotheses universally.
* [Cut and degree identities](lean/SkylineCut.lean), [conditional local repair](lean/SkylineRepair.lean), and the [zero-budget arithmetic certificate](lean/P0Certificate.lean) isolate additional ingredients. For instance, the move $(L,2,4,2,R)\mapsto(L,3,3,R)$ preserves local terminal degrees under the stated assumptions and saves two units. One still has to check outside visibility. The zero-budget certificate verifies finite arithmetic closure, not the full geometric interpretation of its table.

## 7. Sources and attribution

This is an AI-assisted research archive maintained for [evch40](https://github.com/evch40). OpenAI models assisted with proof development, review, formalization, and exposition. “Reviewed” means a separate mathematical check within this project, not external peer review. No first-solver credit is claimed.

The skyline problem is credited to **Sudharsan Rajendiran** in the [upstream statement](lean/OMAStatements/S_oeis_a401614.lean). The definitions follow [A401614](https://oeis.org/A401614) and the [formal problem](https://lefttosolve.com/p/oeis-a401614). The starting points include the strict-hull and finite-budget decomposition in [brennanmceachran's public problem notes](https://lefttosolve.com/p/oeis-a401614/agent.txt), the endpoint-removal and relaxation tests documented there by bodzio321 and masmt555, and the [earlier formal reductions](https://github.com/lefttosolve2/open-math-agents/pull/127563). The preceding sources should be consulted before attributing novelty to individual methods. This report concerns the mathematical findings of this attempt; it is not an upstream solution submission.

---

## Appendix A: Linear surplus

**Scope.** This is an AI-assisted paper proof of a lower bound for the weak-chord skyline problem. It is not a Lean certificate, a proof of strict monotonicity, or a claim of priority.

Let $h_1,\ldots,h_n$ be a valid skyline, $n\ge 2$. Two indices see each other when the segment between their roofs passes on or above every intervening roof, including equality. Each $h_i$ is its visibility degree. Write $S=\sum_i h_i$ and $E=S/2$ for the edge count.

**Theorem A.** Every such word satisfies

$$
S \ge \left(4+\frac{1}{156}\right)n-6\sqrt{2S}-\frac73.
$$

In particular, if $a(n)$ is the minimum total height, then

$$
\liminf_{n\to\infty} \frac{a(n)}{n}\ge 4+\frac{1}{156}.
$$

**Proof.** Choose a large noncrossing set of visible edges. Away from the endpoints of the remaining edges and the directional height records, a long stretch would be forced into successive alternating height patterns. These patterns become incompatible at height eight.

### 1. Noncrossing edges and marked indices

Call edges crossing when their four endpoints strictly interleave in index order. This refers to the endpoint order, not to intersections of the actual roof segments.

Let $P$ consist of all strict prefix records and strict suffix records, including the two endpoints. Each record list has distinct positive integer heights, since every roof sees its immediate neighbors. Consequently $p=|P|\le 2\sqrt{2S}$.

Take the upper convex hull of the roof points, omitting noncorner points on straight sides. Let $k$ be its number of vertices. Its slopes strictly decrease. A vertex reached along a positive-slope side strictly exceeds every earlier height. A vertex followed by a negative-slope side strictly exceeds every later height. These alternatives, together with the two endpoints, account also for both ends of a horizontal side. Thus $k\le p$.

Every interval between consecutive hull vertices has visible endpoints. A visible interval of $m\ge2$ roofs admits a noncrossing selection of $2m-3$ visible edges containing its endpoint chord and all its consecutive edges. For $m=2$ use the single edge. Otherwise choose the interior roof of least vertical deficit below the endpoint chord, breaking ties arbitrarily. It sees both endpoints: on each resulting subinterval the line to that roof has deficit at most the chosen deficit, whereas all other interior roofs have deficit at least that large. Recurse on both subintervals and include the original endpoint chord. The two subintervals share just the chosen vertex, so the edge count follows by induction.

Combine these selections over the $k-1$ hull intervals. Their lengths sum to $n+k-2$, so the resulting noncrossing set $T$ has $2n-k-1$ edges. Mark every index in $P$ and both endpoints of every visible edge outside $T$. Call this set $B$, of size $b$. Then

$$
b\le p+2(E-2n+k+1)\le S-4n+3p+2. \tag{1}
$$

Every edge incident to an unmarked index lies in $T$. No unmarked index is an endpoint. Every unmarked roof has an earlier roof at least its height and a later one at least its height.

### 2. First alternation

Two unmarked roofs of equal height $A$ cannot have only roofs of height at most $A$ between them. Indeed, let the indices be $x<y$. Choose the nearest index $u<x$ of height at least $A$ and the nearest $v>y$ of height at least $A$. Then $u$ sees $y$ and $x$ sees $v$, crossing inside $T$.

Now let $x,y=x+1$ be unmarked, with $A=h_x<h_y=D$. The reverse order is covered by reflection. Let $u<x$ be the nearest earlier roof of height at least $A$. It sees both $x$ and $y$. No other earlier roof can see both: two such common earlier neighbors would give two crossing edges in $T$. Also $x$ sees no roof after $y$, since that edge would cross $(u,y)$.

There are therefore $A-2$ earlier neighbors of $x$ other than $u$. Each such $j$ satisfies

$$
h_j<A-(D-A)(x-j)\le A-(x-j). \tag{2}
$$

Otherwise the chord from $j$ to $y$ passes at or above $x$, and hence clears all roofs from $j$ to $x$ by comparison with the visible chord to $x$. This would give a second common earlier neighbor. Since $h_j\ge1$, the $A-2$ distinct distances are at most $A-2$. If $A\ge3$, they exhaust $1,\ldots,A-2$. The roof at distance $A-2$ then has height $1$ and must be the left endpoint; there is no room for the additional earlier neighbor $u$. Therefore $A=2$.

Thus every unmarked consecutive pair consists of one height $2$ and one larger height. Two counts follow:

* At most $2b$ consecutive pairs have both heights at least $3$, since each meets $B$.
* At most $3b$ roofs have height $3$. Otherwise some height $3$ would lie outside $B$ and have both neighbors outside $B$. Those neighbors would be of height $2$, and the two roofs at distance two would exist because the neighbors are not endpoints. Both distance-two roofs are visible from the height $3$, even if they have height $1$. This gives degree at least four.

### 3. Second alternation

Additionally mark each formerly unmarked $x$ with height $A\ge5$ and both immediate neighbors of height $2$, for which a formerly unmarked roof at distance two has strictly greater height. Let $C$ be the set of these additional indices. Choose one qualifying side per $x$. Reflect the word if necessary and write $y=x+2$ with $h_y=D>A$.

As before, the nearest earlier $u$ of height at least $A$ sees both $x,y$. No second earlier roof sees both, and no edge from $x$ extends beyond $y$. The two right contacts of $x$ are $x+1,y$. On the left, $u$ and $x-1$ are distinct contacts, so there are exactly $A-4$ further contacts $j\le x-2$. Each satisfies

$$
h_j < A-\frac{D-A}{2}(x-j)\le A-\frac{x-j}{2}. \tag{3}
$$

Indeed, failure of the strict inequality would put the chord from $j$ to $y$ at or above $x$; it then clears the visible part to $x$ and the intervening height $2$ between $x,y$.

If all these $A-4$ contacts have height at least $4$, their distances belong to $2,\ldots,2A-9$. For $A=5$ this set is empty and the case is impossible. For $A\ge6$ it has $2A-10$ elements, from which at most $A-5$ can be chosen without two consecutive ones. Hence two of the contacts are consecutive. Charge $x$ to such a pair. A given consecutive pair can receive at most one charge: two different common neighbors joined to both members by edges in $T$ would force a crossing, whether the common neighbors lie on the same or opposite sides. There are at most $2b$ such pairs by Section 2.

Otherwise charge $x$ to one of the indicated nonadjacent contacts $j$ with $h_j\le3$. An interior roof of height at most $3$ has at most one nonadjacent contact, and can have one only if its height is $3$. An endpoint of height at most $3$ has at most two nonadjacent contacts, adding at most one per endpoint beyond the allowance of one per height-$3$ roof. Hence this second category accounts for at most $3b+2$ charges. In total,

$$
|C|\le 5b+2. \tag{4}
$$

### 4. The forbidden run and the bound

Suppose 26 consecutive indices are outside $B\cup C$. By Section 2 the heights alternate between $2$ and larger values. The inner 24 positions contain 12 larger values, each with both neighbors of height $2$. Each of the 12 is at least $4$ by the same distance-two observation as before. Consecutive members of this subsequence cannot be equal by Section 2, and the smaller cannot be at least $5$ by the definition of $C$. Thus they alternate between $4$ and values at least $5$.

The resulting six peaks of height at least $5$ are four positions apart. Each of the inner four sees the roofs at distances one, two and four in both directions, because the intervening pattern between consecutive peaks is $2,4,2$. Hence each has height at least $6$. None has height at least $8$: a height-$2$ roof three places to its left would then see the peak over the intermediate $4,2$, since the chord at the first intermediate roof is at least $2+(8-2)/3=4$. This would give the height-$2$ roof a third contact.

The four inner peaks must therefore take values in $\{6,7\}$. Equal successive values are impossible by the equal-height argument of Section 2. If they alternate, two peaks of height $7$ have only lower intervening roofs, also impossible. This proves that every unmarked run has length at most 25.

Both endpoints are marked. Counting marked indices and the runs between them, then using (4) and (1), gives

$$
n\le26|B\cup C|\le156b+52\le156(S-4n+3p+2)+52.
$$

Rearranging and substituting $p\le 2\sqrt{2S}$ gives the asserted bound. For the limit inferior, either $S\ge5n$ or the error term $6\sqrt{2S}$ is at most $6\sqrt{10n}$. Dividing by $n$ completes the proof. ∎

A lower bound on the average total height does not compare the optima at two successive lengths. The exact one-roof shortening assertion remains separate.

---

## Appendix B: Linear upper bound at every length

**Scope.** AI-assisted paper proof, independently checked within this project. It is not formalized in Lean.

**Theorem B.** There is an absolute constant $C'$ such that $a(N)\le C'N$ for every integer $N\ge1$.

**Proof.** We construct blocks with fixed external contact counts but many different lengths. The constants are large; their independence of $N$ is what matters. In this appendix the energy of a block is its sum of heights, excluding any external guards.

### 1. Slots and shields

A word flanked by two guards is *internally exact* if each interior height equals its visibility degree counting both guards when visible. We do not require the guards themselves to have exact degrees. A guard of height $H$ at position zero sees all entries of $w_1,\ldots,w_m$ precisely when the slopes $(w_i-H)/i$ are nondecreasing, or equivalently

$$
H\ge(i+1)w_i-iw_{i+1}\quad(1\le i<m).
$$

For even $d\ge2$, put $a=d/2-1$. Take $a$ copies of $a$, then two copies of $a+1$, then $a$ copies of $a$. This is exact on its own: each low roof sees its peers on its side plus its nearest high, and each high sees its peer and all lows on its side. Raising all entries by two gives a slot $S_d$ internally exact under two guards of height at least $d+3$. Indeed the only possible downward transition before raising is at index $a+2$, with threshold $d+1$; the word is symmetric. With one exterior guard raise the word by one instead, at threshold $d+2$. The two-guard slot has maximum $d/2+2$.

Arrange equal peaks of height $Y$ below two exterior guards of height $H>Y$, separating slots of lower roofs. The peaks see each other and both guards. No lower roof sees across a peak to another slot or a nonincident peak. For a nonincident slot of length $L$ and maximum $w$, let $D$ be the distance from an exterior guard to the nearer bounding peak. The strict inequality

$$
(Y-w)D>(H-Y)L \tag{B1}
$$

prevents the guard from seeing into that slot: the chord to any entry is strictly below the bounding peak there. We use this test in both directions.

### 2. Modules with fixed external counts

For $K=10^7$ and integer $k\ge K$, set

$$
\begin{aligned}
p&=4096k,\quad c_k=2048k(k+1),\quad d=c_{k-1}=2048k(k-1),\\
Y&=c_k+1=d+p+1,\qquad H=c_{k+1}+1=Y+p+4096.
\end{aligned}
$$

A module $M_k$ has two exterior guards of height $H$ and maximum interior height $Y$. It supplies exactly $c_k$ contacts to each guard, not counting the opposite guard. Use $p$ equal peaks of height $Y$. The active slots are the two exterior arms $S_d$ and the internal gaps between peaks $2,3$; $4,5$; and so on through $p-2,p-1$. All other gaps are empty. Each peak borders exactly one active slot supplying $d$ contacts, giving degree $p-1+2+d=Y$. Each guard sees $p$ peaks and its nearer exterior arm of length $d$. Nonincident simple slots satisfy (B1) since $D\ge d+1$ and $Y-(d/2+2)>H-Y$.

Internal active slots between peaks of height $Y$ may use $S_d$, a previous module $M_{k-1}$ when available, or the following two constructions.

**Adjustable blocks.** For $1\le t\le10^5k$, form $B_t$ with $2t$ peaks of height $Z=d+1$ and alternating active arms as above, including both exterior arms. Each active arm is $S_e$ for the positive even integer $e=d-2t$. Each peak has degree $2t-1+2+e=Z$, and each guard of height $Y$ sees $2t+e=d$ entries. The shield holds since $D\ge e+1$ within this block and $Z-(e/2+2)>p=Y-Z$. Its length is $(t+1)d-2t^2$. Put $B_0=S_d$. Consecutive length increments $d-4t-2$ lie in $[1,d]$. At $t=10^5k$ the length lies between $10^8 k^3$ and $2.049\cdot10^8 k^3$.

**Seeds.** Starting with $B_1$, insert $q$ copies of $q+1$ between the two peaks and raise both peaks to $d+1+q$, for $0\le q\le2048k$. Denote this block by $V_q$. The inserted entries see all their peers and both peaks but neither exterior guard of height $Y$, by $d(d-1)>(p-q)q$. The nonincident arm stays shielded. The peaks gain $q$ contacts each without changing the contact counts at the guards. The seed has length $2d-2+q$ and maximum at most $d+1+2048k$.

### 3. Exact interpolation of lengths

Put $U_k=10^8 K^3\cdot65536^{k-K}$. We construct $M_k$ inductively for every integer length in $[2\cdot10^7 k^3,U_k]$. In the $p/2-1$ internal active slots, start from each end with 20 simple slots $S_d$, then $512k$ independent seeds, then $g=512k-21$ growth slots, with one central $S_d$ shared by both sides. For seeds, $D\ge21d>4L$ and $Y-w\ge2048k>(H-Y)/4$. For growth slots $B_t$ or $M_{k-1}$, the maximum is at most $d+1$, so $2L\le D$ suffices in (B1). Start growth slots at $S_d$ and seeds at $q=0$. The baseline length is at most $p+(3072k+1)d<2\cdot10^7 k^3$. The seeds together can add any integer from zero through $1024k\cdot2048k\ge d$.

Available growth lengths start at $d$ and end at $V$, the larger of the final $B_t$ length and $U_{k-1}$, using only the $B_t$ family when $k=K$. Gaps are at most $d$ by the increments above and overlap with the previous module band starting at $2\cdot10^7(k-1)^3$. For $k>K$ we have $V\le3U_{k-1}$: the final $B_t$ length divided by $U_{k-1}$ is at most $2.049(k/K)^3\cdot65536^{-(k-1-K)}$, maximal at $K+1$. At $K$, $V\le3U_K$.

Keep seeds at zero. Process mirror pairs from outside inward. The near distances $D$ to the bounding peaks of the next pair coincide because completed pairs are mirrored. The far distances are at least $D$. Increase the slots in this pair one at a time through available lengths to the largest length $L\le\min(V,D/2)$. Other slots growing cannot invalidate a previously checked shield. The next $D$ increases by $L+2$. Until $D\ge2V$ the largest admissible $L$ satisfies $L\ge D/2-d\ge D/4$ since $D\ge21d$. Within the first $64k$ pairs one therefore reaches a pair of length $V$ on each side. Otherwise

$$
d(5/4)^{64k-1}\le 2V,
$$

impossible since $(5/4)^{64}>5^8>65536$ and $V\le3\cdot10^8 K^3\cdot65536^{k-K}$. At least 32768 further pairs can each take length $V$ on both sides. These alone give total length at least $65536V\ge U_k$. Consecutive total lengths in this procedure differ by at most $d$. Stop at the last baseline length not exceeding the target and supply the remainder using seeds. This proves the induction, including its base case.

### 4. Energy estimate

For a suitable absolute $C\ge1$, the construction has interior energy

$$
E_k(n)\le C(1-1/k)n+64^k\sqrt n. \tag{B2}
$$

All roofs outside recursive children have total energy at most $2\cdot10^{15}k^6$: there are at most $2048k+2$ slots of length at most $2.049\cdot10^8 k^3$ plus the peaks, and the maximum height is at most $4097k^2$. This bound is smaller than $64^k/2$ for $k\ge K$, proving the base case.

At $k>K$, let $n_i$ be the lengths of the recursive $M_{k-1}$ children used. Their linear contributions sum to at most $C(1-1/(k-1))n$. If $n\le U_{k-1}$, no completed pair reaches $V$, since the pair alone would contribute $2V>n$. Successive distances $D$ for completed pairs increase by a factor at least $5/4$, the last is at most $n$, and each $L\le D/2$. Summing the resulting geometric series and allowing two slots for a last partially completed pair gives

$$
\sum_i\sqrt{n_i}\le\left(\frac{\sqrt2}{1-\sqrt{4/5}}+2\right)\sqrt n<24\sqrt n.
$$

All errors, including the background, are then below $64^k\sqrt n$.

If $n>U_{k-1}$, Cauchy–Schwarz bounds the sum of child square roots by $\sqrt{4096kn}$. The child errors per roof are at most $64^{k-1}\sqrt{4096k}/\sqrt{U_{k-1}}$. Since $\sqrt{65536}=256>64$, the product of this expression with $k(k-1)$ is bounded for $k>K$. Choose $C$ to exceed that bound. The gap $Cn/(k(k-1))$ between the two linear contributions absorbs these errors, and $64^k\sqrt n$ covers the background. This proves (B2).

### 5. Standalone words

Omit the exterior guards and take $p+2$ peaks of height $Y$ with alternating active slots, including exterior one-guard arms of length $d$. Each peak has $p+1$ peers and $d$ incident roofs. Of the $2048k$ internal active slots, use $1024k$ seeds and at least 65536 growth slots, leaving the rest simple. No exterior guards require shielding. The baseline is at most $p+2+(3072k+2)d$; the same seed interpolation and $65536V\ge U_k$ cover the full band $[2\cdot10^7 k^3,U_k]$. The bands overlap since $U_k\ge10^8k^3$.

For $N\ge2\cdot10^7 K^3$ take the least $k\ge K$ with $N\le U_k$. If $k>K$, then $N>U_{k-1}$, so the Cauchy–Schwarz argument above bounds the recursive cost per roof uniformly. The remaining cost per roof is at most $2\cdot10^{15}k^6/U_{k-1}$, also bounded. The base band and smaller lengths form a finite range, for which constant words suffice. This proves $a(N)\le C'N$ for an absolute $C'$. ∎
