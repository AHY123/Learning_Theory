# HW1 Part B — Debriefs

Short explanations (how / why / gotchas) for each question, so you can
explain the solutions in your own words. Written in chat-friendly
markdown with inline math rendered in plain text so it reads correctly
outside LaTeX.

---

## B.0 — Setup

**What's in the solutions doc**: the threshold classifier definition
`h_θ(x) = sign(x − θ)`, and the Δ-separation definition (the key
assumption that every observed `x_t` lies at least Δ away from `θ*`).
Plus one paragraph contrasting with the continuous-threshold
impossibility result.

**Why**: Graders need to see upfront that you understand *why* the
margin assumption matters. Without it, the class is unlearnable in the
mistake-bound model — the adversary can always place the next point
arbitrarily close to the (still-plausible) threshold interval and
force a mistake. The Δ-gap is the single structural change that
makes B.1 and B.2 possible.

**Gotcha**: The definition uses `|x_t − θ*| ≥ Δ` (closed inequality).
This lets us use grid spacing exactly `Δ/2` in B.1 without worrying
about boundary ties. If it were a strict `>`, you'd need to fuss about
the edge case `x_t = θ* + Δ`.

---

## B.1 — Grid + Halving → O(log(1/Δ))

### How (the steps in the proof)

1. **Design a grid.** Place grid points at
   `G = {Δ/2, 3Δ/2, 5Δ/2, ...} ∩ [0,1]`, so spacing is `Δ/2` and
   `|G| = ⌈1/Δ⌉`. Every `θ ∈ [0,1]` is within `Δ/2` of some grid
   point.

2. **Consistency lemma.** Claim: for any Δ-separated sequence with
   true threshold `θ*`, the nearest grid point `θ̃` classifies every
   `x_t` the same way `θ*` does.

   *Proof*: `|θ̃ − θ*| ≤ Δ/2` by construction. Two cases:
   - If `x_t ≥ θ* + Δ`, then `x_t ≥ θ* + Δ ≥ θ̃ + Δ/2 > θ̃`, so both
     `h_θ̃(x_t) = +1` and `h_{θ*}(x_t) = +1`.
   - If `x_t ≤ θ* − Δ`, then `x_t ≤ θ* − Δ ≤ θ̃ − Δ/2 < θ̃`, so both
     classifiers give `−1`.

   Either way, labels match.

3. **Apply Halving.** The finite class `H_G = {h_θ̃ : θ̃ ∈ G}` is
   realizable (by the lemma). Halving's classical mistake bound is
   `M ≤ log₂|H_G| = log₂⌈1/Δ⌉ = O(log(1/Δ))`. Done.

### Why (the big idea)

This is a textbook reduction:

> *margin assumption + cover argument → finite realizable class → Halving.*

The Halving algorithm is purely combinatorial: at each round it
predicts the majority vote of surviving hypotheses, then eliminates
anyone who disagreed with the truth. Whenever it errs, at least half
the version space gets killed — so after `M` mistakes there are at
most `|H_G| / 2^M` hypotheses left, giving `M ≤ log₂|H_G|`.

The only nontrivial step is showing our finite cover `H_G` is actually
expressive enough — which is where the buffer zone pays off.

### Gotchas

- **Why spacing `Δ/2` and not `Δ`?** If spacing were exactly `Δ`, a
  grid point could land *at* `θ*`, and then another grid point `Δ`
  away could still be inside the buffer, making the consistency
  argument fail at the boundary. Any spacing strictly less than `Δ`
  works, but `Δ/2` is the cleanest choice.
- **Why `⌈1/Δ⌉`, not `1/Δ`?** Because the grid has at most
  `⌈(1 − Δ/2) / (Δ/2)⌉ + 1 = O(1/Δ)` points. The ceiling is just
  making the count exact. You don't have to carry it through to the
  asymptotic answer.
- **Halving on the continuous class doesn't work.** Halving needs a
  *finite* version space, so running it directly on `H` is undefined
  — the "majority vote" of an uncountable set isn't a thing. That's
  the whole reason you need the grid.

---

## B.2 — Feature Map + Perceptron → O(1/Δ²)

### How (the steps)

1. **Feature map.** Define `φ(x) = (x, 1) ∈ R²`. Then for any
   `θ ∈ [0,1]`, letting `v_θ = (1, −θ)`:
   ```
   ⟨v_θ, φ(x)⟩ = x − θ,   so   h_θ(x) = sign(⟨v_θ, φ(x)⟩).
   ```
   Threshold classification is now a homogeneous linear classifier on
   the lifted domain `R²`.

2. **Normalize.** Perceptron's margin bound requires a *unit* weight
   vector:
   ```
   w* = v_{θ*} / ‖v_{θ*}‖ = (1, −θ*) / √(1 + θ*²).
   ```

