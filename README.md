# Frattini-Resistant Pro-p Groups with Essential Triple Massey Products

Lean 4 / Mathlib formalization refuting Conjectures 1.4 and 7.3 of Claudio
Quadrelli, *Directed graphs, Frattini-resistance, and maximal pro-$p$ Galois
groups* (<https://arxiv.org/abs/2404.00745>, 2024; *J. Pure Appl. Algebra*
**229** (2025), no. 1, Paper No. 107857), for every odd prime `p`, together with
a local twisted modulo-`p^2` character-lifting criterion, a finite groupoid
twisted wreath-product lifting theorem, exact enumeration of essential triple
Massey products, direct-product and generator-identification sharpness, and
higher-rank families.

## Main Formalized Results

All public definitions, instances, and theorems live in `Arxiv240400745.lean`
under namespace `Arxiv240400745`:

- **Refutation of Conjectures 1.4 and 7.3 and sharp prime-parity dichotomy**
  (`not_arxiv_2404_00745`, `odd_prime_counterexample_quadrelli`,
  `isProP_borromeanProP`, `frattiniResistant_borromeanProP_of_odd`,
  `not_frattiniResistant_borromeanProP_two`,
  `frattiniResistant_borromeanProP_iff`): the one-relator commutator-centralizer
  pro-`p` group `G_p = <a, b, t | [[a, b], t] = 1>_{pro-p}` is
  Frattini-resistant if and only if `p != 2`, and for every odd prime `p` (in
  every universe level) yields a Frattini-resistant pro-`p` group whose
  continuous `Z/pZ`-cohomology carries essential triple Massey products.
- **Frattini-resistance foundations and local twisted modulo-`p^2` lifting**
  (`frattiniResistant_iff_posetEmbedding`,
  `frattiniResistant_torsionFree_and_subgroup`,
  `frattiniResistant_of_twistedModSqLift`,
  `finite_commutatorCentralizer_wreath_lift`): equivalence with poset embedding
  of topologically finitely generated closed subgroups, torsion-freeness and
  subgroup heredity, Frattini-resistance at odd primes from local twisted
  modulo-`p^2` character lifting on open subgroups, and an all-prime finite
  groupoid twisted wreath-product lifting theorem preserving commutator
  centralizers via `F_p` linear duality, carry cancellation, and
  commutator-invariant coboundary orientations.
- **Determinantal classification and exact count of essential triples**
  (`cup_product_trivial_borromeanProP`, `tripleMassey_vanishes_iff_det`,
  `card_essentialTripleMassey_borromeanProP`): every cup product in
  `H^1(G_p, Z/pZ)` vanishes, `<alpha_1, alpha_2, alpha_3>` vanishes if and only
  if `(alpha_1(a) alpha_2(b) - alpha_1(b) alpha_2(a)) alpha_3(t) =
  alpha_1(t) (alpha_2(a) alpha_3(b) - alpha_2(b) alpha_3(a))`, and among the
  `p^9` character triples on `G_p` the number of essential triples is
  `p^4 (p - 1)^3 (p + 1)^2`.
- **Structural separation, direct products, degeneration, and higher ranks**
  (`openSubgroup_torsion_and_no_global_twistedLift`,
  `directProduct_procyclic_dichotomy`,
  `degenerateHNNProP_massey_and_not_frattiniResistant`,
  `rankedBorromeanProP_infinite_family`): for odd `p`, an index-`p^2` normal
  open subgroup `K_p <= G_p` exhibits nontrivial abelianization `p`-torsion and
  a continuous character admitting local but no globally oriented twisted
  modulo-`p^2` lift; `G_p x Z_p` is not Frattini-resistant while
  Frattini-resistance of `G x Z_p` forces `p`-torsion-free abelianizations of
  all topologically finitely generated closed subgroups; the two-generator
  degeneration `B_p = <a, b | [[a, b], b] = 1>_{pro-p}` carries an essential
  triple Massey product and fails to be Frattini-resistant for every prime `p`;
  and `G_{p, k} = <e_0, ..., e_{k + 2} | [[e_0, e_1], e_2] = 1>_{pro-p}` gives
  pairwise non-isomorphic counterexamples in every minimal generator rank
  `k + 3 >= 3`.

## Repository Layout

- `Arxiv240400745.lean` -- self-contained Lean 4 formalization (`27` public
  definitions, `36` public instances, `17` exported theorems, `0` `sorry`,
  axioms strictly `propext`, `Classical.choice`, `Quot.sound`).
- `Challenge.lean`, `Solution.lean`, `comparator.json` -- statement/solution
  harness for independent verification with `comparator`.
- `paper/arxiv_2404_00745.tex`, `paper/arxiv_2404_00745.pdf` -- 24-page AMS
  companion paper.
- `formalization.yaml` -- structured metadata and theorem-alignment manifest.

## Building

With `elan` installed (toolchain `leanprover/lean4:v4.35.0-rc2` from
`lean-toolchain`):

```sh
lake exe cache get
lake build
```

## License

Apache License 2.0 (see `LICENSE`).
