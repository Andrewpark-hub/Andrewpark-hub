<p align="right">
  <a href="./README.md">한국어</a> · <b>English</b>
</p>

<p align="center">
  <a href="https://jungunpark.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/header-en-dark.svg" />
      <source media="(prefers-color-scheme: light)" srcset="./assets/header-en-light.svg" />
      <img src="./assets/header-en-light.svg" width="100%" alt="Jungun Park — Financial IT, Blockchain &amp; Stablecoin" />
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://jungunpark.com">Portfolio</a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/%EC%A0%95%EC%96%B8-%EB%B0%95-975ab1323/">LinkedIn</a> &nbsp;·&nbsp;
  <a href="mailto:parkjungun1102@naver.com">Email</a>
</p>

## About

- Junior in Computer Software Engineering (**double major in Economics & Finance**) and undergraduate researcher at Soonchunhyang University Fintech Lab.
- Currently attending the 420-hour **SeSAC Yeongdeungpo AI Fintech Service Planning** program (Dec 2026 – Mar 2027).
- Awarded **Best Paper Award (1st author)** for a comparative security & gas study of stablecoin freeze procedures and **Grand Prize** (*Verify the Caller*, ZK employee verification) at the **KSDI 2026 Fall Conference**.
- Every study repository follows a 4-step verification loop: `Extract Rule → Naive Build → Break via test_Exploit_ → Fix & Document test_Limit_`.

## Stack

| Category | Technologies |
| :--- | :--- |
| **Backend & Ledger** | `Java` `Spring Boot` `PostgreSQL` `Redis` `Kafka` `Docker` |
| **Blockchain & ZK** | `Solidity` `Foundry` `OpenZeppelin` `EIP-712` `Circom` `snarkjs` `Slither` |
| **Appchain & Web3** | `Go` `Cosmos SDK` `web3j` `ethers.js` `Node.js` `Python` `Hyperledger Indy` |

## Projects

> As of 2026-12-27: **361 passing tests (Foundry 257 + JUnit 104)** verified locally across 11 core lab repositories. Remaining public repositories are for appchain experiments (`kres`), demos, profile, and portfolio hosting.

### Self-Directed Labs

