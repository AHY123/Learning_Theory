# Presentation Specification

## Goal

Interactive web-based proof walkthrough that bridges paper proof and Lean formalization. Machine-verified correctness + human-readable explanations.

## Framework

**Astro** — Static site generator, zero JS by default, islands for interactivity.

## Pages

| Page | Purpose |
|------|---------|
| `index.astro` | Landing / table of contents |
| `theorem.astro` | Main theorem statement + intuition |
| `proof/overview.astro` | Proof roadmap with interactive dependency graph |
| `proof/step-N.astro` | Step-by-step proof walkthrough |
| `lean.astro` | Lean formalization walkthrough |
| `references.astro` | Bibliography |

## Components

| Component | Purpose |
|-----------|---------|
| `ProofBlock` | Theorem/Lemma/Definition callout boxes. Colors: blue (Definition), gold (Theorem), green (Lemma) |
| `LeanCode` | Side-by-side paper proof / Lean code toggle. Left: LaTeX proof step. Right: Lean with syntax highlighting |
| `DependencyGraph` | D3-powered interactive DAG of lemma dependencies. Clickable nodes link to proof step pages |
| `MathBlock` | KaTeX-rendered math display |
| `StepNavigator` | Previous/next step navigation |

## Design Language

Match the course website aesthetic:
- Serif headings (Newsreader or similar)
- Sans-serif body (DM Sans or similar)
- Warm sand backgrounds for theorem blocks
- Color-coded left borders for proof blocks

## Deployment

GitHub Pages via `astro build`. Auto-deploy from main branch via GitHub Actions.
