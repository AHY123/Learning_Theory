# Translation Document Style Guide

Defines the LaTeX style for Phase 1 "Translation Docs" — annotated versions of homework assignments. See `hw/hw1/hw1_translation.tex` as the canonical example.

## Layout

- **Document class**: `extarticle`, 9pt, letterpaper
- **Margins**: left/right/bottom 0.4in, top 0.7in (room for header)
- **Header**: `headheight=14pt`, `headsep=8pt` — prevents clipping at page top
- **Line spacing**: `\linespread{1.05}` (avoids vertical squash at small font sizes)
- **Two-column via `paracol`**: left 60% (original questions), right 36% (annotations), 14pt gap
- **Column separator**: thin rule (`\columnseprule=0.4pt`, color `secblue!20`)
- **Left column**: `\raggedright` to prevent text bleeding into right column

## Aesthetic (modeled on `references/latex_reference.tex`)

- **Section headings**: `titlesec`, blue (`#1a5276`) with underline rule (`\rule{\textwidth}{0.4pt}`)
- **Headers**: `fancyhdr` — left: "HWN Annotated Translation", right: page number
- **Lists**: `enumitem` with `nosep, leftmargin=1.2em`
- **Spacing**: `\parskip=2pt`, `\parindent=0pt`
- **Theorem/definition style**: compact, blue bold title

## Annotation Box Types (right column, via `tcolorbox`)

| Box | Color | Title | Purpose |
|-----|-------|-------|---------|
| `intuit` | Green (`#0e6655`) | In Plain Language | Plain-language restatements, intuition |
| `hintbox` | Blue (`#21618c`) | Key Insight | Key insights, approach hints |
| `prereqbox` | Purple (`#6c3483`) | *(custom)* | Prerequisite theory from lecture |
| `delivbox` | Gold (`#7d6608`) | Deliverables | What to deliver for this question |

All boxes: `scriptsize` font, `0.3pt` rule, `3pt` padding, inline title bar (NOT `attach boxed title` — that breaks with tikz labels).

## Question Numbers

Subsections use the original HW question numbers directly (e.g., `\subsection{B.1: Continuous $\to$ finite class}`). This is different from the working solutions, where narrative titles take precedence and question numbers are appended as a tag. The translation doc is a reference to the original assignment, so question numbers lead; the solutions are narrative, so descriptive titles lead.

## Label Tags

Two label commands are used:

```latex
% Left column — tikz rounded-corner box
\lbl{a}

% Right column — inside tcolorbox title bar (pure text, no tikz)
\titlelbl{a}
```

- **Left column**: Place `\lbl{x}\;` before the content being annotated
- **Right column**: Pass the label as an argument to the box: `\begin{intuit}{a}` — this renders `\titlelbl{a}` right-aligned in the title bar
- Color: blue (`#2874a6`), 15% fill background via `\colorbox`
- Labels use lowercase letters: `a`, `b`, `c`, ... Ranges like `l--p` are valid

## Key Packages

`extarticle`, `geometry`, `paracol`, `amsmath`, `amssymb`, `amsthm`, `tikz`, `tcolorbox` (with `most`), `titlesec`, `fancyhdr`, `enumitem`, `booktabs`, `xcolor`, `hyperref`

## Do NOT Use

- `tufte-handout` — conflicts with `tcolorbox` margin notes (overlapping boxes)
- `twocolumn` class option — use `paracol` instead for independent column control
- `marginnote` or `\marginpar` — not compatible with `paracol`
- `attach boxed title to top left` in tcolorbox — tikz nodes don't render inside detached titles
- 8pt font — looks vertically squashed; use 9pt minimum
- Top margin < 0.7in with `fancyhdr` — header text gets clipped
