# Door 16 · The Review Checklist

From Door 16: Review ("You approved what GitHub showed you"). https://www.codespect.net/advent/door-16

Always unfold:
- [ ] Every "Load diff"
- [ ] Lockfiles: same version but new `resolved` URL or `integrity` hash is a red flag
- [ ] `.github/workflows/`, build scripts, Dockerfiles, Makefiles, `package.json` scripts
- [ ] Binary files: why do they exist, where from
- [ ] Access control: every changed `require`, modifier, role or `onlyOwner`
Make hiding harder:
- [ ] Formatting changes in their own PR
- [ ] Mark generated files, keep them out of hand-written PRs
- [ ] Use "Hide whitespace"
Who reviews:
- [ ] Two reviewers for contracts, access control, CI and dependencies (CODEOWNERS)
- [ ] Branch protection: no merge without review, no self-approval, no force push to main
- [ ] Trust is not a reason to review less
- Note: changes that land after the audited commit are not covered by the audit.