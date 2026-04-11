# Lessons Learned — DSC 190/291 Learning Theory

Record corrections, surprises, and key learnings here. Updated immediately after any user correction or notable discovery.

## 2026-04-10 — Initial Setup

- Canonical project docs belong in `docs/audit/`, not at repo root. Homework details go in `hwN/hwN_plan.md`. Keep them separate.
- Don't rush to execute — set context and priorities first, work through tasks collaboratively.
- Only ask questions whose answers actually change what you'll do.
- `tufte-handout` + `tcolorbox` don't mix — margin notes overlap with boxes. Use `paracol` for two-column annotation layouts instead.
- 8pt font with tight spacing looks vertically squashed. Use 9pt + `\linespread{1.05}`.
- When two columns have related content, add visual connectors (labeled tags, column rules) so the reader can match left to right.

## 2026-04-11 — HW1 Solution Work

- **Always state the question explicitly before answering.** First pass at Part B had the math but not the problem statement; the user had to ask "what question is this answering?" Now every section opens with an italicized restatement of the deliverables, which also makes it easy to map solutions to the rubric.
- **Prose tone needs multiple passes.** Dense academic → too casual → landed on "slightly formal first-person, no colloquialisms". The middle casual pass was needed to break the textbook tone before dialing back.
- **Don't write conclusions before checking the data.** First Experiment 3 discussion hand-waved that "average case approaches worst case". User pushed back: "is there actually a relationship or is it just noise?" Re-running with 20 trials/dim revealed a real two-regime story (monotonic growth for d ≤ 100, plateau for d ≥ 100) with a concrete rejection-sampling mechanism that the first pass missed entirely. **Lesson: run stats before writing interpretation; always check if observed pattern survives wider error bars.**
- **Custom LaTeX macros don't cross over to Jupyter markdown.** `\ip{a}{b}` worked in `hw1_solutions.tex` (defined in preamble) but caused KaTeX parse errors in the notebook. Use standard LaTeX commands only in `.ipynb` markdown cells.
- **The review sub-agent pays for itself.** `feature-dev:code-reviewer` caught that `|G| = ⌈1/Δ⌉` was false (Δ = 0.3 gives 3 grid points, not 4). Main-agent tunnel vision would have missed this. Review protocol (CLAUDE.md) is doing real work.
- **Watch for global jupyter config breaking the venv.** `~/.jupyter/jupyter_nbconvert_config.json` referenced `jupyter_contrib_nbextensions` which wasn't in this project's venv, breaking `nbconvert --to pdf`. Workaround: `JUPYTER_CONFIG_DIR=/tmp/empty_jupyter_config jupyter nbconvert ...`. Don't touch the user's global config without explicit permission.
- **Pandoc default monofont (lmmono10) lacks common Unicode math symbols** (≥, ≤, →). For markdown → PDF via xelatex, either swap fonts or rewrite inline code to avoid those glyphs.
- **"We did X together" vs "I did X" matters in graded reports.** The AI usage report went through several accuracy passes: I originally wrote claims like "I re-derived the math by hand" and "I ran each cell in a scratch session" which attributed actions to the user that were actually Claude's. Reframed to honest collaborative language ("we worked through it in a question-and-answer loop") only after user flagged each instance.
