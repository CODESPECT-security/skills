# Door 17 · Deploy Day Runbook

From Door 17: Deploy ("The fix was in the audit. Not in the script."). https://www.codespect.net/advent/door-17

Before broadcast:
- [ ] Every audit mitigation is a line in the deploy script, not a note in a doc
- [ ] No `TODO` or "run later" for anything security-related
- [ ] Dry-run on a mainnet fork, read every transaction
Order:
1. Deploy and seed in the same transaction (factory or multicall), dead shares to an address nobody controls
2. Caps and limits before anything can use the contract
3. Only then: list as collateral, open deposits, open borrowing
4. Ownership and roles already point to the multisig
Gaps:
- [ ] Any timelocked step: can anyone execute it once the delay ends?
- [ ] Between two transactions: what can a stranger do right now?
- [ ] New Compound v2 markets and ERC-4626 vaults never sit empty, not even one block
After:
- [ ] Explorer check: dead shares exist, caps set, owner is the multisig
- [ ] Monitoring on before the announcement