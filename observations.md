# Gaussian observations through the thermal window

Use the [setup and references](README.md). Embed the square in a larger fixed square $B$. For spins at the unpinned sites of spacing $a$, let
$$
     S_a=a^{-1/8}\sum_x b(x)\sigma_x 1_{C_x}\in L^2(B)
$$
where $C_x$ is the square of side $a$ centered at $x$ and $b$ is continuous on the closed spin square. We write $S=b\Phi$ for the limiting signal in test coordinates. Pinned perimeter contributions are negligible in smooth tests and omitted. Observation in white noise $G$ is $Y_a=S_a+G$. In coordinates $a^{-1}1_{C_x}$ this gives
$$
              Y_x=a^{7/8}b(x)\sigma_x+g_x
$$
with independent standard Gaussians $g_x$. The remaining coordinates contain no information. Given $Y_a$, the conditional spin law is the pure thermal law tilted by the random field $a^{7/8} b(x) Y_x$. Indeed the squared signal norm is deterministic. This is the planting identity of [Huang and Xia](https://arxiv.org/pdf/2612.27205) (HX).

We will verify the hypotheses of HX Lemma 3.11 for every fixed amplitude and prove convergence of posterior laws under a common noise as well. This step uses the full-sequence results of [PC-6884](https://github.com/JD-AI-Research-Labs/physics-commons-pc6884/tree/e5f5e2d7c426205375179d73d477781eaf1c9666), abbreviated J. The arguments work for any converging sequence of bounded rescaled temperatures.

## 1. Second moments

By J the finite lists of smooth coordinates of $S_a$ converge jointly with the field and the loop ensemble. Piecewise-cell integration instead of site evaluation costs $O(a^{7/8})$ for smooth tests by the deterministic gradient bound. For continuous multipliers use uniform approximation by smooth functions and the bounded second moment of the total rescaled spin sum with nonnegative two-point correlations. This also defines $S$ measurably from $\Phi$ in a countable smooth orthonormal basis, and similarly for functions touching the wall by cutoff and uniform integrability of the kernel below.

We need convergence in Hilbert–Schmidt norm of the **uncentered** second moments. On compact interior sets away from the diagonal the kernels
$$
                        a^{-1/4} E[\sigma_x\sigma_y]
$$
converge almost everywhere under cell interpolation. To see it fix separated continuum points and small disjoint boxes of radius $d$ about the associated lattice points. Given the exterior spins, the two interiors are independent. In each conditional mean replace $a^{-1/8}\sigma_x$ by the calibrated small-square FK sign test $Z_u(x)/b_*$ of [J, ratio (1), (10)](https://github.com/JD-AI-Research-Labs/physics-commons-pc6884/blob/e5f5e2d7c426205375179d73d477781eaf1c9666/ratio.md). The product error vanishes in the successive limits $a\to0,u\to0$, since the two means are uniformly bounded for fixed $d$. For fixed $u$ the product of the tests has convergent expectation for almost all centers, by the joint crossing convergence and the continuity tests in [J, field §2](https://github.com/JD-AI-Research-Labs/physics-commons-pc6884/blob/e5f5e2d7c426205375179d73d477781eaf1c9666/field.md). It suffices to take a countable sequence $u\downarrow0$. This proves the assertion by the Cauchy criterion.

For distinct sites, the absolute kernel is bounded by
$$
 C\prod_{v=x,y}\big[(\mathrm{dist}(v,\partial D)\wedge |x-y|)\vee a\big]^{-1/8} .
$$
Use disjoint inner boxes and the wired one-arm upper bound from J, ratio §1, or the trivial spin bound for bounded lattice radii. The same formula works on a single cell. Up to a constant one can drop the cutoff after going to continuous coordinates within the cells, using the distance to the boundary lines. Its square is integrable: expand the two maxima of inverse distances and apply Cauchy–Schwarz to the mixed terms, with power $1/2$ integrable at a line and at a point in the plane. Multiplication by the two bounded continuous weights and dominated convergence prove the required Hilbert–Schmidt convergence. Second moments of finite lists also converge by the higher moment bounds in J, field §3.

## 2. Replica overlaps

For independent spins $\sigma,\tau$ write $V_a=\langle S_a(\sigma),S_a(\tau)\rangle$. For every fixed $c$,
$$
                            \sup_a E e^{c|V_a|}<\infty.                        \tag{1}
$$
We record a local version used in the crossing proof. On a lattice rectangle of scale $M$ and bounded aspect ratio let $X=M^{-7/4}\sum_x b_x^2 \sigma_x\tau_x$ with bounded deterministic weights. The two samples are independent and may have different arbitrary boundary spins. Work at $|\beta-\beta_c|\le C/M$. Then $E e^{c|X|}$ is bounded uniformly with constants depending on the displayed fixed bounds. This includes (1) with $M$ of order $1/a$.

Indeed for a set $I$ of distinct sites the spin product has absolute mean bounded by
$$
 C^{|I|} F(I),\qquad
 F(I)=\prod_{x\in I}\big[1\vee\mathrm{dist}(x,\partial R\cup(I\setminus\{x\}))\big]^{-1/8}
$$
in lattice units. Condition outside disjoint squares of radii one quarter of these distances. Compare the absolute center means to plus boundary by monotonicity and spin reversal. Use the same one-arm estimate, enlarging constants for bounded scales. The geometric summation in [HX Lemma 3.6](https://arxiv.org/pdf/2612.27205#page=18) gives
$$
              \sum_{|I|=j} F(I)^2\le C^j M^{7j/4}/(j!)^{3/4}.
$$
The sum itself is temperature independent. Expand $e^{\pm c X}$ in the product of coshes times the product of $1+\sigma_x\tau_x\tanh(\pm c M^{-7/4} b_x^2)$. The cosh cost is bounded and the remaining sum in absolute value is bounded by $C\sum_j C_c^j/(j!)^{3/4}$. This proves both estimates.

## 3. Conditional variances and conditional laws

Let $U_a$ be the field and loop pair, or include in it any bounded real observable converging jointly with the finite signal coordinates. For a test $F_a$ bounded by one with that joint convergence, HX Lemma 3.11 now gives
$$
         E\operatorname{Var}(F_a\mid Y_a)\longrightarrow
                         E\operatorname{Var}(F\mid S+G).                    \tag{2}
$$
Here expectations are under the planted law. We detail the related common-noise assertion because the physical disorder law uses independent, untilted noise.

On the fixed white-noise probability space with law $\gamma$ set
$$
     N_a(F_a)=E_{\rm spins}[F_a e^{G(S_a)-\|S_a\|^2/2}],
           \qquad Z_a=N_a(1).
$$
These converge in $L^2(\gamma)$, under the same joint convergence assumption, to the densities of the $F$-weighted observation law and the observation law relative to $\gamma$. For a fixed number $m$ of basis coordinates replace $S_a$ by its orthogonal projection $P_m S_a$. The density at each fixed projected observation converges by bounded continuous testing since the exponential is bounded by $e^{|y|^2/2}$ at a fixed $y$. Convergence in $L^2$ follows by a fourth moment bound. Integrate four likelihoods over $G$ and use Hölder on the six exponential pair overlaps. For a projected overlap $V_{a,m}$ the bound $E e^{c V_{a,m}}\le E e^{c V_a}$ for $c>0$ follows by projecting the Gaussian likelihood with signal $\sqrt c\, S_a$ by conditional expectation in $L^2$.

Uniformly in the fine mesh limit, the cost of dropping coordinates after $m$ tends to zero as $m\to\infty$. As in HX (3.19)–(3.21), the squared error is bounded by $E|e^{V_a}-e^{V_{a,m}}|$, by the same Gaussian integration and projection. The overlap difference has second moment equal to the squared Hilbert–Schmidt norm of $(1-P_m)E[S_a\otimes S_a]\, (1-P_m)$. Use §§1–2 and truncate the exponentials from above. This proves convergence by completeness. Testing on cylinders identifies the limits $N(F),Z$ because each projected density is the conditional expectation of the full density. In particular $E_\gamma Z=1$. The variance statement (2) also follows by integrating $N_a(F_a)^2/Z_a$, using $|N_a|\le Z_a$ and uniform integrability.

**Strict positivity.** Apply the construction also with $2b$. At finite mesh averaging the likelihood for $2b$ at $G/2+\sqrt{3}G'/2$ over independent white noise $G'$ gives the likelihood for $b$ at $G$. This identity passes to the limit by contraction. The nonnegative density $Z_{2b}$ has mean one, so its Gaussian average at this nondegenerate noise level is strictly positive almost surely. Indeed the event in $G$ that the average vanishes is unchanged by changing finitely many coordinates, because the corresponding conditional Gaussian laws are equivalent. It has probability zero or one by the tail zero-one law and cannot have probability one. This argument also covers zeros and sign changes in $b$.

Given ordinary white noise $G$, the lattice posterior tested against $F_a$ is $N_a(F_a)/Z_a$. The limit $N(F)/Z$ is the conditional expectation under the limiting planted law given its observation evaluated at $G$. Positivity makes this version unambiguous up to $\gamma$-null sets. For bounded continuous tests of the field and loops the convergence holds in probability. A countable convergence-determining class gives convergence in probability of the random probability measures in the weak topology, by extracting an almost surely converging subsubsequence for the class from each subsequence. This includes joint convergence with the disorder. In this coupling the normalized lattice disorder is the white-noise projection on the cell indicators, which converges to white noise on interior smooth tests and in any fixed ambient negative Sobolev norm of order below $-1$ after restriction to the square. For the latter use convergence of deterministic projections in $L^2$ and summability of the Fourier weights.
