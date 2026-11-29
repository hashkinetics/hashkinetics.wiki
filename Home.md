**HashKinetics** is a post-quantum layer-1 for payments by AI agents: spending limits are enforced by consensus, over shielded balances the chain cannot read. The network is a public testnet, and its units are test units with no monetary value.

This wiki is a map of the [public repository](https://github.com/hashkinetics/hashkinetics) and the live testnet. The repository's README and `docs/` are the source of truth: where this page and the repository differ, the repository wins.

## At a glance

| What | Value |
|---|---|
| Network | testnet-1, live since 2026-09-02; chain id `hashkinetics-1-4e4ea68d` |
| Height | 4,358,494 at 2026-11-29 15:29 UTC (public RPC, `hk_chainInfo`); live figures on the [explorer](https://www.hashkinetics.org/explorer) |
| Current node release | [v0.19.13](https://github.com/hashkinetics/hashkinetics/releases/tag/v0.19.13), dated 2026-11-22 in the changelog and published on GitHub on 2026-11-27: security, client-only |
| Consensus rules | v0.19.0, plus the asset-bound mandate rule (R17) from height 1,872,500 and the PayWord settlement caps (R18) from height 2,038,500 |
| Validator set | 11 seats: 4 founding seats with power 4 each and 7 external seats with power 1 each; total power 23, quorum 16 |
| Wallets | Windows v0.15.0 and Android v0.3.0 (test units and test `USDC.sep` only) |
| Protocol fee | a flat 100 micro per transaction, burned, bound into the genesis from height 1 |
| Audit status | The core chain is not independently audited yet; an audit engagement with CertiK began on 2 September 2026 and no report exists. |
| License | MIT OR Apache-2.0, at your option |

## What it does

- **Allowances, not keys to the vault.** An organization funds a hierarchical MandateTree, and its agents get capped budget envelopes. An overspend is refused by the chain itself, with a signed receipt, and a revocation cascades through the whole subtree in one transaction.
- **Shielded payments.** In the shielded pool, balances, amounts and counterparties are hidden in hash-committed notes, with STARK spend proofs verified in consensus and ML-KEM-768 stealth addresses. A shielded payment puts no amount, recipient or memo on the chain in the clear: the amount and the memo travel only inside encrypted notes, while the tree root, the nullifier set, the conservation total and the account that submits the transaction and pays the fee are public. Moving value into or out of the pool is public, and so is a transparent payment. Shielded by default is the mainnet design; on testnet-1 you choose the shielded side yourself.
- **Disclosure without a master key.** One-time disclosure packages that anyone can verify offline, and viewing keys scoped to one epoch. There is no master view key, and the commitment scheme has no slot for one.
- **Hash-based signatures.** Every signature that moves money or votes in consensus on HashKinetics is hash-based: SLH-DSA roots, LMS/HSS operational trees, WOTS and PayWord. Proofs are STARKs: no pairings and no lattice signatures in the money path. Classical keys remain outside that path: the peer-to-peer transport identity (Ed25519, libp2p only; it secures no ledger state and signs no consensus message), the testnet bridge's attestor keys on Ethereum (ECDSA), and ERC-20 HKN on Base and Node Keys on Ethereum, which move under those chains' own classical signatures.
- **Micropayments at machine speed.** PayWord channels settle 1,000 metered calls as one on-chain transaction; each payment costs the payer a 32-byte preimage and the verifier one hash.
- **Issued assets.** An issuer registers an asset under an id only it can claim, with a policy fixed at registration (whether the asset can be minted, frozen, paused or shielded), and every movement of that asset passes one consensus gate.

## Live services

- **Explorer:** https://www.hashkinetics.org/explorer: search a block height, a transaction id, an account id or a nullifier. Shielded holdings stay invisible by design.
- **Public JSON-RPC:** https://rpc.hashkinetics.org (POST, no authentication). Try:

  ```bash
  curl -s -X POST https://rpc.hashkinetics.org -H 'Content-Type: application/json' \
    -d '{"jsonrpc":"2.0","id":1,"method":"hk_chainInfo","params":{}}'
  ```

  Every method is in [`docs/RPC.md`](https://github.com/hashkinetics/hashkinetics/blob/main/docs/RPC.md).
- **Faucet:** https://www.hashkinetics.org/faucet: test units for a new account, no monetary value.
- **Network roll call:** https://www.hashkinetics.org/network#live: the nodes connected to the gateway, read from its own peer table.

## Get started

### Try it on one machine (about 10 minutes)

Runs in WSL2 or Linux (the SP1 verifier is POSIX-only) with stable Rust. A GPU is needed only for proving: the devnet and the load harness run without one, while the economy demo needs the GPU prover `hk-prove`.

```bash
git clone https://github.com/hashkinetics/hashkinetics
cd hashkinetics/chain && cargo build --release

# a 4-validator devnet (add --prover-url http://127.0.0.1:9911 if the GPU prover is up):
./devnet.sh --fresh -n 4

# the six-act machine economy: budgets, stealth pay, a refused rogue agent, offline disclosure
# (it makes shielded proofs: start hk-prove first and the devnet with --prover-url, in the
#  order docs/RUNBOOK-DEVNET.md section 1 gives; without a reachable prover it stops at once)
./target/release/hk-node demo-economy http://127.0.0.1:26000

# the load harness behind the 274 tx/s row below (that row was measured in the 1,024-cap
# configuration with HK_NONCE_WINDOW=256 set for the nodes; a default devnet gives less)
./target/release/hk-node storm http://127.0.0.1:26000
```

### Use the testnet with a wallet

- **Windows:** `HashKinetics-Wallet.exe` v0.15.0, attached to [release v0.19.2](https://github.com/hashkinetics/hashkinetics/releases/tag/v0.19.2). It is an unsigned testnet build, so SmartScreen warns: verify the sha256 first. The value is in that release's notes and in the `HashKinetics-Wallet.exe (v0.15.0)` row of [`networks/testnet-1/CHECKSUMS`](https://github.com/hashkinetics/hashkinetics/blob/main/networks/testnet-1/CHECKSUMS); in PowerShell, `Get-FileHash .\HashKinetics-Wallet.exe` must print the same value (it prints it in capital letters; `docs/WALLET-GUIDE.md` §0).
- **Android:** `HashKinetics-Wallet-android-0.3.0.apk` on [release wallet-android-v0.3.0](https://github.com/hashkinetics/hashkinetics/releases/tag/wallet-android-v0.3.0) (sideload; signed by the HashKinetics release key, so check the certificate digest on the release page).
- Create a wallet, take test units from the faucet, pay anyone, shield and unshield, and disclose one payment. A plain Send (and `account-send` on the command line) is a transparent payment that the explorer shows; only a payment made from value you have first shielded into the pool hides the amount, the recipient and the memo. The wallets are public-testnet software: keys sit in JSON files on your disk, plain by default and sealed with a passphrase if you choose. The guide: [`docs/WALLET-GUIDE.md`](https://github.com/hashkinetics/hashkinetics/blob/main/docs/WALLET-GUIDE.md).
- One writer per wallet folder: never open the same `account.json` or `shield.json` from two running wallets, or from a wallet and the `hk-node` command line at once (`docs/WALLET-GUIDE.md` §5 explains why).

### Use the command line

These commands use the `hk-node` binary built in *Try it on one machine* above (WSL2 or Linux); run them from `hashkinetics/chain`.

```bash
# 1. keys are made on your machine and never leave it
./target/release/hk-node account-new ~/my-account        # prints your account id and auth commit

# 2. paste the auth commit at https://www.hashkinetics.org/faucet

# 3. check the balance, then pay anyone: a transparent payment that the explorer shows;
#    amounts are in micro (50000 = 0.05 test units)
./target/release/hk-node account-balance https://rpc.hashkinetics.org ~/my-account
./target/release/hk-node account-send ~/my-account https://rpc.hashkinetics.org <TO-ID> 50000
```

### Run a full node

[`networks/testnet-1/`](https://github.com/hashkinetics/hashkinetics/tree/main/networks/testnet-1) holds the pinned genesis, the bootstrap peers, the STARK verifying keys (`vks.json`, pinned by the genesis) and `CHECKSUMS` for every release. Follow its [README](https://github.com/hashkinetics/hashkinetics/blob/main/networks/testnet-1/README.md) and run the current release (v0.19.13 on 2026-11-29; a newer one, if any, is on the [Releases](https://github.com/hashkinetics/hashkinetics/releases) page). On testnet-1, no permission, GPU or stake is needed. Your node verifies every proof itself, and its `app_hash` at any height must equal the one https://rpc.hashkinetics.org gives.

### Run a validator

External operators start as observers: full verification and their own RPC and explorer, with the same binary minus the vote. A voting seat is admitted on the running chain, with no new genesis, by a certificate whose approving root keys hold more than two thirds of the set's voting power. Today the four founding seats hold 16 of the 23 power, so the rule lets them pass an admission alone; by policy, every admission after the eleventh seat (seated 2026-09-12) also carries an external co-signature.

The requirement is one Linux machine with 4 or more cores, 4 GB of RAM (8 GB is comfortable) and 200 GB of disk that you watch (the block log grows 2.4 to 3.9 GB per day at eleven seats), with one inbound TCP port open for consensus (27000 by default); on testnet-1, no GPU and no stake. Keep the node's own RPC port (26000) closed to the public: it has no authentication. Read [`docs/VALIDATOR-ONBOARDING.md`](https://github.com/hashkinetics/hashkinetics/blob/main/docs/VALIDATOR-ONBOARDING.md), then mail **validators@hashkinetics.org** with the contents of your `validator.json` and your public consensus multiaddr.

### Issue an asset, or cross the testnet bridge

- Issued assets: [`docs/X1-ISSUED-ASSETS.md`](https://github.com/hashkinetics/hashkinetics/blob/main/docs/X1-ISSUED-ASSETS.md) (the rule, the commands and the commitment layout).
- The bridge between Sepolia USDC and testnet-1 (testnets only): [`docs/BRIDGE-GUIDE.md`](https://github.com/hashkinetics/hashkinetics/blob/main/docs/BRIDGE-GUIDE.md). Its trust model is stated there first: today one attestor, run by the founder.

## Documentation map

| Document | What it covers |
|---|---|
| [README](https://github.com/hashkinetics/hashkinetics/blob/main/README.md) | The whole project on one page, with the honesty ledger |
| [WHITEPAPER.md](https://github.com/hashkinetics/hashkinetics/blob/main/WHITEPAPER.md) | Motivation, design and economics |
| [YELLOWPAPER.md](https://github.com/hashkinetics/hashkinetics/blob/main/YELLOWPAPER.md) | The formal specification: state transition, proof relations, invariants |
| [docs/ARCHITECTURE.md](https://github.com/hashkinetics/hashkinetics/blob/main/docs/ARCHITECTURE.md) | Where each part of the design lives in the code |
| [docs/RPC.md](https://github.com/hashkinetics/hashkinetics/blob/main/docs/RPC.md) | Every JSON-RPC method with its fields |
| [docs/FEES.md](https://github.com/hashkinetics/hashkinetics/blob/main/docs/FEES.md) | The protocol fee as a genesis fact |
| [docs/WALLET-GUIDE.md](https://github.com/hashkinetics/hashkinetics/blob/main/docs/WALLET-GUIDE.md) | The wallet guide, Windows and Android |
| [docs/RUNBOOK-DEVNET.md](https://github.com/hashkinetics/hashkinetics/blob/main/docs/RUNBOOK-DEVNET.md) | Running a local devnet, the shielded devnet with its prover included |
| [docs/VALIDATOR-ONBOARDING.md](https://github.com/hashkinetics/hashkinetics/blob/main/docs/VALIDATOR-ONBOARDING.md) | Key generation, observer, seat, operating rules |
| [docs/V1-VALIDATOR-SET-CHANGES.md](https://github.com/hashkinetics/hashkinetics/blob/main/docs/V1-VALIDATOR-SET-CHANGES.md) | How seats are admitted and removed on the running chain |
| [docs/X1-ISSUED-ASSETS.md](https://github.com/hashkinetics/hashkinetics/blob/main/docs/X1-ISSUED-ASSETS.md) | The asset registry and its issuer controls |
| [docs/SHIELDED-POOL-SPEC.md](https://github.com/hashkinetics/hashkinetics/blob/main/docs/SHIELDED-POOL-SPEC.md) | The shielded pool protocol, with what the prover is trusted with |
| [docs/BRIDGE-GUIDE.md](https://github.com/hashkinetics/hashkinetics/blob/main/docs/BRIDGE-GUIDE.md) | The Sepolia USDC bridge and its trust label |
| [docs/LAWFUL-ACCESS.md](https://github.com/hashkinetics/hashkinetics/blob/main/docs/LAWFUL-ACCESS.md) | Disclosure for lawful process without a master key (a draft under review) |
| [docs/MAINNET-KEY-MANAGEMENT.md](https://github.com/hashkinetics/hashkinetics/blob/main/docs/MAINNET-KEY-MANAGEMENT.md) | Validator keys: stateless roots, rotating operational trees |
| [docs/TECHNOTE-CONSENSUS-GUARDED-STATEFUL-HASH-SIGNATURES.md](https://github.com/hashkinetics/hashkinetics/blob/main/docs/TECHNOTE-CONSENSUS-GUARDED-STATEFUL-HASH-SIGNATURES.md) | The technical note on stateful hash signatures under consensus |
| [docs/CAPACITY-SHEET.md](https://github.com/hashkinetics/hashkinetics/blob/main/docs/CAPACITY-SHEET.md) | Every measured number with its date, hardware and command |
| [docs/AUDIT-SCOPE.md](https://github.com/hashkinetics/hashkinetics/blob/main/docs/AUDIT-SCOPE.md) | Trust boundaries, the cryptography inventory and the consensus invariants |
| [docs/INCIDENTS.md](https://github.com/hashkinetics/hashkinetics/blob/main/docs/INCIDENTS.md) | The incident log (entries through 2026-09-14) |
| [docs/CEREMONY-TESTNET-1.md](https://github.com/hashkinetics/hashkinetics/blob/main/docs/CEREMONY-TESTNET-1.md) | How the testnet-1 genesis was run, with its record |
| [CHANGELOG.md](https://github.com/hashkinetics/hashkinetics/blob/main/CHANGELOG.md) · [Releases](https://github.com/hashkinetics/hashkinetics/releases) | Every release with its gate and roll receipts |

## Measured numbers

Measured on real hardware and reproducible from the repository; provenance in [`docs/CAPACITY-SHEET.md`](https://github.com/hashkinetics/hashkinetics/blob/main/docs/CAPACITY-SHEET.md).

| What | Number | Where |
|---|---|---|
| Shielded spend proof (full statement) | 1.24 s | SP1-CUDA, RTX 5090 |
| Throughput, end to end, 4 validators | 274 tx/s sustained (1,024-cap configuration) | `hk-node storm` |
| 256 shielded spends folded into one proof | 75.4 s on one GPU | `hk-node agg-bench` |
| Aggregate proof size at any N | 1,242 KB, constant | 4 transactions or 256 |
| Validator cost per block of shielded transactions | one STARK verify (about 100 ms), constant in N | in consensus |
| Crash recovery | `kill -9` on all four validators gives a byte-identical state commitment | durable store |

Not claimed: anything paced over a wide-area network (unmeasured until the public soak) and any throughput beyond the measured configurations. All throughput numbers are from a single machine or a single datacenter.

## Track record

- **2026-08-28:** the staging chain halted itself at height 10,848 rather than reuse a one-time key. Refusing to reuse a key is the designed behavior; the outage itself was an operations gap (the trigger for automatic rotation was not armed). It recovered through rotation certificates signed by the stateless SLH-DSA root. Rotation has fired automatically since v0.10.5, and the peer-carried revival path has since brought a fully exhausted validator back three times.
- **2026-08-31:** an independent observer re-verified every block of the staging chain from genesis and matched its full state commitment byte for byte.
- **2026-09-14:** testnet-1 stopped deciding at height 510,620 for 54 minutes after the root disks of two founding seats filled up: a signer refuses to sign what it cannot store durably. No funds moved wrongly and no one-time key was reused.
- **Since 2026-09-02:** no release has needed a new genesis: every node release that was rolled went onto the running testnet-1, consensus changes included, and seven external seats were admitted on the running chain between 2026-09-05 and 2026-09-12.

## What is not real yet

- The core chain is not independently audited yet; an audit engagement with CertiK began on 2 September 2026 and no report exists.
- **No 30-day public soak yet.** Under the bootstrap governance rule (v0.18.1) the four founding seats hold 16 of the 23 power, so the founders can decide blocks and seat changes alone today. The soak clock starts at the handover, when that weight is lowered by certificate so that external seats hold at least a third. It has not happened yet.
- **The bridge is a testnet bridge with one attestor,** run by the founder. On the Ethereum side the vault trusts its attestor keys, which are ECDSA because Ethereum verifies nothing else, and its owner key. `USDC.sep` is a test asset, never "USDC". The attested mint verified in consensus is designed, not built.
- **The public prover is trusted with the value of each spend it proves, and it sees that spend,** until the circuit change (v4). The Windows and Android wallets send it the whole spend witness by default: the witness would let it redirect both outputs to notes of its own and spend the change note later, and the chain cannot tell. Running your own `hk-prove` keeps that trust in your own hands.
- **Mainnet is not live.** The plan: it follows the independent audits, with their critical findings closed and re-reviewed, and a 30-day incident-free public soak, and it launches with value caps. It may be delayed or may not happen.

## HKN and Node Keys

On testnet-1, HKN units are test units with no monetary value.

ERC-20 HKN, the pre-mainnet form of HKN, is sold on Base at https://sale.hashkinetics.org (since 2026-10-19). It converts 1:1 into native HKN at mainnet through the burn portal, with no deadline. The issuer has announced that this sale ends on 18 December 2026 at 12:00 UTC. The only valid addresses for that site are on its signed address list, https://sale.hashkinetics.org/addresses, verified in the browser against the issuer's Safe's on-chain signature: copy them from there, never from a post or a message.

The issuer's public sales of HKN are the sale contract named on the signed address list and, until 18 December 2026 at 12:00 UTC, its sale on Fjord Foundry at https://app.fjordfoundry.com/token-sales/0x0FC334AdFf5ceCF904b9800eF4B3F0FFA5Cc23D0: any other public offer of HKN, by direct message or otherwise, is not the issuer's.

You may lose all of the money you put in. The ERC-20 has no use until mainnet other than the 1:1 bridge. Mainnet may be delayed. Do not buy if you are on a sanctions list or in a sanctioned country. The sale refuses wallets the Chainalysis sanctions oracle lists (addresses under US sanctions). This communication has not been reviewed or approved by any regulator. Nothing here is investment, legal or tax advice.

The source of the Base contracts used by the HKN sale is published and verified. They were reviewed in independent rounds by an AI system in October 2026, at the issuer's request, and by the issuer's own review; the review reports are not published, and no audit report by a human firm exists on them.

At mainnet each node needs a Node Key: https://nodes.hashkinetics.org. A Node Key is an ERC-721 node licence and does not entitle the holder to any token. The Node Key sale contract (Ethereum mainnet) has no independent audit yet: it is self-reviewed and tested, and its source is verified on Etherscan and Sourcify.

## Security and contributing

Found something? Mail **security@hashkinetics.org**; the policy is in [`SECURITY.md`](https://github.com/hashkinetics/hashkinetics/blob/main/SECURITY.md). The core chain is not independently audited yet; an audit engagement with CertiK began on 2 September 2026 and no report exists.

We accept reports, not code: security findings and reproductions are credited, and every fix and its tests are written in-house ([`CONTRIBUTING.md`](https://github.com/hashkinetics/hashkinetics/blob/main/CONTRIBUTING.md)).

## Official links

- Website: https://www.hashkinetics.org
- GitHub: https://github.com/hashkinetics/hashkinetics
- X: https://x.com/hashkinetics
- Telegram: https://t.me/hashkinetics
- Discord: https://discord.gg/Q7qF87Bzbh (`#testnet` for node operators)
- YouTube: https://www.youtube.com/@Hashkinetics
- Medium: https://medium.com/@hashkinetics
- LinkedIn: https://www.linkedin.com/company/hashkinetics
- E-mail: hello@hashkinetics.org · validators@hashkinetics.org · security@hashkinetics.org

---

*Checked against the repository (commit `e46d632`) and the live chain on 2026-11-29 (UTC); versions, heights and the seat count are as of that date. Where this page and the repository differ, the repository wins.*
