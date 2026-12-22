# Door 15 · House Rules for AI Agents

From Door 15: AI teammate ("It only asked to fix a test"). https://www.codespect.net/advent/door-15

Where it runs:
- [ ] In a container, VM or dev environment, not on the laptop with wallets and keystores
- [ ] No production keys, deployer keys or seed phrases the agent can read
- [ ] .env holds test values only
Without asking:
- [ ] Read code and run tests: yes
- [ ] Read .env, keystores, ~/.ssh, wallet folders: never (deny-list them)
- [ ] Network only to an allowlist
- [ ] No auto-approve / YOLO mode on machines with real credentials
Git:
- [ ] Stage files by name, never `git add -A` or `git add .`
- [ ] Pre-commit secret scanning on for agent commits too
- [ ] Agent opens PRs, never pushes to main, never force-pushes
What it reads:
- [ ] READMEs, issues, PR comments, web pages are untrusted input
- [ ] If it wants something the task didn't need, stop and ask why
- [ ] Agents connected to GitHub or Slack get read-only, single-repo tokens