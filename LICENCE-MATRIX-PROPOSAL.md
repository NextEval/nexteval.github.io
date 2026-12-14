# Proposed licence matrix for the public NextEval release

Status: **proposal for the seven authors**. Nothing here is merged. Code licences
that the arXiv paper already states are listed only to show they are consistent.

The paper's Reproducibility statement (arXiv:2610.36553v2) already commits to:
"the released NextEval Solver 1.0 (Apache-2.0), our experiment and analysis code (MIT)".

## Already in place, matches the paper

| Repository | Content | Licence | Action |
| --- | --- | --- | --- |
| `nexteval` | Solver 1.0 | Apache-2.0 | none |
| `nexteval-bench` | Benchmark harness and CLI | MIT | none |
| `nexteval-bench-2` | Bench 2.0 harness | MIT | none |
| `nexteval-bench-science` | Science suite harness | MIT | none |

## Gaps to close

| Repository | Content | Proposed | Why |
| --- | --- | --- | --- |
| `nexteval.github.io` | Public website, leaderboard, Solver docs | MIT for code, CC-BY-4.0 for the published result data, brand assets reserved | It is the only public repository today and carries no terms at all, so every visitor sees "all rights reserved". |
| `nexteval-bench-data` | Public slim result views, run histories, scores | CC-BY-4.0 | Data, not code. The paper names no data licence; a benchmark that cannot be redistributed cannot be reused or aggregated by others. |
| `nexteval-bench-website` | Build pipeline for the site | MIT | Same code base as the public site; needed if the build is ever opened. |

Private and intentionally unlicensed: `nexteval-research` (internal environment),
`nexteval-bench-heldout` (hidden test material), `nexteval-paper-agentic-dfo`,
`nexteval-analysis`.

## Brand carve-out (required in every licence notice above)

`docs/brand.md` defines the approved identity (the "C / Open N" mark). The mark,
the name "NextEval", and the SVG and PNG exports under `assets/brand/` and
`site-assets/brand/` are **not** covered by the code or data licence and all rights
in them are reserved. Standard wording to append to each LICENSE file:

> The NextEval name and the NextEval logo and brand assets (including the files
> under `assets/brand/` and `site-assets/brand/`) are not licensed under the terms
> above; all rights in them are reserved.

## Decisions the seven authors need to make

1. **Data licence**: CC-BY-4.0 (recommended; standard for benchmarks) or CC-BY-SA-4.0,
   or CC0 for maximum reuse. CC-BY-4.0 keeps attribution, which is what drives citations.
2. **Copyright holder line**: the repositories currently say "NextEval contributors".
   Confirm this, or name the institutions.
3. **Whether the website data licence covers third-party submissions** once external
   teams can submit. Recommended: submitters licence their submitted results CC-BY-4.0
   as a condition of appearing on the leaderboard, stated in `SUBMISSION.md`.
