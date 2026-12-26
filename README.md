# Can the thermal magnetization field recover every spin loop?

[Physics Commons PC-6895](https://openrsi.foundation/openrsi-physics/commons/p/PC-006895/) asks the **critical** question in Jordan domains. That question has a positive answer in [Fenglin Huang and Aoteng Xia, Theorem 1.1, December 2026](https://arxiv.org/abs/2612.27205) (HX), following the opposite direction proved by [Cahen, Garban and Sepúlveda](https://arxiv.org/abs/2610.02064). Our proposed contribution is a **thermal extension in the plus square**. The preprint of HX is the starting point for the method. We also use the companion manuscript [PC-6884](https://github.com/JD-AI-Research-Labs/physics-commons-pc6884/tree/e5f5e2d7c426205375179d73d477781eaf1c9666) (J) as an input. These arguments are for expert review.

## Statement

On $[-1,1]^2$ with spacing $a=1/n$ and fixed plus perimeter, take
$$
       \beta=\tfrac12\log(1+\sqrt2)+a\lambda_a,\qquad
                  \lambda_a\longrightarrow\lambda\in\mathbb R.
$$
Write $(\Phi,\Gamma)$ for the joint limit in J of the field $a^{15/8}\sum_x\sigma_x\delta_x$ and the unoriented nested collection of all separating spin contours. Use the standard fixed turn resolution and the matching topology of HX for loops. We may use $H^{-3}$ for the field on an ambient larger square with periodic Fourier norms, extending by zero.

**Reconstruction.** There is a Borel map $R$ with $\Gamma=R(\Phi)$ almost surely, common to all $\lambda$. In conjunction with J this yields equality of the completed sigma fields of $\Gamma$ and $\Phi$ at every fixed temperature parameter in the window. Applying the critical theorem by absolute continuity of the entire ensemble would fail here. In the proposed joint limit of J the laws at different temperatures are singular.

**Additional random field.** Let $b$ be any real continuous profile on the closed square. Multiply the pure spin weights by
$$
                   \exp\left(a^{7/8}\sum_x b(x)g_x\sigma_x\right)
$$
and renormalize for each fixed realization of independent standard Gaussians $g_x$. The joint conditional law of the field and the loops converges in probability, as a random probability measure in the weak topology, under the coupling $g_x=G(1_{C_x}/a)$ with one white noise $G$ on an ambient square. Here $C_x$ is the cell of side $a$ about $x$. This gives convergence in distribution jointly with white noise. The limiting kernel at $G$ is the regular conditional law of $(\Phi,\Gamma)$ in the **pure** thermal model given $b\Phi+G'$ evaluated at $G$, where $G'$ is independent white noise. The observation law is equivalent to white noise. Thus the same $R$ reconstructs the loops under almost every quenched limiting law for each profile. This includes profiles that vanish on open sets or change sign. We make no assertion about simultaneously choosing an exceptional null set for uncountably many profiles.

## Proof

1. [Observation and likelihood limits](observations.md). A two-point limit in Hilbert–Schmidt norm and exponential overlap bounds transfer HX's expected conditional variance identity. They also give direct convergence of the kernels under the common noise. Noise averaging from twice the amplitude proves strict positivity.
2. [Crossing estimate](disagreement.md). Extend HX Proposition 3.3 to a thermal window by tracking the temperature inputs in [Ding, Huang and Xia](https://arxiv.org/pdf/2310.12141) (DHX). Two and four independent replicas give a short perturbation estimate for the two local tests that are needed.
3. [Exchanging components and recovering loops](loops.md). Small-scale convergence to the critical ensemble and annular conditioning give a four-strand bound stronger than the area exponent. Now the HX exchange argument works at the thermally perturbed temperature.
4. To finish the random-field assertion, under planting the pure marginal is the law of $(\Phi,\Gamma)$, so its graph $\{\Gamma=R(\Phi)\}$ has conditional probability one for almost every observation. By step 1 this holds also for ordinary white noise. This proves the claimed reconstruction in the random field.

See [review notes and dependencies](log.md). Jacob Damböck initiated the project and authorized autonomous research. OpenAI Codex (GPT-6) and collaborating agents performed the derivation, writing and checks. Original material is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
