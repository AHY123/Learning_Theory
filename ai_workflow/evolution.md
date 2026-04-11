# AI Workflow Evolution

This document tracks how our AI collaboration process evolves over the quarter.

## Week 2 — Initial Setup (2026-04-10)

**Tools**: Claude Code via Cursor IDE

**What we did**: Used Claude Code to scaffold the entire project repository — directory structure, canonical reference docs, CLAUDE.md, AGENTS.md, and homework planning.

**What worked**:
- Blueprint-style interrogation to map out the full project before writing any code
- Separating canonical project docs from homework-specific details
- Locking in workflow decisions (git branching, commit style, verification approach) upfront

**What to refine**:
- TBD — will update after first real coding session (HW1)

## Week 2 — HW1 Workflow Design (2026-04-10)

**Tools**: Claude Code via Cursor IDE

**What we did**: Designed a 5-phase homework workflow (Translation → Working Solutions → Review → Compile → Publish) and iterated on the LaTeX style for the translation document.

**Notable AI interactions**:

1. **HW workflow (collaborative design)**: AI proposed the 5-phase structure; user shaped specifics through multiple rounds — format per part type (LaTeX for theory, Jupyter for code, Markdown for writing), the translation doc concept, and the blog-style solution format.

2. **LaTeX style iteration (rejected → modified → accepted)**:
   - *Attempt 1*: Tufte-style (`tufte-handout`) — user liked the left/right annotation concept but wanted denser layout
   - *Attempt 2*: Compact two-column (`extarticle` + `twocolumn`) — user wanted to keep the annotation layout, not pure two-column
   - *Attempt 3*: Hybrid Tufte + `tcolorbox` — packages conflicted, margin boxes overlapped
   - *Attempt 4*: `paracol` + `extarticle` + `tcolorbox` — clean two-column with no conflicts
   - *Refinement*: User caught 8pt font looking squashed → bumped to 9pt with `\linespread{1.05}`
   - *Refinement*: User noted left/right content hard to match → added labeled tags (`\lbl{a}`, `\lbl{b}`, ...) and a column separator rule

3. **README correction (rejected)**: AI titled the README as if repo was only about the UAT project. User flagged it — repo is for all course work. Rewritten to frame as full course repository.

**What worked**:
- Iterating on the LaTeX style through visual feedback (user reviewing PDFs)
- The `paracol` solution for two-column annotation layout — avoids Tufte/tcolorbox conflicts
- Labeled tags to connect left and right columns

4. **Label placement iteration**:
   - Labels initially placed outside/before boxes — user wanted them inside the title bar on the right side
   - Tikz `\lbl` command inside `attach boxed title to top left` didn't render at all (silent failure)
   - Fix: use inline title bar (not detached), create separate `\titlelbl` command using `\colorbox` (pure text, no tikz) for inside titles
   - Tikz `\lbl` still used in left column where it works fine

5. **Header clipping**: 0.4in top margin too tight for `fancyhdr` — header text clipped at page top. Fixed with `top=0.7in`, `headheight=14pt`, `headsep=8pt`.

**What worked**:
- Iterating on the LaTeX style through visual feedback (user reviewing PDFs)
- The `paracol` solution for two-column annotation layout — avoids Tufte/tcolorbox conflicts
- Labeled tags to connect left and right columns
- Splitting label commands: tikz for left column, `\colorbox` for right column tcolorbox titles

**What to refine**:
- Translation doc style is now finalized in `hw/translation_style.md` — reuse for future HWs

## Week 2 — Working Solution Templates (2026-04-10)

**What we did**: Created Phase 2 templates for HW1 — LaTeX for theory (Part B), Jupyter notebook for code (Part C), Markdown for AI report (Part D). Documented the style in `hw/solution_style.md`.

**Key decisions**:
- Theory solutions use single-column `extarticle` (wider margins than translation doc) with narrative sections, tcolorbox for definitions/theorems
- Notebook alternates markdown narrative with code cells — never two code cells without explanation
- All formats follow "blog/report" style, not "Problem/Answer"

**Artifacts created**:
- `hw/solution_style.md` — style guide for all three formats
- `hw/hw1/hw1_solutions.tex` — LaTeX template with narrative sections
- `hw/hw1/perceptron.ipynb` — Jupyter template with experiment structure
- `hw/hw1/ai_usage_report.md` — Markdown template with section prompts

## Week 2 — Review Protocol Added (2026-04-10)

**What we did**: Added a "Review Protocol" to `CLAUDE.md` — after every meaningful step, spawn a sub-agent to double-check the work before reporting it done.

**Why**: The main agent often misses issues due to tunnel vision. An independent reviewer catches math errors, style violations, compilation failures, and spec drift. Especially important given how much iteration the LaTeX style went through.

**Rules**:
- Trigger: finishing a LaTeX doc, a notebook experiment, a markdown report, or any multi-file change to workflow/canonical docs
- Skip for: trivial edits, in-progress drafts, single-line configs
- Agent type: `feature-dev:code-reviewer` for code/LaTeX/notebooks, `superpowers:code-reviewer` for plan/standards alignment
- Reviewer reports issues + severity in under 200 words
- Main agent fixes blocking issues, pushes back on false positives

## Week 2 — HW1 Solutions: Part B + C + D (2026-04-11)

**What we did**: Filled in all of HW1 Part B (theory), Part C (code + experiments), and Part D (AI usage report), then compiled everything into a single submission PDF (`hw1_submission.pdf`, 17 pages). Worked question-by-question in a tight iterative loop: Claude drafts, user reviews in chat, we adjust.

