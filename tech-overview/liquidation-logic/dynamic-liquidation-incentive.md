# Dynamic Liquidation Incentive

When a liquidator inherits a collateral vault, the liquidator does not keep all of the borrower's equity. The liquidator must return a part of the collateral to the liquidated borrower. The part that the liquidator keeps is the **liquidation incentive**.

The incentive is dynamic. It is small when the vault is liquidated early, and it increases with the vault's LTV.

## The Formula

Let $$\lambda_t = B / C$$ be the Twyne LTV of the vault at liquidation. The incentive $$i(\lambda_t)$$ is a fraction of the borrower's collateral $$C$$:

**Range 1: at or below the floor**, $$\lambda_t \leq \beta_{safe} \cdot \tilde{\lambda}_e$$

$$
i(\lambda_t) = 0
$$

**Range 2: between the floor and the maximum liquidation LTV**, $$\beta_{safe} \cdot \tilde{\lambda}_e \lt \lambda_t \lt \tilde{\lambda}_t^{max}$$

$$
i(\lambda_t) = (1 - \tilde{\lambda}_t^{max}) \cdot \frac{\lambda_t - \beta_{safe} \cdot \tilde{\lambda}_e}{\tilde{\lambda}_t^{max} - \beta_{safe} \cdot \tilde{\lambda}_e}
$$

**Range 3: at or above the maximum liquidation LTV**, $$\lambda_t \geq \tilde{\lambda}_t^{max}$$

$$
i(\lambda_t) = 1 - \lambda_t
$$

The liquidated borrower receives:

$$
C \cdot \left(1 - \lambda_t - i(\lambda_t)\right)
$$

In words:

1. **Range 1.** The incentive is zero. The borrower keeps the full equity $$C - B$$.
2. **Range 2.** The incentive increases linearly from zero to $$1 - \tilde{\lambda}_t^{max}$$.
3. **Range 3.** The incentive is all of the remaining equity. The borrower receives nothing.

The incentive depends on the safety buffer, the external liquidation LTV and the maximum Twyne liquidation LTV. It does not depend on the liquidation LTV that the borrower chose. But a borrower with a lower liquidation LTV is liquidated at a lower LTV, and thus gets more collateral back.

## Example

A vault has $$C$$ = 10 ETH of borrower collateral. The parameters are $$\beta_{safe}$$ = 0.95, $$\tilde{\lambda}_e$$ = 75% and $$\tilde{\lambda}_t^{max}$$ = 90%. The effective liquidation LTV is 85%.

The price moves, and the Twyne LTV becomes 86%. The debt is then worth 8.6 ETH, and the vault is liquidatable.

* The incentive is 7.87% of the collateral, which is 0.787 ETH.
* The liquidated borrower receives 0.613 ETH.
* The liquidator inherits the vault: 10 ETH of collateral and debt worth 8.6 ETH. After the payment to the borrower, the liquidator's gain is 0.787 ETH before gas and other costs.

If the same vault is liquidated at an LTV of 92%, which is above the maximum of 90%, the incentive is all of the remaining 8% of equity. The borrower receives nothing.

These values are examples. They are not the parameters of a live vault.

## How The Payment Works

1. The liquidator calls `liquidate()` in an EVC batch. The vault computes the borrower's amount with `collateralForBorrower(B, C)` and stores it.
2. The liquidator becomes the new borrower of the vault.
3. In the same batch, the liquidator makes the vault healthy.
4. At the end of the batch, the vault status check transfers the stored amount of the collateral asset from the liquidator to the liquidated borrower. The liquidator must approve the collateral vault for this transfer.

The same model applies after a [fallback liquidation](fallback-liquidations.md). The function `handleExternalLiquidation()` uses `collateralForBorrower` to divide the remaining user collateral between the borrower and the caller.

## Why The Incentive Is Dynamic

* A borrower who is liquidated early keeps most of their equity. A liquidation on Twyne is then less costly than the loss of the full vault.
* The incentive is largest when the vault is nearest to the external liquidation threshold. This is when a fast liquidation matters most to Credit LPs.
