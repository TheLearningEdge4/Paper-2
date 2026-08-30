# Project Definition

Use this file for stable, project-level information. Replace placeholders only when the information is known; do not infer missing details.

## Research question

Can the nonzero limiting-price hypothesis used in Proposition 4.3 be derived from economically interpretable conditions along finite-state Cass equilibria in the paper's countable-state incomplete-market model? If so, which conditions are sufficient, and do they guarantee:

1. one nonzero cluster point for one admissible equilibrium selection;
2. at least one nonzero cluster point for every admissible selection; or
3. that every cluster point of every admissible selection is nonzero?

The normalization, topology, selection, subsequence, and cluster-point quantifiers are part of the question and must be stated explicitly.

## Intended contribution

Develop and test a theorem-and-counterexample ladder that replaces, where possible, the assumed nonzero limiting price in Proposition 4.3 with explicit sufficient conditions. The project will identify the exact quantifiers, normalization, and topology; isolate the fixed-block and tail controls required by the limiting-budget argument; and determine which version of Proposition 4.3 remains valid.

This is the intended contribution, not an established theorem.

## Scope

### In scope

- The source paper's countable-state incomplete-market model and Proposition 4.3.
- Finite-state truncations and admissible Cass-equilibrium selections.
- Price normalization and product-topology cluster behavior.
- Date-zero and fixed-finite-block price anchors.
- Truncation feasibility, tail safety, and the limiting-budget and optimality steps needed for Proposition 4.3.
- Candidate conditions involving marginal-utility control, state weights, fixed-state positive wealth, and asset returns.
- Counterexamples that distinguish one selection from every selection, one nonzero cluster point from every cluster point, and a fixed-block anchor from a moving-block floor.
- Proposition 3.5 only when it is a dependency of Proposition 4.3 or the subject of a clearly separated secondary audit.

### Out of scope for this phase

- Claiming that Proposition 4.3 has already been extended.
- Claims that any proposed condition is necessary, weakest, sharp, or primitive before that classification is proved.
- General infinite-dimensional market models beyond the source model.
- Ambiguity/MEU extensions, Arrow-Debreu pseudo-interior equivalence, and other portability projects.
- Empirical, calibration, or computational work.
- Journal-placement or novelty claims.

## Core objects and definitions

The notation below records the current research roles. Every symbol and normalization must be checked against the source before it is used in a theorem statement.

- **\(S\):** the finite-state truncation level, with the limiting analysis taken along \(S \to \infty\).
- **Admissible Cass-equilibrium selection:** one equilibrium chosen for each truncation level. Existence of one useful selection and a result for every selection are different claims.
- **\(p^*(S)\):** the normalized finite-economy commodity-price system, subject to confirmation of the source normalization.
- **\(p_0^*(S)\):** the date-zero price block used in the candidate anchor
  \[
  \inf_S \lVert p_0^*(S) \rVert > 0.
  \]
- **\(p_{\tau\ell}^*(S)\):** a state-commodity price coordinate. A uniform moving-block floor over all \(0 \leq \tau \leq S\) and commodities \(\ell\) is a separate, stronger proof obligation and may be incompatible with some aggregate normalizations.
- **\(q^S\) and \(\bar q\):** finite-economy asset/security prices and a candidate limit, where the exact source notation, normalization, and mode of convergence remain to be verified.
- **Product-topology cluster point:** a subsequential coordinatewise limit. Its existence, its nonzeroness, and convergence in \(\ell^1\) are separate issues.
- **\(\lambda\) and \(\alpha^1\):** positive state-weight objects appearing in the current candidate condition
  \[
  \sup_\tau \frac{\alpha_\tau^1}{\lambda_\tau} < \infty.
  \]
  Their exact economic and mathematical roles require source verification.
