Separable Banach spaces with no Auerbach basis
Maxim Cucimacra

The file AuerbachCounterexample.lean contains the complete Lean 4 disproof of
Pelczynski's Auerbach basis problem, proving `OMA.disproof` against the target
statement `OMA.S_mo_245516.main` in `OMAStatements/S_mo_245516.lean`.

`AuerbachCounterexample.lean` matches `proofs/mo-245516.lean` byte for byte at
commit 40e460ad of https://github.com/lefttosolve2/open-math-agents/pull/304371
(SHA-256: a9537e82271a8461178970dc8369b1ed95e252e2d76912c97c898f901db0d729).
`OMAStatements/S_mo_245516.lean` matches `statements/mo-245516.lean` byte for
byte (git blob hash 843d1d2faa87b58d7d9f08ebfbef51b7b2375926).

Scope
-----
`OMA.S_mo_245516.no_auerbach_basis` proves that the concrete Banach space
`C0Read` — a weighted Read-type renorming of `c_0` with weights
`r 0 = 10 / ‖v 0‖` and `r n = 2^{-(n+1)}` for `n ≥ 1` — admits no
Markushevich-Auerbach basis (in fact, no complete Auerbach system).

`OMA.disproof : ¬ (type_of% @OMA.S_mo_245516.main)` deduces the negative
answer to Pelczynski's question (https://mathoverflow.net/questions/245516).

The general weak*-modest Banach space theorem (Theorem 1.1), its strict
convexity, Read-norm, and bidual refinements, and the corollary for Banach
spaces containing c_0 (Corollary 1.2) are proved in Sections 2-3 of the paper
and are outside the Lean formalization.

Reproduction
------------
Lean 4.33.1 (leanprover/lean4:v4.33.1)
Mathlib 0df444a360eaa60ab8c11dca51a86af692955474

With Git and Elan installed, run the following commands in `anc/`:

    lake update
    lake exe cache get
    lake build AuerbachCounterexample
    lake env lean -DautoImplicit=false -DrelaxedAutoImplicit=false -DwarningAsError=true AuerbachCounterexample.lean
    lake env leanchecker --verbose AuerbachCounterexample

The expected axiom dependencies of `OMA.disproof` (verified via
`#print axioms OMA.disproof`) are exclusively `propext`, `Classical.choice`,
and `Quot.sound`. Note that `OMAStatements/S_mo_245516.lean` contains the
target statement `OMA.S_mo_245516.main` (with `sorry`), which is used only via
its type (`type_of% @OMA.S_mo_245516.main`) and never invoked in the proof term.

Guide to declarations in OMA.S_mo_245516
----------------------------------------
L1, C0, L1.IsFinSupp
    Sequence spaces ell_1 and c_0, their Banach space instances, duality
    pairing, and finite support predicate c_00.
S, S_disjoint_finSupp, S_injective, evenPolyToL1, S_evenPoly_dense
    Power-series evaluation operator S : ell_1 -> ell_1 avoiding c_00, and
    norm-density of S on even rational polynomials.
uVec, U, U_injective, T, v
    Parity-splitting contraction U, injective composition T = S o U, and
    v n = T(e_n) with norm-dense positive cone for n >= 1.
r, R_op, C0Read, fromRatList, not_finiteDimensional
    Weighted Read norm p(x) = ||x||_inf + ||R_op x||_1 on c_0, completeness,
    separability, and infinite-dimensionality of C0Read.
Sum1, graphMap, decomp_norm_attaining
    Isometric embedding into c_0 +_1 ell_1 and Hahn-Banach decomposition
    (Lemma 2.1) for norm-attaining unit functionals.
exists_L1_eval_eq, no_auerbach_basis, OMA.disproof
    Sign-pattern realization, infinitude of {k : <v 0, x k> != 0}, compact
    diagonal extraction on [-1,1]^N, and final contradiction.
