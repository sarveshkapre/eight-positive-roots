# Eight positive roots for a shifted product of two trinomials

Let `f` and `g` be real polynomials with at most three nonzero terms each. If `1 + f*g` is nonzero, it has at most eight distinct positive real roots. The degrees and the signs of the coefficients are unrestricted.

NathanNT asked whether nine roots could occur in Question 2 of a research note. **hedanbaomi constructed polynomials attaining eight distinct positive roots**, establishing the lower bound. The theorem proved here gives the matching upper bound. Together the two results determine the exact maximum. [Source question](https://github.com/NathanNT/pequalnp-proofs/blob/7899eeecc840bc735de49f344f83a2da5fad36dd/notes/note-sparse-root-bounds/paper/sparse-root-bounds.tex) · [hedanbaomi’s eight-root construction, L-gct-261](https://github.com/open-goat/pequalnp-proofs/pull/13871) · [NathanNT’s assessment of the upper bound](https://github.com/open-goat/pequalnp-proofs/discussions/27603#discussioncomment-19947062)

## Proof

Expanding the expression gives at most ten terms, so Descartes’ rule of signs alone leaves room for nine positive roots. The nine product coefficients come from a three-by-three table. In each two-by-two rectangle its diagonal products agree. The proof assumes nine positive roots, repeatedly applies Rolle’s theorem to the exponential sum obtained by substituting `x = exp(t)`, and derives inequalities incompatible with those rectangle identities. It handles coincident exponents and zero coefficients. [Proof source](EightPositiveRoots.lean) · [Original proof and replay](https://github.com/sarveshkapre/pequalnp-proofs/tree/03b10d06c8c7b5e7338a137be5946515b4303258/notes/circuit-field-notes/sparse-roots)

## Formal statement and verification

Palomar’s comparison target is `SparseRootBound.eight_positive_roots`. Its conclusion counts the positive elements of the finite set of roots. Repeated roots contribute once. The hypothesis that the polynomial is nonzero appears explicitly. The comparison covers the upper bound. The matching construction has its own proof and author in the source linked above. [Challenge](Challenge.lean) · [Solution](Solution.lean) · [Comparator configuration](comparator.json)

With the pinned Lean and Mathlib versions, run `lake exe cache get` and `lake build`. The included GitHub Actions workflow runs Palomar’s full mechanical preflight, including Comparator and its independent kernel check, on a pinned commit. The proof stores intermediate tables of integer coefficients for the largest sign checks. Lean verifies each table against the arithmetic operation that produced it, then checks the signs of the final coefficients. Its module header and visibility are adapted from the earlier public proof by Sarvesh Kapre with OpenAI Codex. [Workflow](.github/workflows/palomar.yml) · [Attribution and review disclosures](formalization.yaml)