- **Marginal-utility control and fixed-state positive wealth:** current candidate conditions. They must be formally defined and classified before being called primitive.
- **\(R_\tau\) and a finite independent-return block:** return objects used in the representation-selection argument, subject to the source assumptions.
- **\(\mu=c\alpha^1+\nu\):** a reconstructed representation device, with \(c>0\) and \(\nu\) nonnegative and finitely supported. It is not treated as a source theorem until checked against exact source locations.
- **\(NZ_C\):** a working label for the desired non-vanishing-price property. Its selection and cluster-point quantifiers are not yet fixed.
- **\(UB'(P)\):** a working label for a uniform-bound condition whose exact statement and role remain to be source-locked.
- **Truncation feasibility, limiting budgets, and tail safety:** distinct proof obligations needed to carry finite-economy equilibrium conditions to the countable-state limit.

## Main claims or conjectures

All statements in this section are **UNVERIFIED**.

Let \(A\) denote the current candidate condition package: marginal-utility control, \(\sup_\tau(\alpha_\tau^1/\lambda_\tau)<\infty\), fixed-state positive wealth, all source prerequisites, and a fixed price normalization. Each component of \(A\) still requires a formal definition and audit.

### Baseline conjecture — weak existential result

For every economy satisfying \(A\), there exists an admissible Cass-equilibrium selection and a subsequence of its normalized prices that converges in the product topology to a nonzero limit.

**Status:** UNVERIFIED. It is also unresolved whether this quantifier is sufficient for the intended use of Proposition 4.3.

### Intermediate conjecture — current theorem candidate

For every economy satisfying \(A\), every admissible Cass-equilibrium selection has at least one subsequence whose normalized prices converge in the product topology to a nonzero limit.

**Status:** UNVERIFIED. The price-anchor and compactness/subsequence obligations remain open.

### Strong conjecture — cluster-robust result

Under strengthened and explicitly stated uniform conditions, every admissible selection has a nonempty product-topology cluster set and every cluster point is nonzero, preferably certified by a uniform date-zero or fixed-finite-block anchor.

**Status:** UNVERIFIED and exposed to counterexample risk.

Even the strong non-vanishing statement would not by itself prove the intended extension. The truncation-feasibility, limiting-budget, limit-optimality, and Cass-to-standard-equilibrium steps must also be verified before the conclusion of Proposition 4.3 can be invoked without its separate nonzero-price assumption.

## Methods

- Source-locked reconstruction of the relevant definitions, propositions, claims, and displayed equations.
- A claim-assumption-proof-obligation ledger with explicit quantifiers and dependency links.
- Finite-economy normalization, KKT, first-order-condition, and budget-binding analysis.
- Compactness and subsequence arguments with product and \(\ell^1\) convergence kept distinct.
- Counterexample tests for moving price mass, unbounded competitors, moving-state budget failure, marginal-utility degeneration, and state-weight degeneration.
- Bounded repair: if a proposed lemma fails, identify the weakest missing condition before strengthening the theorem.

## Evidence and source requirements

- Register the base paper and supporting papers in [sources/README.md](sources/README.md) before treating this document as a source-backed theorem record.
- Cite exact source locations for every imported definition, assumption, proposition, claim, and equation.
- Keep the statuses **source-verified**, **reconstructed**, **proved**, **conjectured**, and **refuted** separate.
- Do not promote a reconstructed argument to **proved** until every load-bearing assumption and quantifier has been checked.
- Require either a complete proof or an explicit counterexample outcome for each anchor or floor claim.

## Deliverables

- A source-claim and assumption ledger for Proposition 4.3 and its dependencies.
- A proof-obligation dependency map and component-wise verification status.
- A formal theorem ladder with exact normalization, topology, selection, subsequence, and cluster-point quantifiers.
- A proof or counterexample for the date-zero anchor and any proposed moving-block or tail-safety estimate.
- A counterexample matrix for failed weakenings.
- A corrected extension statement only if the full limiting argument closes.

## First verifiable research task

Fix the source normalization and quantifiers, complete the S-FIN prerequisite check—Definition 3.2; Lemma 3.1; Propositions 3.3–3.4; Remark 3.2; Claim B.8; and equations (43)–(45)—and then prove or refute the date-zero anchor
\[
\inf_S \lVert p_0^*(S) \rVert > 0
\]
for the stated class of admissible selections under \(A\).

If the anchor fails, construct a counterexample and identify the weakest missing condition. Do not advance to a moving-block floor until the normalization and the date-zero anchor are resolved.

## Open decisions

- [x] State the research question.
- [x] Define the intended contribution.
- [x] Set the initial scope.
- [x] Identify the first verifiable research task.
- [ ] Source-lock the finite-economy normalization and prerequisite results.
- [ ] Formally define and classify every component of \(A\).
- [ ] Determine the strongest defensible selection and cluster-point quantifiers.
- [ ] Decide whether a moving-block floor is needed or a weaker tail-safety estimate is sufficient.