### Notable AI interactions

1. **Part B prose iteration (rejected → modified → accepted)**:
   - *Attempt 1 — verbose*: First draft framed each sub-question with a paragraph of motivation before stating the math. User said "Just answer the question directly."
   - *Attempt 2 — too casual*: Swung too far, ended up with "That's the whole thing" / "So far so good" / "Not surprising" — reads like a blog. User said "slightly more formal."
   - *Attempt 3 — landed*: Compact but still-formal voice, first-person where it reads naturally, numbered deliverables each tagged with what they answer.
   - Same pattern repeated for the Part C notebook markdown cells.

2. **Explicit deliverable framing (correction)**:
   - User: "For each question, be explicit about what it's answering. For B.2 I'm not seeing how you did the linearly-separable thing."
   - Fix: added an italicized question restatement at the top of each B section, and numbered each deliverable (`(1) Feature map`, `(2) Unit vector`, `(3) Linear separability with margin ≥ Δ/√2`, etc.). Now each sub-part maps 1-to-1 with the rubric.

3. **Experiment 3 push-back (the most substantive collaboration)**:
   - First draft of the C.4 discussion said "the empirical curve isn't flat, and at high d the average case approaches but never exceeds the bound." Technically consistent with the data, but shallow.
   - User: "Double check — is it not that there is simply no relationship?"
   - Re-ran with 20 trials/dim. Data actually shows a clean **two-regime structure**: monotonic growth from d=2 (M≈5) to d≈100 (M≈40), then plateau from d=100 to d=500 (means 40.5 / 44.0 / 41.0, within one std). Stds of 2-4 vs mean gaps of 30+ = ~13-sigma gap from d=2 to d=100, not noise.
   - Chased the mechanism: at d=2, rejection sampling keeps 87% of candidates with mean survivor margin 0.48 (easy zone). At d=500, keeps only 2.5% with mean survivor margin 0.115, right at γ=0.1. Once d is large enough that essentially all survivors sit in the thin boundary shell, the problem can't get any harder — hence the plateau.
   - Rewrote the discussion to describe both regimes and the concrete rejection-sampling mechanism. **Substantially better answer than the first pass — this is exactly the kind of push-back/re-examination loop the AI workflow rubric is looking for.**

4. **Dogfooding the review protocol**:
   - After finishing Part B and C, spawned `feature-dev:code-reviewer` per the protocol we'd just added. Reviewer caught one blocker: the B.1 statement `|G| = ⌈1/Δ⌉` was wrong (counterexample: Δ=0.3 gives 3 grid points, not 4). Correct exact formula is `⌊1/Δ + 1/2⌋`, but the cleanest fix is the upper bound `|G| ≤ ⌈1/Δ⌉`, which is all the Halving argument needs. Fixed, recompiled.
   - Reviewer also flagged runtime risk on C.5 (γ down to 0.001 in d=20). Empirically ~26s full-notebook execution on this machine, acceptable.

5. **KaTeX `\ip` macro error (caught by user at render time)**:
   - Used `\ip{w^*}{w_t}` in the C.3 and C.4 discussion markdown cells. This worked in the LaTeX source because the macro was defined in the `.tex` preamble, but Jupyter renders markdown math via KaTeX, which doesn't see custom LaTeX macros. User sent a screenshot of "ParseError: Undefined control sequence \ip". Replaced with literal `\langle w^*, w_t \rangle`. **Lesson added to `lessons.md`.**

### Compile pipeline (Phase 4)

- **Part B**: `pdflatex hw1_solutions.tex` — 2 pages
- **Part C**: `jupyter execute --inplace perceptron.ipynb` to run all cells (26s), then `JUPYTER_CONFIG_DIR=/tmp/empty_jupyter_config jupyter nbconvert --to pdf perceptron.ipynb` to convert. Needed the empty config override because user's global `~/.jupyter/jupyter_nbconvert_config.json` references `jupyter_contrib_nbextensions`, which isn't installed in this project's venv. 13 pages.
- **Part D**: `pandoc ai_usage_report.md -o ai_usage_report.pdf --pdf-engine=xelatex -V geometry:margin=1in -V fontsize=11pt`. Had to rewrite two `≥`/`≤` Unicode characters in inline code spans because the default `lmmono10-regular` font doesn't carry them. 2 pages.
- **Merge**: `pdfunite hw1_solutions.pdf perceptron.pdf ai_usage_report.pdf hw1_submission.pdf`. 17 pages total.

### AI usage report (Part D) — accuracy audit

The Part D report went through multiple "who actually did what" corrections. Initial drafts claimed things like "I re-derived the math by hand", "I ran each cell in a scratch session", "I wrote four explicit assertions" — all of which attributed Claude's actions to the user. User flagged each one and we reframed to honest collaborative language:

- "I re-derived the math by hand" → "I worked through each proof in a question-and-answer mode — asking Claude why a particular step followed, where the buffer-zone assumption was being used, why a constant came out to √2 instead of 2 — until I was confident I could explain the argument myself."
- "I hand-traced the Perceptron update rule" → "To make sure the code was doing what it was supposed to, we sprinkled in print statements... and I reviewed those outputs in the chat."
- "AI drafted X" → "We drafted X together, in the same iterative mode."

**Lesson**: the first instinct when writing an AI usage report is to attribute action verbs to the user (because "I did X" reads stronger than "I watched AI do X"). That's a trap. The honest frame is collaborative — "we worked through it together" — and graders will read false attributions as worse than an accurate "I directed Claude and reviewed the output."
