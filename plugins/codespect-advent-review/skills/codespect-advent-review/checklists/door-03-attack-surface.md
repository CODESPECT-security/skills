# Door 3 · Attack Surface Checklist

From Door 3: Count your doors (Attack surface). https://www.codespect.net/advent/door-3

Every "I don't know" is a finding.

**1. On-chain**
- [ ] Which functions can change state, and who can call each of them?
- [ ] Which contracts are upgradeable, and who holds the upgrade key?
- [ ] Which external contracts do you call (oracles, bridges, DEXes, lending markets)?
- [ ] Are there old or test contracts on mainnet that still hold funds or roles?
- [ ] Can anyone pause the protocol? Can anyone un-pause it?

**2. Frontend**
- [ ] Who can change your DNS records? Is registrar lock enabled?
- [ ] Where is the frontend hosted, and who can deploy to it?
- [ ] Which third-party scripts load at runtime (analytics, wallet connectors, CDNs)?
- [ ] Do you pin dependency versions, or load "latest"?
- [ ] Would you notice if your frontend's JavaScript changed without a deploy?

**3. Backend and infrastructure**
- [ ] Which APIs are public? Which ones should not be?
- [ ] Where do private keys for bots, keepers and relayers live?
- [ ] Who has admin access to your cloud account?
- [ ] Which secrets does CI/CD hold, and who can read them?
- [ ] Which RPC providers do you depend on, and what happens if one lies or goes down?

**4. Supply chain**
- [ ] Which packages do you publish? Who has publishing rights right now?
- [ ] Which packages do you depend on, and how many are maintained by one person?
- [ ] Are lockfiles committed and reviewed?
- [ ] Do you run install scripts from dependencies on developer machines and in CI?

**5. People**
- [ ] Who are your multisig signers, and what devices do they sign on?
- [ ] Do developers run code from strangers (job "test tasks", random repos) on work machines?
- [ ] Who can your support team reset or change things for?
- [ ] Is there an offboarding checklist covering GitHub, npm, cloud, registrar, multisig, socials and password vaults?
- [ ] When did you last check that people who left really lost access?

**6. Community and comms**
- [ ] Who are the admins of your X, Discord and Telegram? Is 2FA enforced?
- [ ] Which bots have admin permissions in your Discord?
- [ ] Is SPF, DKIM and DMARC set up?
- [ ] Do users know your official links, and how you will never contact them?

**7. Third parties**
- [ ] Registrar, DNS, hosting, cloud: hardware 2FA supported and on?
- [ ] Which external UIs do you sign through (multisig UI, custody dashboards)?
- [ ] Which vendors have access to your code, infrastructure or data?

Score: 0 to 5 "I don't know" = nice; 6 to 15 = normal, you have a to-do list; 16+ = also normal.