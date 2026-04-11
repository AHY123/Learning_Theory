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
5. After completing any step or task, remind the user what's next by referencing `progress.txt` and `docs/audit/IMPLEMENTATION_PLAN.md`.
6. Spawn a review sub-agent after every meaningful step (see "Review Protocol" below).

## Review Protocol

Before reporting a meaningful step as complete, spawn a sub-agent to independently review the work. This catches mistakes the main agent might miss due to tunnel vision.

### What counts as a "meaningful step"

Review is REQUIRED after:
- Finishing a LaTeX document or major section (e.g., a proof, a template)
- Completing a Jupyter notebook experiment or the full implementation of an algorithm
- Finishing a markdown document (reports, plans, style guides)
- Any multi-file change that touches the workflow, style guides, or canonical docs
- Before marking a homework part as done

Review is NOT needed for:
- Trivial edits (typo fixes, whitespace, renaming)
- In-progress drafts the user is actively shaping
- Single-line config changes

### How to invoke

Use the `Agent` tool with one of these `subagent_type` values (these are **Agent tool subagent types**, NOT Skills):
- `feature-dev:code-reviewer` — for code, LaTeX, and notebook reviews (bug/logic/style focus)
- `superpowers:code-reviewer` — for plan/standards alignment and multi-file changes

The review prompt must include:
- What file(s) were changed and their paths
- What the step was supposed to accomplish
- Which style guide or spec applies (e.g., `hw/translation_style.md`, `hw/solution_style.md`)
- Any specific concerns to investigate (math correctness, compilation, style compliance)

Ask the reviewer to report in under 200 words: issues found (if any) + severity.

### What to do with review findings

- **Blocking issues** (math errors, compilation failures, style violations): Fix before reporting done.
- **Minor issues** (wording, polish): Fix if quick, otherwise note in the summary to the user.
- **False positives**: Push back with reasoning, don't blindly implement review suggestions.

### Fallback when reviewer is unavailable

If the named sub-agent fails or is unavailable, do a self-review pass against the relevant style guide and note in the summary to the user that an automated review was not performed.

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

## Homework Workflow

Every homework follows a 5-phase process. The goal is understanding, not just answers.

**Format per part type**: Use the format natural to each part — LaTeX for pure math, Jupyter for code, Markdown for writing. All outputs convert to HTML/PDF for a unified submission.

### Phase 1: Translation Doc
- Create `hw/hwN/hwN_translation.tex` using the style defined in `hw/translation_style.md`
- Two-column layout: left = original questions, right = annotations (connected by labeled tags)
- Annotation types: "In Plain Language" (green), "Key Insight" (blue), "Prerequisite" (purple), "Deliverables" (gold)
- Covers ALL parts of the HW in one polished document
- Compile to PDF. Student confirms understanding before moving to Phase 2.
- See `hw/hw1/hw1_translation.tex` as the canonical example

### Phase 2: Working Solutions
- Style guide: `hw/solution_style.md` — narrative blog/report, NOT "Problem 1 / Answer"
- Format varies by part type:
  - **Theory** → LaTeX (`.tex`): proofs, derivations, mathematical arguments
  - **Code** → Jupyter notebook (`.ipynb`): implementation with interleaved markdown explanations
  - **Writing** → Markdown (`.md`): reports, reflections
- Student develops and writes solutions in their own words
- See `hw/hw1/` for canonical examples of each format

### Phase 3: Review & Check
- AI reviews solutions, flags issues (logic gaps, errors, missing justification)
- Student and AI discuss — student makes final call

### Phase 4: Compile
- LaTeX → PDF (or HTML via pandoc/make4ht)
- Notebook → HTML export
- Markdown → HTML render
- Combine all parts into single PDF for Gradescope submission

### Phase 5: Publish
- Commit and push all deliverables

## AI Usage

AI is a collaborator, not an oracle. Verification responsibility is the student's. Document notable AI interactions for the graded AI workflow deliverable.
