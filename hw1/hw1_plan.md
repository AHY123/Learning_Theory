# HW1 Plan — DSC 190/291

**Due: Friday April 10, 2026, 11:59 PM**
**Submission: Single PDF on Gradescope + code pushed to repo**

## Parts

| Part | Points | Description | Format |
|------|--------|-------------|--------|
| A | 10 | Repo setup (README, CLAUDE.md, hw1/) | Git repo |
| B | 40 | Theory: Delta-separated thresholds | LaTeX -> PDF |
| C | 35 | Perceptron implementation + experiments | Jupyter Notebook |
| D | 15 | AI usage report | Markdown |

## Part A: Repository Setup (10 pts)

- [x] Public GitHub repo
- [x] README.md with name and description
- [x] CLAUDE.md with AI workflow instructions
- [x] hw1/ directory
- [ ] Share repo link on Canvas

## Part B: Theory Problem (40 pts)

Setup: X = [0,1], Y = {-1,+1}, h_theta(x) = sign(x - theta)

**Delta-separated threshold-realizable sequences**: Exists theta* in [0,1] and Delta > 0 such that y_t = h_{theta*}(x_t) and |x_t - theta*| >= Delta for all t.

### B.1: Grid + Halving -> O(log(1/Delta))
- Design grid G subset [0,1] with spacing Delta/2
- Grid size |G| = ceil(2/Delta) + 1 = O(1/Delta)
- Prove: for any Delta-separated sequence, exists theta_tilde in G consistent with all labels
- Key argument: closest grid point to theta* is within Delta/2, so no data point falls between them
- Apply Halving theorem: at most log2(|G|) = O(log(1/Delta)) mistakes

### B.2: Feature map + Perceptron -> O(1/Delta^2)
- Feature map: phi(x) = (x, 1) in R^2
- Weight vector encoding threshold theta*: u* = (1, -theta*) / ||(1, -theta*)||
- Margin: y_t * <u*, phi(x_t)> = |x_t - theta*| / ||(1, -theta*)|| >= Delta / sqrt(1 + 1) = Delta/sqrt(2)
- Norm bound: ||phi(x)|| = sqrt(x^2 + 1) <= sqrt(2) = R
- Perceptron bound: R^2/gamma^2 = 2 / (Delta^2/2) = 4/Delta^2 = O(1/Delta^2)

### B.3: Comparison
- No contradiction with continuous-threshold impossibility because Delta-separation adds structural constraint (rules out adversarial point placement near the threshold)
- O(log(1/Delta)) vs O(1/Delta^2): different because...
  - Halving exploits combinatorial structure (finite effective class) -> log of class size
  - Perceptron only sees geometric structure (margin) -> inverse square of margin
  - Combinatorial bound is tighter here, but Perceptron is more general (works for any linear separator, not just thresholds)

### B.4 (Optional): AI Proof Audit
AI claim: "continuous thresholds effectively form a class of size O(1/Delta), therefore any learner makes at most O(log(1/Delta)) mistakes"
Errors:
1. "Any online learner" is wrong — O(log(1/Delta)) requires Halving specifically. Perceptron doesn't achieve this bound.
2. The claim conflates effective class size with universal mistake bounds. Different algorithms achieve different bounds depending on what structure they exploit.

## Part C: Perceptron Experiments (35 pts)

### Data Generation
- Choose true w* in R^d with ||w*|| = 1
- Sample x uniformly from ball of radius R
- Keep points with |<w*, x>| >= gamma (rejection sampling)
- Labels: y = sign(<w*, x>)

### Experiments
1. M vs 1/gamma^2 (fix d=2, R=1, vary gamma)
2. Actual vs theoretical bound R^2/gamma^2
3. Dimension independence (fix gamma=0.1, R=1, vary d)
4. gamma -> 0 behavior
5. Code verification strategy

### Plots
- mistakes_vs_margin.png
- bound_tightness.png
- dimension_independence.png
- gamma_to_zero.png

## Part D: AI Usage Report (15 pts)

- Which parts used AI
- Accepted suggestion example + why
- Rejected suggestion example + why
- Verification approach
