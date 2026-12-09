# Collateral Vault Factory

The primary purpose of the collateral vault factory contract is to create Twyne collateral vaults. The factory also holds the pause state for all collateral vaults. Collateral vault functions with the `whenNotPaused(...)` modifier read it. The pause state has three levels: see [Governance & Emergency Controls](../governance-and-emergency-controls.md).

### Function Calls <a href="#function-calls" id="function-calls"></a>

The key functions in the factory contract are `createEulerCollateralVault()` and `createAaveV3CollateralVault()`, which borrowers call to create their Twyne collateral vault:

```solidity
/// @notice Deploy a new Euler V2 collateral vault.
/// @param _intermediateVault address of the intermediate vault the new collateral vault will reserve credit from
/// @param _targetVault address of the Euler vault to borrow from (e.g., eUSDC)
/// @param _liqLTV borrower's chosen liquidation LTV in 1e4 precision
/// @return vault address of the newly created collateral vault
function createEulerCollateralVault(
    address _intermediateVault,
    address _targetVault,
    uint _liqLTV
) external returns (address vault);

/// @notice Deploy a new Aave V3 collateral vault.
/// @param _intermediateVault address of the intermediate vault the new collateral vault will reserve credit from
/// @param _targetVault address of the Aave V3 Pool
/// @param _liqLTV borrower's chosen liquidation LTV in 1e4 precision
/// @param _targetAsset asset to borrow from the Aave V3 Pool (e.g., USDC)
/// @return vault address of the newly created collateral vault
function createAaveV3CollateralVault(
    address _intermediateVault,
    address _targetVault,
    uint _liqLTV,
    address _targetAsset
) external returns (address vault);
```

The factory validates that the combination of intermediate vault and target vault (and, for Aave V3, the target asset) has been whitelisted in the `VaultManager` before deploying the new `BeaconProxy`. For Aave V3 vaults the factory also reads the eMode category id configured via `setCategoryId(...)` and passes it to the vault's `initialize`.

The frontend typically combines this function call in an EVC batch that also performs the user’s first deposit and borrow — the collateral vault's address can be recovered from `evc.batchSimulation(...)` before the batch is actually executed.

If you want to track creation of collateral vaults, you can monitor this event emission from this factory:

```solidity
event T_CollateralVaultCreated(address indexed vault);
```

### Pause <a href="#pause" id="pause"></a>

```solidity
enum PauseState { Active, Frozen, Paused }

/// @notice Current pause level. Collateral vaults read it.
function pauseState() external view returns (PauseState);

/// @notice Emergency escalation to full pause. Callable by the admin or the pause guardian.
function pause() external;

/// @notice Set any pause level. Admin-only.
function setPauseState(PauseState newState) external;
```

Vault creation is blocked in the `Frozen` and `Paused` states. The factory emits `T_PauseStateChanged(uint8 newState)` on each change.
