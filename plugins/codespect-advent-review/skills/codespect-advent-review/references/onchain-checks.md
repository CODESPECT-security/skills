# On-chain checks (optional, step 2b)

Read-only checks of the live contracts, with Foundry's `cast`. They answer what the repo alone cannot: who controls each contract right now, whether that is one key or a multisig, how the multisig is set up, and how long the timelock is.

Serves doors 1, 7, 17, 19 and 23.

## When to run

All three must be true:
1. `cast --version` works. If not, skip and mark these checks `? Unknown` with reason "Foundry not installed". Do not install it.
2. The repo gives you contract addresses (deployment JSON, `deployments/`, `deployment-config/`, broadcast files, constants in scripts, README). Never guess an address and never take one from memory.
3. The user said yes to one question, asked once, for example:
   "Can I read the live contracts with `cast` (read-only calls through your RPC, no transactions, no keys)? I would check: <n> addresses on <chains>."

RPC, in this order:
- `ETH_RPC_URL` already in the environment. `cast` reads it by itself, so leave out `--rpc-url` entirely. For another chain, use a chain-specific variable by name (`--rpc-url "$BASE_RPC_URL"`). Never print the value: RPC URLs often contain an API key.
- An RPC URL the user gives you in chat. Same rule.
- A public RPC, only if the user agrees to it in the same yes.

Without a yes, skip this file and list the open on-chain questions under "What we could not check" with reason "network lookup not allowed".

## Hard rules for this step

- Allowed: `cast call`, `cast code`, `cast storage`, `cast balance`, `cast nonce`, `cast block-number`, `cast chain-id`, plus local helpers (`cast keccak`, `cast to-dec`, `cast to-check-sum-address`, `cast abi-decode`).
- Never: `cast send`, `cast publish`, `cast rpc`, `cast wallet`, `cast mktx`, anything with `--private-key`, `--keystore`, `--ledger`, `--trezor` or `--unlocked`.
- Record the chain id and block number once per chain (`cast block-number`). Every on-chain result in the report says "on-chain, block N".
- Chain state changes. Say what you read, not what is always true.
- If `cast` fails with a config or `foundry.toml` parse error (an older Foundry reading a newer config), run it from a folder outside the repo. The calls do not need the repo.
- Max ~60 calls in total. If there are more addresses, prioritize: contracts that hold funds or control upgrades, then their owners, then everything else. Say what you skipped.

## A · Map who controls what

For each contract from the repo, read the control points that exist (a reverting call just means the contract does not have that function; note it and move on):

| Read | Command |
|---|---|
| Owner | `cast call <c> "owner()(address)"` |
| Pending owner (two-step) | `cast call <c> "pendingOwner()(address)"` |
| Authority (Solmate `Auth`) | `cast call <c> "authority()(address)"` |
| EIP-1967 implementation | `cast storage <c> 0x360894a13ba1a3210667c828492db98dca3e2076cc3735a920a3ca505d382bbc` |
| EIP-1967 proxy admin | `cast storage <c> 0xb53127684a568b3173ae13b9f8a6016e243e63b6e8ee1178d6a717850b5d6103` |
| Owner of a ProxyAdmin | `cast call <proxyAdmin> "owner()(address)"` |
| OpenZeppelin role | `cast call <c> "hasRole(bytes32,address)(bool)" <role> <addr>` (`DEFAULT_ADMIN_ROLE` is `0x00...00`) |
| Solmate RolesAuthority role | `cast call <authority> "doesUserHaveRole(address,uint8)(bool)" <addr> <role>` |
| Paused | `cast call <c> "paused()(bool)"` or `"isPaused()(bool)"` |

Storage slots return 32 bytes: the address is the last 20 bytes.

Role checks only answer "does this address have this role". Check the addresses the repo names for each role (admins, strategists, pausers, and any address the repo labels compromised, old or exploited). You cannot list every holder without reading logs: say so.

## B · Classify every controlling address

For each owner, admin, authority owner and role holder found in A:

1. `cast code <addr>`
   - `0x` (empty): an EOA, a single key.
   - Starts with `0xef0100`: an EOA with an EIP-7702 delegation. Still a single key. Note the delegate.
   - Anything else: a contract. Go on.
2. Is it a Safe? `cast call <addr> "getThreshold()(uint256)"` succeeds and `"getOwners()(address[])"` returns a list. Then run section C.
3. Is it a timelock? Try `"getMinDelay()(uint256)"` (OpenZeppelin TimelockController), `"delay()(uint256)"`, `"MINIMUM_DELAY()(uint256)"`. If the repo has its own timelock contract, read its source for the right getter. Then run section D.
4. Otherwise: an unknown contract. Read its source in the repo if it is there. If not, mark `? Unknown` and say "controller is an unidentified contract".

Follow chains of control: a timelock is only as strong as whoever can propose to it and cancel it, and a ProxyAdmin as its owner.

## C · Safe multisig checks

Run for each Safe. One finding per check that fails.

