## 🛠️ MellonKey◉fs◉ Web3 — v3.0.0 — Portfolio Project
> MellonKey◉fs◉, inspired by the gate of Moria.

Document originally drafted in Spanish by https://github.com/fabiola-serralunga. Translated into English using a large language model (LLM) and hosted in README.md

### v3.0.0 **Silmarilli Collection - The Borne, the Cast, and the Fallen**  
by MellonKey◉fs◉ - Documentation

Successor to *Mellon-Key-Decrypt* v2.1.0 | A non-commercial proof of concept: a decentralized gallery where each artwork is certified by a Soulbound Token (SBT) on Base Sepolia. Claiming the token unlocks the original digital asset, delivered through web3 and the blockchain.

No cookies. No analytics. No backend. No accounts.

🌐 https://wpk6tsjzm2pgtqsnaghgb2bfag5vdnmkkh4ryqsbl7bgptxtcxha.arweave.net/s9XpyTlmnmnCTQGOYOglAbtRtYpR-RxCQV_CZ87zFc4

🌐 **It is accessible via any Arweave gateway via its Arweave transaction ID: 
ARWEAVE TXID | ar://`s9XpyTlmnmnCTQGOYOglAbtRtYpR-RxCQV_CZ87zFc4`

*You can find the best Arweave gateway right now—or compare others based on performance—by visiting my site at*
**https://arweave-via-ario.pages.dev/**

E.g. https://aro.noddex.com/s9XpyTlmnmnCTQGOYOglAbtRtYpR-RxCQV_CZ87zFc

**Developer's note (valid for 2026-12-15)**: Because Arweave gateway URLs combine a Base32-encoded sandbox subdomain, a gateway host, and a TXID, they tend to be long—gateways isolate each transaction on its own case-insensitive subdomain for browser security. To address this, name and domain resolution on Arweave works much like DNS replaces raw addresses in Web2. Right now, the ecosystem is awaiting the rollout of Permaweb Names, an initiative led by Forward Research (headed by Arweave and AO founder Sam Williams), which is set to become the true decentralized, public-good naming solution for the network. 

