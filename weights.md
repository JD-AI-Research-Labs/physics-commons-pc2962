# Cost of a competing phase

Use the notation of [the setup](README.md) and [the geometric construction](geometry.md). Fix $L,M$, a partial description (3), and any event that a corresponding contour $W$ occurs with exterior label $F_0$. We can choose one witness if needed. Let $M_1$ count the odd centers of symmetric type outside $\mathcal B$ in $X$, and $M_2$ those of secondary type, so $M=M_1+M_2$. We establish a bound for one description, before summing (4). All small-order terms below are uniform for $0\le s\le2$. Constants may depend on the fixed margin $\epsilon$.

## 1. Removing the regions with background labels

Outside $U$ the records are specified. Take $S$ to consist of $U^+$, the endpoints of edges with two specified different records and all specified odd centers of nonbackground type. Put $T=S^+$. Then
$$
 D_X\subseteq S\subseteq K_X^{+4},\qquad T^+\subseteq W .
$$
Outside $S$ a site and all its neighbors have the same specified record. Outside $T$ this record specifies a background pattern, since the site itself or an adjacent odd site outside $S$ specifies one. Group the sites outside $T$ by this background label into regions $H_F$, $F\in\mathcal B$. Distinct such regions are nonadjacent. On an edge between $T$ and $H_F$ both endpoints have this background record, the actual colors belong to $F$, and an odd endpoint has recorded type $F$. This uses the agreement on $T^+$, and erased islands only occur in regions assigned a nonbackground pattern. No $H_F$ with $F\ne F_0$ contains an exterior site or an internal boundary site of the cube, by the exterior records.

For a finite set and a collection of colorings write its weight as the sum of products of the site activities. On a larger box containing $\Lambda$ and $W^+$ the extended law has weights proportional to these products subject to legality and $F_0$ on the exterior and internal boundary of $\Lambda$. Let $\mathcal F$ be the possible restrictions of our event to $T$, and write $\omega(\mathcal F)$ for their weight. Put
$$
 J=\{x\in\operatorname{int}\Lambda:N(x)\cup\{x\}\subseteq T\}
$$
where the interior excludes the internal boundary. Then the probability of the event is at most
$$
 \frac{\omega(\mathcal F)}
 {a_0^{|T|}\exp\big((z_0-o(\tau))|J|\big)} . \tag{5}
$$
Indeed, the numerator count before normalization is at most the product of the weights of the restrictions on $T$ and its complement. For each complementary restriction in the event, flip all signs in $H_N$ if the background is $P$. For central background no change is needed. The map is injective and preserves weights because the regions are fixed. Every boundary color next to $T$ is now in $F_0$. Fill $T$ independently in $F_0$ and also allow single-site defects on a subset of $J$ at pairwise distances greater than two. Their closed stars are disjoint, so the relative factor is exactly $z_0$ per site from the table in the README. Distinct defect sets give disjoint collections of fillings. The sum of the relative factors is the independence polynomial on $J$ with conflict distances one and two, of degree bound $\Delta\le (2d+1)^2$ for the conflict graph. Inserting a vertex increases this partition sum by a factor at least $1+z_0(1+z_0)^{-\Delta}$, by removing its neighbors in the partition sum for the occupied choice. This proves (5).

We have
$$
 |J|\ge 2M-C d^{C}L . \tag{6}
$$
Ignore nonbackground centers within distance ten of $D_X$, costing at most $C d^C L$. For any remaining center all nearby records agree, and all odd centers in that neighborhood are in $S$. Thus both the center and its translate by $e_1$ have their full stars in $T$. They are interior sites of $\Lambda$, since any nearby exterior record would instead give $F_0$. These pairs are disjoint.

## 2. Small defects inside the competing regions

