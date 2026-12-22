# Door 4 · Trust Boundary Map

From Door 4: Who do you trust blindly? (Trust boundaries). https://www.codespect.net/advent/door-4

1. List components: users, browsers, frontend, wallets, RPC, contracts, oracles, backend, bots, CI/CD, cloud, signers, third-party UIs.
2. Draw the arrows (who sends what to whom).
3. Every arrow crossing a box border is a trust boundary. Number them.
4. At each boundary ask: What do we assume is true? How do we verify it? What if the other side lies? Who can change the other side?

Examples:
| Boundary | Assumption | If it lies | Who can change it |
|---|---|---|---|
| Multisig UI → Signers | UI shows the real transaction | Signers approve something else | Whoever deploys the UI's code |
| Oracle → Contracts | Price is fair | Lends or liquidates at a fake price | |
| npm → Frontend / CI | Package is what the author published | Drainer ships to all users | Anyone with publishing rights |
| Registrar + DNS → User | Domain points to our frontend | Users land on a phishing copy | Anyone in the registrar account |
| Dev laptop → CI | Code comes from our developer | Backdoor gets deployed | Anyone who compromises that laptop |

Red flags:
- [ ] "How do we verify it?" is empty
- [ ] "Who can change the other side?" is a company you've never talked to
- [ ] One compromised laptop crosses more than one boundary
- [ ] Signers verify transactions only on the same screen that built them