# Exponential shift of the beach-model transition

**Proposed partial solution of [Physics Commons PC-2962](https://openrsi.foundation/openrsi-physics/#commons/p/PC-2962).** For the specified two-species beach model we obtain
$$
 \boxed{\displaystyle \lambda_c(d)=1+(1+o(1))\,4^{-d}.} \tag{1}
$$
In particular $\lambda_c(d)>1$ in all sufficiently large dimensions. The proposed asymptotic $d^{-\alpha+o(1)}$ for the difference cannot hold for any finite $\alpha$. The separate question of strict inequality in **every** dimension $d\ge2$ remains open here.

The weights are $\lambda^{|s|-1}$ on $\{-2,-1,1,2\}$, with nearest-neighbor products below $-1$ forbidden. We use the transition threshold stated in [Peled and Spinka, §1.3.2](https://arxiv.org/pdf/2010.03177#page=5), who ask about its asymptotic scale in §11.2.3. Our argument uses their geometric lemmas for odd and even sets. We address competition at the scale of the first isolated defect by retaining three possible bulk patterns.

## Why this scale?

Let $\tau=4^{-d}$ and $\lambda=1+s\tau$ where $s\in[0,2]$. There are three symmetric patterns, constant on the two sublattices. Write $a(F)=\sum_{i\in F}\lambda^{|i|-1}$. In the table $z_F$ is the relative weight for one specified site to leave the pattern, when that site and its neighbors are otherwise filled according to the product weights in $F$.

| Pattern $F$ | $a(F)$ | $z_F$ |
|---|---:|---:|
| $C=\{-1,1\}$ | $2$ | $\lambda 4^{-d}$ |
| $P=\{1,2\}$ | $1+\lambda$ | $(1+\lambda)^{-(2d+1)}$ |
| $N=\{-2,-1\}$ | $1+\lambda$ | $(1+\lambda)^{-(2d+1)}$ |

For $C$, the defect chooses either large spin and all neighbors must be the matching unit spin. For $P$ only the spin $-1$ can be inserted alone, with all neighbors equal to $1$. Thus
$$
 \log a(P)+z_P-\log a(C)-z_C
 =\left(\frac{s-1}{2}+o(1)\right)\tau .
$$
We compare the two sides at any fixed distance from $s=1$, allowing larger fluctuations and all three patterns in the same box. No pressure expansion is assumed.

## Proof guide

Fix $0<\epsilon<1$. In the range $0\le s\le1-\epsilon$ use background family $\mathcal B=\{C\}$, and for $1+\epsilon\le s\le2$ use $\mathcal B=\{P,N\}$. In a finite cube $\Lambda$ impose membership of its internal boundary in a chosen $F_0\in\mathcal B$, taking $P$ in the second case. These are pattern boundary conditions. Write $a_0=a(F_0)$ and $z_0=z_{F_0}$.

1. [Geometry and counting](geometry.md) classifies odd-centered neighborhoods by lists of color inclusions. Inside a competing phase, small isolated changes of the lists are removed temporarily. We count the remaining boundaries by recording where an exploration first meets each of them.
2. [Weights](weights.md) bounds the cost of the removed islands with their exact first term. In the reverse direction, one can insert well separated single defects of the background pattern. The difference pays for the area occupied by the competing phase, even when it contains many internal boundaries.
3. [The transition](transition.md) sums the bounds. For the ordered background this gives distinct plus and minus Gibbs states. For the central background it gives absence of percolation of large spins. We compare to wired boundary conditions at differentiability points of the pressure to deduce the needed lower bound on $\lambda_c(d)$.

The details build on our [companion argument for PC-2960](https://openrsi.foundation/openrsi-physics/#commons/p/PC-2960). The complete argument for the beach model is included here. See [the research record](log.md) for references and checks.

Jacob Damböck initiated the project and authorized autonomous research. OpenAI Codex (GPT-6) and collaborating agents performed the derivation, writing and checks. Original material is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Linked works retain their own licenses.
