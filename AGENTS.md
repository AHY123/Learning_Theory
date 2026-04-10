# AGENTS.md — DSC 190/291 Learning Theory

## Overview

This file documents the agent configurations and AI collaboration patterns used throughout this project. It evolves over the quarter as workflows are refined.

## Active Agents

### Claude Code (Primary)

- **Interface**: Cursor IDE
- **Role**: Code generation, proof exploration, experiment design, documentation
- **Workflow**: Guided collaboration — Claude drafts, student reviews and verifies
- **Session tracking**: Notable interactions logged in `ai_workflow/session_logs/`

## Agent Guidelines

1. **Always verify**: Never trust AI output blindly. Run tests, check proofs, validate results.
2. **Document decisions**: When AI suggests an approach, document why it was accepted or rejected.
3. **Iterate on instructions**: Update `CLAUDE.md` at major milestones to improve future sessions.

## Milestone Log

| Milestone | Date | CLAUDE.md Changes | Key Learnings |
|-----------|------|-------------------|---------------|
| Initial setup | 2026-04-10 | Created initial version | — |

## Skills

Custom skills will be added to `ai_workflow/skills/` as the project progresses.
