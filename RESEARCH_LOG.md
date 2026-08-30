# Research Log

Record progress chronologically. Keep observations, interpretations, conjectures, and decisions distinguishable.

## Entry template

### YYYY-MM-DD — Short title

**Objective:**  
_TBD._

**Work completed:**  
_TBD._

**Evidence or sources:**  
_TBD._

**Decisions:**  
_TBD._

**Open questions:**  
_TBD._

**Next actions:**

- [ ] _TBD._

---

## 2026-08-30 — Repository initialization

**Objective:**  
Create a minimal, usable research workspace without adding unsupported project details.

**Work completed:**

- Normalized `README.md` from UTF-16 LE to UTF-8 with LF line endings.
- Added neutral files for project definition, research logging, and source tracking.
- Added repository-wide text and ignore rules.

**Evidence or sources:**  
The initial repository contained one commit and a single 24-byte `README.md` whose intended heading was `# Paper-2`.

**Decisions:**  
Leave the research question, contribution, scope, methods, and deliverables explicitly undecided.

**Open questions:**  
See [PROJECT.md](PROJECT.md).

**Next actions:**

- [x] Complete the first known fields in `PROJECT.md`.
- [ ] Register the first source in `sources/README.md`.
- [x] Define one verifiable research task.

## 2026-08-30 — Define the Proposition 4.3 research program

**Objective:**  
Record the established Paper-2 program without turning working hypotheses into result claims.

**Work completed:**

- Defined the central question: derive, if possible, the nonzero limiting-price hypothesis in Proposition 4.3 from economically interpretable conditions.
- Set the initial scope around finite-state Cass equilibria, price normalization, cluster behavior, fixed-block anchors, tail controls, and the limiting-budget argument.
- Recorded the main objects and current candidate condition package, with source-verification warnings.
- Added baseline, intermediate, and strong conjectures as an explicit quantifier ladder.
- Chose the S-FIN source check and date-zero anchor T1 as the first verifiable task.
- Aligned `README.md` with the active research program.

**Evidence or sources:**  
The established project record identifies Proposition 4.3 as the primary target; Proposition 3.5 as a secondary dependency/audit; and the price-anchor, moving-block, truncation-feasibility, and limiting-budget steps as open proof obligations. No source has yet been registered in this repository, so this entry records the research charter rather than source verification.

**Decisions:**

- Treat every conjecture as **UNVERIFIED**.
- Preserve the distinctions between one and every equilibrium selection, one and every cluster point, product and (ell^1) convergence, and a fixed-block anchor and a moving-block floor.
- Keep the moving-block floor as a separate proof obligation until its compatibility with price normalization is checked.
- Do not claim that Proposition 4.3 has been extended.

**Open questions:**

- What is the exact source normalization for the finite-economy prices?
- Which candidate conditions can be formally classified as primitive?
- Does the candidate package imply the date-zero anchor for every admissible selection?
- Is a moving-block floor actually required, or is a weaker tail-safety estimate sufficient?
- Which non-vanishing quantifier is sufficient for the original conclusion of Proposition 4.3?

**Next actions:**

- [ ] Register and source-lock the base paper and the exact prerequisite locations.
- [ ] Complete the S-FIN checklist for Definition 3.2; Lemma 3.1; Propositions 3.3–3.4; Remark 3.2; Claim B.8; and equations (43)–(45).
- [ ] Prove or refute (inf_S lVert p_0^*(S) Vert>0) under the formally stated candidate package.
- [ ] If the anchor fails, construct a counterexample and identify the weakest missing condition.
