# Branch Protection Setup Checklist

Use this checklist when setting up branch protection for a new database repository.

---

## Main Branch (`main` or `master`)

### Required Settings
- [ ] **Require a pull request before merging**
  - [ ] Required approving reviews: ___ (recommend: 1-2)
  - [ ] Dismiss stale pull request approvals when new commits are pushed
  - [ ] Require review from Code Owners
  - [ ] Require approval of the most recent reviewable push

### Status Checks
- [ ] **Require status checks to pass before merging**
  - [ ] Require branches to be up to date before merging
  - [ ] Status checks required:
    - [ ] `DB Risk Check`
    - [ ] `SQL Lint`
    - [ ] `_________________`
    - [ ] `_________________`

### Additional Protection
- [ ] **Require conversation resolution before merging**
- [ ] **Require signed commits**
- [ ] **Require linear history** (optional - enables squash/rebase only)
- [ ] **Include administrators** (admins must follow rules too)

### Restrictions
- [ ] **Restrict who can push to matching branches** (optional)
  - People/teams allowed: _______________
- [ ] **Allow force pushes**: NO
- [ ] **Allow deletions**: NO

---

## Develop Branch (`develop`)

### Settings
- [ ] Require pull request: YES
- [ ] Required approvals: 1
- [ ] Require CODEOWNERS: Optional
- [ ] Status checks: YES (same as main)
- [ ] Allow force push: With lease only
- [ ] Include administrators: YES

---

## Release Branches (`release/*`)

### Settings
- [ ] Require pull request: YES
- [ ] Required approvals: 1 (from release manager)
- [ ] Require status checks: YES
- [ ] Lock branch after release: YES
- [ ] Allow deletions: After release complete

---

## Feature Branches (`feature/*`)

### Settings
- [ ] No branch protection (developer flexibility)
- [ ] OR minimal protection:
  - [ ] Require status checks only
  - [ ] No approval required

---

## Hotfix Branches (`hotfix/*`)

### Settings
- [ ] Require pull request: YES
- [ ] Required approvals: 1 (can be any senior dev)
- [ ] Require status checks: YES
- [ ] Require post-merge review: Create issue automatically

---

## Verification

After setup, verify by attempting:

- [ ] Direct push to main (should FAIL)
- [ ] PR without approval (should BLOCK merge)
- [ ] PR with failing checks (should BLOCK merge)
- [ ] Force push to main (should FAIL)
- [ ] Delete main branch (should FAIL)

---

## Documentation

- [ ] Document branch protection rules in repo README
- [ ] Document emergency bypass procedure
- [ ] Add branch strategy diagram to wiki
- [ ] Notify team of new protections

---

## Notes

_________________________________
_________________________________
_________________________________

**Setup completed by:** _______________
**Date:** _______________
