# Lean Proof Specification

## Goal

Formalize the Universal Approximation Theorem in Lean 4.

**Version**: TBD (decide by Week 3, ~Apr 16)
- **Width (Cybenko 1989 / Hornik 1991)**: Single hidden layer with enough neurons approximates any continuous function on compact sets
- **Depth (Lu et al. 2017)**: Narrow networks with bounded width but sufficient depth are universal approximators
- **Fallback**: If full UAT is too ambitious, scope to a key supporting lemma (e.g., Weierstrass approximation, Stone-Weierstrass)

## Location

`lean/` subdirectory — self-contained. `cd lean && lake build` must work independently.

## Module Structure

```
lean/
├── lakefile.lean
├── lean-toolchain
├── UniversalApproximation/
│   ├── Basic.lean              # Neural network definitions
│   ├── Topology.lean           # Topological prerequisites (density, compactness)
│   ├── Approximation.lean      # Core approximation lemmas
│   └── UniversalApproximation.lean  # Main theorem statement and proof
└── UniversalApproximation.lean # Root import file
```

## Key Mathlib Dependencies

- `Mathlib.Topology.ContinuousFunction.Compact`
- `Mathlib.Topology.Algebra.Module.Basic`
- `Mathlib.Analysis.NormedSpace`
- `Mathlib.MeasureTheory.Integral.Lebesgue` (if Lp version)

## Configuration

```lean
leanOptions := #[⟨`autoImplicit, false⟩]
```

Force explicit variable declarations — better for beginners and readability.

## Workflow

1. Write theorem statement with `sorry` — get it compiling first
2. Decompose into lemmas, each with `sorry`
3. Fill in proofs bottom-up, starting from the most basic lemmas
4. `lake build` after every change
5. Remove all `sorry`s for final submission
