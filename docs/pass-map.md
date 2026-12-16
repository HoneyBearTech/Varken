# Pass map

A short record of each piece of work on Varken: what shipped, or what a review
found, and where to look. Newest first. The reasons behind the choices are in
the [decisions log](decisions-log.md); what is planned next is in the
[roadmap](roadmap.md).

## 2026-12-16: `renovate-all-monday`

Renovate's schedule is all of Monday instead of before 06:00 America/Chicago,
because its hosted runs come only every few hours and missed the window.

## 2026-11-20: `renovate-automerge`

Renovate merges its pull requests itself once every check passes, majors
included; new versions wait 3 days, security fixes and image rebuilds don't. The
fuzz workflow's Python hold stays (#65). `platformAutomerge` is false ("Allow
auto-merge" is off). Nothing merges until the review rule on `main` no longer
needs an approving or code-owner review (an owner setting). (#66)

## 2026-11-20: `fuzz-python-rule`

The Renovate rule that keeps the fuzz workflow on Python 3.14 now matches
(`matchDepNames` instead of `matchPackageNames`), so Renovate's group
(#64) stops moving it to 3.15, which the fuzzing library doesn't support yet.
Proved with a Renovate dry run (3.15 offered before, nothing after) and by
running Renovate's own rule matching against the config. Security review
clear; code audit approved.
