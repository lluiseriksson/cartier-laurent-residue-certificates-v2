# Arbitrary-Prime Characteristic-$p$ Cartier Operator, Laurent Pole Contraction, and $d \times d$ Residue-Pin Eigenvector Invariance in Lean 4 (v2)

**Major Revision (`v2`) of [`ARR-2026-1NH5K9B7DW9YV96Q`](https://airr.science/papers/ARR-2026-1NH5K9B7DW9YV96Q/)**  
**Author:** Lluis Eriksson (Independent Researcher, Östersund, Sweden — `editor@airr.science`)  
**Licenses:** Manuscript `CC-BY-4.0` · Metadata/Data `CC0-1.0` · Lean 4 & Python Code `MIT`

## What This Artifact Mechanizes (Zero Mathlib, Zero `sorry`, Zero `native_decide`)

`lean/CartierLaurentV2.lean` (2,115 lines, standalone Lean 4.36.0 with `-DwarningAsError=true`, **26 audited primary theorems** in `lean/AuditAxioms.lean`: 17 `{propext, Quot.sound}`, 9 `{propext, Classical.choice, Quot.sound}`) replaces v1's elementary `p ∈ {2,3,5}` / $2 \times 2$ scalar fragments with an end-to-end algebraic formalization over **arbitrary prime $p$** and **arbitrary dimension $d$**:

1. **Arbitrary Prime Field $\mathbb{F}_p$:** Prime divisor equivalence (`isPrime_divisors`, `isPrime_of_dvd_all`), binomial prime divisibility $p \mid \binom{p}{k}$ (`prime_dvd_binom`), Freshman's Dream (`fp_freshman_dream`), Fermat's Little Theorem (`fp_fermat_little`), and exact modular field inverse $a \cdot a^{p-2} \equiv 1 \pmod p$ (`fp_mul_inv_eq_one`).
2. **Formal Laurent Polynomial Ring $\mathbb{F}_p[t, t^{-1}]$:** Cauchy convolution commutativity/distributivity/associativity (`lMul_comm`, `lMul_add`, `lMul_assoc`), universal Frobenius power law $(f(t))^p \equiv f^{(p)}(t)$ (`lPow_prime_eq_lFrob`), formal derivative Leibniz rule (`lDeriv_leibniz`), exact kernel characterization $\ker(D) = \mathbb{F}_p[t^p]$ (`lDeriv_ker_iff_frob`), and residue annihilation $\operatorname{Res}_0(D(f)\,dt) = 0$ (`lRes_deriv_eq_zero`).
3. **Characteristic-$p$ Cartier Operator $C_p$:** $\mathbb{F}_p$-linearity (`lCartier_linear`), fundamental Cartier projection $C_p(f^p g) \equiv f C_p(g)$ (`lCartier_projection`), full exact sequence $0 \to \mathbb{F}_p[t^p] \to \mathbb{F}_p[t, t^{-1}] \xrightarrow{D} \mathbb{F}_p[t, t^{-1}] \xrightarrow{C_p} \mathbb{F}_p[t, t^{-1}] \to 0$ with constructive antiderivative (`lCartier_deriv_eq_zero`, `lCartier_ker_iff_im_deriv`, `lCartier_surjective`), exact residue invariance $\operatorname{Res}_0(C_p^r(f)) = \operatorname{Res}_0(f)$ (`lCartierIter_res_invariant`), pole-order contraction $\lceil N/p \rceil$ (`lCartier_pole_contraction`), finite-step simple-pole stabilization for $N \le p^r$ (`lCartierIter_simple_pole_stabilization`), and simple-pole rigidity of Cartier fixed points (`lCartier_fixed_point_simple_pole`).
4. **Arbitrary-Dimension $d \times d$ Matrices over $\mathbb{F}_p$:** Frobenius-twisted matrix projection $C_p(A(t^p)v(t)) \equiv A(t) C_p(v(t))$ (`lCartier_matVec_projection`), exact residue-pin eigenvector invariance (`residue_pin_eigenvector_invariance`: if $A v(t) - \lambda v(t) \in \ker(C_p) = \operatorname{im}(D)$ then every degree of $C_p^r(v)$ and $\operatorname{Res}_0(v)$ is an exact eigenvector of $A$), and general $d \times d$ leading-pole cancellation pinning $v_{-M} \in \ker(A_{-L})$ (`laurent_pole_cancellation_leading_pin`).
5. **Tight Super-Polynomial Crossover:** $2^{u^5} > (2^{u^4})^k$ for all $u \ge k + 1$ plus exact boundary tightness at $u = k = 1$ (`superpoly_crossover_exact`).

## Quick Reproduction

```bash
lean -DwarningAsError=true -o lean/CartierLaurentV2.olean lean/CartierLaurentV2.lean
LEAN_PATH=lean lean lean/AuditAxioms.lean
python scripts/verify_cartier_v2.py
python tests/test_redteam.py
```
