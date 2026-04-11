# AI Usage Report — HW1

**DSC 190/291: Learning Theory** | Andrew Yang | Spring 2026

---

## Which parts used AI? &nbsp; *[D.1]*

I used Claude (Claude Code / Opus 4.6) throughout all of HW1, as a back-and-forth collaborator rather than a handoff target. Before touching any of the graded deliverables, we designed a reusable homework workflow together — a five-phase process (Translation → Working Solutions → Review → Compile → Publish), documented in `CLAUDE.md` — along with a style guide for the translation document (`hw/translation_style.md`) and one for the working solutions (`hw/solution_style.md`).

For the actual assignment:

- **Part B (theory).** We iterated on the LaTeX for each sub-question (B.1 grid + Halving, B.2 feature map + Perceptron, B.3 comparison) together. Rather than just reading drafts and checking them, I worked through each proof in a question-and-answer mode — asking Claude why a particular step followed, where the buffer-zone assumption was being used, why a constant came out to $\sqrt 2$ instead of $2$, and so on — until I was confident I could explain the argument myself. I also pushed back several times on the prose: the first version was too verbose, the second too casual, and we converged on a compact but still-formal voice.
- **Part C (code).** We drafted `perceptron()`, the rejection-sampling data generator, and all four experiment cells (including the discussions after each plot) together, in the same iterative mode as Part B. To make sure the code was doing what it was supposed to, we sprinkled in print statements — `min margin` / `max norm` checks on the generated data, a table of mean and std at each sweep point, a sanity-check cell at the end — and I reviewed those outputs in the chat before moving on.
- **Part D.** I am writing this section in the same iterative mode, using my notes from the session and working with AI on the phrasing.

For the statements of the theorems themselves (Halving, Novikoff), I tried to refer back to lecture notes and the annotated translation doc rather than asking AI to recall them.

## Accepted suggestion &nbsp; *[D.2]*

For the Part C data generator, I knew I wanted rejection sampling with a known margin, but I was not sure how to sample uniformly from the radius-$R$ ball in $\mathbb{R}^d$. Working through it with Claude, we settled on the standard construction: sample a Gaussian direction and normalize to get a uniform direction on the sphere, then scale by $R \cdot U^{1/d}$ where $U \sim \text{Uniform}[0,1]$ — the $1/d$ exponent is the correct radial CDF transform for a $d$-ball.

I accepted this because I could verify it directly: I ran the resulting `sample_ball` function, computed the minimum and maximum norms of 500 samples, and confirmed they respected the radius. I also added a self-check in the C.1 cell (`min margin` and `max norm` assertions on 500 generated points) so that any future change to the function would be caught immediately. Once the generator's guarantees were verified, the rest of Part C was "plug and play" — every experiment could treat $\gamma$ and $R$ as exact inputs.

## Rejected or modified suggestion &nbsp; *[D.3]*

The first version of the Experiment 3 (dimension independence) discussion we wrote framed the result as "the empirical curve isn't flat, and at high $d$ the average case approaches but never exceeds the bound." This was technically consistent with the data, but when I looked at the raw numbers I was not convinced there was really a pattern in the high-$d$ regime — I thought it might just be noise. I pushed back and asked Claude to double-check, and we re-ran the experiment together with more trials per dimension.

It turned out my suspicion was right for part of the data but wrong overall. The re-run showed that (a) there *is* a real, statistically strong monotonic increase from $d=2$ ($M \approx 5$) to $d \approx 100$ ($M \approx 40$) — the distributions at different $d$ barely overlap, so this is not noise — but (b) beyond $d \approx 100$, the means really are flat within one standard deviation, so the "no relationship" intuition is correct in the high-$d$ regime.

Pushing on this also produced a concrete mechanism that the first draft did not have. We computed, for each dimension, the fraction of candidate points surviving the rejection filter and their mean margin: at $d=2$, 87% survive with mean survivor margin $\approx 0.48$ (well inside the easy zone), while at $d=500$ only 2.5% survive with mean survivor margin $\approx 0.115$, barely above $\gamma = 0.1$. Once $d$ is large enough that essentially all survivors are crammed into the boundary shell, the problem can't get any harder, which explains the plateau. The revised discussion in the notebook reports both regimes and the rejection-sampling mechanism, which is a substantially better answer than what the first pass produced.

## Verification &nbsp; *[D.4]*

I relied on four kinds of verification, in rough priority order:

1. **Question-and-answer on the math.** For every proof in Part B I went back and forth with Claude until I was sure I understood why each step worked — the grid-consistency case split in B.1, the margin bound $\Delta/\sqrt 2$ in B.2 (including where the $\sqrt 2$ comes from), and the final constant $4/\Delta^2$. I did not accept any proof I could not re-explain in my own words afterwards.
2. **Running the code before committing it.** For each Part C cell, I executed the code in a scratch Python session and inspected the numerical output, plots, and std ranges before trusting the discussion text. The data generator was separately tested on a small example (`generate_data(n=500, d=5, gamma=0.1, R=1.0)`) and confirmed to produce a minimum signed margin of at least $0.1$ and a maximum norm of at most $1.0$.
3. **Sanity-check cell (C.6).** I wrote four explicit assertions covering different bug classes: (a) the data generator respects its guarantees, (b) Perceptron converges to zero classification error on separable data and stays below $R^2/\gamma^2$, (c) the update rule matches a hand-traced 2-point example (expected final $w = (1, 0)$ after exactly one mistake), and (d) non-separable data triggers the `max_mistakes` safety cap rather than looping forever.
4. **Automated sub-agent review.** After finishing Part B and Part C, I spawned an independent AI code-reviewer sub-agent (per the protocol I added to `CLAUDE.md`) to check the files against the assignment spec. The reviewer caught one real error I had missed: the B.1 statement `|G| = \lceil 1/\Delta \rceil` was wrong — the grid $\{\Delta/2, 3\Delta/2, \ldots\} \cap [0,1]$ has $\lfloor 1/\Delta + 1/2\rfloor$ points, not $\lceil 1/\Delta \rceil$ (counterexample: $\Delta = 0.3$ gives 3 grid points but $\lceil 1/0.3 \rceil = 4$). I corrected the statement to an inequality $|G| \leq \lceil 1/\Delta \rceil$, which is a valid upper bound and is all the Halving argument needs.