| # | Check | How | Status and impact |
|---|---|---|---|
| C1 | Threshold | `getThreshold()` | 1: `✗` **Critical** (one key) |
| C2 | Threshold vs owners | `getThreshold()` and `getOwners()` | Below a majority of owners (for example 2 of 5, 3 of 8): `✗` **High**. A majority or more: `✓` |
| C3 | Owners are single keys or contracts | `cast code` on each owner | Contract owners: name them. Nested Safe: run C1 and C2 on it too. Unknown contract owner: `?` Medium |
| C4 | Same keys in several roles | Compare owner lists of all Safes found, and the EOAs found in A | The same signer set controls upgrade, treasury and pause: `✗` Medium (door 7: different keys for different roles) |
| C5 | Modules | `cast call <safe> "getModulesPaginated(address,uint256)(address[],address)" 0x0000000000000000000000000000000000000001 10` | Any module: list it. A module can execute transactions with no signatures. Module the repo does not explain: `?` **High**. Module that is an EOA: `✗` **Critical** |
| C6 | Guard | `cast storage <safe> 0x4a204f620c8c5ccdca3fd54d003badd85ba500436a431f0cbda4f558c93c34c8` | Zero: informational, "no transaction guard". Set: name it; if unexplained, `?` Medium (a broken guard can block the Safe) |
| C7 | Fallback handler | `cast storage <safe> 0x6c9a6c4a39284e37ed1cf53d337577d14212a4870fb976a4366c693b939918d5` | Known handler (list below): `✓`. Other address: `?` Medium, needs manual review |
| C8 | Singleton (implementation) | `cast storage <safe> 0` | Known singleton (list below): `✓`. Other address: `?` High, "Safe does not use a known Safe singleton: check it against the official safe-deployments list". Do not call it malicious |
| C9 | Version | `cast call <safe> "VERSION()(string)"` | Below 1.3.0: `✗` Medium, "old Safe version". 1.3.0 or newer: report the version |
| C10 | Usage | `cast call <safe> "nonce()(uint256)"` | 3 or fewer executed transactions on a Safe that controls a live protocol: `?` Low, "signers have little practice with this Safe" |
| C11 | Same Safe on other chains | Only if the repo lists the same Safe address on more than one chain and you have an RPC for each | Different owners or threshold across chains: `✗` Medium, name the chains |

Known Safe contracts on Ethereum mainnet and most EVM chains (canonical deterministic deployments; some chains, for example zkSync, use other addresses). If an address is not here, the result is `?`, not `✗`:

| Contract | Address |
|---|---|
| Safe 1.3.0 singleton | `0xd9Db270c1B5E3Bd161E8c8503c55cEABeE709552` |
| SafeL2 1.3.0 singleton | `0x3E5c63644E683549055b9Be8653de26E0B4CD36E` |
| Safe 1.3.0 singleton (EIP-155 variant) | `0x69f4D1788e39c87893C980c06EdF4b7f686e2938` |
| SafeL2 1.3.0 singleton (EIP-155 variant) | `0xfb1bffC9d739B8D520DaF37dF666da4C687191EA` |
| Safe 1.4.1 singleton | `0x41675C099F32341bf84BFc5382aF534df5C7461a` |
| SafeL2 1.4.1 singleton | `0x29fcB43b46531BcA003ddC8FCB67FFE91900C762` |
| CompatibilityFallbackHandler 1.3.0 | `0xf48f2B2d2a534e402487b3ee7C18c33Aec0Fe5e4` |
| CompatibilityFallbackHandler 1.3.0 (EIP-155 variant) | `0x017062a1dE2FE6b99BE3d9d37841FeD19F573804` |
| CompatibilityFallbackHandler 1.4.1 | `0xfd0732Dc9E303f09fCEf3a7388Ad10A83459Ec99` |

Not covered by these checks, say so in the report when the Safe matters: signers' devices and how they verify (door 4), whether signers use hardware keys (door 9), when the Safe was created and last used (needs an explorer).

## D · Timelock checks

| # | Check | How | Status and impact |
|---|---|---|---|
| D1 | Delay | Getter from B3 | 0: `✗` **High**. Under 24 hours: `✗` Medium, "too short for someone to notice". 24 hours or more: `✓`, report the value in hours |
| D2 | Who can propose and execute | OpenZeppelin: `hasRole(PROPOSER_ROLE, x)`, `hasRole(EXECUTOR_ROLE, x)`, `hasRole(CANCELLER_ROLE, x)` for the addresses the repo names; role ids are `cast keccak "PROPOSER_ROLE"` and so on | Proposer is an EOA: `✗` **Critical** (one key queues anything). `EXECUTOR_ROLE` held by `address(0)` means anyone can execute after the delay: note it (door 17: "can anyone execute it once the delay ends?") |
| D3 | Who can change the delay | Usually only the timelock itself. If an admin role on the timelock is held by an EOA: `✗` **Critical** |

## E · Scoring rules (on top of the ones in SKILL.md)

- A contract that holds user funds or can be upgraded, controlled by an EOA (directly, or through a ProxyAdmin, authority or timelock proposer that is an EOA): **Critical**, door 7 (and door 17 if the deploy script left it there).
- An address the repo labels exploited, compromised or old that still has a role: **Critical**, door 23.
- `paused() == true` on a live contract: not a finding by itself. Report it in door 19 as a fact.
- On-chain evidence beats repo evidence. If the deploy script left ownership on the deployer but on-chain the owner is a Safe, the door 17 row becomes "fixed on-chain, script still wrong": `✗` Medium, so the next deploy does not repeat it.

## F · How to show it in the report

- Header: add `**On-chain:** <n> reads on <chains> at block <N>` after "From your answers". If skipped, `**On-chain:** not run (<reason>)`.
- Evidence column: start with `On-chain:` for anything read from the chain, for example "On-chain: owner is a Safe, 3 of 5, no modules, 48h timelock in front".
- Addresses: shorten to `0x1234...abcd` in tables, full address only in Top 5 first steps where the team needs to act on it.
- Never print the RPC URL or any part of it.
