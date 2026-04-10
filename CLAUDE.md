# CLAUDE.md — DSC 190/291 Learning Theory

## Course Context

- **Course**: DSC 190/291 Topics in Learning Theory, UCSD Spring 2026
- **Instructor**: Prof. Tianhao Wang
- **Three Pillars**: Learning Theory, Formal Proof (Lean 4), Presentation
- **Project**: Formalize the Universal Approximation Theorem in Lean 4 + interactive web presentation
- **Course Website**: https://teach-learning-theory.tianhaowang.com/

## CRITICAL WORKFLOW

1. Read `progress.txt` and `lessons.md` at session start.
2. Update `progress.txt` after every completed sub-task.
3. Update `lessons.md` immediately after any user correction.
4. Obey all `.md` reference files.

## Repository Structure

- `docs/audit/` — Canonical reference docs (PRD, specs, implementation plan). Source of truth for project scope and tech stack.
- `hw/hwN/` — Homework submissions. Each has its own `hwN_plan.md`.
- `lean/` — Lean 4 project (self-contained, `lake build` must work independently).
- `presentation/` — Astro web presentation (self-contained, `npm run dev` must work independently).
- `course_content/` — Instructor-provided slides, assignments, workshop materials. Reference only.
- `ai_workflow/` — Skills, session logs, evolution narrative.

## Tech Stack

- **Homework**: Python (uv), numpy, matplotlib, LaTeX (MacTeX)
- **Formal Proof**: Lean 4 + Mathlib4 (coming Weeks 2-3)
- **Presentation**: Astro + KaTeX + D3.js + Shiki (coming Weeks 6+)
- **Deployment**: GitHub Pages

## Naming Conventions

- **Python files**: `snake_case.py`
- **Lean files**: `PascalCase.lean` (Mathlib convention)
- **Web pages**: `kebab-case.astro`
- **Web components**: `PascalCase.astro`
- **Homework dirs**: `hw/hw1/`, `hw/hw2/`, etc.
- **Docs**: `snake_case.md`

## Git Workflow

- **Branching**: One branch per homework or project milestone
- **Commits**: Conventional commits (`feat:`, `fix:`, `docs:`, `chore:`)
- **Never commit**: `build/`, `.lake/`, `node_modules/`, `dist/`, `__pycache__/`, `.venv/`, `course_content/*` (except its README)

## Code Quality

- Write tests for all code
- Run tests before marking work complete
- Explanations should complement the code — don't just write code, explain what it does and why
- For Lean: run `lake build` after every change, use `sorry` for WIP proofs

## AI Usage

AI is a collaborator, not an oracle. Verification responsibility is the student's. Document notable AI interactions for the graded AI workflow deliverable.
