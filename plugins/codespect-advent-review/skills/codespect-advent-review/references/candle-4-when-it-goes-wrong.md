# Candle 4 · When it goes wrong (doors 20 to 23)

How to use this file: these doors are mostly about people and documents. Run the repo checks, then ask the **[core]** questions one at a time (or in one batch, max 6, if the user chose batch mode).

Scoring rule from the spec: missing incident readiness (doors 20 to 23) on a live protocol is at least High. If the project is not live yet, lower it by one level and say so.

---

## Door 20 · Disclosure ("A whitehat found your bug. Can they find you?")

Link: https://www.codespect.net/advent/door-20 · Checklist: `checklists/door-20-disclosure-kit.md`

Why it matters: Bedrock uniBTC, September 2024. A whitehat could not reach the team; a war room tried for two hours while it was exploited for about $1.8M to $2M.

**R · repo checks**
- `SECURITY.md` (root, `.github/`, `docs/`): has a contact a human reads, a response time, a link to a bug bounty.
- `.well-known/security.txt` in a web folder (`public/`, `static/`, `app/`, `web/`): has `Contact`, `Expires` (not in the past), `Policy`, `Preferred-Languages`.
- Bug bounty links (Immunefi, Cantina, or others) in README or docs.

**Q · questions**
- **[core]** Is there a 24/7 security contact (Telegram, Signal or phone) with an on-call rotation, not only an email or ticket system?
- **[core]** Is your security contact registered with SEAL 911, and have you adopted SEAL Safe Harbor?

**Impact hints**
- No `SECURITY.md`, no `security.txt` and no 24/7 contact on a live protocol: High.
- Expired `security.txt`: Medium.
- Draft: if `security.txt` is missing, add a draft to "Drafts you can copy" with placeholders the user fills in. Never invent their email.

---

## Door 21 · The first hour ("The vault is paused. Now who does what?")

Link: https://www.codespect.net/advent/door-21 · Checklist: `checklists/door-21-first-hour-runbook.md`

Why it matters: Cetus, May 2025, about $223M drained. Fast freezes saved about $162M.

**R · repo checks**: `docs/incident*`, `runbook*`, `RESPONSE*`, `playbook*`, `docs/ops*`. Check whether they name roles, backups, a freeze contact list and templates.

**Q · questions**
- **[core]** Are the first-hour roles named in advance (Incident lead, Tracer, Freeze caller, Comms, Scribe), each with a backup, and is there a freeze contact list for exchanges, bridges and stablecoin issuers?

**Impact hints**
- No named roles or no freeze contact list on a live protocol: High.
- No tabletop exercise in the last quarter: Low.

---

## Door 22 · The first post ("You have one post. Everyone is reading the replies.")

Link: https://www.codespect.net/advent/door-22 · Checklist: `checklists/door-22-incident-post-templates.md`

Why it matters: Radiant Capital, October 2024. Impostors posted fake revoke links during the incident and one was shared by mistake.

**R · repo checks**: incident post templates in docs (`docs/comms*`, `templates/`). Otherwise N/A.

**Q · questions**
- **[core]** Do you have a ready first-post template that says what is paused, what users should do, when the next update comes, and "We will never DM you or post a refund link"?

**Impact hints**
- No template on a live protocol: High.

---

## Door 23 · Relaunch ("The bug is fixed. Are you ready to unpause?")

Link: https://www.codespect.net/advent/door-23 · Checklist: `checklists/door-23-relaunch-checklist.md`

Why it matters: UwU Lend, June 2024. After about $20M was drained, the team relaunched; three days later the same attacker took $3.7M more using tokens from the first exploit that were still accepted as collateral.

**R · repo checks**: relaunch or post-incident checklist in docs. Otherwise N/A.

**Q · questions**
- **[core]** Is there a written relaunch checklist: auditor reviews the fix, same pattern checked in every market, attacker positions frozen or removed as collateral, low caps, withdrawals first?

**Impact hints**
- No relaunch checklist on a live protocol: High.
