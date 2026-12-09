# Vault Manager

The Twyne Vault Manager manages global Twyne parameters, including: allowed intermediate vaults, allowed liquidation LTVs, safety buffer (aka external liquidation buffer), borrow buffer and other governance configuration parameters.

The contract has two privileged roles. The **owner** upgrades the contract and replaces the admin. The **admin** sets the operational parameters. On Ethereum mainnet, the owner is a timelock with a 48-hour delay and the admin is the Twyne Safe. See [Governance & Emergency Controls](../governance-and-emergency-controls.md).

There are no user-facing functions in this contract, all state-modifying functions are access controlled. Some view functions may be useful for protocols or bots integrating with Twyne.

{% hint style="info" %}
The risk parameters are stored for each **(intermediate vault, target asset)** pair. The target asset is the asset that the collateral vault borrows from the external market (e.g. USDC). Two collateral vaults that use the same intermediate vault but borrow different assets can thus have different parameters.
{% endhint %}

## Function Calls <a href="#function-calls" id="function-calls"></a>

### Read the risk parameters <a href="#read-the-risk-parameters" id="read-the-risk-parameters"></a>

```solidity
/// @notice Current effective values for an (intermediate vault, target asset) pair in one call (1e4 precision).
/// @return externalLiqBuffer effective externalLiqBuffer after applying ramp interpolation.
/// @return maxTwyneLiqLTV effective maxTwyneLTV after applying ramp interpolation.
/// @return borrowBuffer max-borrow buffer for the pair.
function liqParams(address _intermediateVault, address _targetAsset)
    external view returns (uint16, uint16, uint16);

function maxTwyneLTVs(address _intermediateVault, address _targetAsset) external view returns (uint16);

function externalLiqBuffers(address _intermediateVault, address _targetAsset) external view returns (uint16);

function borrowBuffer(address _intermediateVault, address _targetAsset) external view returns (uint16);
```

These getters return the effective value. If a ramp is in progress, they return the interpolated value at the current block timestamp.

### Whitelist intermediate vault <a href="#whitelist-intermediate-vault" id="whitelist-intermediate-vault"></a>

Intermediate vaults are deployed by Twyne governance. They are registered with the Vault Manager via:

```solidity
/// @notice Register or unregister an intermediate vault.
/// @param _intermediateVault address of the intermediate vault.
/// @param _value true to register, false to unregister.
function setIntermediateVault(IEVault _intermediateVault, bool _value) external onlyAdmin;
```

Only whitelisted intermediate vaults can be used when creating collateral vaults.

### Whitelist target vault <a href="#whitelist-target-vault" id="whitelist-target-vault"></a>

Every collateral vault is tied to a single intermediate vault and a single target (external) vault. Governance maintains an allowlist of `(intermediate, target)` pairs:

```solidity
/// @notice Allow a target vault to be used with a specific intermediate vault.
function setAllowedTargetVault(address _intermediateVault, address _targetVault) external onlyAdmin;
```

`CollateralVaultFactory.createEulerCollateralVault` uses `isAllowedTargetVault` to gate Euler collateral vault creation.

### Whitelist target asset (Aave-style targets) <a href="#whitelist-target-asset" id="whitelist-target-asset"></a>

For integrations where a single target vault can be used to borrow multiple assets (e.g., the Aave V3 Pool), governance additionally whitelists each borrowable asset:

```solidity
/// @notice Allow a target asset to be borrowed from a target vault.
function setAllowedTargetAsset(
    address _intermediateVault,
    address _targetVault,
    address _targetAsset
) external onlyAdmin;
```

`CollateralVaultFactory.createAaveV3CollateralVault` uses `isAllowedTargetAssets` to gate Aave V3 collateral vault creation.

### Set maximum liquidation LTV <a href="#set-maximum-liquidation-ltv" id="set-maximum-liquidation-ltv"></a>

Every borrower picks a liquidation LTV for their collateral vault. The upper bound is set for each (intermediate vault, target asset) pair:

```solidity
/// @notice Set maxTwyneLiqLTV for an (intermediate vault, target asset) pair with an optional linear ramp-down.
/// @param _intermediateVault address of the intermediate vault.
/// @param _targetAsset address of the target asset.
/// @param _ltv new target maxTwyneLiqLTV (1e4 precision).
/// @param _rampDuration ramp duration in seconds. 0 for immediate update. If > 0, `_ltv` must be strictly lower
///        than the current effective value; the current value is snapshotted as the ramp start.
function setMaxLiquidationLTV(
    address _intermediateVault,
    address _targetAsset,
    uint16 _ltv,
    uint32 _rampDuration
) external onlyAdmin;
```

