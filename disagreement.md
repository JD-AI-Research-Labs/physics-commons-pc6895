# The crossing estimate with a temperature perturbation

We extend [HX Proposition 3.3](https://arxiv.org/pdf/2612.27205#page=13). Follow the notation of [Ding, Huang and Xia](https://arxiv.org/pdf/2310.12141) (DHX), with fields expressed directly as coefficients of spins in the exponential. Work on the lattice of mesh one, in max norm. Let $B_{6N}$ be in the region of observation, $|\beta-\beta_c|\le C/N$ and use a homogeneous observation amplitude $\theta$ on this box. The planting spins have the pure law at this $\beta$, with arbitrary surrounding spins. Write $h=\theta Y=\theta g+\theta^2\sigma$ there.

For two independent extended spins at the same $h$ with plus and minus boundary conditions, let $D_\partial$ denote the positive disagreements connected through positive disagreements to the boundary. We claim
$$
 E_{\rm planted}\,\mu^{+/-}_{B_{6N},h}
             (D_\partial\cap B_N\ne\varnothing)\le C_1 K^{-\zeta},
 \qquad K=N/M,\qquad
                   t_0/2\le\theta M^{7/8}\le t_0,                         \tag{3}
$$
for small fixed $t_0>0$, large $K,M$, with $\zeta>0$. We only need the bound for $M$ tending to infinity. Constants can depend on the fixed window.

## 1. Pure disagreement crossings

The extended spin representation puts an intermediate variable at each edge midpoint: it has the common spin if the Edwards–Sokal edge is open and zero otherwise. Conditional on the original spins these choices are independent. Compare the replicas pointwise, writing $D^+$ for sites and midpoints where the first is larger. The sign of a disagreement is constant on its connected component. We use the finite-graph identities of DHX §2, in particular swapping components, positive association with the second order reversed, and comparison of boundary conditions. These hold for positive inverse temperature. We explain the scale inputs in the pure crossing argument since a critical-only crossing estimate would not suffice.

* In any fixed-shape square annulus of scale $L\le C' N$ the probability of a $D^+$ traversal is at most $1-c$ under arbitrary fields common to the samples and arbitrary pins. Use extreme $+/-$ pins on both boundaries and DHX Lemma 4.2. Its comparison with zero field uses the external-field Ising inequality and its zero-field identity uses the probability of connecting the two separately wired rims by FK bonds. These steps do not use criticality. The FK probability is at most $1-c'$ by a dual circuit in the middle under thermal RSW ([Feng, §2.4](https://arxiv.org/pdf/2610.32860)). The same proof works for nested rectangular boundaries with a fixed positive relative gap: contraction of the two rims, the spin ratio identity and the external-field comparison are graph statements, and a finite chain of fixed-shape rectangles gives the dual circuit. The annular partition-function bound in DHX Lemma 5.3 follows unchanged. All claims hold with the replica order reversed as well.
* For zero field, in a rectangle of half-sides $(\iota+1)M,2M$ and arbitrary boundary spins in each replica, the probability of a $D^+$ horizontal crossing of the central rectangle of half-sides $\iota M,M$ is at least $c(\iota)>0$ for fixed aspect $\iota$. Here are details of the extension of DHX Theorem 3.24. As in their Corollary 4.5, rule out positive and negative disagreement traversals in different nested subannuli by the first bullet and successive conditioning. This has probability bounded below. Exploring disagreements from outside therefore leaves, with positive probability, a common agreed boundary about the inner rectangle of half-sides $(\iota+0.1)M,0.8M$, inside the one of half-sides $(\iota+0.2)M,0.9M$. Use the outermost boundary as in DHX (4.12)–(4.14). The two remaining laws have identical pins.
* Count ordered pairs $u,v$ on the two vertical lines with abscissae $\pm\iota M$ and heights in $[-M/2,M/2]$ joined by a $D^+$ path inside this remaining region. Such a path contains the required crossing. For a common pinned law the probability for a pair is a positive constant times the truncated spin correlation, by swapping disagreement components (DHX (2.8)). It is at least $c M^{-1/4}$. Indeed DHX Appendix A, (A.6)–(A.9) bounds that correlation below by the chance of FK connection avoiding the pins. The two sign blocks are conditioned to be disconnected. A surrounding closed dual circuit inside the common region has probability bounded below even with that conditioning, by FKG for decreasing events before conditioning. After a successful outside exploration the interior has free law. Two buffered one-arm events at $u,v$ of probabilities at least $c M^{-1/8}$ and a chain of crossings with open circuits for gluing give the bound. Here we use [J, ratio §1](https://github.com/JD-AI-Research-Labs/physics-commons-pc6884/blob/e5f5e2d7c426205375179d73d477781eaf1c9666/ratio.md) at the small physical scale $M a$, or equivalently the one-arm input with $|\beta-\beta_c|M$ sufficiently small. In (3) this is ensured by large $K$. A common boundary containing fixed edge midpoints just fixes neighboring spins or cuts edges, as in DHX §2. The inner buffer is untouched.
* The expected count is consequently at least $c M^{7/4}$, and the second moment is at most $C M^{7/2}$. For four distinct endpoints the two simultaneous connections are bounded, by the even-component swap identity in DHX (4.18), by a constant times the expectation of the product of the four replica differences. Expand and apply the spin product bound of [observations §2](observations.md) in disjoint squares, each radius a small fraction of the nearest separation or the buffer. This gives $C(1+|u-u'|)^{-1/4}(1+|v-v'|)^{-1/4}$ after summing the fixed number of terms. Coinciding endpoints cost at most $O(M^3)$ altogether by counting. The second moment inequality proves the pure crossing assertion.

## 2. A small Gaussian perturbation by overlaps

The following argument avoids a separate field expansion for the disagreement crossing itself. In a box of size comparable to $M$, let $U$ be any bounded test of two independent extended spins with fixed boundary conditions. Uniformly over $|U|\le1$, in the sense of a bound on the failure probability for each fixed test, its quenched expectation in a common Gaussian field $\theta g$ differs from its pure expectation by $o(1)$ in probability as $t_0\downarrow0$, uniformly for large $M$ in (3).

To see this multiply each replica weight by
$$
            L(\sigma)=\exp(\theta\sum_x g_x\sigma_x-\theta^2|R|/2)
$$
on the free spin sites $R$. Write $A(g)=E_0[U L(\sigma^1)L(\sigma^2)]$ with $E_0$ averaging pure samples. The first and second Gaussian moments of $A$ use respectively two and four independent pure samples and an extra factor
$$
                 \exp\left(\theta^2\sum_{i<j}\sum_x\sigma^i_x\sigma^j_x\right).
$$
It tends to one in $L^1$ uniformly by the exponential overlap bound in [observations §2](observations.md) and Hölder, since $\theta^2 M^{7/4}\le t_0^2$. Thus $A$ tends to $E_0 U$ in mean square. Do the same for $U=1$ and divide. The argument also works for tests with uniformly bounded second moments by Cauchy–Schwarz, using independence of the two test pairs in the second moment and the same exponential bound in $L^2$. This is a fixed-test estimate and does not claim closeness in total variation of microscopic laws.

Cover $B_{2N}\setminus B_N$ by boxes $Q=B_M(z)$ on a regular grid of bounded overlap. For fixed $h$ call a box good if both conditions hold:

1. Under every surrounding pair of spin boundary conditions on $B_{5M}(z)$, a positive-disagreement circuit surrounds $Q$ inside $B_{2M}(z)$ with probability at least $c_1$.
2. In $B_{4M}(z)$ with opposite $+/-$ pins, $E|D_\partial\cap Q|\ge c_2 M^{15/8}$.

For the first test use the worst pins $-/+$ by monotonicity and glue the pure crossings of §1 using positive association. The second test is the expectation of half the sum of replica spin differences over $Q$, by swapping components not connected to the boundary. With zero field the lower bound is the wired one-arm estimate. The sum divided by $M^{15/8}$ has bounded second moment by the two-point box estimates in observations §1, or by conditioning on the exteriors of two disjoint squares as in §1 here. Thus under ordinary Gaussian disorder the failure probability can be made arbitrarily small for fixed suitable $c_1,c_2$ by the two-test argument above. Under planting, even conditional on spins and noises outside the larger local box, it is still arbitrarily small. The planted observation density relative to standard Gaussian has bounded second moment by the two-replica overlap estimate, uniformly in the surrounding pure spins. Cauchy–Schwarz proves the assertion.

## 3. Crossing on the larger scale

We detail the remaining uses of HX §3.2.1 to specify uniformity as the temperature moves.

* For any fixed $h$, if $Q$ is good,
$$
        E_{\mu^{+/-}_{B_{6N},h}}|D_\partial\cap Q|
               \ge c M^{15/8}\mu^{+/-}_{B_{6N},h}(D_\partial\cap Q\ne\varnothing).
$$
As in HX (3.12), positive association supplies the circuit of test 1 together with the hitting path, so that circuit is connected to the exterior boundary. Given its outermost such realization, the probability that a point inside is connected to it by positive disagreements dominates the corresponding probability with $+/-$ boundary on $B_{4M}(z)$, by the domain comparison of DHX Corollary 2.12 and Lemma 2.13. Sum over $Q$ using test 2. This only uses the aggregate mass in test 2.
* The expected total mass in $B_{3N}$, averaged also over planting, is at most $CN/\theta$. This is HX Lemma 3.10: integrate the plus-minus expected spin difference over a constant field shift on $B_{3N}$. The partition-function ratio on the surrounding annulus is bounded by the first bullet of §1. Conditional on the planting spins, the random field is a deterministic shift plus $\theta g$, whose constant Gaussian component on the box has density at most $CN/\theta$.
* Except with probability $C K^{-\zeta}$ every positive-disagreement traversal of the middle annulus visits at least $c K^{1+\zeta}$ distinct boxes. Use the proof of HX Lemma 3.9 (the Aizenman–Burchard tortuosity argument) verbatim: for a fixed field the only model-dependent input is DHX Lemma 5.1. That bound on simultaneous crossings of well separated long rectangles follows by conditioning outside their disjoint buffers and using §1's nontraversal probability for an annulus forced by each long crossing. It is uniform in the field and the temperature window. The capacity argument then applies at cutoff $1/K$ in units of $N$.
* Except with exponentially small probability every connected set of at least $c K^{1+\zeta}$ visited boxes has at least half good. Indeed there are at most $C K^2 C_3^j$ connected sets of size $j$ and at most $2^j$ choices of bad subcollections. A subcollection of size at least $j/2$ admits at least $c'j$ boxes with disjoint enlarged supports. Their joint failure probability is at most $p^{c'j}$ by the conditional estimate of §2, with $p$ arbitrarily small.

Summing the first bound over good boxes and using the second gives an expected number at most $C N/(\theta M^{15/8})=O(K)$ of good boxes hit. The final two bounds and Markov's inequality give (3).
