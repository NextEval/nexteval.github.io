# Getting a DOI for NextEval Bench

## The constraint that decides the route

Zenodo's GitHub integration **only archives public repositories**. Today the only
public repository in the organisation is `nexteval.github.io`, and the benchmark
harness `nexteval-bench` is private. So there are two routes.

## Route A (recommended): manual deposit now, GitHub integration later

Works today, does not require opening any repository, and gives a concept DOI that
stays stable across later versions.

1. Sign in at https://zenodo.org with the GitHub or ORCID account that should own
   the record (this needs a human; it cannot be automated here).
2. New upload, then upload the release bundle described below.
3. Paste the metadata from `zenodo.json` in this directory (title, authors,
   licence, keywords, related identifiers).
4. Reserve the DOI **before** publishing (Zenodo offers "Reserve DOI"), so the DOI
   can be written into `CITATION.cff` and into the paper before the record goes live.
5. Publish. Zenodo issues a **concept DOI** (always points at the newest version)
   and a **version DOI** (this release only). Cite the concept DOI in the paper.

### What goes in the bundle

| Item | Source | Why |
| --- | --- | --- |
| `nexteval-bench-<version>.tar.gz` | `git archive` of the harness release tag | the runnable artifact |
| `site-results-<sha256>.tar.gz` | the published slim site release asset | the exact result data behind the leaderboard |
| `MANIFEST.json` | same release | per-file SHA-256, file count, displayed group counts |
| `README-DEPOSIT.md` | written at deposit time | what the archive is, how to run it, what is deliberately excluded |

The slim site tarball and its manifest already exist for every release and are
already published on GitHub Releases, so no new build is needed; the latest is
`site-primary264-ui-20261212` (464 files, 66.8 MB, manifest SHA-256
`1c2d54d3d93419480876b1514602dae2e00d9d52d47b089f0c98f6d5108f2f18`).

## Route B: after `nexteval-bench` goes public

1. Zenodo, Settings, GitHub, flip the switch on `NextEval/nexteval-bench`.
2. Create a GitHub release (for example `v1.0.0`). Zenodo archives it and mints a
   DOI automatically, and repeats this for every later release.
3. Add the DOI badge to the README and the DOI to `CITATION.cff`.

Route B is the steady state; Route A can be done this week and the two can share a
concept DOI if Route A is published from the same Zenodo account.

## Before any repository is made public

`nexteval-bench` has existed since 2026-08-22 and its history has never been
scanned for secrets. Making it public exposes **every commit**, not just the head.
Run, at minimum:

- a full-history secret scan (for example `gitleaks detect --log-opts="--all"`),
- the existing `nx-privacy-scan.py` over a checkout of the head,
- a manual review of `review-artifacts/`, `harbor/`, and any credential paths in docs.

If the history is not clean, publish a squashed fresh repository instead of
flipping the existing one.

## After the DOI exists

1. Add `doi:` to `CITATION.cff` in `nexteval-bench` and `nexteval.github.io`.
2. Add the DOI badge to the public site footer and the bench README.
3. Add the DOI to the arXiv paper's Reproducibility statement in the next revision.
