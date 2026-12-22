# Candle 1 · Threat model (doors 1 to 7)

How to use this file: for each door, run the repo checks (R) if a repo is available, then ask the questions (Q) that the repo did not answer. Questions marked **[core]** are part of the default ~30 question interview. Ask the others only if the user wants a deeper review of this candle or a core answer was "no" or "not sure".

Status rules are in `SKILL.md`. "Not sure" is `? Unknown` and counts as a finding.

---

## Door 1 · Know what you're guarding (Assets)

Link: https://www.codespect.net/advent/door-1 · Checklist: `checklists/door-01-asset-inventory.md`

Why it matters (one line, if needed): Balancer, September 2023. The registrar was social engineered and the frontend served a fork that asked for approvals. About $238k stolen.

**R · repo checks**
- Find admin, owner, upgrade and pause roles in contracts: `onlyOwner`, `Ownable`, `AccessControl` role constants, `DEFAULT_ADMIN_ROLE`, `UUPSUpgradeable`, `TransparentUpgradeableProxy`, `ProxyAdmin`, `pause()`, `guardian`.
- List who receives them in deploy scripts (`transferOwnership`, `grantRole`, `changeAdmin`). Note any role left on the deployer EOA.
- Look for a written inventory: `docs/assets*`, `SECURITY.md`, `docs/security*`, `threat-model*`.

**Q · questions**
- **[core]** Is there a written list of every key and role that can move funds, upgrade or pause, with one named owner each and where it physically lives?
- Is the domain registrar and DNS account on that list, with its 2FA device?
- Do old deployer keys or test contracts on mainnet still hold funds or roles?

**Impact hints**
- Role left on a deployer EOA that can move funds or upgrade: Critical (one key, no second check).
- No inventory at all: Medium. No inventory and a live protocol with upgradeable contracts: High.

---

## Door 2 · Meet your attackers

Link: https://www.codespect.net/advent/door-2 · Checklist: `checklists/door-02-attacker-cards.md`

Why it matters: Ronin, March 2022. A fake job offer delivered spyware, 4 of 9 validator keys were taken, the fifth came from a permission never revoked. About $540M.

**R · repo checks**: none. Mark R as N/A for this door.

**Q · questions**
- **[core]** Do developers and signers never run code from strangers (job "test tasks", random repos) on work machines?
- Has the team named its top 3 likely attacker types and the asset each would go for first?

**Impact hints**
- Strangers' code runs on machines that also sign or hold deploy keys: High.
- No named attackers: Low.

---

## Door 3 · Count your doors (Attack surface)

Link: https://www.codespect.net/advent/door-3 · Checklist: `checklists/door-03-attack-surface.md`

Why it matters: Ledger Connect Kit, 14 December 2023. A former employee's npm access was never revoked. A drainer shipped to every dApp loading the kit. About $600k stolen.

**R · repo checks**
- `package.json`: `preinstall`, `install`, `postinstall` scripts; dependency ranges like `^`, `~`, `*`, `latest`.
- Lockfile committed (`package-lock.json`, `yarn.lock`, `pnpm-lock.yaml`, `bun.lockb`). If missing: finding.
- Lockfile `resolved` URLs that are not the official registry (`registry.npmjs.org`, `registry.yarnpkg.com`). Report the package and URL host.
- Frontend loading third-party scripts at runtime: `<script src="https://` in HTML, CDN imports, wallet connector kits loaded by URL.
- `foundry.toml` / `remappings.txt` / `.gitmodules`: libraries pinned to a commit or tag.

**Q · questions**
- **[core]** Does your offboarding checklist cover GitHub, npm, cloud, registrar, multisig, socials and password vaults, and did you check the last person who left really lost access?
- Who has publishing rights on the packages you publish, right now?

**Impact hints**
- Unofficial `resolved` URL in a lockfile: High, ask the user to check it before anything else.
- No offboarding for npm or registrar: High if the team publishes packages or runs a frontend.
- Unpinned ranges with a committed lockfile: Low. Without a lockfile: Medium.

---

## Door 4 · Who do you trust blindly? (Trust boundaries)

Link: https://www.codespect.net/advent/door-4 · Checklist: `checklists/door-04-trust-boundary-map.md`