For a configuration witnessing $X$, the original spins and its new records agree in the following sense. Near retained changes they have the original closure description. Elsewhere in $T$, every site with homogeneous local record obeys its indicated side, except possibly in erased islands. List as defects exactly the latter sites outside that side. The defect list is read only in $W$. Every erased island meeting this list lies deep within a nonbackground region. More explicitly, its exceptional sites lie within one step of an erased $D_i$, at distance at least 15 from any retained endpoint. After erasure the record is constant out to distance 13 from $D_i$. The entire exceptional set of this island and its neighbors are in $T$ whenever the island contributes a defect in $T$. Here is a connectivity detail justifying the last statement. The odd centers in that constant neighborhood away from retained changes are generators of $K$. Along a chain of points in $D_i$ at successive distances at most 15, every shortest intervening path stays within eight of $D_i$. Its odd vertices are in $K$ and its even vertices touch $K$. Hence this whole neighborhood close to the island (in particular $D_i^{+3}$) lies in a single component of $K^{+7}$ and is covered by the odd centers and their immediate neighbors. If this component is $W$, those odd centers are in $S$ and $D_i^{+2}\subseteq T$. If it is another component the island has no effect on $T$.

Group the defects into connected sets $B$ at distances at most two. Each has size at most $b_d$ in (2), and its entire neighborhood $B^+$ is in $T$, with the same specified nonbackground pattern $A$ throughout. These neighborhoods are pairwise disjoint. They and their neighboring stars are far from retained changes and from uncertainty sets in (3).

For a fixed defect set $B$ and assignment of its wrong colors, allow each site of $B^+\setminus B$ the subset of its indicated side compatible with all its defect neighbors. At a defect itself allow just its assigned color. Call these lists $C_x$. Use as cost factor
$$
 b(B)=\prod_{x\in B^+}\frac{a(C_x)}{a(A(x))},
$$
including dependence on the assigned colors. Each ratio outside $B$ is at most $1-c$ by maximality of the pattern. For symmetric patterns the bound there is $1/2$, since $\lambda\ge1$ and the only possible surviving colors next to a wrong spin are unit spins (or the list is empty). The ratios inside $B$ are bounded by an absolute constant.

At any fixed possible root, the sum of $b(B)$ over all sets containing that root with their color assignments is at most
$$
 \begin{cases}
 z_A+o(\tau)&A\text{ symmetric},\\
 o(1)&A\text{ secondary}.
 \end{cases} \tag{7}
$$
For singletons this is the table for symmetric patterns, and the bound is exponentially small for a secondary pattern. For $k=|B|\ge2$, Cauchy–Schwarz on the neighbor multiplicities, using that two sites share at most two neighbors, gives
$$
 |B^+\setminus B|\ \ge\ \frac{(2dk)^2}{2dk+2k(k-1)}-k .
$$
For $k\le\sqrt d$ this is at least $(2-o(1))dk$. Up to $b_d$ it is at least $cdk/\log^3 d$. The count of rooted connected sets and assignments times the bounded inside factors is at most $(Cd)^{Ck}$ by traversing a spanning tree in the distance-two graph. Summing these bounds proves (7).

The possible roots of each pattern are in a fixed set determined by the description. Indeed use only sites with that specified pattern and the same specified record in their radius-two neighborhood. Their number is at most $2M_A$ where $M_A$ counts odd centers of this type in any realization of the description. For even roots use the matching odd site in direction $e_1$. For summing over descriptions with variable $M_A$, one can either fix all seven counts at a polynomial cost or use the actual counts of specified odd centers, which are lower bounds on every $M_A$.

## 3. Entropy from the odd centers

Let $m$ count the adjacent pairs $(o,e)$ in $T$, $o$ odd, for which some $A$ satisfies
$$
 e\in K_A^-,\qquad \text{the recorded type at }o\text{ is not contained in }A.
$$
Each such edge is a retained change of $X$, since the odd site's record omits $A$. At the even endpoint the spin is restricted to $A$ as well as the even side specified by the odd center. On the recorded type at $o$ this is a strict restriction with a loss of at least a constant in log weight.

For an event with $m\ge m_0$ in every witness, split $\mathcal F$ by defect sets and assigned colors, summing upper bounds if a restriction has several witnesses. In each subcollection use the probability proportional to the site weights on $T$. Its entropy plus the expected log product of activities equals the log total weight. We claim the latter is at most
$$
 |T|\log a_0+\frac{|U|\log7}{2d}-c\frac{m_0}{d}
 +\sum_{A\notin\mathcal B}M_A\log\frac{a(A)a(R(A))}{a_0^2}
 +\sum_B\log b(B). \tag{8}
