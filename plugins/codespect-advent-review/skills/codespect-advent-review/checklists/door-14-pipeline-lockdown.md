# Door 14 · Pipeline Lockdown

From Door 14: Build ("Your build log is public"). https://www.codespect.net/advent/door-14

- [ ] Every `uses:` pinned to a full commit SHA, version as a comment
- [ ] Dependabot or Renovate updates pins, a human reviews the diff
- [ ] Fewer actions; can a 3-line script replace it?
- [ ] Default `permissions: contents: read`
- [ ] Secrets only in the job that needs them
- [ ] Deploy job uses a protected `environment` with required reviewers
- [ ] No `pull_request_target` unless you know exactly why, never with checkout of PR code
- [ ] Short-lived cloud credentials (OIDC)
- [ ] No `curl | bash`
- [ ] `npm ci --ignore-scripts` in CI
- [ ] Logs of public repos never print secrets
If an action you use is compromised: find runs in the window, read logs, rotate every secret those workflows could see.