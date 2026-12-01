# ip-approvals

One JSON record per code batch submitted for prior approval, under
`records/<project>/<date>-<sha>.json`. The `ip-approval-gate` workflow in
each project repo reads this repo on every pull request to `main` and
refuses the merge unless a record matches the PR's diff hash and is either
past its objection window or explicitly approved. Records are written by
`sandmill-infra/bin/ip-submit.sh`.

Build configuration (own package versions, compiler/base-image/CI-action
pins, dependency updates for upstream security fixes, CI/deployment
configuration) needs no prior approval: see
[policy/build-config.md](policy/build-config.md). Those records carry
`"exempt": "build-config"`.

## Closed 2026-11-30

Dan's notice period at Avail ended on 2026-11-30. Every submission recorded here was
approved (by email or by the build-configuration policy) and merged; the
final summary email of 2026-11-30 disclosed the two build-configuration
changes that went slightly beyond the confirmed categories, and Avail
replied that everything was clear. On 2026-12-01 the `ip-approval-gate`
workflow and branch protection were removed from all five repositories and
this repository was archived. The records are kept as they were.
