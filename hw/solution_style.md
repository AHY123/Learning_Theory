# Working Solution Style Guide

Defines the style for Phase 2 "Working Solutions" — where the student develops answers. See `hw/hw1/` for canonical examples.

## General Principles

- **Narrative flow**: Read like a blog post or informal research report, not "Problem 1 / Answer"
- **Descriptive section titles with question number tags**: "Discretizing the Problem [B.1]" — the narrative title comes first, the original question number is appended as a tag so graders can map solutions to the rubric
- **Each format uses its natural tool**: LaTeX for math, Jupyter for code, Markdown for writing

## Question Number Tags

Every section that answers a specific HW question must include the original question number as a tag. This keeps the narrative flow readable while ensuring graders can easily find each answer.

**Format conventions:**
- **LaTeX**: `\section{Descriptive Title \hfill \normalsize\color{gray}[B.1]}`
- **Jupyter markdown**: `## Descriptive Title &nbsp; *[C.2]*`
- **Markdown**: `## Descriptive Title &nbsp; *[D.1]*`

The tag should be visually subdued (gray in LaTeX, italic in Markdown) so it doesn't compete with the narrative title. Use brackets `[...]` consistently.

---

## Theory Solutions (LaTeX)

**Canonical example**: `hw/hw1/hw1_solutions.tex`

### Layout
- **Document class**: `extarticle`, 9pt, letterpaper, single-column
- **Margins**: left/right 0.8in, top 0.7in, bottom 0.6in (more breathing room than translation doc)
- **Line spacing**: `\linespread{1.1}`
- **Headers**: `fancyhdr` — left: "HWN Solutions", right: page number

### Aesthetic (same palette as translation doc)
- **Section headings**: `titlesec`, blue (`#1a5276`) with underline rule
- **Lists**: `enumitem` with `nosep, leftmargin=1.2em`
- **Spacing**: `\parskip=3pt`, `\parindent=0pt`

### Box Types (via `tcolorbox`)

| Box | Color | Purpose |
|-----|-------|---------|
| `defnbox` | Blue (`#1a5276`) | Definitions — state formally before using |
| `thmbox` | Gold (`#7d6608`) | Theorem/lemma statements |
| `proofbox` | Gray (`#f2f3f4`) | Proof sketches or key arguments (optional) |

### Structure
- Sections flow as a narrative with descriptive titles
- Begin with setup/context, not raw problem statements
- Definitions and theorems in boxes, proofs in regular text
- Interpretation/discussion after each result — explain what it means

---

## Code Solutions (Jupyter Notebook)

**Canonical example**: `hw/hw1/perceptron.ipynb`

### Structure
- **Markdown cells**: Narrative explaining what and why — written in first person
- **Code cells**: Implementation with brief inline comments
- **Alternating**: Markdown → Code → Markdown → Code (never two code cells in a row without explanation)

### Sections
1. **Introduction**: What are we investigating? State the theorem/bound to verify.
2. **Implementation**: The algorithm itself, with explanation of design choices.
3. **Data Generation**: How synthetic data is created, why this approach gives known guarantees.
4. **Experiments**: One section per experiment, each with:
   - Goal (what question are we answering?)
   - Code (generate data, run algorithm, collect results)
   - Plot (clear labels, title, legend)
   - Discussion (what do we observe? does it match theory?)
5. **Verification**: How did we check the code is correct?

### Code Style
- Python, using numpy and matplotlib
- Functions have docstrings
- Plots: `matplotlib` with clear titles, axis labels, legends
- Seed random state for reproducibility

---

## Writing (Markdown)

**Canonical example**: `hw/hw1/ai_usage_report.md`

### Structure
- Short document (~half page)
- Section headers for each required topic
- Concrete examples over vague statements
- First person, honest, reflective tone

---

## Do NOT

- Use "Problem 1 / Answer" format — narrative flow instead
- Leave code cells without surrounding markdown explanation
- Submit raw code output without discussion of what it shows
- Copy problem statements verbatim — rephrase in your own words
