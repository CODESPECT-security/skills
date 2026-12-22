# Candle 2 · People and accounts (doors 8 to 12)

How to use this file: most of this candle cannot be seen in a repo. Ask the **[core]** questions one at a time (or in one batch, max 6, if the user chose batch mode), yes / no / not sure, "skip" allowed. Run the few repo checks first so you do not ask what you already know.

---

## Door 8 · First day access

Link: https://www.codespect.net/advent/door-8 · Checklist: `checklists/door-08-first-day-access.md`

Why it matters: Coinbase, 2025. Bribed support staff had broader access than the job required; data of 69,461 customers was used for impersonation scams. Kraken, 2025, caught a North Korean applicant with live questions about his claimed city.

**R · repo checks**
- `CODEOWNERS` and docs that list who can merge, deploy or publish. If a single person or a large team alias owns everything: note it.
- Docs for onboarding (`docs/onboarding*`, `CONTRIBUTING.md`) that grant broad access by default.

**Q · questions**
- **[core]** Do new joiners start with least privilege (no push to main, no CI secrets, no deployer key, no registrar login), with every access having an approver and a review date?
- Does hiring include a live, camera-on identity check?

**Impact hints**
- New joiners or contractors get deploy keys, CI secrets or org admin by default: High.
- No review dates on access: Medium.

---

## Door 9 · Kill SMS 2FA

Link: https://www.codespect.net/advent/door-9 · Checklist: `checklists/door-09-kill-sms-2fa.md`

Why it matters: Michael Terpin, 2018, about $24M lost after a SIM swap.

**R · repo checks**: none. N/A.

**Q · questions**
- **[core]** Is SMS still a 2FA or recovery method on your work email, password manager, registrar, GitHub, cloud or exchange accounts?
- **[core]** Does everyone with admin access use hardware keys (two per person, one in a safe)?

**Impact hints**
- SMS or phone recovery on registrar, work email or GitHub org owner accounts: High.
- No hardware keys for admins: High on a live protocol, Medium otherwise.

---

## Door 10 · Your socials are a hot wallet (X + Discord)

Link: https://www.codespect.net/advent/door-10 · Checklist: `checklists/door-10-lock-down-socials.md`

Why it matters: Bored Ape Yacht Club, June 2022. A community manager's Discord account posted a fake giveaway, about 200 ETH in NFTs stolen.

**R · repo checks**: Discord bot code or configs in the repo that request the `Administrator` permission (`permissions=8` in invite URLs, `ADMINISTRATOR` flags). Otherwise N/A.

**Q · questions**
- **[core]** In Discord: are there at most 2 Administrators, no bot with Administrator, and only admins can mention @everyone and edit webhooks?
- Is the X password shared, or do agencies get delegated access?

**Impact hints**
- More than 2 admins or a bot with Administrator: Medium (High if the community is large and the server is the main announcement channel).
- Shared X password: Medium.

---

## Door 11 · Browser extensions ("the silent update")

Link: https://www.codespect.net/advent/door-11 · Checklist: `checklists/door-11-extension-review.md`

Why it matters: Trust Wallet, 24 December 2025. A leaked store API key let attackers publish an update that extracted recovery phrases; about $8.5M from 2,520 addresses.

**R · repo checks**: if the team publishes an extension, check how the store publishing key is handled in CI (it should be treated like a deployer key, see door 14). Otherwise N/A.

**Q · questions**
- **[core]** Do signers keep their wallet in a separate browser profile (or dedicated machine) with no other extensions?
- Does the team have an approved extension list?

**Impact hints**
- Signers sign in a browser profile full of extensions: High.
- No extension policy: Low.

---

## Door 12 · Impostors ("Someone is wearing your face")

Link: https://www.codespect.net/advent/door-12 · Checklist: `checklists/door-12-impostor-playbook.md`

Why it matters: MailerLite, January 2024. A compromised newsletter tool sent drainer links from real addresses of crypto companies.

**R · repo checks**
- SPF, DKIM, DMARC: this needs a DNS lookup. Only run it if the user says yes to network access (for example `nslookup -type=txt _dmarc.example.com` or `dig txt _dmarc.example.com +short`). Without a yes, mark `? Unknown` with reason "network lookup not allowed".
- Website copy that tells users where official announcements come from.

**Q · questions**
- **[core]** Are money, signing, key or access requests always confirmed on a second channel (a number you already have), even when "the CEO" asks?
- Is DMARC set to p=reject on your main domain? (Ask only if the lookup was not allowed.)

**Impact hints**
- No second-channel rule for signing or payments: High.
- DMARC missing or at p=none: Medium.
