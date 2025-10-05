# **BitForge Protocol**

### *Bitcoin-Backed Liquidity Engine for the Stacks Ecosystem*

---

## **Overview**

**BitForge** transforms dormant Bitcoin holdings into productive on-chain liquidity through a decentralized, over-collateralized stablecoin system. Built natively on **Stacks**, it leverages Bitcoin’s security and finality to enable programmable financial primitives that allow users to unlock liquidity without selling their BTC.

By integrating **vault-based collateralization**, **autonomous liquidity markets**, and **oracle-driven price validation**, BitForge creates a Bitcoin-native DeFi framework that balances capital efficiency with robust risk management.

---

## **Core Features**

* 🟧 **Bitcoin-Collateralized Stablecoin Minting**
  Users lock BTC as collateral to mint USD-pegged stablecoins at a **150% collateral ratio**, preserving BTC exposure while gaining liquidity.

* 🟧 **Automated Liquidity Pools (AMM)**
  Integrated AMM supports BTC-stablecoin swaps with a **0.3% trading fee**, rewarding liquidity providers for participation.

* 🟧 **Dynamic Risk Management**
  Built-in liquidation triggers at a **130% collateralization threshold**, combined with oracle-driven pricing to maintain peg integrity.

* 🟧 **Composable DeFi Layer**
  Designed for interoperability with other Stacks protocols, enabling cross-protocol integrations and future Bitcoin Layer 2 bridges.

---

## **System Architecture**

### **1. Vault System**

* Each user maintains a personalized vault that records:

  * `btc-locked` — BTC collateral deposited.
  * `stablecoin-minted` — Amount of stablecoin issued.
  * `last-update-height` — Block height of last modification.

Vaults ensure **individual collateralization tracking**, allowing precise liquidation and minting logic per participant.

### **2. Oracle Layer**

* A trusted price feed mechanism updates the `oracle-price` variable with real-time BTC/USD rates.
* Only the contract owner can update oracle values.
* Validation ensures price data remains within an acceptable range, preventing manipulation or outlier errors.

### **3. Liquidity Pool**

* A dual-asset AMM pool holds **BTC** and **stablecoins**.
* LP providers deposit proportional BTC and stablecoins to mint LP tokens.
* Liquidity is redeemable at any time, based on pool share ratios.

### **4. Stablecoin Engine**

* Over-collateralized minting ensures each stablecoin is backed by BTC at or above a **150% collateral ratio**.
* Burn operations reduce minted supply and free collateral.
* Aggregate supply is tracked via `total-supply`.

---

## **Contract Architecture**

| **Component**          | **Type**                                                                | **Description**                               |
| ---------------------- | ----------------------------------------------------------------------- | --------------------------------------------- |
| `balances`             | `map principal → uint`                                                  | Tracks BTC balances within the protocol       |
| `stablecoin-balances`  | `map principal → uint`                                                  | Tracks stablecoin balances of users           |
| `collateral-vaults`    | `map principal → { btc-locked, stablecoin-minted, last-update-height }` | Records per-user collateral and minting state |
| `liquidity-providers`  | `map principal → { pool-tokens, btc-provided, stable-provided }`        | Records LP contributions and pool shares      |
| `oracle-price`         | `uint`                                                                  | Current BTC/USD oracle rate                   |
| `pool-btc-balance`     | `uint`                                                                  | Total BTC in liquidity pool                   |
| `pool-stable-balance`  | `uint`                                                                  | Total stablecoins in liquidity pool           |
| `total-supply`         | `uint`                                                                  | Circulating stablecoin supply                 |
| `contract-initialized` | `bool`                                                                  | Prevents reinitialization                     |

---

## **Key Constants**

| **Constant**               | **Value**    | **Description**                    |
| -------------------------- | ------------ | ---------------------------------- |
| `MINIMUM-COLLATERAL-RATIO` | `150%`       | Required ratio to mint stablecoins |
| `LIQUIDATION-RATIO`        | `130%`       | Threshold for liquidation trigger  |
| `MINIMUM-DEPOSIT`          | `0.01 BTC`   | Minimum BTC deposit amount         |
| `POOL-FEE-RATE`            | `0.3%`       | AMM trading fee                    |
| `PRECISION`                | `1e6`        | Decimal precision constant         |
| `MAX-MINT-AMOUNT`          | `10,000 USD` | Maximum mintable amount per vault  |

