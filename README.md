# itgc-lab-change-demo

Demo repository for the [ITGC & Access Review Audit Lab](https://github.com/MingqiZhang7710/ITGC-Access-Review-Audit).
It plays the change pipeline of a fictional company (Larkspur Freight Co.): issues are change tickets
(`LFC-<issue number>`, approved by the `change-approved` label), pull requests are production changes and
GitHub Actions is the CI gate.

- **Baseline window** (PRs #2-#35): no branch protection. Some changes deliberately break the change-management
  controls (self-merged PRs, an approval followed by unreviewed commits, merges with failing CI, missing or
  unapproved tickets, two direct pushes to `main`) so that the audit has exceptions to find.
- **Remediation**: a `ticket-link` required check was added, failing tests were removed, and `main` was protected
  (PR + one non-author approval, stale approvals dismissed, last-push approval, required checks `test` and
  `ticket-link`, enforced for admins, no force pushes).
- **Retest window** (PRs #38-#52): every change was approved by the independent reviewer, passed both checks and
  links an approved ticket.

The repository is kept as evidence. It contains no credentials or personal data.
