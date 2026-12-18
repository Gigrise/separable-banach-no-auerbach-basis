# Separable Banach spaces with no Auerbach basis

**Maxim Cucimacra** · [Preprint v2](https://github.com/Gigrise/separable-banach-no-auerbach-basis/releases/tag/v2) · 18 December 2026

[Read the paper (PDF)](Cucimacra-Auerbach.pdf) · [LaTeX source](main.tex) · [Lean proof](anc/AuerbachCounterexample.lean) · [Verification instructions](anc/README.txt)

Every finite-dimensional normed space admits an Auerbach basis—a biorthogonal system $(x_i, f_i)$ with $\|x_i\| = \|f_i\| = 1$. In infinite dimensions, Pełczyński (1976) showed that every separable Banach space admits a $(1+\varepsilon)$-bounded Markushevich basis for every $\varepsilon > 0$, and asked whether $\varepsilon$ can be taken to be $0$, i.e., whether every separable infinite-dimensional Banach space admits an Auerbach basis (see [MathOverflow 245516](https://mathoverflow.net/questions/245516)).

This paper resolves Pełczyński's question in the negative via weighted Read-type renormings, and provides a machine-checked Lean 4 formal disproof.

## Main results

Let $(X, \|\cdot\|)$ be a real Banach space and let $\mathrm{NA}(X, \|\cdot\|) \subset X^*$ be the set of norm-attaining functionals.

- **General obstruction (Theorem 1.1).** If $\mathrm{span}(\mathrm{NA}(X, \|\cdot\|))$ is weak\*-modest in $X^*$, then for every $\varepsilon > 0$ there exists a $(2+\varepsilon)$-equivalent strictly convex Read norm $p$ on $X$ such that $(X, p)$ admits no complete Auerbach system (of any cardinality), and hence no Auerbach basis. If $\mathrm{span}(\mathrm{NA}(X, \|\cdot\|))$ is modest in $X^*$, then $(X, p)^{**}$ is strictly convex and $(X, p)^*$ is Gâteaux smooth.
- **Spaces containing $c_0$ (Corollary 1.2).** Every real Banach space containing an isomorphic copy of $c_0$ and admitting a countable norming system of functionals—in particular, every separable Banach space containing $c_0$, such as $c_0$ and $C([0,1])$—admits an equivalent strictly convex Read norm with no complete Auerbach system. When $X^*$ is separable, $(X, p)^{**}$ is strictly convex and $(X, p)^*$ is Gâteaux smooth.
- **Explicit counterexample on $c_0$ (Theorem 4.1).** Using an elementary injective contraction $T_0 = S \circ U : \ell_1 \to \ell_1$ built from power-series evaluation and parity splitting, the norm

$$
p(x) = \|x\|_\infty + \sum_{n=0}^{\infty} r_n |\langle v_n, x \rangle| \qquad (x \in c_0, \; v_n = T_0(e_n))
$$

with $r_0 = (1+\varepsilon/2)/\|v_0\|_1$ and $r_n = (\varepsilon/4)\,2^{-n}$ for $n \ge 1$ (or concretely $r_0 = 10/\|v_0\|_1$ and $r_n = 2^{-(n+1)}$) is an equivalent strictly convex Read norm on $c_0$ admitting no complete Auerbach system.

## What Lean verifies

The [Lean 4 proof](anc/AuerbachCounterexample.lean) formalizes the concrete $c_0$ counterexample `C0Read` (Theorem 4.1 with $r_0 = 10/\|v_0\|_1$ and $r_n = 2^{-(n+1)}$ for $n \ge 1$), proves that `C0Read` is a separable infinite-dimensional real Banach space admitting no Auerbach basis (`OMA.S_mo_245516.no_auerbach_basis`), and deduces

```lean
theorem OMA.disproof : ¬ (type_of% @OMA.S_mo_245516.main)
```

against the verbatim target statement in [`OMAStatements/S_mo_245516.lean`](anc/OMAStatements/S_mo_245516.lean) (also submitted as [Open Math Agents PR #304371](https://github.com/lefttosolve2/open-math-agents/pull/304371)). The general weak\*-modest Banach space theorem, its strict convexity / Read-norm / bidual refinements, and the general $c_0$-containing corollary are proved mathematically in Sections 2–3 and lie outside the Lean formalization.

## Reproducing the checks

To typeset the paper from the repository root, run `pdflatex main.tex` (two or three passes; the bibliography is inline and only standard AMS-LaTeX and `hyperref` are required).

With Git and Elan installed, run the following from the repository root to build the Lean 4 proof and replay it in the kernel:

```sh
cd anc
lake update
lake exe cache get
lake build AuerbachCounterexample
lake env lean -DautoImplicit=false -DrelaxedAutoImplicit=false -DwarningAsError=true AuerbachCounterexample.lean
lake env leanchecker --verbose AuerbachCounterexample
```

The [verification instructions](anc/README.txt) record the pinned Lean and Mathlib versions, expected axioms (`propext`, `Classical.choice`, `Quot.sound`), and a guide to the declarations. The paper's acknowledgements describe the use of AI in developing the argument, formalization, and manuscript.
