# Safety and Buffer Variables

These parameters ensure Twyne triggers liquidations before the external protocol, protecting Credit LPs from losses.

## Safety Buffer <a href="#safety-buffer" id="safety-buffer"></a>

| Context           | Notation                                                                   | Description                              |
| ----------------- | -------------------------------------------------------------------------- | ---------------------------------------- |
| **Whitepaper**    | $$\beta_{safe}$$                                                           | Safety buffer below external liquidation |
| **Litepaper**     | $$\beta_{safe}$$                                                           | Safety buffer below external liquidation |
| **Solidity**      | `externalLiqBuffers(intermediateVault, targetAsset)` | Getter on VaultManager, for each intermediate vault and target asset (1e4 precision) |
| **Plain English** | How much “breathing room” to maintain below external liquidation threshold |                                          |

## Borrow Buffer <a href="#borrow-buffer" id="borrow-buffer"></a>

| Context           | Notation                                                        | Description                                                        |
| ----------------- | --------------------------------------------------------------- | ------------------------------------------------------------------ |
| **Solidity**      | `borrowBuffer(intermediateVault, targetAsset)`                  | Mapping on VaultManager (1e4 precision). Also the third value of `liqParams(...)` |
| **Plain English** | The margin between the maximum borrow LTV and the liquidation LTV, for a vault at the maximum liquidation LTV |  |

See [Borrow Buffer](../borrow-buffer.md). Euler collateral vaults do not use it.

## Dynamic Safety Buffer (not implemented) <a href="#dynamic-safety-buffer" id="dynamic-safety-buffer"></a>

{% hint style="info" %}
Do not confuse this with the [Dynamic Liquidation LTV](../dynamic-liquidation-ltv.md), which is live. The dynamic safety buffer below is a different mechanism from the whitepaper, and the contracts do not implement it.
{% endhint %}

| Context           | Notation                                                       | Description                                |
| ----------------- | -------------------------------------------------------------- | ------------------------------------------ |
| **Whitepaper**    | $$\beta^{dyn}_{safe}$$                                         | User-specific dynamic safety buffer        |
| **Litepaper**     | Not covered                                                    | Advanced topic                             |
| **Solidity**      | Not implemented                                                | Adjusts based on user’s risk level         |
| **Plain English** | An adaptive safety margin that increases for riskier positions | Currently NOT implemented in Solidity code |

**Formula**: $$\beta^{dyn}_{safe} = max(\rho, \beta_{safe})$$ where $$\rho = \tilde{\lambda}_t / \tilde{\lambda}^{max}_t$$.
