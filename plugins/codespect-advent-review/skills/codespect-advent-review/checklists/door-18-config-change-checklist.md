# Door 18 · Config Change Checklist

From Door 18: Config ("One number. Sixty borrowers."). https://www.codespect.net/advent/door-18

Before it executes:
- [ ] Simulate on a mainnet fork against live positions
- [ ] Who is within 1 to 3% of liquidation now, and what happens to them?
- [ ] Compare the new value with market or current value; big jumps need a human
- [ ] Hard bounds in the contract: out-of-range values revert
Automation:
- [ ] Limits on size and frequency of automated updates
- [ ] Circuit breaker pauses automation when output looks wrong
- [ ] Alert for every automated parameter change
Governance:
- [ ] Proposals show old value, new value, simulated effect
- [ ] Risky changes go through a timelock
- [ ] A plan for mistakes: who reverts, how fast, how users are made whole