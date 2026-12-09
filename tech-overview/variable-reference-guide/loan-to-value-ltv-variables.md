# Loan-to-Value (LTV) Variables

These parameters control when positions can be liquidated and how much can be borrowed. Understanding their relationships is crucial for grasping Twyne’s dual-LTV system.

## Twyne LTV (User Perspective) <a href="#twyne-ltv-user-perspective" id="twyne-ltv-user-perspective"></a>

| Context           | Notation                                                           | Description                                                                                            |
| ----------------- | ------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ |
| **Whitepaper**    | $$\lambda_t$$                                                | Twyne loan-to-value ratio                                                                              |
| **Litepaper**     | $$\lambda_{twyne}$$                                                | Simplified notation                                                                                    |
| **Solidity**      | No stored variable | <p>Computed from the debt <code>maxRepay()</code> and the user collateral <code>totalAssetsDepositedOrReserved - maxRelease()</code>, both in a common unit of account</p> |
| **Plain English** | The borrower’s effective LTV considering only their own collateral |                                                                                                        |

**Formula**: `λ_t = B / C`

## External LTV (Protocol Perspective) <a href="#external-ltv-protocol-perspective" id="external-ltv-protocol-perspective"></a>

| Context           | Notation                                                  | Description                  |
| ----------------- | --------------------------------------------------------- | ---------------------------- |
| **Whitepaper**    | `λ_e`                                                     | External loan-to-value ratio |
| **Litepaper**     | `λ_ext`                                                   | External protocol’s view     |
| **Solidity**      | Function call to external protocol                        | External protocol’s view     |
| **Plain English** | How the external lending protocol sees the position’s LTV |                              |

**Formula**: `λ_e = B / (C + C_LP)`

## Twyne Liquidation LTV <a href="#twyne-liquidation-ltv" id="twyne-liquidation-ltv"></a>

| Context           | Notation                                                            | Description                                                   |
| ----------------- | ------------------------------------------------------------------- | ------------------------------------------------------------- |
| **Whitepaper**    | $$\tilde{\lambda}_t$$                                               | Twyne liquidation LTV threshold (tilde indicates liquidation) |
| **Litepaper**     | $$\tilde{\lambda}^{liq}_{twyne}$$                                   | User-selected liquidation parameter                           |
| **Solidity**      | `twyneLiqLTV`                                                       | Stored as basis points (e.g., 9300 = 93%)                     |
| **Plain English** | The liquidation LTV that the borrower chose. It is the upper limit of the effective liquidation LTV (see below) | |

**Implementation Note**: Users select this value within protocol-defined bounds: $$\beta_{safe} \cdot \tilde{\lambda}_e \leq \tilde{\lambda}^{chosen}_t \leq \tilde{\lambda}^{max}_t$$.

## Effective Twyne Liquidation LTV <a href="#effective-twyne-liquidation-ltv" id="effective-twyne-liquidation-ltv"></a>

| Context           | Notation                                                            | Description                                                   |
| ----------------- | ------------------------------------------------------------------- | ------------------------------------------------------------- |
| **Notation**      | $$\tilde{\lambda}_t$$                                              | Effective (dynamic) liquidation LTV                           |
| **Solidity**      | `_collateralScaledByLiqLTV1e8(...)`                                 | Internal function of `CollateralVaultBase`. Returns $$C \cdot \tilde{\lambda}_t$$ in 1e8 precision |
| **Plain English** | The Twyne LTV at which the position becomes liquidatable internally |                                                               |

**Formula**: $$\tilde{\lambda}_t = \max(\beta_{safe} \cdot \tilde{\lambda}_e,\ \min(\tilde{\lambda}^{dyn}_t,\ \tilde{\lambda}^{chosen}_t,\ \tilde{\lambda}^{max}_t))$$ with $$\tilde{\lambda}^{dyn}_t = \beta_{safe} \cdot \tilde{\lambda}_e \cdot (C + C_{LP}) / C$$. See [Dynamic Liquidation LTV](../dynamic-liquidation-ltv.md).

## Maximum Twyne Liquidation LTV <a href="#maximum-twyne-liquidation-ltv" id="maximum-twyne-liquidation-ltv"></a>

| Context           | Notation                                                         | Description                                |
| ----------------- | ---------------------------------------------------------------- | ------------------------------------------ |
| **Whitepaper**    | $$\tilde{\lambda}^{max}_t$$                                      | Maximum allowed Twyne liquidation LTV      |
| **Litepaper**     | $$\tilde{\lambda}^{max}_t$$                                      | Protocol-enforced upper bound              |
| **Solidity**      | `maxTwyneLTVs(intermediateVault, targetAsset)` | Getter on VaultManager, for each intermediate vault and target asset (1e4 precision) |
| **Plain English** | The highest liquidation LTV a user can select for their position |                                            |

## External Protocol Liquidation LTV <a href="#external-protocol-liquidation-ltv" id="external-protocol-liquidation-ltv"></a>

| Context           | Notation                                                             | Description                               |
| ----------------- | -------------------------------------------------------------------- | ----------------------------------------- |
| **Whitepaper**    | $$\tilde{\lambda}_e$$                                                | External protocol’s liquidation threshold |
| **Litepaper**     | $$\lambda^{liq}_{ext}$$                                              | Underlying protocol’s liquidation LTV     |
| **Solidity**      | `_getExtLiqLTV()` | Internal function of each collateral vault. Reads the value from the external protocol |
| **Plain English** | The LTV at which the external protocol (e.g., Euler) would liquidate |                                           |

## Maximum Borrow LTV <a href="#maximum-borrow-ltv" id="maximum-borrow-ltv"></a>

| Context           | Notation                    | Description                                                              |
| ----------------- | --------------------------- | ------------------------------------------------------------------------ |
| **Solidity**      | `maxBorrow()`               | Returns the maximum total debt in units of the target asset              |
| **Plain English** | The highest Twyne LTV that a borrow can reach. It is below the effective liquidation LTV on Aave V3 vaults |  |

**Formula**: see [Borrow Buffer](../borrow-buffer.md).
