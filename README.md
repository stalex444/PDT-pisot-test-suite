# Pisot Test Suite

**Computational verification of Pisot pruning across the trinomial family x^n = x + 1**

---

## ▶ Run the Suite (one click, no installation)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/stalex444/PDT-pisot-test-suite/blob/main/notebooks/PDT_Pisot_Test_Suite.ipynb)

**Click the badge above.** When Colab opens, click **Runtime → Run all**. The full suite runs in approximately five minutes. No installation required — Colab provides the Python environment and all dependencies install automatically.

The notebook is also viewable directly in this repository at [`notebooks/PDT_Pisot_Test_Suite.ipynb`](notebooks/PDT_Pisot_Test_Suite.ipynb) — GitHub renders the executed notebook with all computed outputs and figures embedded, so you can read the results without running anything.

---

## What the Suite Verifies

A three-test suite verifying the foundational Pisot mathematics of [Pisot Dimensional Theory](https://github.com/stalex444/dimensional-origin-Newton) (PDT). Each test is independent of the others and addresses a distinct skeptical objection. The suite functions both as verification (the algebraic foundation is sound and the boundary is where the framework claims) and as visualization (the abstract Pisot/non-Pisot distinction becomes geometrically intuitable through the figures).

The framework's foundational claim is that the polynomial family `x^n = x + 1` has a Pisot root at `n = 3` (the plastic constant `ρ ≈ 1.3247`) and a non-Pisot root at `n = 4` (the constant `Q ≈ 1.2207`), with the Pisot/non-Pisot boundary at this transition serving as the algebraic origin of the classical/quantum divide in physics.

| Test | Question | Result |
|------|----------|--------|
| 1. Pisot Pruning | Is the Pisot/non-Pisot distinction empirically real, visible at the polynomial structure, and located at exactly n=3/4? | **Verified at three levels.** Power behavior, conjugate moduli, and family location all confirm the boundary at n=3/4 with no other transition in the trinomial family. |
| 2. Phase Transition | Is there a quantum phase transition at the Pisot boundary? | **Verified.** Pisot regime reaches 94% coherence equilibrium; non-Pisot collapses to 1% coherence. |
| 3. Qiskit Verification | Does the phase transition survive contact with realistic quantum-circuit infrastructure? | **Verified.** Same qualitative result with phase-damping noise models in Qiskit Aer. At 100 steps, Pisot retains 24x more coherence than non-Pisot. |

---

## Why This Matters Beyond Verification

These tests do more work than a verification suite typically does. The Pisot property is abstract on the page — `|σ| < 1` is just an inequality — but visible in the figures. Watching the conjugate roots sit inside the unit circle for n=2, 3 while the n=4 squares poke through it, watching the cumulative gamma flatline at 0.153 in the Pisot regime while running to 52 in the non-Pisot regime over 100 steps — these visualizations make the structural claim of the framework geometrically intuitable in a way that the algebra alone cannot.

Even this framework's author found the suite epistemically useful: the Pisot property and the unit-disk picture became fully thinkable only after seeing the figures the suite produces. Visualization is not just illustration here — it is the medium through which the algebraic boundary becomes the physical intuition that the framework requires.

---

## Highlights

- **No fitted parameters anywhere.** Every numerical value is computed from the polynomial roots themselves.
- **At n=50:** `‖Q⁵⁰‖` is **230× farther** from an integer than `‖ρ⁵⁰‖`, and **7165× farther** than `‖φ⁵⁰‖`.
- **Pisot's 1938 theorem confirmed numerically:** `Σ‖θⁿ‖²` converges for φ and ρ, diverges for Q.
- **Galois conjugates computed directly:** `|σ|` = 0.618 for φ, 0.869 for ρ (both inside the unit circle, hence Pisot). `|σ|` = 1.063 for Q (outside the unit circle, hence non-Pisot). Visualized on the complex plane.
- **Trinomial family swept n=2 to n=8:** the Pisot boundary appears exactly between n=3 and n=4, confirming Smyth's 1971 theorem. The non-Pisot regime persists at all higher degrees with `|σ_max|` remaining above 1.
- **Quantum phase transition:** under cumulative amplitude damping with noise scaling `Σ|σ|ⁿ`, Pisot gives bounded equilibrium (94% coherence retained); non-Pisot diverges to complete decoherence (1% coherence retained).
- **Qiskit-verified at 100 steps:** the qualitative phase transition reproduces in Qiskit Aer with realistic phase-damping noise models. Pisot plateaus at γ → 0.153; non-Pisot reaches γ ≈ 52 with no equilibrium. Pisot retains 24× more coherence than non-Pisot. (Technical note: `optimization_level=0` is required during transpilation to preserve the identity gate that the noise model attaches to.)

---

## Mathematical Foundation

A **Pisot number** is an algebraic integer θ > 1 all of whose Galois conjugates have modulus `|σ| < 1`.

- **Pisot's Theorem (1938):** θ > 1 is Pisot iff `‖θⁿ‖ → 0` as n → ∞, where `‖x‖` is the distance from x to the nearest integer. Equivalently, `Σ‖θⁿ‖²` converges.
- **Siegel (1944):** ρ ≈ 1.3247 (the plastic constant) is the smallest Pisot number.
- **Smyth (1971):** The Pisot boundary of `x^n = x + 1` falls strictly between n=3 and n=4.

The constant Q (root of `x^4 = x + 1`) has complex conjugates with `|σ| ≈ 1.063 > 1`, hence is non-Pisot. This is the algebraic boundary that PDT identifies with the classical/quantum boundary in physics.

**Physical interpretation.** Integer values represent classical/coherent states; fractional parts represent quantum uncertainty. The condition `‖θⁿ‖ → 0` means perturbations decay and the system converges to classical definiteness. The condition `‖θⁿ‖ ↛ 0` means perturbations persist and the system retains quantum indefiniteness. The 3/4 boundary in the polynomial family is the classical/quantum boundary in physics.

---

## Scope

This suite verifies the foundational mathematics of the Pisot/non-Pisot distinction and demonstrates its consequences for quantum coherence under a specific noise model. It does not, by itself, establish PDT as the correct theoretical framework for fundamental physics. That broader claim depends on derivations of specific physical constants from first principles, connections to deeper mathematical machinery (Langlands, arithmetic geometry), and engagement with experimental physics across the framework's claimed domain — all of which are developed in the broader corpus, with this notebook providing tests related only the Pisot/nob-Pisot algebraic substrate.

---

## Repository Contents

- `notebooks/PDT_Pisot_Test_Suite.ipynb` — The three-test suite. Click the Colab badge above to run it interactively, or open the file directly in this repo to view the embedded outputs and figures.
- `LICENSE` — CC-BY 4.0.

---

## Citation

If you use this test suite in academic work, please cite:

> Alexander, S. (2026). *Computational verification of Pisot pruning: A three-test suite for the polynomial family x^n = x + 1. GitHub: stalex444/PDT-pisot-test-suite.

---

## References

- Pisot, C. (1938). "La répartition modulo un et les nombres algébriques." *Annali di Pisa* 7, 205–248.
- Siegel, C.L. (1944). "Algebraic integers whose conjugates lie in the unit circle." *Duke Math. J.* 11, 597.
- Smyth, C.J. (1971). "On the product of the conjugates outside the unit circle of an algebraic integer." *Bull. London Math. Soc.* 3, 169–175.
- Alexander, S. (2026). "The Dimensional Origin of Newton's Constant." Submitted to the 2026 Gravity Research Foundation Essay Competition (March 4, 2026).

---

## Related Repositories

- [`stalex444/dimensional-origin-Newton`](https://github.com/stalex444/dimensional-origin-Newton) — GRF essay supporting computations
- [`stalex444/golden-ratio-unit-norm`](https://github.com/stalex444/golden-ratio-unit-norm) — N(ρQ) = −1 unit norm identity
- [`stalex444/pdt-strong-coupling`](https://github.com/stalex444/pdt-strong-coupling) — α_s = Ω₄/23 via Gross-Zagier
- [`stalex444/arithmetic-geometry`](https://github.com/stalex444/arithmetic-geometry) — Six theorems on E₃ and E₄

---

## License

CC-BY 4.0. You are free to share and adapt with attribution.

## Contact

Stephanie Alexander · stephanie@baryonix.com 

---

