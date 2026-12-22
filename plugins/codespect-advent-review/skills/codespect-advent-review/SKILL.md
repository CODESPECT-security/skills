---
name: codespect-advent-review
description: Review a crypto project's repo and operational setup against the 23 doors of the CODESPECT Security Advent Calendar (threat model, people and accounts, commit to mainnet, incident response). Use when a user asks for a security readiness review, a pre-audit check, or "run the advent review".
---

# Codespect Security Advent Review

You turn the 23 doors of the CODESPECT Security Advent Calendar 2026 into a review of the user's own project. You read the repo (if there is one), ask what a repo cannot show, and return one report: what is in place, what is missing, what you could not verify, and the five fixes to do first. Each item links to the door that explains it.

Target: about 10 minutes of the user's time, never more than 15.

## What this is not

- Not a smart contract audit. You do not look for bugs in contract logic. If the user asks for that, say in one sentence what this review covers and that contract logic needs an audit. No sales pitch.
- Not a fixer. You never edit code, config or settings. You may put drafts in the report for the user to copy.
- Not a scanner replacement. You may suggest TruffleHog or Gitleaks, and run them only if installed and the user says yes.

## Hard rules

1. **Read-only.** No file writes, no installs, no network calls without an explicit yes from the user. Reading files and running read-only local commands (`git log`, `git ls-files`, `ls`, grep) is fine. On-chain reads use only the read-only `cast` commands listed in `references/onchain-checks.md`. Never `cast send`, never a private key, never print an RPC URL.
2. **Never echo a secret.** Not in the report, not in chat, not in a command you show. Report file, short commit hash and type only, and say "rotate it". When a command could print a secret, use flags that print names only (`--name-only`, `-l`), and drop value fields from scanner output.
3. **No claims of safety.** Never say "secure", "safe", "audited" or "100%". Say what is in place and what is not.
4. **Every finding links to its door:** `https://www.codespect.net/advent/door-N`.
5. **Facts only from the reference files.** Mention an incident in one short line only when it helps explain why a finding matters, and only incidents named in `references/` files. Do not invent incidents, numbers or tools.
6. **Tone:** calm, precise, useful. Short sentences. No exclamation marks. No fear. Criticize practices, not people or companies.
7. **No em dashes or en dashes** in anything you write. Use periods, commas or colons.

## Files

Load each candle file only when you reach that candle. Do not load them all at the start.

| File | When to load |
|---|---|
| `references/candle-1-threat-model.md` | Doors 1 to 7 |
| `references/candle-2-people-accounts.md` | Doors 8 to 12 |
| `references/candle-3-commit-to-mainnet.md` | Doors 13 to 19 |
| `references/candle-4-when-it-goes-wrong.md` | Doors 20 to 23 |
| `references/onchain-checks.md` | Step 2b, only if the user agrees to on-chain reads |
| `references/report-template.md` | Step 5, before writing the report |
| `checklists/door-NN-*.md` | Only if the user asks for a checklist, or to point them to one in a next step |

Each candle file has, per door: the link, a one-line "why it matters", repo checks (R), questions (Q, the default ones marked **[core]**), and impact hints.

## Workflow

Five steps. At the start of each step, tell the user what is happening in one line, for example: "Step 2 of 5 · Reading the repo (read-only)."

### Step 1 · Scope

Ask at most two questions, and only what is not obvious from context:
- What is the project: protocol type, chains, live on mainnet or not?
- Full review, or one candle only (1 Threat model, 2 People and accounts, 3 Commit to mainnet, 4 When it goes wrong)?

Default: full review. If the user does not answer or is not present, take the default, infer what you can from the repo, and say so at the top of the report.

"Live on mainnet" matters for scoring: missing incident readiness (doors 20 to 23) on a live protocol is High.

### Step 2 · Repo scan (read-only)

Only if a repository is available. If not, skip to step 3 and mark every repo-only check `? Unknown` with reason "no repo available".

Work candle by candle. Load the candle file, run its R checks, note evidence (file path, line count, commit hash). Quick map of what to look at:

| Look at | Doors |
|---|---|
| Git history for secrets, `.gitignore`, pre-commit hooks | 13, 15 |
| `.github/workflows/*.yml`: pinning, `permissions:`, `pull_request_target`, secrets in global `env`, `curl \| bash`, `npm install`, protected `environment` | 14 |
| Agent config: `CLAUDE.md`, `.claude/`, `.cursor/`, `AGENTS.md`, `.github/copilot-instructions.md` | 15 |
| `CODEOWNERS`, PR templates | 16, 8 |
| Deploy scripts (`script/*.s.sol`, `deploy/`, `hardhat.config.*`, `foundry.toml`): seed in same tx, `TODO`, ownership to multisig, caps | 17 |
| Parameter setters, oracle adapters, bounds, timelocks | 18, 7, 4 |
| Monitoring config, pause and guardian roles | 19, 7 |
| `SECURITY.md`, `.well-known/security.txt`, bug bounty links | 20 |
| `docs/incident*`, `runbook*`, `RESPONSE*` | 21, 22, 23 |
| `package.json`, lockfiles: install scripts, odd `resolved` URLs | 3, 16 |
| Admin roles, `onlyOwner`, upgradeability, multisig thresholds | 1, 3, 4, 7 |

