# 🛠️ DeFi Bridge: Secure Bitcoin-Stablecoin Liquidity Protocol

**DeFi Bridge** is a robust, overcollateralized stablecoin protocol built on the [Stacks](https://stacks.co) blockchain, leveraging Clarity smart contracts to enable secure Bitcoin-backed stablecoin minting, automated liquidity provisioning, and oracle-driven price reliability — all without custodians or centralized intermediaries.

---

## 📌 Table of Contents

- [🛠️ DeFi Bridge: Secure Bitcoin-Stablecoin Liquidity Protocol](#️-defi-bridge-secure-bitcoin-stablecoin-liquidity-protocol)
  - [📌 Table of Contents](#-table-of-contents)
  - [✅ System Overview](#-system-overview)
  - [🔧 Contract Architecture](#-contract-architecture)
    - [1. **Vault Management**](#1-vault-management)
    - [2. **Stablecoin Operations**](#2-stablecoin-operations)
    - [3. **Liquidity Pool**](#3-liquidity-pool)
    - [4. **Oracle Price Feed**](#4-oracle-price-feed)
    - [5. **Access Control and Initialization**](#5-access-control-and-initialization)
  - [⭐ Key Features](#-key-features)
  - [📂 Data Structures](#-data-structures)
    - [Global State Variables](#global-state-variables)
    - [Maps](#maps)
  - [🔁 Collateralization Flow](#-collateralization-flow)
  - [💧 Liquidity Provision Flow](#-liquidity-provision-flow)
  - [📡 Oracle Integration](#-oracle-integration)
  - [⚙️ Constants and Safety Parameters](#️-constants-and-safety-parameters)
  - [❌ Error Handling](#-error-handling)
  - [🔐 Security Considerations](#-security-considerations)
  - [📜 License](#-license)
  - [🤝 Contributing](#-contributing)

---

## ✅ System Overview

**DeFi Bridge** is a decentralized protocol that allows users to:

- **Lock Bitcoin (BTC)** on Stacks as collateral
- **Mint a USD-pegged stablecoin**
- **Participate in an automated liquidity pool**
- **Earn LP tokens and fees**
- **Use or redeem stablecoins in a non-custodial, overcollateralized system**

> The system ensures solvency through enforced **collateral ratios**, an integrated **oracle price feed**, and **liquidation protection** mechanisms.

---

## 🔧 Contract Architecture

The smart contract is composed of the following logical modules:

### 1. **Vault Management**

- Users lock BTC into their own vault.
- Minting stablecoins requires maintaining a **minimum 150% collateral ratio**.
- Collateral ratio is dynamically calculated based on oracle price.

### 2. **Stablecoin Operations**

- Over-collateralized minting of USD-pegged stablecoin.
- Burning of stablecoins reduces supply and unlocks collateral.

### 3. **Liquidity Pool**

- Users can contribute BTC and stablecoins to the pool.
- Receive LP tokens representing their share.
- Pool operates on constant-product AMM logic.

### 4. **Oracle Price Feed**

- Only the contract owner (or designated oracle) can update prices.
- Includes safety checks to validate price range and prevent manipulation.

### 5. **Access Control and Initialization**

- Initialization must be performed by the contract owner.
- Critical operations gated by `contract-initialized` flag.

---

## ⭐ Key Features

- **Trustless Collateralization**: BTC locked directly on-chain.
- **Dynamic Collateral Ratio Calculation**: Enforced at mint time using oracle price.
- **Stablecoin Supply Cap**: Minting is restricted by a global cap.
- **AMM with Dynamic Pricing**: Liquidity pool manages exchange between BTC and stablecoin.
- **LP Tokens**: Represent claim on underlying pool reserves.
- **Fail-Safe Errors**: Error codes for granular failure analysis and debugging.

---

## 📂 Data Structures

### Global State Variables

| Variable               | Description             |
| ---------------------- | ----------------------- |
| `contract-initialized` | Ensures one-time setup  |
| `oracle-price`         | External BTC/USD price  |
| `total-supply`         | Total stablecoin minted |
| `pool-btc-balance`     | BTC held in AMM pool    |
| `pool-stable-balance`  | Stablecoin in AMM pool  |

### Maps

| Map                   | Purpose                                              |
| --------------------- | ---------------------------------------------------- |
| `balances`            | BTC balances of users                                |
| `stablecoin-balances` | Stablecoin balances                                  |
| `collateral-vaults`   | BTC locked, stablecoins minted per user              |
| `liquidity-providers` | Tracks LP token ownership and liquidity contribution |

---

## 🔁 Collateralization Flow

```mermaid
sequenceDiagram
    participant User
    participant Contract

    User->>Contract: deposit-collateral(btc-amount)
    Contract->>Contract: transfer-balance(btc)
    Contract->>Vault Map: Update BTC locked

    User->>Contract: mint-stablecoin(amount)
    Contract->>Oracle: fetch current BTC price
    Contract->>Contract: check-collateral-requirement()
    Contract->>Stablecoin Balances: mint amount
```

- Users **must deposit ≥ 0.01 BTC** (`MINIMUM-DEPOSIT`) to create a vault.
- Minting is only allowed if **vault collateralization ≥ 150%**.
- Price is dynamically fetched from `oracle-price`.

---

## 💧 Liquidity Provision Flow

```mermaid
sequenceDiagram
    participant LP
    participant Contract

    LP->>Contract: add-liquidity(btc, stable)
    Contract->>Contract: transfer BTC and stablecoin
    Contract->>LP Map: mint LP tokens

    LP->>Contract: remove-liquidity(lp-tokens)
    Contract->>Contract: calculate proportional returns
    Contract->>LP Map: update balances
    Contract->>LP: return BTC and stablecoin
```

- **Initial LPs** bootstrap the pool using BTC and stablecoin.
- AMM design uses square root formula for LP share.
- Withdrawals are proportional to pool share.

---

## 📡 Oracle Integration

- Price updates are performed by the contract owner using `update-price`.
- Safety validations ensure:

  - Price > 0
  - Price ≤ `MAX-PRICE` (1M USD)

> Future enhancements may include decentralized oracles or integration with off-chain price feeds via [Chainlink](https://chain.link) or [Stacks Nakamoto oracles](https://docs.stacks.co).

---

## ⚙️ Constants and Safety Parameters

| Constant                   | Value   | Purpose                              |
| -------------------------- | ------- | ------------------------------------ |
| `MINIMUM-COLLATERAL-RATIO` | 150%    | Required to mint stablecoins         |
| `LIQUIDATION-RATIO`        | 130%    | Below this, vaults may be liquidated |
| `POOL-FEE-RATE`            | 0.3%    | Placeholder for future fee logic     |
| `MAX-MINT-AMOUNT`          | 10K USD | Limits minting per user/session      |
| `PRECISION`                | 1e6     | Price and token precision            |

---

## ❌ Error Handling

| Code   | Description             |
| ------ | ----------------------- |
| `1000` | Unauthorized call       |
| `1001` | Insufficient balance    |
| `1002` | Invalid amount          |
| `1003` | Insufficient collateral |
| `1004` | Empty pool              |
| `1005` | Slippage too high       |
| `1006` | Below minimum           |
| `1007` | Above maximum           |
| `1008` | Already initialized     |
| `1009` | Not initialized         |
| `1010` | Invalid oracle price    |

---

## 🔐 Security Considerations

- Collateral ratio checked before minting.
- Price validation before updates.
- Controlled initialization and oracle access.
- Proper use of `unwrap!`, `asserts!`, and error propagation.
- LP token mechanics prevent draining or mispricing.

---

## 📜 License

MIT License — feel free to fork and build upon responsibly.

---

## 🤝 Contributing

Pull requests are welcome! For major changes or security-sensitive features, please open an issue first to discuss what you would like to change or add.
