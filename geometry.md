# Records, islands and their enumeration

Use the [activity and background conventions](README.md). Constants in geometric bounds are absolute, and all assertions involving large dimension hold for $d$ sufficiently large. Write $U^{+r}$ for the lattice $r$-neighborhood in $\ell^1$, $U^+=U^{+1}$, $\partial U$ for the edge boundary and $N(v)$ for nearest neighbors. We refer to [Peled and Spinka](https://arxiv.org/pdf/2010.03177) as PS and use the numbering there. The cited lemmas concern only lattice geometry.

## 1. Initial records

For a nonempty set $I$ of colors with some common compatible color, let $R(I)$ be the set of all common compatible colors. Its closure $R(R(I))$ is the least closed set containing it, by reversal of inclusion under $R$. The seven nonempty closed sets with nonempty partners are
$$
 \mathcal A=\{C,P,N,\{1\},\{-1\},\{-1,1,2\},\{-2,-1,1\}\}.
$$
Each of the first three is its own partner under $R$. The last four pair singletons with three-element sets. Use the same letter $A$ for the pattern giving $A$ to even sites and $R(A)$ to odd sites. Call the last four patterns secondary. Their side weight products tend to three as $d$ grows. Use $A(v)$ for the side prescribed at $v$.

Extend the box sample outside by independent $F_0$ colors with their normalized activities. This leaves an admissible configuration $f$. At even sites put $I_e=\{f(e)\}$ in the cube and $I_e=F_0$ outside. Using the full set outside avoids spurious changes in the exterior. For odd $o$ set
$$
 A_o=R\left(R\left(\bigcup_{e\sim o} I_e\right)\right),\qquad
 Z_A=\{o\text{ odd}:A_o\subseteq A\}^{+}.
$$
The union has a common compatible color, namely $f(o)$, also at the boundary because of the imposed pattern. Thus $f(o)\in R(A_o)$ and $f(e)\in A_o$ for every neighbor.

Each $Z_A$ is regular even. Its inner boundary consists of even sites, and neither side has isolated sites. In fact an excluded odd center has a neighbor with $I_e\not\subseteq A$, which is excluded as well. If $e\in Z_A$ is even then $I_e\subseteq A$. Each site has a record listing the $A$ whose set contains it. At an odd center its record is exactly the list of supersets of $A_o$ in $\mathcal A$. At a site off the endpoints of changing edges the common record with its neighbors specifies a pattern by its least member, and the site obeys that pattern. All exterior records specify $F_0$, since every exterior site has an exterior neighbor and the internal boundary is in $F_0$.

## 2. Small components of changes

Call the set of all endpoints of edges with different records $D$. It is finite. Partition $D$ into components $D_i$ using adjacency at distances at most 15. Equivalently, $D_i^{+7}$ are the nearest-neighbor components of $D^{+7}$. Let $L_i$ count changing edges there **with multiplicity**, one for each $A$ that changes across the edge.

Each $D_i$ can be studied in isolation. Keep the records on $D_i^{+7}$ and continue them constantly into each component of its complement from the boundary. Indeed each such complementary component has connected complement, as all the other components touch $D_i^{+7}$. Its two-sided boundary is connected by PS, Lemma 4.3, and avoids $D$. This extension retains exactly the changes of $D_i$, preserves regularity (no new boundary edges), and agrees with the original records even up to distance 15 from $D_i$. For the last assertion follow a shortest path to $D_i$ until it reaches the kept region. No other change is possible along that segment.

Let $A_i^\infty$ be the pattern of the resulting constant record at infinity. It exists since the complement of a finite set has a unique infinite component and the boundary record comes from a site off $D$. By PS, Lemma 4.1, $L_i\ge d^2$ since some regular parity set or its complement is finite and nonempty. Call the component small if
$$
 L_i\le B_d=d^2\log^3 d .
$$
In the isolated description of a small component, all but at most
$$
 b_d=C_1 d\log^3 d \tag{2}
$$
sites have the exterior record. Indeed for each of the seven sets take its finite side. Its volume is at most $(L_i/(2d))^{d/(d-1)}$ by edge isoperimetry, which follows by counting exposed edges in each coordinate and using Loomis–Whitney. Sum these bounds, fixing a large absolute $C_1$. Every exceptional site lies within distance one of $D_i$, since otherwise a whole radius-two ball would have its record, exceeding (2). In particular all sites at distances 2 through 15 from $D_i$ originally had the record of $A_i^\infty$.

For each small component with $A_i^\infty\notin\mathcal B$, **erase** its changes by using that exterior record throughout $D_i^+$. These operations are disjoint, preserve regularity and leave the records up to distance 13 from any retained change unchanged. They do not change the exterior of the cube. Indeed if an exterior site lay within distance 13 of such a $D_i$, a path in the exterior to infinity would visit a site at distance between 2 and 15 with the exterior record $F_0$, a contradiction. Keep the actual spins unchanged. Inside an erased island they can fail to obey the substituted pattern. All such exceptions lie in $D_i^+$ and number at most $b_d$ per island. Their weights are addressed in [the counting estimate for spins](weights.md).

## 3. A single contour

From now on $D$ means the retained endpoint set after the erasures. Put
$$
 K=D\ \cup\ \{o\text{ odd}:\operatorname{dist}(o,D)\ge2,\ \text{the recorded pattern is outside }\mathcal B\}.
$$
Consider one connected component $W$ of $K^{+7}$. Keep its records and continue them constantly into each complementary component as in §2. The two-sided boundaries are connected and have records from $\mathcal B$ because they are far from $D$ and the added centers. More explicitly, on such a boundary the distance to the chosen component of $K$ is seven or eight and that to any other is at least eight. Hence odd centers there are in the background family, and adjacent even sites have the same records. The continued records are called $X$, and $X_A$ are their seven regular even sets. Write $D_X,K_X$ for their associated endpoints and set defined as above, and
$$
 L=\sum_A|\partial X_A|,\qquad
 M=\#\{o\text{ odd}: \text{the recorded pattern in }X\text{ is outside }\mathcal B\}.
$$
All retained changes within $W$ persist, and no new ones appear. We have $K_X^{+7}=W$. To check the distance cutoff in the definition of $K_X$, note that the records in the boundary layers are background records and all changes retained in $W$ are at distance at least seven from its inner boundary. The odd centers of nonbackground type in $X$ all lie in $K_X^+$.

Every such $W$ has at least one change. Otherwise its entire extended record would be constant and in the background family. Each retained small component is alone in its $W$. To see this, repeat the isolation argument of §2 on the records after erasure. The retained component and its radius-seven neighborhood are unchanged, so the isolated description and its agreement out to distance 15 apply to these records as well. Its exterior pattern belongs to $\mathcal B$, so no added center is within 15 steps, by §2 and the exclusion of centers at distance one in the definition of $K$. In this case $L\le B_d$ and $M\le b_d$. In every other case, if $n$ denotes the number of distance-15 components in $D_X$, we have $n\le L/B_d$.

We bound only contours whose unbounded complementary component is labeled $F_0$. Then all exterior sites of the original cube have record $F_0$ in $X$. To see this, exterior sites in $W$ retain their original records. Follow an exterior path from any other exterior site to infinity. If its complementary component is bounded, the path first meets $W$ at a site with record $F_0$, giving the same label to the component. The unbounded component has the required label by assumption.

## 4. Counting partial descriptions

Fix a site $v$. Consider the contours in §3 that disconnect $v$ from infinity, counting membership in $W$ as disconnection. For given $L,M$ as above they admit a family of descriptions
$$
 K_A^-\subseteq X_A\subseteq K_A^-\cup U_A,\qquad
 U=\bigcup_A U_A\subseteq D_X^{+3},\qquad |U|\le C L\log d/\sqrt d, \tag{3}
$$
where every odd $o\in U_A$ has at least $d$ neighbors in $K_A^-$. With $T_d=C d^{C}(L+M)$ and
$$
 n_*=\begin{cases}1&L\le B_d,\\ \lfloor L/B_d\rfloor&L>B_d,\end{cases}
$$
the number of descriptions is at most
$$
 T_d^C\exp\left(
  \frac{C L\log^2 d}{d^{3/2}}+
  C n_* \log(eT_d/n_*)\right). \tag{4}
$$
Here and below different occurrences of $C$ in estimates denote absolute constants, distinct from the central pattern $C$.

We justify the placement term in (4), since encoding locations at a cost proportional to $M$ would be too expensive.

**One component with a known site.** Isolate a component $D_i$ of $D_X$ as in §2. By PS, Lemma 8.3 with parities exchanged, there is a set $J_i\subseteq D_i^+$ with $|J_i|\le C L_i\log d/d^{3/2}$ whose open neighborhood meets every changing edge of this component. Put $Q_i=J_i^{+2}$. Then
$$
 D_i\subseteq Q_i\subseteq D_i^{+3}.
$$
Given an anchor site in $D_i$, there are at most $\exp(C L_i\log^2 d/d^{3/2})$ possibilities for this $J_i$. Indeed $J_i^{+9}$ contains $D_i^{+7}$ and is connected, so PS, Lemma 8.4 applies with radius ten and this anchor.

We can also encode the isolated records outside $Q_i$ at that same order of cost. Apply PS, Lemma 8.2 to each of the seven **individual** regular even sets in the isolated description, with separator $N(J_i)$, exchanging parities and using the rule allowing either membership (rank one). Its uncertainty set lies in $N(J_i)^+\subseteq Q_i$, and its logarithmic count is bounded by $C |N(J_i)|\log d/d$. In particular the records just outside $Q_i$ are available, and they agree with the actual $X$ by the distance-15 agreement in §2.

**Discovering the components.** The first anchor can be chosen within eight steps of the initial $T_d$ sites of the positive first-coordinate ray from $v$. Indeed $W$ is connected, contains at most $(Cd)^7(2L+M)$ sites and meets both first-coordinate rays. The record in $X$ is constant at infinity. If the ray does not hit $D_X$ itself, use instead an anchor within distance at most eight of the last site of $W$ on that ray. To justify this bound, that site is within seven steps of a generator in $K_X$. If the generator is a nonbackground center, follow the path of length at most eight to the next ray site outside $W$. There must be a change along it. Thus the anchor, allowing this bounded offset, costs only $T_d^C$ choices.

Start with the encoded $Q_i$ of that anchor. Maintain as seeds all sites of encoded $Q_i$ and all discovered odd nonbackground sites outside those sets. Process seeds once each in a fixed queue order. For a seed $y$, inspect the entire radius-15 ball, asking in fixed order at each site outside the currently encoded sets whether it belongs to a new $D_j$. If yes, encode it as above with this anchor, adding $Q_j$ to the seeds. At the end of the ball inspection all changes there lie in known sets. Determine the record at every inspected site outside those sets by following a shortest path from $y$. After its last exit from an encoded set, the record just outside is known from the isolated description and is constant along the rest of the path. If there was no such exit, the seed's own known record suffices. Add all new odd nonbackground sites outside the sets to the queue.

This discovers all components since $K_X$ is connected at distance 15 and the seeds cover every generator encountered. The sets $Q_i$ are mutually separated and each is in $D_X^{+3}$. Thus the number of questions is at most $T_d$, after adjustment of the constants. The binary answer string has at most $n_*$ positive answers and can be padded to this deterministic bound. Its number of choices is at most $\exp(C n_*\log(eT_d/n_*))$. The ordered list of positive sizes $L_i$ summing to $L$ costs at most this much again by compositions.

Finally use the union of the separators $N(J_i)$ for the full $X$ in PS, Lemma 8.2, again for each single regular even set. This yields (3) including its neighbor guarantee at cost $\exp(C L\log^2 d/d^{3/2})$. The isolated descriptions were needed to find this separator without recording every interior site. Combining the counts proves (4).
