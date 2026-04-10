# Product Requirements Document

## Problem Statement

Formalize the Universal Approximation Theorem in Lean 4 and create an interactive web-based proof presentation, demonstrating mastery across the three course pillars: Learning Theory, Formal Proof, and Presentation.

## Target User

- **Course instructor** — Grading project deliverables (40% of course grade)
- **Peers** — Workshop feedback and collaboration
- **Portfolio reviewers** — Both ML/AI research and software engineering audiences

## Core Workflows

1. **Paper proof study** — Read UAT literature, write human-readable proof, decompose into lemmas
2. **Lean formalization** — Translate proof into Lean 4 with Mathlib, iterative `lake build` verification
3. **Web presentation** — Build interactive Astro site, deploy to GitHub Pages
4. **AI workflow documentation** — Track and refine AI collaboration throughout the quarter

## In-Scope Features

- Lean 4 proof of UAT (or scoped lemma if full theorem too ambitious)
- Astro web presentation with paper proof / Lean code side-by-side toggle
- Interactive lemma dependency graph (D3)
- KaTeX math rendering throughout
- AI workflow artifacts (CLAUDE.md, AGENTS.md, skills, session logs, evolution narrative)
- Weekly homework submissions in `hw/hwN/` directories

## Strictly Out-of-Scope

- Implementing neural networks for training or inference
- General-purpose proof presentation framework or library
- Mobile application
- Automated grading or testing infrastructure
- Support for proof assistants other than Lean 4
