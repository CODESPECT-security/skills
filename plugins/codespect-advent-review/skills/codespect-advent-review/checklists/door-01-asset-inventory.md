# Door 1 · Asset Inventory Template

From Door 1: Know what you're guarding (Assets). https://www.codespect.net/advent/door-1

The 5-minute test. Answer from memory:
- [ ] Every key that can move funds
- [ ] Every key or role that can upgrade or pause contracts
- [ ] Who holds each of them
- [ ] Where each of them physically lives (hardware wallet, laptop, cloud, HSM)
- [ ] Who can change your domain's DNS

Rules: one row per asset, be specific ("deployer key on Alice's laptop"), impact 1 (annoying) to 5 (company-ending), every asset has one named owner ("the team" is not an owner).

Inventory columns: Asset · Category · Where it lives · Who has access · If stolen / changed / lost · Impact (1 to 5) · Owner

Prefilled assets:
| Asset | Category | If stolen / changed / lost | Impact |
|---|---|---|---|
| Treasury multisig | Funds | Funds drained | 5 |
| Multisig signer keys | Keys | Attacker gets closer to quorum | 5 |
| Deployer key | Keys | Deploys in your name; if still owner, full control | |
| Contract admin / upgrade role | On-chain permissions | Logic swapped for malicious code | 5 |
| Pause / guardian role | On-chain permissions | Protocol frozen, or can't be frozen when needed | |
| Oracle / keeper bot keys | Keys | Prices or automated actions manipulated | |
| Domain registrar account | Web | Frontend serves a drainer | 5 |
| DNS provider account | Web | Same as above | 5 |
| CDN / hosting account | Web | Malicious JavaScript injected | 5 |
| GitHub organization | Code | Backdoored code, leaked secrets | |
| npm / package publishing tokens | Supply chain | Every app using your package is poisoned | |
| CI/CD secrets | Infra | Deploy access, cloud keys | |
| Cloud account (AWS, GCP...) | Infra | Everything hosted there | |
| RPC / API keys | Infra | Service abuse, data leaks | |
| X, Discord, Telegram admin | Community | Fake "airdrop" links sent to your users | |
| Company email domain | Comms | Phishing as you, password resets | |
| User data (emails, KYC) | Data | Legal trouble, targeted phishing | |
| Reputation | Intangible | Users leave even if funds are safe | |

Commonly forgotten:
- [ ] Domain registrar login and its 2FA device
- [ ] Old deployer keys that still own something
- [ ] Test contracts on mainnet that still hold funds or roles
- [ ] Publishing rights of people who left the team
- [ ] Shared password manager vaults
- [ ] The laptop your lead dev also uses for "quick side projects"