---

## **Functional Modules**

### **Initialization**

```clarity
(define-public (initialize (initial-price uint)))
```

Bootstraps the protocol by setting the initial oracle price and activating the contract.
Access restricted to the contract owner.

---

### **Oracle Updates**

```clarity
(define-public (update-price (new-price uint)))
```

Owner-controlled update mechanism for BTC/USD price feeds.
Includes range validation and overflow protection.

---

### **Vault Operations**

```clarity
(define-public (deposit-collateral (btc-amount uint)))
(define-public (mint-stablecoin (amount uint)))
(define-public (burn-stablecoin (amount uint)))
```

* **Deposit Collateral:** Locks BTC into the user’s vault.
* **Mint Stablecoin:** Issues stable tokens against BTC collateral if collateral ratio ≥ 150%.
* **Burn Stablecoin:** Reduces stable supply and unlocks proportional BTC.

---

### **Liquidity Operations**

```clarity
(define-public (add-liquidity (btc-amount uint) (stable-amount uint)))
(define-public (remove-liquidity (lp-tokens uint)))
```

* **Add Liquidity:** Deposits BTC + stablecoins to earn LP tokens.
* **Remove Liquidity:** Burns LP tokens to redeem underlying assets.

---

### **Read-Only Functions**

```clarity
(get-vault-details (owner principal))
(get-collateral-ratio (owner principal))
(get-pool-details)
(get-lp-details (provider principal))
```

Provides external visibility into vault, pool, and liquidity provider states for frontends, dashboards, and analytics.

---

## **Error Codes**

| **Code** | **Identifier**                | **Description**                          |
| -------- | ----------------------------- | ---------------------------------------- |
| `u1000`  | `ERR-NOT-AUTHORIZED`          | Caller lacks permissions                 |
| `u1001`  | `ERR-INSUFFICIENT-BALANCE`    | Not enough balance for operation         |
| `u1003`  | `ERR-INSUFFICIENT-COLLATERAL` | Below required collateral ratio          |
| `u1004`  | `ERR-POOL-EMPTY`              | Liquidity pool is uninitialized or empty |
| `u1005`  | `ERR-SLIPPAGE-TOO-HIGH`       | Trade exceeds allowed slippage           |
| `u1008`  | `ERR-ALREADY-INITIALIZED`     | Contract initialization repeated         |
| `u1010`  | `ERR-INVALID-PRICE`           | Invalid or out-of-range price feed       |

---

## **Security Considerations**

* **Permissioned Oracle Control**: Only contract owner can update oracle data to prevent unauthorized manipulation.
* **Collateral Ratio Enforcement**: Minting is strictly controlled by real-time BTC/USD value and ratio requirements.
* **Vault Isolation**: Each user’s vault is independent, eliminating contagion risk.
* **Reentrancy Safety**: No external contract calls or callbacks within critical state transitions.

---

## **Future Extensions**

* 🔹 **Decentralized Oracle Integration** (e.g., ALEX or Chainlink feeds on Stacks)
* 🔹 **Automated Liquidation Bots** for undercollateralized positions
* 🔹 **Cross-Chain Collateral Support** for wrapped Bitcoin (e.g., sBTC, XBTC)
* 🔹 **Governance Layer** for parameter tuning and protocol upgrades

---

## **Developer Notes**

* Language: **Clarity** (Stacks Smart Contract Language)
* Network Compatibility: **Stacks 2.5+ / Nakamoto Upgrade Ready**
* Testing Framework: **Clarinet**
* License: **MIT**
* Owner Access: Limited to initialization and oracle updates only

---

## **Example Flow**

1. **User deposits 1 BTC** (as collateral).
2. Oracle price = `$60,000` → Collateral value = `$60,000`.
3. User mints `$40,000` worth of stablecoins (150% ratio).
4. User supplies part of minted stablecoins + BTC into the AMM pool.
5. Liquidity providers earn swap fees in both assets.
6. When BTC price rises, user maintains exposure and can later burn stablecoins to unlock collateral.

---

## **Conclusion**

**BitForge** introduces a foundational liquidity layer for the **Bitcoin DeFi economy** on Stacks. By enabling Bitcoin-backed stablecoin issuance, secure vaulting, and native liquidity markets, it unlocks new dimensions of capital efficiency, yield generation, and decentralized monetary stability — all anchored to Bitcoin’s unmatched security.