Why it matters: Bybit, February 2025. The multisig UI JavaScript was modified and signers signed something else. About $1.5B.

**R · repo checks**
- Oracle adapters and RPC usage: is there any second source or sanity check (staleness, deviation)? Grep `latestRoundData`, `updatedAt`, `getPrice`, `TWAP`.
- Docs describing the multisig signing process (`docs/signing*`, `docs/ops*`).

**Q · questions**
- **[core]** Do signers verify the raw transaction (target, calldata, value, hash) on a second device, not only in the multisig UI that built it?
- Is it written down which external parties you trust (oracle, RPC, multisig UI, custody dashboard) and who can change each of them?

**Impact hints**
- Signers verify only on the same screen: High (Critical if the multisig controls upgrades or treasury and there is no timelock).
- Oracle read without staleness check: Medium, and note it is a practice observation, not a contract audit finding.

---

## Door 5 · STRIDE for crypto teams

Link: https://www.codespect.net/advent/door-5 · Checklist: `checklists/door-05-stride-cheat-sheet.md`

Why it matters, pick the letter that fits the finding:
- R: on-chain is logged forever, cloud, CI and DNS changes often are not.
- I: Slope wallet, August 2022, seed phrases sent to a logging server, 9,231 wallets drained.
- D: Parity multisig, November 2017, a shared library was deleted, about 513,000 ETH frozen.

**R · repo checks**
- Logging of secrets: grep for `console.log`, `logger.`, `print(` near `privateKey`, `mnemonic`, `seed`, `PRIVATE_KEY`, `apiKey`. Report file and line only.
- Third-party SDKs that send data out (analytics, error reporting) in wallet or key handling code.

**Q · questions**
- **[core]** Are off-chain admin actions (cloud console, CI settings, DNS changes) logged so you can prove who did what?
- Is there any single shared dependency (library, contract, service) that, if broken, freezes everyone's funds?

**Impact hints**
- Secret written to a log: High (Critical if it is a key that can move funds).
- No off-chain audit logs: Medium.

---

## Door 6 · Pre-mortem

Link: https://www.codespect.net/advent/door-6 · Checklist: `checklists/door-06-pre-mortem.md`

Why it matters: Gary Klein's premortem technique (HBR, 2007). Imagining the event already happened raises the ability to identify reasons by about 30%.

**R · repo checks**: look for `docs/premortem*`, `docs/threat-model*`, `docs/risks*`. Otherwise N/A.

**Q · questions**
- **[core]** Has everyone who can deploy, sign or answer users run a pre-mortem (or similar exercise) in the last 12 months?

**Impact hints**
- Never run: Low on its own. Medium if doors 1 and 4 are also missing.

---

## Door 7 · Blast radius ("Close the bulkheads")

Link: https://www.codespect.net/advent/door-7 · Checklist: `checklists/door-07-fire-doors.md`

Why it matters: Harmony Horizon bridge, June 2022. A 2 of 5 multisig, two keys compromised, about $100M gone in 11 transactions.

**R · repo checks**
- Timelock: `TimelockController`, `minDelay`, custom delay variables. Note the delay value.
- Role separation: are deploy, upgrade, pause and treasury roles different addresses or the same one in deploy config?
- Multisig threshold if visible (Safe setup scripts, `threshold`, `getThreshold`, config files). A threshold below a real majority (for example 2 of 5) is a finding.
- Withdrawal or rate limits: `dailyLimit`, `rateLimit`, `maxWithdraw`, caps.
- Pause guardian: can the pause role also move funds, upgrade, or change parameters?

**Q · questions** (ask only what the repo did not show)
- **[core]** Do upgrades and admin actions go through a timelock long enough for someone to notice, and is the multisig threshold a real majority?
- **[core]** Is there a pause guardian who can stop the protocol fast but cannot move funds, and has the pause been tested on a fork?
- Do bots and keepers hold only the funds and permissions they need?

**Impact hints**
- One key (EOA or a single role holder) can upgrade or move funds with no timelock and no second signer: Critical.
- Multisig without a real majority, or no timelock on upgrades: High.
- No withdrawal limits: Medium.