3. **Margin bound.** For every `t`:
   ```
   y_t ⟨w*, φ(x_t)⟩ = y_t (x_t − θ*) / √(1 + θ*²)
                    = |x_t − θ*| / √(1 + θ*²)      (since y_t (x_t − θ*) = |x_t − θ*|)
                    ≥ Δ / √(1 + θ*²)              (Δ-separation)
                    ≥ Δ / √2                       (θ* ∈ [0,1] ⇒ 1+θ*² ≤ 2).
   ```
   So margin `γ ≥ Δ/√2`.

4. **Radius bound.** `‖φ(x_t)‖² = x_t² + 1 ≤ 1 + 1 = 2`, so `R ≤ √2`.

5. **Plug into Novikoff.** Perceptron mistake bound:
   ```
   M ≤ R² / γ² ≤ 2 / (Δ/√2)² = 2 / (Δ²/2) = 4/Δ² = O(1/Δ²).
   ```

### Why (the big idea)

The feature map is the single clever step. Thresholding `x` against
`θ` is *already* linear in `x`, so you just add the constant feature
`1` to turn `x ≥ θ` into a homogeneous linear decision
`⟨(1, −θ), (x, 1)⟩ ≥ 0`. Once the problem looks like standard linear
classification, the Perceptron theorem does all the work.

The Δ-separation assumption shows up as a lower bound on the margin,
because the distance from a point to the decision boundary in the
lifted space is `|x − θ*| / ‖v_{θ*}‖`, and Δ-separation is a direct
lower bound on `|x − θ*|`.

### Gotchas

- **Must normalize `w*`.** Novikoff's theorem uses a unit `w*`. If
  you forget to normalize, you'll compute a "margin" of `|x − θ*|`
  which isn't the geometric margin — it's off by the weight norm.
- **Why the denominator is bounded by `√2`.** This uses
  `θ* ∈ [0,1]`, which gives `1 + θ*² ≤ 2`. If thresholds lived in a
  bigger interval like `[0, T]`, you'd get `√(1+T²)` and the constant
  would grow with `T`.
- **The constant `4` is nice but not required.** The problem asks for
  `O(1/Δ²)`, so the precise `4/Δ²` is bonus arithmetic — it shows you
  tracked the constants.

---

## B.3 — Why Do the Bounds Differ?

The two bounds are `log₂⌈1/Δ⌉` (Halving) versus `4/Δ²` (Perceptron).
For `Δ = 0.01` that's roughly **6 vs 40,000** — an exponential gap.

### Sub-question 1: Does this contradict continuous-threshold impossibility?

**No**, because the impossibility result assumed *no margin*. The
adversarial construction works by placing `x_{t+1}` inside the
shrinking interval of still-plausible thresholds and flipping the
label — forcing a mistake every round.

Δ-separation explicitly forbids this move: every point is at least Δ
away from `θ*`, so the adversary can't play in the buffer zone. The
two regimes (no margin vs. margin) are genuinely different problems.
Impossibility holds in one; finite mistake bounds hold in the other.

### Sub-question 2: Why do the two bounds differ so much?

Halving and Perceptron exploit **different structural properties** of
the problem:

| Algorithm | Structure it exploits | Bound form |
|---|---|---|
| **Halving** | Combinatorial: finite realizable class | `log₂\|H\|` |
| **Perceptron** | Geometric: large margin in feature space | `R² / γ²` |

- **Halving** doesn't care about geometry at all — just that the
  class is finite and realizable. We engineered a finite cover of
  size `O(1/Δ)`, so the bound becomes `log(1/Δ)`.
- **Perceptron** doesn't care about the class — just the margin and
  the radius. Under the lift, `R = O(1)` and `γ = Θ(Δ)`, so the
  bound is `1/Δ²`.

Neither bound is "tighter" in general; they're tight relative to the
structure each algorithm sees.

### Sub-question 3: Is there a tradeoff?

Not between the two bounds on *this* problem — Halving wins hands
down. But across the space of all online problems, the choice flips:

- **When the class is small, combinatorial bounds win.** Halving
  pays `log|H|`, Perceptron pays `R²/γ²` which can be huge if the
  margin is thin.
- **When the margin is wide, geometric bounds win.** Perceptron's
  bound is dimension-free (see Experiment 3 in Part C) and doesn't
  know how big `H` is. Halving would pay `log|H|`, which is bad
  if `|H|` is enormous but the margin is fine.

So the real "tradeoff" is a choice between algorithmic strategies
across problems, not between the two bounds on one problem.

### Gotcha to avoid

The trap answer is to say "Halving is just better than Perceptron."
It's not — it's better *for this specific problem where the effective
class is small*. The next homework / exam question will probably
reverse the comparison.

---

## Quick self-check (can you explain these out loud?)

- [ ] Why does grid spacing `Δ/2` work but `Δ` wouldn't?
- [ ] What role does the normalization `‖w*‖ = 1` play in B.2?
- [ ] Why isn't B.1's log bound a contradiction with the impossibility result?
- [ ] What structural property does Halving exploit that Perceptron ignores, and vice versa?

If you can answer those four without peeking, you've got Part B cold.
