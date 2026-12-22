# Door 2 · Attacker Cards

From Door 2: Meet your attackers. https://www.codespect.net/advent/door-2

Pick the 3 most likely to come after your company; for each, note which Door 1 asset they would go for first.

1. **The State Actor.** State-backed (Lazarus). Very high skill, months of patience. Entry: fake job offers, "test tasks", malicious repos, compromised dev machines. Examples: Ronin 2022, Bybit 2025. Defense starts with: separate machines for signing; never run strangers' code on a work laptop.
2. **The Drainer Crew.** Rents drainer-as-a-service kits. Hours to days. Entry: hijacked domains, fake airdrops, hacked X and Discord. Example: Balancer 2023. Defense: lock down registrar, DNS and socials like a treasury.
3. **The Insider.** Current or former staff, malicious or careless. Entry: access never revoked. Example: Ledger Connect Kit 2023. Defense: offboarding checklist covering npm, GitHub, cloud, registrar, multisig.
4. **The On-chain Opportunist.** Bots watching the chain and mempool, copying exploits. Entry: unprotected functions, oracle manipulation. Defense: audits, invariant testing, a pause plan.
5. **The Social Engineer.** Talks their way in via your support, your registrar's support, your telecom (SIM swap). Defense: verification procedures nobody can skip, even for "the CEO".
6. **The Governance Raider.** Buys or flash-loans voting power. Entry: low quorum, no timelock, nobody reading proposals. Example: Beanstalk 2022 (~$182M). Defense: timelocks, quorum rules, proposal monitoring.
7. **The AI Agent.** Autonomous, never logs off, cents per attempt. Example: Anthropic research (Dec 2025), AI agents reproduced 207 of 405 past contract exploits in simulation and found two new zero-days. Defense: assume a tireless expert reads your code today; audit before deploy, monitor after, point the same AI at your own code first.

Note: every other attacker is now AI-assisted too (deepfaked recruiters, cloned frontends, voice-cloned CEOs).

Your top 3 table: Rank · Attacker card · Why us? · Asset they'd target first.