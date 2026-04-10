# Adytum

> _A TEE IP marketplace to monetize private algorithms without exposing the underlying code._

**Adytum** is a TEE-enforced intellectual property marketplace implementing the [NDAI Agreements paper](https://arxiv.org/abs/2502.07924) — enabling secure disclosure without expropriation risk.

---

## 🔮 What is Adytum?

Adytum solves **Arrow's Information Paradox** in knowledge markets: How can a seller prove an algorithm's value to a buyer without revealing the underlying code (and risking immediate theft)?

We use **Trusted Execution Environments (TEEs)** as cryptographic "hardware-enforced NDAs" that:

- ✅ Let buyers **trial** inventions without seeing the code
- ✅ Enable **Nash bargaining** for fair price discovery
- ✅ Release decryption keys **only** to verified winners
- ✅ Provide **cryptographic attestation** of all executions

---

## 🏗️ Architecture

```
┌─────────────┐     ┌─────────────┐     ┌─────────────────┐
│  Frontend   │ ──▶ │  Backend    │ ──▶ │   TEE Worker    │
│  (Next.js)  │     │  (FastAPI)  │     │ (nsjail/dstack) │
└─────────────┘     └─────────────┘     └─────────────────┘
                           │
                           ▼
                  ┌─────────────────┐
                  │ AdytumMarketplace│
                  │  (Base Sepolia)  │
                  └─────────────────┘
```

---

## 📦 Repositories

| Repo                                                              | Description                        |
| ----------------------------------------------------------------- | ---------------------------------- |
| [**adytum-contracts**](https://github.com/adytum-app/contracts)   | Solidity smart contracts (Foundry) |
| [**adytum-frontend**](https://github.com/adytum-app/marketplace)  | Next.js marketplace UI             |
| [**adytum-backend**](https://github.com/adytum-app/relay)         | FastAPI backend server             |
| [**adytum-tee-worker**](https://github.com/adytum-app/tee-worker) | TEE execution environment          |

---

## 🎯 Monetization Models

### Pay-Per-Use

Buyers pay per execution. Code runs in TEE sandbox, results returned, code never exposed.

### Nash Negotiation

Sealed-bid auction with commit-reveal. Winner gets full decryption key. Implements Nash bargaining solution for optimal price discovery.

---

## 👥 Who is Adytum for?

- **Quants & ML Researchers (Sellers):** Monetize your proprietary alpha, trading bots, or predictive models without doxing your intellectual property.
- **Hedge Funds & Web3 Protocols (Buyers):** Trustlessly verify and utilize specialized algorithmic intelligence without the friction of traditional legal NDAs.

---

## 📚 Research Foundation

Based on the NDAI Agreements paper:

> **"NDAI Agreements"**  
> Matt Stephenson, Andrew Miller, Xyn Sun, Bhargav Annem, Rohan Parikh  
> [arXiv:2502.07924](https://arxiv.org/abs/2502.07924) — February 2025

---

## 🛠️ Tech Stack

| Layer           | Technology                      |
| --------------- | ------------------------------- |
| Smart Contracts | Solidity, Foundry, Base         |
| Frontend        | Next.js 16, wagmi, RainbowKit   |
| Backend         | FastAPI, Web3.py                |
| TEE             | nsjail, dstack                  |
| Crypto          | Fernet (AES), ECIES (secp256k1) |

_Note: To ensure defense-in-depth, Adytum nests strict `nsjail` kernel-level sandboxing inside the `dstack` TEE, allowing the safe execution of untrusted third-party Data Science and ML workloads._

---

## 🔗 Links

- 📄 [NDAI Agreements Paper](https://arxiv.org/abs/2502.07924)
- 🌐 [Live Demo](https://adytum.app)

---
