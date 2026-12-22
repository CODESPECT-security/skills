# Candle 3 · From commit to mainnet (doors 13 to 19)

How to use this file: this is the candle where the repo says the most. Run every repo check first. Ask only the **[core]** questions the repo did not answer.

Never print a secret value. Report file, commit (short hash) and secret type only.

---

## Door 13 · Commit ("Git never forgets")

Link: https://www.codespect.net/advent/door-13 · Checklist: `checklists/door-13-leaked-key-drill.md`

Why it matters: Unlonely, June 2024. A repo was made public for a grant application with a wallet key still in history. Drained in 2 minutes. GitGuardian: 70% of secrets leaked in 2022 were still valid.

**R · repo checks**
1. Check if a scanner is installed: `trufflehog --version`, `gitleaks version`. If one is, ask: "Can I run `<command>` locally? It reads git history and sends nothing." Commands:
   - `trufflehog git file://. --results=verified` (note: verification contacts providers, so it needs a network yes; without it use `--no-verification`)
   - `gitleaks git -v .` (in older versions: `gitleaks detect -v`)
   When summarizing scanner output, keep only file, commit, rule or detector name. Drop the secret value and any `Match`, `Secret` or `Raw` fields.
2. If no scanner: grep history for patterns, printing only names, never matched content. Example:
   ```
   git log --all -G "PRIVATE_KEY|MNEMONIC|BEGIN (RSA|EC|OPENSSH) PRIVATE KEY|0x[0-9a-fA-F]{64}|AKIA[0-9A-Z]{16}|ghp_[0-9A-Za-z]{36}|xox[baprs]-|sk_live_" --format="%h %s" --name-only
   ```
   Then classify each hit by type (wallet key, mnemonic, cloud key, GitHub token, RPC URL with key) from the variable name or pattern. A 64-hex string may be a hash, not a key: say "possible private key, confirm".
3. Files that should never be committed, in history: `git log --all --diff-filter=A --name-only --format="%h" -- "*.env" ".env*" "*keystore*" "*.pem" "*.key" "id_rsa*" "*.secret*"`.
4. `.gitignore` covers `.env`, `.env.*`, keystores, `*.pem`, `*.key`, broadcast folders with private data.
5. Pre-commit hook: `.pre-commit-config.yaml`, `.husky/`, `lefthook.yml` with gitleaks or trufflehog.

**Q · questions**
- **[core]** Are GitHub secret scanning and push protection on for the organization?
- Are deployer and treasury keys ever stored in a file (`.env`, keystore on disk)?

**Impact hints**
- A real secret (key, mnemonic, token) anywhere in git history: Critical. The fix is "rotate it", not "delete it". For wallet keys: move roles, ownership and funds to a new address.
- `.env` not in `.gitignore`: High.
- No pre-commit scanning and no push protection: Medium.

---

## Door 14 · Build ("Your build log is public")

Link: https://www.codespect.net/advent/door-14 · Checklist: `checklists/door-14-pipeline-lockdown.md`

Why it matters: tj-actions/changed-files, March 2025. Existing tags were moved to a malicious commit; 23,000+ repos used it and pipelines printed secrets into logs.

**R · repo checks** in `.github/workflows/*.yml` (and `.gitlab-ci.yml`, `.circleci/` if present, same ideas):

| Look for | Risk | Fix |
|---|---|---|
| `pull_request_target:` | Fork PRs run with your secrets | `pull_request:` |
| `permissions: write-all`, or no `permissions:` at all | Every step can push and move tags | `contents: read`, more per job only |
| Secrets (`DEPLOYER_KEY`, `PRIVATE_KEY`, any `${{ secrets.* }}`) in top-level `env:` | Every step sees the key | Only in deploy job behind `environment` approval |
| `uses: owner/action@v45` (tag) or `@main` / `@master` (branch) | Tag or branch can move | Full 40-char commit SHA, version as comment |
| `curl ... \| bash`, `curl ... \| sh`, `wget ... \| sh` | Runs whatever the server returns | Pinned version and checksum |
| `npm install`, `yarn install` without `--frozen-lockfile` / `--immutable`, no `--ignore-scripts` | Install scripts of hundreds of packages | `npm ci --ignore-scripts` |
| Deploy job without `environment:` | No human approval before deploy | Protected `environment` with required reviewers |

Count them: "4 of 6 `uses:` lines point to tags" is better than "some actions are unpinned". First-party `actions/*` on a tag is still a finding, rank it lower than third-party.

**Q · questions**
- Only if no workflows are in the repo: **[core]** Where does CI/CD run, and are deploy secrets limited to the deploy job with a required approval?

**Impact hints**
- `pull_request_target` with checkout of PR code, or a key that moves funds in global `env`: Critical.
- Third-party actions on tags or branches: High.
- No `permissions:` block, `npm install` in CI, no protected deploy environment: Medium.

---

## Door 15 · AI teammate ("It only asked to fix a test")

Link: https://www.codespect.net/advent/door-15 · Checklist: `checklists/door-15-ai-agent-house-rules.md`

Why it matters: Nx "s1ngularity", August 2025. Malicious package versions ran installed AI CLIs with permission checks off to hunt for keys and wallets; GitGuardian counted 2,349 leaked credentials.

**R · repo checks**
- Agent config files: `CLAUDE.md`, `.claude/settings.json`, `.claude/settings.local.json`, `.cursor/`, `.cursorrules`, `AGENTS.md`, `.github/copilot-instructions.md`, `.windsurfrules`, `.aider*`.
- Deny-lists: do they block reading `.env`, keystores, `~/.ssh`, wallet folders? (In Claude Code: `permissions.deny` with entries like `Read(./.env)`.)
- Auto-approve or broad allow: `defaultMode: "bypassPermissions"`, `--dangerously-skip-permissions` or `--yolo` in scripts, `Bash(*)` allow rules.
- Instructions that tell agents to `git add -A`, `git add .`, push to main, or force-push.
- `.claude/settings.local.json` committed to git (it is meant to be local): note it.