$$
If the counts $M_A$ are not fixed, use the expectation of the corresponding sum.

Apply Shearer's inequality to the even colors using the even neighbors in $T$ of every odd center in $T$ and one extra singleton for every crossing edge with even endpoint inside $T$. Each even site is covered $2d$ times. Divide by $2d$, allocating its log activity in equal shares too. Bound the remaining conditional entropy of odd sites by the sum of their entropies given their own neighbors in $T$, and include their log activities. Recall that entropy plus expected log activity for a color in a list $I$ is at most $\log a(I)$.

At an odd center of recorded type $A$, the even neighbors are in $A$ and the odd spin is in $R(A)$, except for the explicit defect lists in homogeneous regions. A type is specified outside $U$. At an uncertain center we can determine it from its even neighbors, using the full-set rule at exterior sites, since uncertainty lies within three steps of retained changes. All those neighbors are in $T$. Include this type in the neighborhood entropy at a cost of at most $\log 7$ before division. Thus a full star contributes at most $\log(a(A)a(R(A)))$, less the indicated losses on counted edges. Missing even neighbors occur only with background type at the odd endpoint, subtracting $\log a_0/(2d)$ each. Extra singletons add the same amount each. These crossing terms convert $2|T_{\rm odd}|\log a_0$ into $|T|\log a_0$ by counting degrees. Within each $B^+$ use its explicit lists instead of the corresponding sides. All stars involved have that same specified type, and all incident edges are inside $T$. The ratios therefore contribute exactly the final sum in (8). This proves the claim.

Now sum over defect sets by the product bound, dropping disjointness after the individual costs have been assigned. With a deterministic root per set, the sum of the products of the $b(B)$ is at most the exponential of the sum of all individual costs. By (7) the resulting addition to (8), in place of its final sum, is at most
$$
 2\sum_{A\notin\mathcal B,\ A\text{ symmetric}} M_A(z_A+o(\tau))+o(1)M_2.
$$
This upper bound is valid for any realization, using the specified root counts in §2. For definiteness we may henceforth separate the at most $(M+1)^7$ vectors of type counts.

Combining with (5)–(6), each symmetric competing center has net exponent at most
$$
 2\big(\log a(A)+z_A-\log a_0-z_0+o(\tau)\big)\le -c_\epsilon\tau
$$
by the choice of background. Each secondary center has a strictly negative constant upper bound since the weight product tends to three. Consequently the event probability for fixed counts is bounded by
$$
 \exp\left(-c\,m_0/d-c_\epsilon\tau M+
        C|U|/d+C d^C\tau L\right). \tag{9}
$$

## 4. Paying for the partial description

For a fixed $X$, take $K_A^-=X_A$ with no uncertainty. Every changing edge is counted by $m$, since each even set has its inner boundary on even sites. Hence $m\ge L/7$. By (9) the probability for this $X$ is at most
$$
 \exp(-c_0 L/d-c_\epsilon\tau M). \tag{10}
$$

For a partial description call an odd center exceptional if it lies in $U_A\setminus X_A$ for some $A$. There are at least $d$ counted pairs from each such center by (3). Set $b=\delta L/(d\log d)$ with small fixed $\delta>0$. For at least $b$ exceptional centers use (9) with $m_0=db$, absorbing the error by (3) and $\tau=4^{-d}$. Otherwise list the fewer than $b$ exceptional centers in $U$ and their full records. All other odd entries are determined by assuming inclusion for uncertain entries. Thus all seven sets are recovered since regular even sets are closed neighborhoods of their odd parts. The number of choices is at most $\exp(C b\log d)$ by the binomial bound since $|U|/b\le C\sqrt d\log^2 d/\delta$. Choose $\delta$ small and apply (10). Combining the cases gives, for fixed type counts, probability at most
$$
 \exp(-c L/(d\log d)-c_\epsilon\tau M) \tag{11}
$$
per partial description, for sufficiently large $d$.
