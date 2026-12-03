---
title: "Review: edge-reference-check"
parent: Reviews
nav_order: 1
---

# Review: edge-reference-check

Reviewed at commit `3ccca46` of [revenue7-eng/edge-reference-check](https://github.com/revenue7-eng/edge-reference-check), against the [entry rules](../rules.html) at the Nullius commit that adds this page. Observed on 2026-12-04.
Verdict: **listed**, with two gaps recorded below.

| Rule | Result | Evidence |
|------|--------|----------|
| 1. Repeatable without us | Met | Every verdict carries a command pinned to a release and the output obtained, with its date (`docs/methodology.md`, section "Publishing the check itself"). The level 1 to 3 check runs in the browser with no backend (`docs/check.html`). The device collector `collect.sh` is published. |
| 2. Pinned verdicts | Partly met | Each section names the release tag it was checked against and gives the command output for that tag. Dates are kept per section, and each system page ends with a check history whose rows are never deleted. Gap: catalog verdicts are recomputed by hand. The CI workflow only rebuilds the checker and runs synthetic tests. At the time of this review the last pass for TactiQ OS used `v2.1.0-rc14` while `v2.1.0-rc15` was already tagged. That row was re-checked against `v2.1.0-rc15` on the same day (see its check history). The manual process that let it age remains the gap. |
| 3. Limits in writing | Met | The README states what each level proves. Level 1 covers the configuration as the system reported it. Level 3 does not adjudicate freshness. |
| 4. Known errors stay visible | Met | History rows that a re-check overturns stay on the page. The methodology records one of the catalog's own errors (a Sigstore signature first recorded as absent). |
| 5. A check that can fail | Partly met | Level 3 has synthetic cases that must be rejected, run in CI on every change: a changed manifest, a changed quote, another attestation key, a moved counter, among others. Gap: no deliberately altered input was found for levels 1 and 2. |
| 6. Scope | Met | The catalog reads publishers' public release downloads. The device check runs on the reader's own device. |
| 7. No offers | Met | No offer appears on the site. The README says the project is maintained by TactiQ AI, and the catalog says that TactiQ OS is built by the project's authors. That is a disclosure. |

## Outside repetition

An independent verifier prints the TactiQ OS release root fingerprint it observed at <https://ankr.in/tactiq-verification.html>.

## What this review does not prove

This review checks that the project follows the entry rules. It does not re-run the catalog verdicts.
