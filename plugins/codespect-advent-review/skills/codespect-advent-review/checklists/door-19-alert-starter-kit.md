# Door 19 · Alert Starter Kit

From Door 19: Monitor ("It's 3:12 a.m. Does your phone ring?"). https://www.codespect.net/advent/door-19

Five alerts that should wake someone:
1. More than X% of a vault or pool leaves in one block or transaction
2. Admin, owner or role changes on any contract you control
3. Oracle price differs from a second source beyond your margin
4. A fresh, unverified contract interacts with your protocol, especially with a flash loan
5. Pause, unpause, upgrade or timelock execution you didn't schedule
Digest:
- [ ] Gas, CI, community growth, small TVL moves: once a day
- [ ] Monthly review: if an alert fired and nobody acted, fix or delete it
Who answers:
- [ ] On-call rotation with a phone call, not just a message
- [ ] On-call can pause, or reach someone who can, in under 5 minutes
- [ ] Pause tested on a fork
- [ ] Automated response for the clearest signals
Tools to look at: Hypernative, Hexagate, Cyvers, Forta, alerts in Tenderly. Compare real-time detection, not only post-incident views.