# Borrow Buffer

On Aave V3 collateral vaults, you cannot borrow up to your liquidation LTV. Twyne sets a **maximum borrow LTV** that is below the [effective liquidation LTV](dynamic-liquidation-ltv.md). The difference is the borrow buffer.

The buffer keeps a margin between a new borrow and liquidation. Without it, a borrower can take debt up to the liquidation threshold, and a small price movement or a short period of interest then makes the vault liquidatable.

{% hint style="info" %}
Euler collateral vaults do not use the Twyne borrow buffer. Euler markets have their own borrow LTV, which is below their liquidation LTV.
{% endhint %}

## The Formula

$$
\lambda_t^{borrow} = \tilde{\lambda}_t - \Delta \cdot \frac{\tilde{\lambda}_t - \tilde{\lambda}_e}{\tilde{\lambda}_t^{max} - \tilde{\lambda}_e} \quad \text{when } \tilde{\lambda}_t > \tilde{\lambda}_e
$$

$$
\lambda_t^{borrow} = \tilde{\lambda}_t \quad \text{otherwise}
$$

Where:

* $$\tilde{\lambda}_t$$ = the effective liquidation LTV of the vault
* $$\tilde{\lambda}_e$$ = the liquidation LTV of the external lending market (without the safety buffer)
* $$\tilde{\lambda}_t^{max}$$ = the maximum Twyne liquidation LTV
* $$\Delta$$ = the borrow buffer, a governance parameter for each intermediate vault and target asset

The buffer scales with the boost. A vault at the maximum liquidation LTV gets the full buffer $$\Delta$$. A vault with a liquidation LTV at or below the external value gets no buffer.

The maximum debt is then:

$$
B^{max} = \lambda_t^{borrow} \cdot C
$$

## Example

With $$\tilde{\lambda}_t$$ = 85%, $$\tilde{\lambda}_e$$ = 75%, $$\tilde{\lambda}_t^{max}$$ = 90% and $$\Delta$$ = 2%, the maximum borrow LTV is 83.67%. Without the buffer, it is 85%.

These values are examples. They are not the parameters of a live vault.

## How The Check Works

The collateral vault applies the check at the end of each EVC batch:

* If the debt was at or below the maximum before the batch, it must be at or below the maximum after the batch. If it is not, the batch reverts with `T_BorrowExceedsMaxLTV`.
* A position can be above the maximum but not liquidatable. This occurs after interest accrual, a price movement or a parameter change. Such a position can repay debt and add collateral. It cannot increase its debt, and the excess debt for each unit of collateral cannot increase.

The buffer applies to new debt only. It does not change when a vault is liquidatable.

## How To Read The Values On-chain

| Value                    | Where to read it                                                                              |
| ------------------------ | --------------------------------------------------------------------------------------------- |
| Maximum total debt       | `maxBorrow()` on the collateral vault, in units of the target asset                           |
| Current debt             | `maxRepay()` on the collateral vault                                                          |
| Borrow buffer $$\Delta$$ | The third value of `VaultManager.liqParams(intermediateVault, targetAsset)`, in 1e4 precision |

`maxBorrow()` returns the ceiling for the total debt. To get the remaining capacity, subtract `maxRepay()`.