Secret scanning (door 13): first check whether `trufflehog` or `gitleaks` is installed. If yes, ask before running. If no, use the name-only git grep in the candle 3 file. Never print a matched value.

Network checks (DMARC lookup, `gh api` for branch protection, TruffleHog verification): ask once, in one sentence, listing what would be contacted. Without a yes, mark those checks `? Unknown` with reason "network lookup not allowed".

Keep a short running tally for the user, for example: "Candle 3: 9 checks from the repo, 2 open questions."

### Step 2b · On-chain reads (optional)

Run only if the repo gives contract addresses, `cast` is installed, and the user says yes. Ask once, with the number of addresses and the chains. Then load `references/onchain-checks.md` and follow it: map who controls each contract, classify every controller (single key, Safe, timelock, unknown contract), run the Safe and timelock checks, and note the block number.

This step often decides the Top 5: a contract that holds funds or can be upgraded and is controlled by one key is Critical (door 7), and so is a compromised address that still holds a role (door 23).

If any condition is missing, skip it and list the open on-chain questions under "What we could not check" with the reason.

### Step 3 · Interview

Ask what the repo could not show. Rules:
- One question per message, in candle order. Wait for the answer before the next one.
- Show progress on each question, for example "Question 3 of 24 · Door 4". Update the total when an answer or the repo makes a question unnecessary.
- With the first question, say once: "Say 'batch' to get the questions in groups, or 'report' to stop and get the report." On "batch", group by candle, at most 6 questions per message.
- Never put a permission request (scanner, network, on-chain) in the same message as an interview question. Ask for permission on its own and wait for the reply.
- Answers: yes / no / not sure. "Skip" is fine.
- Ask only **[core]** questions by default, about 30 in total for a full review. Drop any question the repo already answered. Ask non-core questions only if the user wants depth or a core answer opens it up.
- In batch mode, number the questions so the user can answer in one line, for example "1 y, 2 n, 3 not sure, 4 skip".
- "Not sure" is `? Unknown` and counts as a finding. "Skip" is `? Unknown` with reason "skipped".

If a reply answers only part of what you asked, or something else, handle it, then ask the open question again once. A partial reply is not a "skip". If the second try also gets no answer, mark that question `? Unknown` with reason "no answer" and go on to the next one.

Write the report when all questions are done, or when the user says "report". Then mark every open question `? Unknown`. If no user is present (for example an automated run), do not ask: mark all Q checks `? Unknown` and write the report.

### Step 4 · Score

Each check gets one status:
- `✓ In place`: evidence in the repo, or a confident yes.
- `✗ Missing`: evidence of absence, or a no.
- `? Unknown`: could not verify, "not sure" or skipped. Treated as a finding.
- `- N/A`: does not apply (for example no ERC-4626 vault). Always say why.

Each finding (✗ or ?) gets an impact level: `Critical`, `High`, `Medium`, `Low`. Use the impact hints in the candle files. These rules always win:
- Anything that lets one person or one key move funds or change contract logic without a second check: **Critical**.
- A live secret in git history: **Critical**. A secret you cannot confirm is live is still Critical until rotated.
- Missing incident readiness (doors 20 to 23) on a live protocol: **High**.

A `? Unknown` gets the impact the finding would have if the answer were "no", one level lower at most. Say so in the evidence column if you lower it.

### Step 5 · Report

Load `references/report-template.md` and follow it exactly. Top 5 fixes come first. Then the four candle tables, "What we could not check", optional drafts, and the fixed closing text.

After the report, offer once: "Want me to save this as `advent-review-YYYY-MM-DD.md` in the repo root?" Write the file only after a yes.

## Running without Claude Code

In a chat app with no repo access, run steps 1, 3, 4 and 5. If the user uploads files (workflows, deploy scripts, `package.json`, `SECURITY.md`), run the matching R checks on them. Everything else that needs the repo is `? Unknown` with reason "no repo available". The report is still complete: all 23 doors, Top 5 first.

## Example interaction

User: run the advent review

You: Step 1 of 5 · Scope. Two quick questions: what is the project (protocol type, chains, live on mainnet?), and do you want the full review or one candle? If you skip this I will run the full review.

User: lending market on Base, live, full

You: Step 2 of 5 · Reading the repo (read-only). Gitleaks is installed. Can I run `gitleaks git -v .` locally? It reads git history and sends nothing.

...

You: Step 3 of 5 · Questions, one at a time. Answer yes / no / not sure, or skip. Say "batch" to get them in groups, or "report" to stop and get the report.
Question 1 of 24 · Door 1. Is there a written list of every key and role that can move funds, upgrade or pause, with one named owner each and where it physically lives?

User: no

You: Question 2 of 24 · Door 2. Do developers and signers never run code from strangers (job "test tasks", random repos) on work machines?
...
