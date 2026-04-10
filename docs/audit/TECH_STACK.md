# Tech Stack

## Current (Week 2)

| Layer | Technology | Version |
|-------|-----------|---------|
| Homework code | Python | 3.11+ |
| Package manager | uv | latest |
| Numerical computing | numpy | latest |
| Plotting | matplotlib | latest |
| Document typesetting | LaTeX (MacTeX) | TeXLive 2024+ |

## Upcoming (Weeks 2-3)

| Layer | Technology | Version |
|-------|-----------|---------|
| Proof assistant | Lean 4 | Track Mathlib stable (~v4.17.0) |
| Lean package manager | Lake | Bundled with Lean |
| Math library | Mathlib4 | master (pinned via lake-manifest.json) |

## Upcoming (Weeks 6+)

| Layer | Technology | Version |
|-------|-----------|---------|
| Web framework | Astro | >=5.0 |
| Math rendering | KaTeX | via rehype-katex + remark-math |
| Code highlighting | Shiki | Built into Astro (Lean 4 grammar) |
| Interactive graphs | D3.js | >=7.0 |
| Hosting | GitHub Pages | Via Astro static build |

## Forbidden

- No technologies not listed here without explicit discussion
- No `pip install` — use `uv` exclusively
- No Lean dependencies beyond Mathlib without justification
