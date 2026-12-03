---
title: Rules
nav_order: 2
---

# How an item gets in

1. **Repeatable without us.** The item publishes its inputs, the exact procedure or command, and the output it expects. If a reader has to ask us anything to repeat it, the item is not ready.
2. **Pinned verdicts.** Every verdict names exactly what it checked (a commit, a release tag, a file hash) and the revision of the check that produced it. The date is recorded too, because it says when outside sources were observed, but it does not identify the verdict. A verdict about an older revision says so. Recomputation is automated wherever the inputs allow it.
3. **Limits in writing.** Each item has a section that says what the check does not prove.
4. **Known errors stay visible.** When we find an error, we publish it with the item, together with the correction and its date. Nothing is replaced silently.
5. **A check that can fail.** Where possible, the item ships with a deliberately altered input that the check must reject, so a reader can watch it fail.
6. **Scope.** Our own systems, open standards and claims that others have published. We do not probe systems that belong to other parties.
7. **No offers.** Nothing here sells a product or a service.

## Conflict of interest

The maintainer of Nullius co-founded TactiQ AI. Its operating system, TactiQ OS, appears as one row in edge-reference-check and is measured by the same procedure as every other row.
For that reason every verdict about it must be repeatable from published files alone, and readers are invited to repeat it.

## Corrections

If a verdict here is wrong, open an issue in the repository. The correction is published with the item and its date.
