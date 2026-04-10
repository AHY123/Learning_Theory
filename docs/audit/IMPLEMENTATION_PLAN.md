# Implementation Plan

## Phase 0: Repository Setup (Week 2) — CURRENT

- [x] 0.1 Update README.md with name and project description
- [x] 0.2 Create CLAUDE.md + AGENTS.md
- [x] 0.3 Update .gitignore for Python + Lean + Node + LaTeX
- [x] 0.4 Create directory structure
- [x] 0.5 Create canonical docs in docs/audit/
- [x] 0.6 Initialize progress.txt + lessons.md
- [x] 0.7 Initialize uv Python environment
- [x] 0.8 Initial commit and push

## Phase 1: Lean Setup (Week 3, starting ~Apr 16)

- [ ] 1.1 Install elan + Lean 4
- [ ] 1.2 Complete Lean 4 tutorials (Natural Number Game, TPIL chapters 1-4)
- [ ] 1.3 `lake init` in lean/
- [ ] 1.4 Add Mathlib dependency, verify `lake build`
- [ ] 1.5 Write Basic.lean — neural network definitions
- [ ] 1.6 Write UAT theorem statement with `sorry`

## Phase 2: Paper Proof Study (Weeks 3-4)

- [ ] 2.1 Read Cybenko (1989) and/or Hornik (1991)
- [ ] 2.2 Decide UAT version (Width vs Depth)
- [ ] 2.3 Write docs/paper_proof.md — complete human-readable proof
- [ ] 2.4 Create docs/formalization_plan.md — map lemmas to Lean modules

## Phase 3: Lean Formalization (Weeks 4-8)

- [ ] 3.1 Formalize prerequisites in Topology.lean
- [ ] 3.2 Formalize core lemmas in Approximation.lean
- [ ] 3.3 Complete main theorem in UniversalApproximation.lean
- [ ] 3.4 Remove all `sorry` — full `lake build` with no warnings

## Phase 4: Web Presentation (Weeks 6-9)

- [ ] 4.1 Initialize Astro project in presentation/
- [ ] 4.2 Set up KaTeX, Shiki, base layout
- [ ] 4.3 Create ProofBlock, MathBlock, LeanCode components
- [ ] 4.4 Write theorem statement and proof overview pages
- [ ] 4.5 Write step-by-step proof walkthrough pages
- [ ] 4.6 Build lemma dependency graph with D3
- [ ] 4.7 Deploy to GitHub Pages

## Phase 5: Polish and Submit (Weeks 9-10)

- [ ] 5.1 Iterate based on workshop feedback
- [ ] 5.2 Finalize AI workflow documentation (evolution.md, session logs)
- [ ] 5.3 Polish README for portfolio
- [ ] 5.4 Final `lake build` verification
- [ ] 5.5 Final presentation deployment
