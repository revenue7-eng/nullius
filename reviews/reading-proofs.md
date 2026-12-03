---
title: "Review: Reading proofs"
parent: Reviews
nav_order: 2
---

# Review: Reading proofs

Reviewed at commit `37d91d3` of [revenue7-eng/reading-proofs](https://github.com/revenue7-eng/reading-proofs), against the [entry rules](../rules.html) at the Nullius commit that adds this page. Observed on 2026-12-04.
Verdict: **under review**. Rules 3, 6 and 7 are met. Rules 1, 2, 4 and 5 need the additions listed at the end.

| Rule | Result | Evidence |
|------|--------|----------|
| 1. Repeatable without us | Partly met | The numeric checks on `riemann/checks.html` publish each program in plain Python next to its output. The map is generated from `riemann/board.json` by `build.py`. `vp-vnp/statement.html` pins the source repository commit and the git object hash of `Statement.lean`. Gaps: most Riemann pages do not name the archive revision they read (only `primes-to-zeros.html` pins `40e56bab0`). The claim that every Lean name on the map is used by the final theorem has no published procedure that a reader can run. |
| 2. Pinned verdicts | Not met | Most Riemann pages do not name the archive revision they read, and no page says which revision of the site's own checks produced its numbers. There is no change history. |
| 3. Limits in writing | Met | The index pages say that the site is a reading, not the authors' account, and not peer reviewed. The checks page says its checks are sanity checks, not proofs. The VP ≠ VNP page has a section on what the result does not settle. |
| 4. Known errors stay visible | Partly met | Every page invites corrections as issues. There is no page where corrections, once made, are recorded with their dates. |
| 5. A check that can fail | Not met | The numeric checks print values that agree with the reading. None ships with a deliberately wrong input that the check must reject. |
| 6. Scope | Met | The site reads claims that others have published. |
| 7. No offers | Met | No offer and no company appears on the site. |

## Additions that would list it

1. One line under each page title: the revision read (archive commit or repository commit).
2. A dependency check that a reader can run: the command that lists the declarations the final theorem uses, and the list it produced, pinned to the same commit.
3. A corrections page: each correction with its date and what changed.
4. For each numeric check, one variant with a deliberately wrong constant or identity, and the output showing that the check disagrees.

## What this review does not prove

This review checks that the site follows the entry rules. It does not check the mathematics.
