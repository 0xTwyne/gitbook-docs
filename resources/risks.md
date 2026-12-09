# Risks

Twyne adds risks to those of the underlying lending market. This page lists the main risks for each type of user. It is not a complete list, and it is not financial advice.

## Risks For Credit LPs

| Risk                          | Specific to Twyne? | Can you lose principal?  |
| ----------------------------- | ------------------ | ------------------------ |
| Fallback liquidation          | Yes                | A partial loss is possible |
| Liquidity                     | Yes                | No, but funds can be locked |
| Underlying lending market     | No (inherited)     | Yes, in extreme cases    |
| Smart contracts               | Partly             | Yes, if a bug is exploited |

### Fallback liquidation

This is the main risk that Twyne adds for Credit LPs. When a collateral vault becomes unhealthy, Twyne liquidators are expected to liquidate it first. If they do not act in time, the underlying lending market liquidates the vault.

* If the liquidation occurs on Twyne, Credit LPs lose nothing.
* If the underlying market liquidates the vault, Credit LPs can lose a part of the reserved credit. The result depends on the liquidation incentive and the closing factor of the underlying market, and on the LTV of the vault at that time.

A loss that the vault cannot cover is shared between all Credit LPs of that Credit Vault. See [Fallback Liquidations](../tech-overview/liquidation-logic/fallback-liquidations.md).

### Liquidity

Credit that borrowers reserve is not available for withdrawal. If the utilization of a Credit Vault is high, you can withdraw only up to the free amount. High utilization also increases the CLP supply rate, which is an incentive for borrowers to release credit and for new Credit LPs to deposit.

### Underlying lending market

Your assets stay on the underlying lending market (Aave, Euler). Twyne inherits its risks: an exploit, an oracle failure, bad debt, or a governance change. Twyne does not add to these risks, and it does not protect you from them.

### Smart contracts

The Credit Vault uses the unmodified Euler Vault Kit. The collateral vaults, the factory and the Vault Manager are Twyne code. See [Security](security.md) for the audits and the bug bounty.

## Risks For Borrowers

| Risk                              | Specific to Twyne? | What can happen                                  |
| --------------------------------- | ------------------ | ------------------------------------------------ |
| Liquidation on Twyne              | Yes                | You lose the vault and a part of your equity     |
| A lower effective liquidation LTV | Yes                | Liquidation at an LTV below the value you chose  |
| Interest rate                     | Yes                | Your LTV increases with time                     |
| Fallback liquidation              | Partly             | A partial or full loss of equity                 |
| Parameter changes                 | Both               | The liquidation threshold moves                  |
| Oracles, underlying market        | No (inherited)     | The same as on the underlying market             |

### Liquidation on Twyne

Twyne liquidates by inheritance. The liquidator becomes the owner of your collateral vault, with all of its collateral and debt. You receive a part of your equity back. The part depends on your LTV at liquidation: see [Dynamic Liquidation Incentive](../tech-overview/liquidation-logic/dynamic-liquidation-incentive.md). At or above the maximum liquidation LTV, you receive nothing.

Twyne does not do partial liquidations. Manage your position actively.

### A lower effective liquidation LTV

The liquidation LTV that you choose is an upper limit. If the Credit Vault does not have enough free credit, or if the underlying market or Twyne governance changes a parameter, your effective liquidation LTV can be lower. See [Dynamic Liquidation LTV](../tech-overview/dynamic-liquidation-ltv.md).

### Interest rate

You pay the borrow rate of the underlying market on your debt, and the CLP supply rate on your reserved credit. The CLP supply rate increases sharply at high utilization. Twyne collects it from your collateral, so your collateral decreases with time and your LTV increases. See [Interest Rates](../tech-overview/interest-rates/README.md).

### Fallback liquidation

If no Twyne liquidator acts in time, the underlying market liquidates your vault with its own incentive. The vault can then no longer be used. The remaining collateral is divided between the Credit LPs, you, and the caller that settles the vault.

### Parameter changes

* The underlying market can change its liquidation LTV, its caps, or its interest rate model.
* Twyne governance can change the maximum liquidation LTV, the safety buffer and the borrow buffer. See [Governance & Emergency Controls](../for-developers/governance-and-emergency-controls.md).

### Pause

Twyne governance can freeze or pause the collateral vaults. In the `Paused` state, you cannot repay or withdraw through the collateral vault. The underlying market continues to operate.

## What You Can Do

* Start with a small position to learn the mechanics.
* Keep a margin between your LTV and your liquidation LTV.
* Monitor the utilization of the Credit Vault and the parameters of the underlying market.
* Read the audit reports on the [Security](security.md) page.