**Q · questions**
- **[core]** Do AI coding agents run on machines that also hold real keys, wallets or production `.env` files, and is auto-approve ever on there?

**Impact hints**
- Auto-approve on a machine with real credentials: High (Critical if deployer or treasury keys are readable).
- No deny-list for `.env` and keystores: Medium.
- Instructions to push to main or `git add -A`: Medium.

---

## Door 16 · Review ("You approved what GitHub showed you")

Link: https://www.codespect.net/advent/door-16 · Checklist: `checklists/door-16-review-checklist.md`

Why it matters: xz utils, 2024. A trusted maintainer hid a backdoor in binary test files plus a build script.

**R · repo checks**
- `CODEOWNERS` (root, `.github/`, `docs/`): covers contracts (`src/`, `contracts/`), `.github/workflows/`, lockfiles, deploy scripts? Two owners for those paths?
- PR template (`.github/pull_request_template.md`) asks about access control, workflows, dependencies.
- Branch protection is not visible in the repo. If `gh` is installed and authenticated, you may ask to run `gh api repos/{owner}/{repo}/branches/{branch}/protection` (network, needs a yes). Otherwise ask.
- Binary files in the repo: `git ls-files | grep -Ei "\.(bin|gz|xz|zip|so|dylib|dll|exe)$"`. Note them as review targets, not as findings by themselves.

**Q · questions**
- **[core]** Does branch protection require at least one review (two for contracts and CI), block self-approval and block force pushes to main?
- Do reviewers unfold lockfiles, workflows and binary files?

**Impact hints**
- One person can merge contract or CI changes without review: Critical (one person changes logic without a second check).
- No CODEOWNERS on contracts and CI: Medium.
- Remind once: changes after the audited commit are not covered by the audit.

---

## Door 17 · Deploy ("The fix was in the audit. Not in the script.")

Link: https://www.codespect.net/advent/door-17 · Checklist: `checklists/door-17-deploy-day-runbook.md`

Why it matters: ResupplyFi, June 2025, a nearly empty ERC-4626 vault was used as collateral, about $9.6M lost hours after launch. Sonne Finance, May 2024, seeding was split across transactions, about $20M lost. CODESPECT: "We find share inflation in audits again and again. Different codebases, same empty vault."

**R · repo checks** in `script/*.s.sol`, `deploy/`, `scripts/`, `ignition/`, `hardhat.config.*`, `foundry.toml`:
- `TODO`, `FIXME`, `later`, `run after`, `manual step` in deploy scripts. Any of these near seed, cap, owner, role, oracle, pause: finding.
- ERC-4626 vaults or Compound v2 style markets (`ERC4626`, `cToken`, `CErc20`, `_supportMarket`, `Comptroller`): is a seed deposit made in the same transaction as the deploy (factory, multicall, or constructor), with shares sent to a dead address?
- Ownership and roles: are they transferred to a multisig or timelock at the end of the script, or left on `msg.sender` / the deployer?
- Caps and limits set before the contract is listed as collateral or opened for deposits.
- Fork dry-run: `--fork-url` in scripts or Makefile, or docs that describe it.

**Q · questions**
- **[core]** Is every audit mitigation a line in the deploy script (not a note in a doc), and is each deploy dry-run on a mainnet fork first?

**Impact hints**
- Empty vault or market can exist for any block (seed later, seed next tx): Critical.
- Ownership or admin role left on the deployer EOA after the script: Critical.
- Security-related `TODO` in a deploy script: High.
- No fork dry-run: Medium.

---

## Door 18 · Config ("One number. Sixty borrowers.")

Link: https://www.codespect.net/advent/door-18 · Checklist: `checklists/door-18-config-change-checklist.md`

Why it matters: Aave CAPO, 10 March 2026. An automated ratio update capped wstETH about 2.85% low; 34 accounts, about $27M liquidated.

**R · repo checks**
- Setter functions for risk parameters (`set*`, `update*` on LTV, caps, oracle, rate): do they enforce hard bounds (`require(new <= MAX)`, custom errors)?
- Automated updaters (keepers, bots, scripts) that change parameters: limits on size and frequency, circuit breaker.
- Parameter change scripts: do they simulate on a fork first?

**Q · questions**
- **[core]** Are parameter changes simulated on a fork against live positions before they execute, and are automated updates limited in size and frequency?

**Impact hints**
- Automated parameter updates with no bounds and no human check: High.
- Setters without hard bounds: Medium.

---

## Door 19 · Monitor ("It's 3:12 a.m. Does your phone ring?")

Link: https://www.codespect.net/advent/door-19 · Checklist: `checklists/door-19-alert-starter-kit.md`

Why it matters: Sonne Finance noticed its exploit about 25 minutes in.

**R · repo checks**
- Monitoring config or references: Forta bots, Tenderly alerts, Hypernative, Hexagate, Cyvers, OpenZeppelin Defender/Monitor, custom alert scripts.
- Which of the five wake-up signals are covered: large outflow in one block, admin or role change, oracle deviation, fresh unverified contract with flash loan, unscheduled pause / unpause / upgrade / timelock execution.
- Pause or guardian role in contracts and a script to call it.

**Q · questions**
- **[core]** Who is woken up by a phone call at 3 a.m. if 1% of the vault leaves in one block, and can they pause (or reach someone who can) in under 5 minutes?
- Has the pause been tested on a fork?

**Impact hints**
- Live protocol with no wake-up alerts or no on-call: High.
- Alerts exist but go to a muted channel: High.
- Pause never tested: Medium.
