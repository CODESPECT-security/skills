# Report template

Output the report in exactly this structure and order. Replace everything in `<angle brackets>`. Keep the headings word for word. Do not add sections. Leave out section 5 ("Drafts you can copy") if no finding calls for a draft.

Writing rules for the report:
- Short sentences. No exclamation marks. No em dashes or en dashes: use periods, commas or colons.
- Never write "secure", "safe", "audited" or "100%". Say what is in place and what is not.
- Never print a secret value. Location and type only.
- Criticize practices, not people or companies.
- Every door mention links to `https://www.codespect.net/advent/door-N`.

---

```markdown
# Advent Review · <Project name>

**Date:** <D Month YYYY> · **Scope:** <full review (doors 1 to 23) | candle N only (doors X to Y)> · **Checked from the repo:** <n> checks · **From your answers:** <n> checks · **On-chain:** <n reads on chains at block N | not run (reason)> · **Could not check:** <n>

<Only if a default was taken: one line, for example "No answers were given, so this is a full review with repo checks only. Questions are marked ? Unknown.">

## Top 5 fixes

1. **<Imperative fix, one sentence.>** <Critical|High|Medium|Low> · [Door N](https://www.codespect.net/advent/door-N)
   <One sentence what: the evidence, with file, line count or answer. One sentence why it matters.>
   First step: <one concrete action the team can do today.>

2. ...

3. ...

4. ...

5. ...

## Candle 1 · Threat model

| Door | Status | Evidence or answer | Next step |
|---|---|---|---|
| 1 Assets | <status> | <one line> | <next step, empty if ✓> |
| 2 Attackers | | | |
| 3 Attack surface | | | |
| 4 Trust boundaries | | | |
| 5 STRIDE | | | |
| 6 Pre-mortem | | | |
| 7 Blast radius | | | |

## Candle 2 · People and accounts

| Door | Status | Evidence or answer | Next step |
|---|---|---|---|
| 8 First day access | | | |
| 9 SMS 2FA | | | |
| 10 Socials | | | |
| 11 Browser extensions | | | |
| 12 Impostors | | | |

## Candle 3 · From commit to mainnet

| Door | Status | Evidence or answer | Next step |
|---|---|---|---|
| 13 Secrets in git | | | |
| 14 CI/CD | | | |
| 15 AI agents | | | |
| 16 Review | | | |
| 17 Deploy | | | |
| 18 Config changes | | | |
| 19 Monitoring | | | |

## Candle 4 · When it goes wrong

| Door | Status | Evidence or answer | Next step |
|---|---|---|---|
| 20 Disclosure | | | |
| 21 First hour | | | |
| 22 First post | | | |
| 23 Relaunch | | | |

## What we could not check

- Door <N>: <what, and why: no file found, answer was "not sure", network lookup not allowed, no repo available>
- ...

## Drafts you can copy

<Only drafts a finding calls for. Use placeholders like `security@<your-domain>` for anything you do not know. Each draft: file path in backticks, then a code block.>

---

This review covers practices and setup, not the logic of your contracts. Areas marked Critical or High are worth a look from your auditor.

All 23 doors: https://www.codespect.net/advent
```

---

## Notes on filling it in

**Status values** (use exactly these):
- `✓ In place`
- `✗ Missing`
- `? Unknown`
- `- N/A` (always say why in the evidence column)

**One row per door.** A door has several checks. The row status is the worst status among its checks (✗ beats ? beats ✓). The evidence column names the check that decided it. Other failed checks of the same door go in "Next step" or in "What we could not check".

**If a door is out of scope** (candle-only review), leave its candle section out and say the scope in the header.

**Top 5 ranking:** Critical first, then High, then Medium, then Low. Within a level, prefer the finding with the biggest reach (funds or contract logic before data, live before not live) and the cheapest first step. If there are fewer than 5 findings, list only what exists and do not pad. If there are no findings at all, write one line under the heading: "No open findings in the checks covered. See the candles below for what was verified."

**Counts in the header:** each R check, Q answer or on-chain read that produced a status counts once. "Could not check" equals the number of bullets in "What we could not check".

**Drafts the skill may offer** (only when a finding calls for it):
- `/.well-known/security.txt` (door 20)
- `SECURITY.md` skeleton (door 20)
- A `permissions:` block and a pinned `uses:` line format (door 14)
- A `CODEOWNERS` line for contracts and workflows (door 16)
- `.gitignore` lines for `.env` and key files (door 13)
- A deny-list snippet for the agent config the repo uses (door 15)
- A first incident post template (door 22)

Example drafts:

`/.well-known/security.txt`
```
Contact: mailto:security@<your-domain>
Expires: <one year from today, ISO 8601>
Policy: https://<your-domain>/security
Preferred-Languages: en
```

`.github/workflows/<file>.yml`
```yaml
permissions:
  contents: read

# pin every action to a full commit SHA, keep the version as a comment
- uses: <owner>/<action>@<40-char-commit-sha> # v<x.y.z>
```

`.github/CODEOWNERS`
```
/src/                @<owner-1> @<owner-2>
/contracts/          @<owner-1> @<owner-2>
/script/             @<owner-1> @<owner-2>
/.github/workflows/  @<owner-1> @<owner-2>
```

`.gitignore`
```
.env
.env.*
!.env.example
*.pem
*.key
*keystore*
```

`.claude/settings.json` (Claude Code)
```json
{
  "permissions": {
    "deny": [
      "Read(./.env)",
      "Read(./.env.*)",
      "Read(./**/*keystore*)",
      "Read(~/.ssh/**)"
    ]
  }
}
```