| Project | What Broke & What I Built | Tech |
| :--- | :--- | :--- |
| [**KRW Stablecoin Lab (KRWS)**](https://github.com/Andrewpark-hub/krw-stablecoin-lab)<br/><img src="https://img.shields.io/badge/tests-219%20passed-146C2E?style=flat-square" alt="219 passed" /> | A KRW stablecoin built step by step from the issuer's side across stages 1–7: holder-only `redeem` replacing arbitrary `burn(from)`, independent auditor reserve proof, bidirectional KYC inside `_update`, 7-day freeze timelock, constant daily mint cap & emergency pause, and 2-of-3 multisig blocking duplicate approvals by the same signer (76 tests). Stage 7 adds a web dashboard for reserves and supply, deployed on Sepolia. In Stage 8 each institution runs its own Spring Boot server. The bank's server reports reserves on-chain, and issuance needs approval from both the bank and the issuer (76 more Foundry tests and 67 JUnit tests, 219 in total). | `Solidity`, `Foundry`, `OpenZeppelin`, `Spring Boot` |
| [**Stock Order & Settlement Lab**](https://github.com/Andrewpark-hub/stock-order-settlement-lab)<br/><img src="https://img.shields.io/badge/tests-27%20passed-146C2E?style=flat-square" alt="27 passed" /> | A brokerage order system in Spring Boot with no blockchain: order entry, price-time priority matching, modify/cancel, T+2 settlement, Redis price cache & idempotency, and transactional Outbox-backed Kafka trade notices with crash recovery. Caught a false-passing concurrency test masked by single-stock locking; verified multi-stock lock contention via Testcontainers (25 JUnit tests). | `Java`, `Spring Boot`, `PostgreSQL`, `Redis`, `Kafka`, `Docker` |
| [**KRES**](https://github.com/Andrewpark-hub/kres)<br/><img src="https://img.shields.io/badge/stage-1%20of%205-0B57D0?style=flat-square" alt="stage 1 of 5" /> | Dedicated Cosmos SDK appchain where KRWS will migrate. Stage 1 complete: scaffolded with Ignite CLI and running a local node with `kres1` addresses. Stage 2 adds a custom module for registering stablecoin issuers. | `Go`, `Cosmos SDK`, `Ignite CLI` |
| [**Tokenized Stock Backoffice Lab**](https://github.com/Andrewpark-hub/tokenized-stock-backoffice-lab)<br/><img src="https://img.shields.io/badge/tests-10%20passed-146C2E?style=flat-square" alt="10 passed" /> | Spring Boot issuer backoffice built on top of the record-date dividend contract. Reconciles DB investor registry against on-chain Anvil balances via incremental `Transfer` event syncing (`EventSyncCursor`) and dry-runs transactions with `eth_call` so revert reasons reach API responses (10 JUnit tests). | `Java`, `Spring Boot`, `web3j`, `Solidity`, `Foundry` |
| [**Stablecoin Freeze ZK Lab**](https://github.com/Andrewpark-hub/stablecoin-freeze-zk-lab)<br/><img src="https://img.shields.io/badge/tests-15%20passed-146C2E?style=flat-square" alt="15 passed" /> | Companion implementation for the KSDI 2026 Best Paper. Uses commit-reveal to prevent front-running pending freeze proposals and Groth16 Merkle proofs to prove approved freeze reasons without exposing them, binding the target address as a public input (15 tests). | `Solidity`, `Foundry`, `Circom`, `snarkjs` |
| [**K-Gold Trade Escrow Lab**](https://github.com/Andrewpark-hub/kgold-trade-escrow-lab)<br/><img src="https://img.shields.io/badge/tests-20%20passed-146C2E?style=flat-square" alt="20 passed" /> | A 2-of-3 approver trade escrow for K-Gold. Fixed document-swap-after-signing, deadline refund stalling, and lock-time price underpayment, preserving each counterexample as an exploit test (20 tests). | `Solidity`, `Foundry`, `EIP-712` |
| [**K-Gold Reserve Breaker Lab**](https://github.com/Andrewpark-hub/kgold-reserve-breaker-lab)<br/><img src="https://img.shields.io/badge/tests-25%20passed-146C2E?style=flat-square" alt="25 passed" /> | Weight-denominated (mg) mint cap, 3-of-5 proof-of-reserve oracle, and automated circuit breaker for K-Gold. Kept all four broken initial designs as tests (25 tests, including 16,384 invariant fuzz calls). | `Solidity`, `Foundry`, `EIP-712` |
| [**SEC TSV Tokenized Stock Lab**](https://github.com/Andrewpark-hub/sec-tsv-tokenized-stock-lab)<br/><img src="https://img.shields.io/badge/tests-13%20passed-146C2E?style=flat-square" alt="13 passed" /> | Translated four reported SEC tokenized stock "innovation exemption" conditions (volume cap, halt linkage, issuer veto, dividend rights) into Solidity to expose where literal translations fail (13 tests). | `Solidity`, `Foundry` |

### KISA Blockchain Meetup Labs (2026 · Sessions 20–22 & 30)

| Project | What I Did | Tech |
| :--- | :--- | :--- |
| [**K-Gold Bar Receipt NFT**](https://github.com/Andrewpark-hub/kgold-bar-receipt-nft)<br/><img src="https://img.shields.io/badge/tests-22%20passed-146C2E?style=flat-square" alt="22 passed" /> | Session 30 NFT track. Adapted VibeMint into a gold bar receipt (1 bar = 1 NFT), fixed duplicate minting, mint-only KYC, and post-redemption transfers, and proved callback reentrancy bypassing the 3-per-wallet cap (22 tests). On-chain metadata, deployed on Sepolia. | `Solidity`, `Foundry`, `OpenZeppelin`, `React`, `wagmi` |
| [**Smart Contract Audit Lab**](https://github.com/Andrewpark-hub/smart-contract-audit-lab)<br/><img src="https://img.shields.io/badge/tests-10%20passed-146C2E?style=flat-square" alt="10 passed" /> | Session 22 security track. Reproduced five textbook vulnerabilities (missing access control, delegatecall init, tx.origin phishing, reentrancy, cross-function reentrancy) as exploit/fix pairs and compared Slither coverage (10 tests). | `Solidity`, `Foundry`, `Slither` |
| [**Multichain Wallet Lab**](https://github.com/Andrewpark-hub/multichain-wallet-lab) | Session 21 wallet track. Library-free mnemonic & EVM address derivation, raw EIP-1559/712 transaction assembly (dry-run default), unlimited approval revoker, and Sui/Solana address lookup from the same mnemonic. | `Node.js`, `ethers.js`, `@mysten/sui`, `@solana/web3.js` |
| [**Indy DID Credential Demo**](https://github.com/Andrewpark-hub/indy-did-credential-demo) | Session 20 DID track. Local Docker Indy network (von-network) walkthrough of DID registration, VC issuance, and selective-disclosure VP verification via AnonCreds. | `Python`, `Hyperledger Indy`, `Docker` |

<br/>

<p align="center">
  <a href="https://jungunpark.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/footer-dark.svg" />
      <source media="(prefers-color-scheme: light)" srcset="./assets/footer-light.svg" />
      <img src="./assets/footer-light.svg" width="100%" alt="jungunpark.com" />
    </picture>
  </a>
</p>
