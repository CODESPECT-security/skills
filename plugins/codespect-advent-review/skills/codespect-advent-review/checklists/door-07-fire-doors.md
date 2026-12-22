# Door 7 · 10 Fire Doors

From Door 7: Blast radius ("Close the bulkheads"). https://www.codespect.net/advent/door-7

For each: do we have it, when was it last tested?
1. Withdrawal limits: no single key or bot can move more than X per day
2. Timelock on admin and upgrade actions, long enough for someone to notice
3. Different keys for different roles (deploy, upgrade, pause, treasury)
4. Multisig thresholds that need a real majority, not "2 of 5"
5. Signers on separate devices, in separate places, ideally separate companies
6. Hot wallet holds only what operations need this week; the rest is cold
7. Bots and keepers hold only the funds and permissions they need
8. A pause guardian who can stop the protocol fast, and who can't steal anything
9. Governance changes wait for a delay and need a meaningful quorum
10. Separate environments: test keys never touch mainnet, dev laptops never sign

Score: 8 to 10 bulkheads; 4 to 7 one breach floods several compartments; 0 to 3 one key sinks the ship.