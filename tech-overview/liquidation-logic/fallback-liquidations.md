# Fallback Liquidations

Despite the best efforts of liquidators, positions may not always be inherited promptly under extreme market conditions. In such cases, the underlying protocol executes its own liquidation. This fallback process can result in potential losses for Credit LPs.

### Understanding External Protocol Liquidations <a href="#understanding-external-protocol-liquidations" id="understanding-external-protocol-liquidations"></a>

When Euler or another underlying protocol liquidates a Twyne position, it has no notion of the internal split between borrower and Credit LP collateral. From its perspective, the liquidation applies to a single combined position.

The challenge for Twyne is to determine how to fairly redistribute the remaining assets between borrowers and Credit LPs following such an external liquidation.

### Post-Liquidation Accounting <a href="#post-liquidation-accounting" id="post-liquidation-accounting"></a>

After an external liquidation, Twyne must:

1. **Assess Remaining Assets**: Determine what collateral and debt remain
2. **Prioritize CLP Protection**: Ensure CLPs recover maximum possible value
3. **Maintain Over-collateralization**: Keep loan healthy enough that an incentive exists to inherit the position
4. **Prevent Gaming**: Avoid creating exploitable conditions

After an external liquidation, the collateral vault is locked. The only function that works is `handleExternalLiquidation()`. The caller repays all of the remaining external debt $$B$$, and the vault divides the remaining collateral in this order:

1. **User part**: the vault sets aside the collateral that covers the remaining debt at the maximum Twyne liquidation LTV, $$B / \tilde{\lambda}^{max}_t$$.
2. **Credit LPs**: the rest returns to the Intermediate Vault, up to the amount of reserved credit.
3. **Borrower and caller**: the collateral that remains after step 2 is divided between the borrower and the caller with the [dynamic liquidation incentive](dynamic-liquidation-incentive.md). The caller’s part is the reward for the settlement.
4. **Bad debt**: if the Intermediate Vault did not get all of the reserved credit back, the caller must settle the difference in the same batch. The loss is shared between the Credit LPs of that vault.

If no external debt remains, the Credit LPs get their reserved credit back first, and the borrower gets the rest.

Two conditions apply:

* The position must be healthy on the external protocol before the settlement.
* If the vault has no reserved credit, only the borrower can call `handleExternalLiquidation()`.

The [whitepaper](https://github.com/0xTwyne/papers/blob/main/Twyne_V1_Whitepaper.pdf) gives the mathematical framework.

### Calculating CLP Losses <a href="#calculating-clp-losses" id="calculating-clp-losses"></a>

Credit LPs face potential losses when external liquidations occur. The loss amount depends on several factors:

* The borrower’s risk level  $$\rho = \tilde{\lambda}_t / \tilde{\lambda}_{\text{max}_t}$$
* The external protocol’s liquidation parameters (incentive and closing factor)
* The safety buffer maintained by Twyne

Credit LPs have no loss when the collateral that remains after the external liquidation covers two amounts: the user part from step 1 above, and all of the reserved credit. If less collateral remains, the Credit LPs take the difference as a loss.

The result thus depends on how much collateral the external liquidator takes. That quantity depends on the liquidation incentive and the closing factor of the external market. The [whitepaper](https://github.com/0xTwyne/papers/blob/main/Twyne_V1_Whitepaper.pdf) gives the loss analysis.