The maximum is also a term of the [effective liquidation LTV](../../tech-overview/dynamic-liquidation-ltv.md) of every vault. If governance lowers the maximum below the value that a borrower chose, the effective liquidation LTV of that vault decreases.

### Set external liquidation buffer <a href="#set-external-liquidation-buffer" id="set-external-liquidation-buffer"></a>

The lower bound of the user-chosen liquidation LTV is `externalLiqLTV * externalLiqBuffer`, where `externalLiqBuffer` (at most `1e4`) provides the safety margin below the underlying protocol's liquidation threshold. It too supports linear ramp-down:

```solidity
/// @notice Set externalLiqBuffer for an (intermediate vault, target asset) pair with an optional linear ramp-down.
function setExternalLiqBuffer(
    address _intermediateVault,
    address _targetAsset,
    uint16 _liqBuffer,
    uint32 _rampDuration
) external onlyAdmin;
```

Ramp metadata (target value, start value, end timestamp, duration) is exposed via `maxTwyneLTVFull(_intermediateVault, _targetAsset)` and `externalLiqBufferFull(_intermediateVault, _targetAsset)` for monitoring.

### Set borrow buffer <a href="#set-borrow-buffer" id="set-borrow-buffer"></a>

The borrow buffer keeps the maximum borrow LTV below the liquidation LTV. See [Borrow Buffer](../../tech-overview/borrow-buffer.md).

```solidity
/// @notice Set the max-borrow buffer for an (intermediate vault, target asset) pair. 1e4 precision (e.g. 300 = 3%).
/// @dev `_borrowBuffer` must be strictly less than `maxTwyneLiqLTV - liqLTV_e` for the pair.
function setBorrowBuffer(address _intermediateVault, address _targetAsset, uint16 _borrowBuffer) external onlyAdmin;
```

This parameter has no ramp. Euler collateral vaults do not use it.

### Set LTV parameters on the intermediate vault <a href="#set-ltv-parameters-for-intermediate-vaults" id="set-ltv-parameters-for-intermediate-vaults"></a>

At creation time, `CollateralVaultFactory` configures the newly deployed collateral vault as a collateral inside its intermediate vault. This goes through the Vault Manager:

```solidity
/// @notice Set new LTV values for an intermediate vault by calling EVK.setLTV().
///         Callable by the admin or the collateral vault factory.
function setLTV(
    IEVault _intermediateVault,
    address _collateralVault,
    uint16 _borrowLimit,
    uint16 _liquidationLimit,
    uint32 _rampDuration
) external onlyCollateralVaultFactoryOrAdmin;
```

The factory always calls this with `(1e4, 1e4, 0)`. That is safe because the intermediate vault is not permitted to liquidate the collateral vault during normal operation — `IEVault.liquidate(...)` is only enabled as a bad-debt-settlement step after an external liquidation has been handled.

### Set resolved vault on the oracle router <a href="#set-resolved-vault" id="set-resolved-vault"></a>

Each collateral vault must be priced by the oracle router of its intermediate vault. The factory configures this via:

```solidity
/// @param _oracleRouter Oracle router which will be called by Vault Manager.
/// @param _vault EVK or collateral vault address. Must implement `convertToAssets()`.
/// @param _allow True to configure the vault, false to clear the record.
function setOracleResolvedVault(
    address _oracleRouter,
    address _vault,
    bool _allow
) external onlyCollateralVaultFactoryOrAdmin;
```

### Set collateral vault factory and admin <a href="#set-collateral-vault-factory" id="set-collateral-vault-factory"></a>

These two functions are owner-only, so they go through the timelock:

```solidity
function setCollateralVaultFactory(address _factory) external onlyOwner;

/// @notice Set the operational admin.
function setAdmin(address _admin) external onlyOwner;
```

### Arbitrary external call <a href="#arbitrary-external-call" id="arbitrary-external-call"></a>

`VaultManager` is the owner/admin of many contracts in the Twyne system. To avoid having to ship a new manager for every one-off admin operation it exposes:

```solidity
/// @notice Perform an arbitrary external call.
function doCall(address to, uint value, bytes memory data) external payable onlyAdmin;
```

This function is admin-only. It does not go through the timelock.