The context is key to understanding why Arweave is taking the initiative once again to build a new naming service with Permaweb Names. The narrative goes that the original team backed by Forward Research in 2022 to build gateways and a naming service not only failed to deliver the expected verifiable gateways, but in March 2026 announced its intention to drop the "Arweave" name and move to a hosting solution outside the permaweb. Faced with that scenario, Forward Research launched Permaweb Names as the replacement: an AO-native naming protocol designed as a public good to unify all legacy naming systems (ArNS, decent.land's ANS, ArProfile) under a single umbrella. Whatever the true story—or drama—behind all of this, **I stand on the side of whoever actually delivers decentralization, permanent hosting, and easy access to information for every being in the universe.**

Let me elaborate a bit further. HyperBEAM changes the trust model, not just the availability model. Access stops being something you *trust* and becomes something you *verify*: responses carry hashpaths against Arweave commitments, so an invalid or censored answer is detectable rather than merely avoidable, and `hb_store_multi` resolves across multiple peers in parallel, taking the first *verified* result rather than the first to respond. At the same time, the access layer stops being a monolithic endpoint: `arweave.net` is served from a distributed set of HyperBEAM nodes, and devices like `~name@1.0`, `~scheduler@1.0` and `~copycat@1.0` move resolution, scheduling and indexing into local-first, verifiable computation (a node indexes Arweave blocks itself by default, with a shared block index and header-only schedules). The practical shift: "switch to another or run your own" stops being an escape hatch you exercise after a failure and becomes the default
architecture — replaceability is no longer a promise about access, it is a property enforced by verification and parallel resolution.

Note on current alternatives (as of December 2026): While Permaweb Names is still in development, existing options include ArNS (Arweave Name Service) provided by AR.IO, cross-chain Web3 services like Ethereum Name Service (ENS), Unstoppable Domains, or Handshake (HNS) linked to the transaction ID, and traditional DNS providers (such as Cloudflare or Namecheap) that connect classic domains to a gateway via CNAME and TXT records. Since this is a portfolio project, purchasing a domain or ArNS name isn't warranted, though these approaches are already used in projects focused on decentralization, digital sovereignty, and governance.
This project used the AR.IO devnet (integrated with Solana devnet) for technical testing.

<br>

---

## What it is MellonKey◉fs◉ Web3 — v3.0.0

*Silmarilli Collection - The Borne, the Cast, and the Fallen Web3* is a public gallery for a series of AI-generated images created from human-designed prompts and themes. Each piece is paired with a non-transferable token (SBT) that certifies authorship and provenance.

The gallery web is a static, decentralized web application that presents a series of AI-generated placeholder visuals, each linked to its own ERC-721 contract with the ERC-5192 soulbound extension deployed on the Base Sepolia Testnet as a **proof of concept**. These tokens carry no commercial value. 

There is no centralized backend, database, or hosting platform controlling the app—state lives on-chain on Base Sepolia, static assets live on Arweave, and any gateway or RPC endpoint can serve them. Users interact through their own wallets rather than accounts owned by a vendor, and the application rules live in public contract code rather than mutable terms of service. While Layer 2 infrastructure and admin keys can still introduce trust assumptions, those boundaries remain transparent and verifiable on-chain. In this portfolio project, we are still in that exact scenario: even though gateways and RPC endpoints act as access layers, they are replaceable—if one goes down or restricts access, anyone can switch to another or run their own without losing the app or its history. HyperBEAM promises to change this (see above). That distinction matters for governance and digital sovereignty. I am glad that this project ultimately stands as a historical snapshot of how things had to be done—and how much better they will be built in the future. 

When a visitor claims the SBT for an edition, the original digital asset for that edition is delivered to their browser. The delivery is resolved entirely
in web3: the wallet, the contract, and the permanent storage layer.

Rather than deploying through curated creator platforms or marketplace contract factories, this project uses custom contracts deployed directly on-chain. Platforms simplify distribution and inherit domain reputation, but they also constrain contract logic and reintroduce centralized gatekeepers. Here, token metadata is built directly on-chain without hardcoding a single gateway URL—so holders can view their SBT or download the underlying file through any Arweave gateway, with clear guidance built into the inmutable SBT description.

---

## How it works

1. **The gallery** loads a registry (`data.json`) and renders one card per edition: artist, series, collection, format, aspect ratio, claim price,
   contract address, and a preview.

2. **The wallet** is discovered with EIP-6963. If several wallets are installed, the visitor chooses which one to use. No SDK, no third-party
   connector, no dependency on a single injected provider.

3. **The network** is checked against the chain configured in the registry. If the wallet is on the wrong network, the gallery says so and offers to
   switch. Claim and Reveal stay available; the visitor is never left with a cryptic error.

4. **The claim** mints the SBT to the visitor's wallet. The token is non-transferable and open edition. The price is paid to the author, not to
   any platform.

5. **The reveal** delivers the original asset to the holder. The gallery verifies the holder on-chain, resolves the asset through the permanent
   storage layer, and presents it in the browser. Everything happens locally in the visitor's browser and on the public blockchain.

6. **The contract verification** is included on the page, and clicking the contract address links directly to its details on BaseScan.

---

## Stack

- **Static frontend**: HTML, CSS, vanilla JavaScript. No framework, no build
  step required at runtime.
- **ethers.js 5.7.2** (vendored) for wallet and contract interaction.
- **EIP-6963** for multi-wallet discovery.
- **Solidity** contracts (SBT) deployed on Base Sepolia.
- **Foundry** for contract development, testing, and deployment.
- **Arweave** for permanent storage of the gallery and the digital assets.
- **ar.io devnet** for public pre-release testing before mainnet.

---
*Stay human, be kind...* 🌿




