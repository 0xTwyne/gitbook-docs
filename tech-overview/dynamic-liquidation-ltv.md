# Dynamic Liquidation LTV

On Aave or Euler, each market has one fixed liquidation LTV. On Twyne, each borrower chooses a liquidation LTV for their collateral vault. But the chosen value is not always the LTV at which Twyne liquidates the vault.

Each time Twyne checks a vault, it computes an **effective liquidation LTV**. This is the threshold that the liquidation check uses.

{% hint style="warning" %}
Your vault is liquidatable when your Twyne LTV is above the **effective** liquidation LTV. The effective value can be lower or higher than the value you chose.
{% endhint %}

## The Formula

$$
\tilde{\lambda}_t = \max\left(\beta_{safe} \cdot \tilde{\lambda}_e,\ \min\left(\tilde{\lambda}_t^{dyn},\ \tilde{\lambda}_t^{chosen},\ \tilde{\lambda}_t^{max}\right)\right)
$$

Four values go into the formula:

| Term                             | Name          | Meaning                                                                                                             |
| -------------------------------- | ------------- | ------------------------------------------------------------------------------------------------------------------- |
| $$\tilde{\lambda}_t^{chosen}$$   | Chosen        | The liquidation LTV that the borrower sets with `setTwyneLiqLTV`.                                                   |
| $$\tilde{\lambda}_t^{max}$$      | Maximum       | The highest liquidation LTV that governance permits for this intermediate vault and target asset.                  |
| $$\tilde{\lambda}_t^{dyn}$$      | Dynamic       | The highest liquidation LTV that the credit reserved by the vault can support.                                      |
| $$\beta_{safe} \cdot \tilde{\lambda}_e$$ | Floor | The external liquidation LTV multiplied by the safety buffer. A vault at this LTV needs no reserved credit. |

The dynamic term comes from the [credit reservation invariant](protocol-invariants/non-negative-excess-credit.md). The invariant gives the credit that a liquidation LTV needs. The dynamic term turns this around: it gives the liquidation LTV that a quantity of credit supports.

$$
\tilde{\lambda}_t^{dyn} = \beta_{safe} \cdot \tilde{\lambda}_e \cdot \frac{C + C_{LP}}{C}
$$

Where:

* $$C$$ = the borrower's own collateral
* $$C_{LP}$$ = the credit that the vault reserves from the intermediate vault
* $$\tilde{\lambda}_e$$ = the liquidation LTV of the external lending market
* $$\beta_{safe}$$ = the safety buffer

The first three terms can only lower the effective value. The floor is the only term that can raise it.

## Why The Threshold Is Dynamic

A fixed threshold has a problem. If the intermediate vault does not have enough free credit, the vault cannot reserve the credit that the chosen liquidation LTV needs. With a fixed threshold, the deposit or the borrow must revert, or the vault breaks the invariant.

The dynamic threshold removes this problem:

1. **It keeps your choice when credit is sufficient.** If the vault can reserve the full amount, the effective value is the chosen value.
2. **It keeps the invariant true at all times.** If credit is short, the threshold moves down to the level that the reserved credit supports.
3. **It lets operations complete when credit is scarce.** Deposits and liquidations do not revert because the intermediate vault has high utilization.
4. **It follows changes on the external market.** If the external market changes its liquidation LTV, the threshold adjusts in the next check.

## Which Term Applies

The examples below use these values: $$C$$ = 10 ETH, $$\beta_{safe}$$ = 0.95, $$\tilde{\lambda}_e$$ = 75%, $$\tilde{\lambda}_t^{max}$$ = 90%, and a chosen liquidation LTV of 85%.

{% hint style="info" %}
These values are examples. They are not the parameters of a live vault. See [How To Read The Values On-chain](dynamic-liquidation-ltv.md#how-to-read-the-values-on-chain).
{% endhint %}

| Case                                                        | Reserved credit | Dynamic | Floor  | Effective  | Term that applies |
| ----------------------------------------------------------- | --------------- | ------- | ------ | ---------- | ----------------- |
| 1. Enough credit is available                               | 1.93 ETH        | 85.00%  | 71.25% | **85.00%** | Chosen            |
| 2. The intermediate vault has only 1 ETH of free credit     | 1.00 ETH        | 78.38%  | 71.25% | **78.38%** | Dynamic           |
| 3. The intermediate vault has no free credit                | 0 ETH           | 71.25%  | 71.25% | **71.25%** | Floor             |
| 4. The external market raises its liquidation LTV to 92%    | not applicable  | ≥ 87.40% | 87.40% | **87.40%** | Floor             |
| 5. Governance lowers the maximum to 80%                     | any             | any     | 71.25% | **≤ 80%**  | Maximum           |

**Case 1** is the usual case. The vault reserves 1.93 ETH of credit, which is the amount that an 85% liquidation LTV needs. You get the value that you chose.

**Case 2** shows limited credit. The vault reserves all the credit that is available. The effective liquidation LTV is 78.38%, not 85%. If your Twyne LTV is above 78.38%, the vault is liquidatable.

**Case 4** shows the floor. The floor moves from 71.25% to 87.40%, which is above the chosen 85%. The effective value moves up to the floor. This is safe: the external market now permits more debt against the same collateral, so the vault needs no reserved credit at this LTV.

## When The Effective Value Can Change

The effective liquidation LTV can change when you do nothing. These events change it:

* **The intermediate vault runs out of free credit.** The vault adjusts its reserved credit on each operation. If the full amount is not available, the dynamic term applies.
* **The external market changes its liquidation LTV.** A lower external value lowers the dynamic term and the floor. A higher external value raises them.
* **Twyne governance changes the maximum or the safety buffer.** A decrease can use a linear ramp, so that the value moves down gradually. See [Governance & Emergency Controls](../for-developers/governance-and-emergency-controls.md).

## What This Means For Borrowers

* Keep a margin between your Twyne LTV and your liquidation LTV. Do not operate at the limit.
* Look at the utilization of the intermediate vault before you open or enlarge a position. High utilization means that less credit is free.
* Monitor the governance of the external market. Twyne does not protect you from a parameter change on Aave or Euler.
* A lower effective liquidation LTV does not change your debt. It decreases the distance to liquidation.

## How To Read The Values On-chain

| Value                          | Where to read it                                                                                    |
| ------------------------------ | --------------------------------------------------------------------------------------------------- |
| Chosen liquidation LTV         | `twyneLiqLTV()` on the collateral vault (1e4 precision)                                             |
| Safety buffer and maximum      | `VaultManager.liqParams(intermediateVault, targetAsset)` returns `(externalLiqBuffer, maxTwyneLiqLTV, borrowBuffer)` |
| Reserved credit $$C_{LP}$$     | `maxRelease()` on the collateral vault                                                              |
| Total collateral $$C + C_{LP}$$ | `totalAssetsDepositedOrReserved()` on the collateral vault                                         |
| Liquidation status             | `canLiquidate()` on the collateral vault                                                            |

In the contracts, `CollateralVaultBase._collateralScaledByLiqLTV1e8` computes $$C \cdot \tilde{\lambda}_t$$ with the formula on this page. The function `_canLiquidate` of each integration uses the result.

## Related Pages

* [Borrow Buffer](borrow-buffer.md): the maximum borrow LTV is below the effective liquidation LTV on Aave V3 vaults.
* [Dynamic Liquidation Incentive](liquidation-logic/dynamic-liquidation-incentive.md): how the collateral is divided when a vault is liquidated.
* [Position Health Invariant](protocol-invariants/position-health-invariant.md)
