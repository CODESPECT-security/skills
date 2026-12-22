# Door 5 · STRIDE Cheat Sheet

From Door 5: STRIDE for crypto teams. https://www.codespect.net/advent/door-5

Pick one part of the system. Ask all six. Every "not sure" is a threat.
| Letter | Ask yourself | First defense |
|---|---|---|
| S | Could anyone look like a trusted address, signer or site? | Address book, verify full address, test transaction |
| T | Can anyone change a message, parameter or root we rely on? | Upgrade tests, invariants on message verification |
| R | If an admin action goes wrong, can we prove who did it? | Logs for every off-chain admin action |
| I | Where could a secret end up in a log or a third party? | Never log secrets, check what third-party SDKs send |
| D | What single thing, if broken, freezes everyone's funds? | No unprotected shared critical dependencies, init tests |
| E | Can a normal call end up changing who is in charge? | Limit what cross-chain and generic calls can call |

Worksheet: Part of the system · S · T · R · I · D · E · Threats found.