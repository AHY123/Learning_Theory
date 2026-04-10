# Process Flow

## State Machine

```
[1. Topic Selection]
    |
    | chosen
    v
[2. Paper Proof Study]
    |
    | proof understood, lemmas identified
    v
[3. Lean Skeleton]
    |
    | theorem statements compile with sorry
    v
[4. Lean Formalization]
    |
    | all sorry's removed, lake build passes
    v
[5. Web Presentation]
    |
    | site deployed, all pages written
    v
[6. Workshop Iteration]
    |
    | peer feedback incorporated
    v
[7. Final Deliverable]
    = Compiling Lean proof + deployed web presentation + polished AI workflow
```

## Triggers and Actions

| State | Trigger | Action | Output |
|-------|---------|--------|--------|
| 1 -> 2 | UAT version selected | Read papers, write paper_proof.md | docs/paper_proof.md |
| 2 -> 3 | Paper proof complete | Write Lean theorem statements with sorry | lean/ compiles |
| 3 -> 4 | Skeleton compiles | Fill in proofs bottom-up | Each lemma passes lake build |
| 4 -> 5 | All sorry removed | Build Astro site, write walkthrough pages | presentation/ serves locally |
| 5 -> 6 | Site deployed | Present in workshop, collect feedback | Feedback notes |
| 6 -> 7 | Feedback incorporated | Polish all artifacts | Final submission |

## Error Fallbacks

| Error | Fallback |
|-------|----------|
| Lean proof stuck on a lemma | Use `sorry`, document the gap, revisit later or scope down |
| Mathlib API breaking change | Pin `lake-manifest.json`, update when stable release available |
| UAT too ambitious for beginners | Scope down to a key supporting lemma (Weierstrass, Stone-Weierstrass) |
| Web framework issues | Fall back to simpler static HTML + KaTeX if Astro causes problems |
