# DSC 190/291: Learning Theory

**Andrew Yang** | UC San Diego | Spring 2026

Course repository for [DSC 190/291: Topics in Learning Theory](https://teach-learning-theory.tianhaowang.com/) (Prof. Tianhao Wang). The course studies the mathematical foundations of machine learning — what can be learned from data, how many samples are needed, and when efficient algorithms exist — through three pillars:

1. **Learning Theory** — Definitions, theorems, and calculations (PAC learning, VC dimension, Rademacher complexity, online learning, etc.)
2. **Formal Proof** — Machine-verified proofs in Lean 4, assisted by AI
3. **Presentation** — Human-readable explanations and visualizations bridging formal verification and mathematical exposition

## Homework

Weekly assignments combining theory problems and code, stored in `hw/hwN/`. Each homework has its own plan doc with approach notes.

## Quarter-Long Project

Formalizing the **Universal Approximation Theorem** in Lean 4 with an interactive web-based proof presentation. Project specifications live in `docs/audit/`.

## Repository Structure

```
.
├── docs/audit/          # Project specifications and canonical reference docs
├── hw/                  # Weekly homework (hw/hw1/, hw/hw2/, ...)
├── lean/                # Lean 4 formalization (coming soon)
├── presentation/        # Interactive web presentation (coming soon)
├── course_content/      # Lecture slides, assignments, workshop materials (local only)
├── ai_workflow/         # AI collaboration artifacts, skills, session logs
├── CLAUDE.md            # AI workflow instructions for Claude Code
└── AGENTS.md            # Agent configurations and usage patterns
```

## AI Workflow

This project uses Claude Code as a collaborative AI tool. The AI workflow evolves throughout the quarter:
- `CLAUDE.md` — Workspace instructions refined at each milestone
- `AGENTS.md` — Agent configuration and collaboration patterns
- `ai_workflow/` — Session logs, custom skills, and an evolution narrative
