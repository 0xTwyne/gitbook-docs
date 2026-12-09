# Liquidation by Inheritance

In traditional DeFi systems, liquidations function like fire sales: liquidators repay debt, seize collateral at a discount, and immediately sell it for profit. While effective, this approach introduces selling pressure during market stress and demands sophisticated infrastructure to remain profitable.

Twyne introduces a fundamentally different mechanism: liquidation by inheritance. Instead of dismantling positions, they are transferred intact to new owners, who can recapitalize them by adding collateral to satisfy the liquidation thresholds.

### How Inheritance Works <a href="#how-inheritance-works" id="how-inheritance-works"></a>

When a position becomes liquidatable, any user with sufficient collateral can “inherit” it entirely. Let’s walk through the process:

1. **Position Identification**: Alice’s position becomes liquidatable with:
   * Collateral: 10 ETH of her own
   * Debt: worth 8.6 ETH
   * Twyne LTV: 86% (above her effective liquidation LTV of 85%)
2. **Inheritance Execution**: Bob calls `liquidate()` and becomes the owner of Alice’s collateral vault. He inherits the collateral, the reserved credit and the debt.
3. **Restore Health**: In the same transaction, Bob makes the position healthy. He can add his own collateral, repay debt, or do both.
4. **Borrower Compensation**: Bob returns a part of the collateral to Alice. With the example parameters of the [Dynamic Liquidation Incentive](dynamic-liquidation-incentive.md) page, Alice receives 0.613 ETH.
5. **Profit Mechanism**: Bob keeps the liquidation incentive. Here it is 7.87% of Alice’s collateral, which is 0.787 ETH, before gas and other costs.

{% hint style="info" %}
The incentive is dynamic. It is near zero when a position is liquidated early, and it increases with the LTV of the position. At or above the maximum liquidation LTV, the liquidator keeps all of the remaining equity.
{% endhint %}

### Economic Incentives for Inheritance <a href="#economic-incentives-for-inheritance" id="economic-incentives-for-inheritance"></a>

The inheritance model creates a set of unique incentives that strengthen the protocol:

#### **For Liquidators**:

* No requirement for specialized infrastructure, flash loans, or DEX liquidity, resulting in reduced technical and capital barriers to entry.
* Acquire assets passively at a discount, with the potential to profit from subsequent market recovery.
* Earn yield while holding positions prior to liquidation execution.

#### **For the Protocol**:

* Capital remains within the system (i.e., liquidated positions are retained rather than exiting through immediate forced sales)
* No adverse market impact from collateral being dumped into external markets
* Broader participation in the liquidation process, due to lower technical and capital barriers

#### **For Credit LPs**:

* A liquidation on Twyne causes no loss for Credit LPs. The reserved credit stays in the collateral vault with its new owner
