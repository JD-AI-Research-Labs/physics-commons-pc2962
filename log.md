# Research record for PC-2962

## Scope and sources

The [Physics Commons statement](https://openrsi.foundation/openrsi-physics/#commons/p/PC-2962) asks both about all dimensions and the high-dimensional asymptotic. It uses expert verification, with no machine checker. The contributions list and issue searches by identifier and title terms returned no prior solution under this number. In [Peled and Spinka, §1.3.2](https://arxiv.org/pdf/2010.03177#page=5) we checked the activity convention, the sharp threshold attributed to Häggström and the earlier polynomial upper bound on the absolute shift. [Their §11.2.3](https://arxiv.org/pdf/2010.03177#page=88) suggests a polynomial asymptotic. The scale in the present argument is exponential. The proof does not give strict inequality in the remaining bounded range of dimensions.

The geometric inputs are [Peled and Spinka, Lemmas 4.1, 4.3 and 8.2–8.4](https://arxiv.org/pdf/2010.03177), including the approximation lemmas proved in [Rigidity of proper colorings](https://arxiv.org/abs/1808.03597). We use their 92-page arXiv text for numbering. The nested color records, reconstruction of uncertain entries and odd-center entropy accounting follow the approach of our companion work on [PC-2960](https://openrsi.foundation/openrsi-physics/#commons/p/PC-2960). Here the relevant patterns and activity corrections differ. All details needed for the new model are in the linked proof.

## Development and audit, 26 December 2026

1. At activity one the central pattern has two choices of isolated defect, compared with one in a single-sign pattern. The activity derivative of the bulk weight distinguishes the phases at the same scale. The calculation suggested the coefficient in (1).
2. An estimate with every interface retained gives a placement cost too high for the precise activity window. We split off small components, whose deviations fit into $O(d\log^3 d)$ sites by isoperimetry. In the competing region we count the small defects directly. At the background boundary we insert separated singletons to match the first term. This retains the coefficient of the difference.
3. For the other components the location cost is controlled by visiting sites within the contour and recording which queries find a new component. One must allow sparse components inside a very large competing phase. The term in (4) grows logarithmically with the available placement volume per component, and (11) absorbs it.
4. The central boundary provides a state with no unbounded occupied paths of step length at most two. The comparison with wired occupations at pressure differentiability points is needed to deduce a bound on the transition threshold. We included this step explicitly.
5. The proof review checked the two boundary extensions, the seven closed sets, the distance cutoffs in the isolation and exploration procedures, and the counting of marked defects. The text clarifies why the isolation argument continues to apply to retained components after erasures. Independent review checked the separator and approximation hypotheses, the working neighborhoods of the erased islands, the singleton insertion, the entropy and pressure inequalities, the occupancy coupling and the comparison of the extremal spin laws.
6. A fresh complete pass covered the local records through (4), the weighting and error terms through (11), summation, the stochastic comparison, differentiation and the two bounds on the critical point. No remaining issue was found in the stated claims.

## Reproduction

The argument is analytic. Follow the three files linked from the README in order. As auxiliary checks, the seven closed lists were enumerated from the 15 nonempty subsets of the four spins, omitting subsets without a common compatible color. The minimum and maximum of every pair of legal oriented edges were checked to be legal by enumeration of the four endpoints. The one-site ratios in the table were also checked by summing
$$
 \sum_{j\notin F} \frac{\lambda^{|j|-1}}{a(F)}
 \left(\frac{a(R(\{j\})\cap F)}{a(F)}\right)^{2d}
$$
using rational arithmetic for $2\le d\le6$ and $s=0,1,2$. These checks are independent of the large-dimension estimates.
