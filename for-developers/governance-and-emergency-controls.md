# Governance & Emergency Controls

This page describes who can change the Twyne contracts and parameters, and how the pause mechanism works.

## Roles

`VaultManager` and `CollateralVaultFactory` each have two privileged roles:

| Role      | Powers                                                                                  |
| --------- | --------------------------------------------------------------------------------------- |
| **Owner** | Upgrades the contract, replaces the admin, and changes the core wiring.                 |
| **Admin** | Sets the operational parameters: allowlists, risk parameters, pause state and beacons.  |

The split lets the slow, high-impact actions go through a timelock, while the operational settings stay fast.

### Roles On Mainnet

On Ethereum mainnet, the owner of `VaultManager` and of `CollateralVaultFactory` is a timelock with a minimum delay of 48 hours (172800 seconds). The admin of both contracts is the Twyne Safe. The addresses are on the [On-chain Addresses](../resources/on-chain-addresses.md) page. You can read the roles with `owner()` and `admin()` on each contract.

### Vault Manager

**Functions that require the timelock (`onlyOwner`):**

* `upgradeToAndCall`: upgrade the `VaultManager` implementation.
* `setAdmin`: replace the operational admin.
* `setCollateralVaultFactory`: change the factory.
* `transferOwnership` / `renounceOwnership`: change or give up ownership.

**Functions that the Safe admin can call directly (`onlyAdmin`):**

* `setIntermediateVault`: register or unregister an intermediate vault.
* `setAllowedTargetVault`, `setAllowedTargetAsset`: add allowed targets and assets.
* `setMaxLiquidationLTV`, `setExternalLiqBuffer`: change the risk parameters, with an optional ramp.
* `setBorrowBuffer`: change the [borrow buffer](../tech-overview/borrow-buffer.md).
* `doCall`: make an arbitrary external call with the permissions of `VaultManager`.

{% hint style="warning" %}
`doCall` is a broad power. `VaultManager` is an owner or admin of other contracts in the Twyne system. For example, it sets the LTV configuration of the intermediate vaults and configures the oracle router. The admin can thus change their configuration without the timelock delay.
{% endhint %}

`setLTV` and `setOracleResolvedVault` are callable by the admin or by the collateral vault factory. The factory calls them when it creates a collateral vault.

The timelock can also call the admin functions.

### Collateral Vault Factory

**Functions that require the timelock (`onlyOwner`):**

* `upgradeToAndCall`: upgrade the factory implementation.
* `setAdmin`: replace the operational admin.
* `setVaultManager`: change the Vault Manager.

**Functions that the Safe admin can call directly (`onlyAdmin`):**

* `setBeacon`: set the beacon, and thus the collateral vault implementation, for a target vault.
* `setCategoryId`: set the Aave eMode category for a combination of target vault, collateral asset and target asset.
* `setPauseGuardian`, `setPauseState`: see [Pause Levels](governance-and-emergency-controls.md#pause-levels).

## Parameter Ramps

`setMaxLiquidationLTV` and `setExternalLiqBuffer` take a `_rampDuration` argument.

* With `_rampDuration = 0`, the new value applies immediately.
* With `_rampDuration > 0`, the new value must be lower than the current value. The effective value then moves down linearly from the current value to the target during the ramp.

A ramp gives borrowers time to adjust before a lower maximum liquidation LTV or a lower safety buffer changes their [effective liquidation LTV](../tech-overview/dynamic-liquidation-ltv.md).

You can read the ramp state with `maxTwyneLTVFull(intermediateVault, targetAsset)` and `externalLiqBufferFull(intermediateVault, targetAsset)`. Each returns the target value, the initial value, the timestamp at which the ramp ends, and the ramp duration.

## Pause Levels

`CollateralVaultFactory` holds one pause state for all collateral vaults. There are three levels:

```solidity
enum PauseState {
    Active,
    Frozen,
    Paused
}
```

| Action                                              | `Active` | `Frozen` | `Paused` |
| --------------------------------------------------- | -------- | -------- | -------- |
| Create a collateral vault                           | Yes      | No       | No       |
| `deposit`, `skim`                                   | Yes      | No       | No       |
| `borrow`                                            | Yes      | No       | No       |
| `setTwyneLiqLTV`                                    | Yes      | No       | No       |
| `repay`                                             | Yes      | Yes      | No       |
| `withdraw`, `redeemUnderlying`                      | Yes      | Yes      | No       |
| `liquidate`, `rebalance`, `handleExternalLiquidation` | Yes    | Yes      | No       |

`Frozen` stops the actions that add risk. Borrowers can still repay and withdraw, and liquidations continue. `Paused` stops all the actions in the table.

{% hint style="warning" %}
The pause state applies to the Twyne collateral vaults only. It does not stop the external lending market. A position can still be liquidated on Aave or Euler while Twyne is paused.
{% endhint %}

Who can change the pause state:

* The **admin** can set any level with `setPauseState(PauseState)`.
* The **pause guardian** can call `pause()`. This sets the level to `Paused`. The guardian cannot lower the level. The admin sets the guardian with `setPauseGuardian`.

The factory emits `T_PauseStateChanged(uint8 newState)` on each change.
