# From contours to the critical activity

## 1. Sum over contours

We use [the geometric descriptions](geometry.md) and [the weight bound](weights.md) at a fixed $0<\epsilon<1$. For any site $v$, consider contours $W$ whose unbounded exterior label is $F_0$ and which meet or disconnect $v$ from infinity. We claim, uniformly in the finite cube, that
$$
 \Pr(\text{some such }W)\le \exp(-c d/\log d). \tag{12}
$$
In addition, at each sufficiently large fixed $d$ the probability of such a $W$ of diameter at least $r$ tends to zero as $r\to\infty$, uniformly in the cube.

Multiply (11) by (4) and the polynomial factor $(M+1)^7$. For $d^2\le L\le B_d$ we have $M\le b_d$, and all the counting costs in the exponent are $o(L/(d\log d))$. This gives the desired bound after summation over the polynomially many choices.

For $L>B_d$, the position term has $n_*\le L/B_d$. Using $T_d=C d^C(L+M)$ and monotonicity of $x\log(eT_d/x)$ for $0<x\le T_d$ it costs at most
$$
 C\frac{L}{B_d}\left(C'\log d+\log(1+M/L)\right).
$$
Use $\log(1+y)\le \log(1/\tau)+\tau y$ for $y\ge0$, with $\tau=4^{-d}$. Since $B_d=d^2\log^3 d$ this bound is $o(L/(d\log d))+o(\tau M)$. The logarithms of all polynomial factors are bounded by $C(\log d+\log L+d+\tau M/L)$ and are absorbed as well. The remaining count term $C L\log^2 d/d^{3/2}$ is negligible. The probability for fixed $L,M$ is thus at most
$$
 \exp(-c' L/(d\log d)-c'_\epsilon\tau M).
$$
Summing first over $M$ costs $O_\epsilon(4^d)$, absorbed by $L>B_d$. Summing over $L$ proves (12). The diameter assertion follows from the same summable bounds and $|W|\le (Cd)^7(2L+M)$.

## 2. Interpreting the contours

In the full records after the erasures, sites off $K^{+7}$ obey the background pattern specified by their record. This holds since any nonbackground odd center is within one of $K$, adjacent even sites off the changing edges have an odd neighbor of the same record, and all erased exceptions are well inside a nonbackground region.

Fill each finite component $W$ of $K^{+7}$ by adjoining the finite components of its complement. The maximal fills are disjoint and nonadjacent. Indeed, two disjoint connected components are either nested after filling or have disjoint fills. If one lies in a bounded complementary component of the other its fill lies there as well, since the complement of that hole is connected and unbounded. If each is in the other's exterior, every hole of the first also has an escape avoiding the second, by connecting through the first. Distinct disjoint fills cannot touch by an edge, since their inside boundary sites belong to the original components. Each fill is connected with connected complement, so its two-sided boundary is connected by PS, Lemma 4.3.

Every site outside all fills has the same record as at infinity. Connect two such sites by any path and replace excursions into maximal fills by walks on the two-sided boundaries. These boundaries avoid $D$ because of the enlargement by seven. Hence records do not change on the resulting walk. In particular every maximal fill has the exterior label $F_0$. This also follows by looking at its external boundary, which meets no other maximal fill. Thus a site violating $F_0$ is in a maximal fill and the corresponding contour is counted by (12).

When $1+\epsilon\le s\le2$, take $F_0=P$ and take a subsequential local limit on growing cubes. This is a Gibbs state since local resampling sufficiently far from the boundary is unconstrained except by the ordinary specification. It gives positive sign at any specified site with probability at least $1-\exp(-cd/\log d)$. Its sign reversal is a different Gibbs state. Hence
$$
 \lambda_c(d)\le1+(1+\epsilon)\tau . \tag{13}
$$

When $0\le s\le1-\epsilon$, take $F_0=C$. A site with magnitude two must be in $K^{+2}$ by the same record and exception facts, since there is just one background pattern. Thus any path of magnitude-two sites using steps of lattice length at most two is in **one** component of $K^{+7}$. All these components have exterior label $C$. By the diameter assertion of §1, uniformly in the box and starting site, the probability of such a path reaching distance $r$ tends to zero with $r$. This property passes to local limits, also after spatial averaging. Below we explain why this suffices for the uniqueness side of the critical bound.

## 3. Comparing magnitudes

Call sites of magnitude two occupied. For the central boundary, the occupied set $R$ in $\Lambda$ must avoid its internal boundary $B$. For $R\subseteq\Lambda$, let $k(R)$ be the number of connected components, including isolated sites, in the graph on $\Lambda$ with all edges incident to $R$ retained and the other edges deleted. The signs are constant on these components and otherwise unrestricted. Thus the central occupancy law has weights
$$
 1_{\{R\cap B=\varnothing\}}\lambda^{|R|}2^{k(R)}.
$$
Now impose exterior spins $+2$, equivalently the internal pattern $P$. The corresponding occupancy weights are
$$
 \lambda^{|R|}2^{k_w(R)-1},
$$
where $k_w$ identifies all boundary sites into one, whose sign is pinned positive.

The latter law stochastically dominates the central law. Here are details. Component count is supermodular in the edge set since the drop from adding an edge is one if the endpoints were separate and zero otherwise. The retained-edge map preserves unions, and the edges retained at an intersection form a subset of the intersection of the edge sets. Since component count decreases under inclusion, both $k,k_w$ are supermodular in $R$. Hence the occupancy laws have positive association by the finite FKG inequality, also with boundary occupancy fixed to zero. First condition the wired law to have no occupied boundary sites, which can only decrease it. On these sets its density relative to the central law is increasing, since the drop in component count from wiring $B$ decreases as more edges are retained. Apply positive association for the central law.

The spin laws with all-$+2$ exterior decrease stochastically on increasing boxes to a translation-invariant maximal spin law $\mu^+$. Their reversals give the minimal law $\mu^-$. To justify this order, use $-2<-1<1<2$. The legal interval of neighbors of a spin has both endpoints nondecreasing in the spin. Hence componentwise minimum and maximum preserve a legal edge between two configurations, and the site weight products are unchanged. The finite Holley comparison applies for ordered exterior conditions, giving the asserted monotonicity by conditioning on the outer sites. The limits bound every Gibbs state, and translation invariance follows by squeezing between translates of nested boxes. In particular uniqueness holds if $\mu^+=\mu^-$.

## 4. Differentiability and absence of boundary influence

Let $p(t)$ be the free pressure at $t=\log\lambda$. For either central or plus internal boundary, log partition functions per site on cubes converge to $p(t)$. To see this, start with any free coloring on a cube shrunk by two layers on every side. Extend it to the larger cube by clamping coordinates to the smaller cube and applying one step of the following target maps per unit of lattice distance from it. First keep the sign and change the magnitude to one. Then change all unit spins to $+1$ and continue constantly. The first map preserves compatibility and each spin is compatible with its image. Adjacent sites in different layers have the same clamped point. Adjacent sites in the same layer have equal or neighboring projections, and all spins are self-compatible. Thus the extension is legal and satisfies either boundary, at a surface-order cost. The reverse bound follows by inclusion. This argument also gives the free pressure limit by tiling with separated cubes and filling the gaps by $+1$ after extension. Alternatively, subadditivity of log counts on disjoint blocks for hard constraints gives the free limit directly.

At a differentiability point of $p$, the two expected occupancy fractions tend to the same value $p'(t)$, by the upper and lower secant bounds on the derivatives of the convex finite-volume pressures. Couple the two occupancy laws monotonically as in §3. Choose a uniformly random site of a growing cube as origin. The probability of a disagreement in any fixed translated test window tends to zero by the equality of limiting mean fractions and a union bound, allowing for the vanishing boundary fraction. The averaged wired law converges to the occupancy marginal of $\mu^+$, since for sites far from the boundary the spin laws converge locally uniformly by the stochastic sandwich of §3. Thus this marginal inherits the absence of infinite occupied distance-two paths from the central law.

In the finite plus law an unpinned connected component of the retained-edge graph has a fair sign. For the spin at zero to be connected to the wired boundary, there must be a distance-two occupied path from within one of zero to within one of the boundary. For each fixed $r$ the probability of reaching distance $r$ this way converges to that in $\mu^+$ by locality, and the latter tends to zero. So the expected sign at zero under $\mu^+$ is zero, and so is the mean spin, since the magnitude is bounded and fixed by $R$ before sampling signs. The same holds at every site and for $\mu^-$. The stochastic ordering then gives equality of the laws, by coupling them in order and comparing the means. This proves uniqueness at the differentiability points in $0<s<1-\epsilon$.

A finite convex function of one variable is differentiable on a dense set. Taking such points arbitrarily near the upper end of the last interval, the transition threshold gives
$$
 \lambda_c(d)\ge1+(1-\epsilon)\tau. \tag{14}
$$
Together (13)–(14), for every fixed $\epsilon\in(0,1)$ and sufficiently large $d$, prove (1).
