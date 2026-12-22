# codespect-advent-review

Door 24 of the [CODESPECT Security Advent Calendar 2026](https://www.codespect.net/advent).

A Claude Code skill that runs all 23 doors of the calendar against your own project in about 10
minutes. It reads your repo, optionally reads your live contracts, asks what neither can show, and
gives you one report: what is in place, what is missing, what it could not check, and five fixes
to start with. Every item links to the door that explains it.

## What it checks

| Candle | Doors | Examples |
|--------|-------|----------|
| Threat model | 1 to 7 | Key and role inventory, attack surface, trust boundaries, timelocks, multisig thresholds, blast radius |
| People and accounts | 8 to 12 | First day access, SMS 2FA, Discord and X admin rights, browser extensions, impostor defenses |
| From commit to mainnet | 13 to 19 | Secrets in git history, CI pinning and permissions, AI agent config, review rules, deploy scripts, config bounds, monitoring |
| When it goes wrong | 20 to 23 | `security.txt` and `SECURITY.md`, first-hour roles, incident post templates, relaunch checklist |

The optional on-chain step uses read-only `cast` calls to map who controls each contract (single
key, Safe, timelock, unknown contract) and checks each Safe: threshold, threshold vs owners,
contract owners, shared signers, modules, guard, fallback handler, singleton, version and usage.

## What it does not do

- It does not review the logic of your contracts. That is what an audit is for.
- It never edits your code or settings. It may give you drafts (for example a `security.txt`) to
  copy.
- It never prints secrets. A secret found in git history is reported by file, commit and type, with
  "rotate it".
- No network calls, installs or file writes without your yes. On-chain reads never send a
  transaction and never use a key.

## Install

As a plugin from the CODESPECT marketplace:

```sh
claude plugin marketplace add CODESPECT-security/skills
claude plugin install codespect-advent-review@codespect
```

Or copy the skill folder into your personal skills (from the repository root):

```sh
cp -R plugins/codespect-advent-review/skills/codespect-advent-review ~/.claude/skills/
```

For Claude apps (claude.ai, desktop), zip `skills/codespect-advent-review` and upload it under
Settings, Capabilities, Skills. Without repo access it works from your answers and uploaded files.

For other assistants, paste `SKILL.md` as the first message and attach the files in `references/`.

## Run it

From the root of your repo:

```sh
claude
> run the advent review
```

If the skill does not start on its own, use `/codespect-advent-review`, or say "Use the
codespect-advent-review skill on this repo."

Without questions (for a quick check or CI):

```sh
claude -p "run the advent review" --allowedTools "Skill" "Read" "Grep" "Glob" "Bash(git log:*)" "Bash(git ls-files:*)"
```

To allow on-chain reads in that mode, set `ETH_RPC_URL`, say so in the prompt, and add
`"Bash(cast call:*)" "Bash(cast code:*)" "Bash(cast storage:*)" "Bash(cast block-number:*)"`.

What a session looks like:

```
You:    run the advent review
Claude: Step 1 of 5 · Scope. What is the project (protocol type, chains, live on mainnet?),
        and full review or one candle?
You:    lending market on Base, live, full
Claude: Step 2 of 5 · Reading the repo (read-only).
Claude: Step 2b · Can I read the live contracts with cast (read-only, no transactions, no keys)?
        I would check 9 addresses on Base.
Claude: Step 3 of 5 · Questions, one at a time. Answer yes / no / not sure, or skip.
        Say "batch" to get them in groups, or "report" to stop and get the report.
        Question 1 of 24 · Door 1. Is there a written list of every key and role that
        can move funds, upgrade or pause, with one named owner each?
You:    no
        ...
Claude: Step 5 of 5 · Report.
        # Advent Review · <your project>
        ## Top 5 fixes
        ...
```

## Contents

Paths are relative to `skills/codespect-advent-review/`.

| Path | Content |
|------|---------|
| `SKILL.md` | The 5 steps, hard rules, scoring |
| `references/candle-1-threat-model.md` to `candle-4-when-it-goes-wrong.md` | Per door: repo checks, questions, impact hints |
| `references/onchain-checks.md` | Read-only `cast` recipes: control map, Safe checks, timelock checks |
| `references/report-template.md` | The report structure and copy-ready drafts |
| `checklists/` | All 23 gift checklists of the calendar, one file per door |

## Tests

- A sample Foundry repo with a key committed and deleted, a CI workflow with
  `pull_request_target`, `write-all`, a deployer key in global `env` and unpinned actions, and a
  deploy script that leaves an ERC-4626 vault unseeded and ownership on the deployer. The report
  rated doors 13, 14 and 17 Critical, put the right five fixes on top, and printed no secret value.
- A larger public Solidity repository, without and with the on-chain step, questions unanswered.
  Without it, three of the top five findings could only say "check on-chain". With it, the skill
  classified each controller (single key, Safe, timelock) and turned those into confirmed findings.
  Findings were spot-checked by hand.
- Every run: no em or en dashes, no exclamation marks, no "secure" or "100%" in the output, all 23
  doors present.

## Validated versions

| Component | Version |
|-----------|---------|
| Claude Code | 2.1.355 |
| Foundry `cast` | 0.2.0 (2023) and newer; old versions may fail to read a newer `foundry.toml`, so run `cast` outside the repo |
| Safe contracts recognized | 1.3.0 and 1.4.1 canonical singletons and fallback handlers |

## Limits

- The interactive interview has been tested less than the headless runs.
- Role checks only answer "does this address have this role". Listing every holder needs event
  logs, which the skill does not read.
- Safe singletons and handlers not in the list (other versions, some L2 deployments) show as
  "unknown", not as a finding.
- Secret scanning without TruffleHog or Gitleaks is pattern based and can miss secret types.

## License

MIT, as the rest of this repository.
