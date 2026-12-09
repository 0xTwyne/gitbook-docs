---
hidden: true
---

# Precision and Implementation Considerations

When working with Twyne’s codebase, keep these implementation details in mind:

#### Basis Points vs Decimals <a href="#basis-points-vs-decimals" id="basis-points-vs-decimals"></a>

* **Theory**: Uses decimals (0.85 for 85%)
* **Solidity**: Uses basis points (8500 for 85%) to avoid precision loss
* **Conversion**: Multiply decimals by 10,000 for basis points

#### Fixed-Point Arithmetic <a href="#fixed-point-arithmetic" id="fixed-point-arithmetic"></a>

* LTVs and buffers use 1e4 precision. A product of two of them, such as $$\beta_{safe} \cdot \tilde{\lambda}_e$$, uses 1e8 precision
* The interest rate model uses 1e18 precision for utilization and returns a rate with 1e27 precision
* Always scale appropriately when interfacing with external protocols

#### Rounding Direction <a href="#rounding-direction" id="rounding-direction"></a>

* **User collateral calculations**: Round down (conservative for protocol)
* **Required credit calculations**: Round up (ensures sufficient backing)
* **Interest calculations**: Follow specific rules to prevent exploitation

## Common Formula Transformations <a href="#common-formula-transformations" id="common-formula-transformations"></a>

The Solidity code often rearranges theoretical formulas for precision. Here are key examples:

#### Credit Reservation Invariant <a href="#credit-reservation-invariant" id="credit-reservation-invariant"></a>

**Theoretical** (Whitepaper Equation 7):

```
C_LP = C * (λ̃_t / (β_safe * λ̃_e) - 1)
```

**Solidity Implementation**:

```solidity
// C · λ̃_t in 1e8 precision, without a division
scaled = max(
    adjExtLiqLTV * userCollateral,                  // floor: C · β_safe · λ̃_e
    min(
        adjExtLiqLTV * totalCollateral,              // dynamic: β_safe · λ̃_e · (C + C_LP)
        userCollateral * 1e4 * min(twyneLiqLTV, maxTwyneLiqLTV)
    )
);

// total collateral (C + C_LP) that the vault must hold
invariantCollateralAmount = ceilDiv(scaled, adjExtLiqLTV);   // adjExtLiqLTV = β_safe · λ̃_e
```

The contract computes the target for the **total** collateral $$C + C_{LP}$$, not for $$C_{LP}$$ alone. It multiplies first and divides one time, and it rounds up. The `max`/`min` structure is the [Dynamic Liquidation LTV](../dynamic-liquidation-ltv.md).

#### Excess Credit Calculation <a href="#excess-credit-calculation" id="excess-credit-calculation"></a>

**Theoretical**:

```
C_excess = C_LP - C_ideal_LP
```

**Solidity Implementation**:

```solidity
// canRebalance()
require(totalAssetsDepositedOrReserved > invariantCollateralAmount, CannotRebalance());
return min(totalAssetsDepositedOrReserved - invariantCollateralAmount, intermediateVault.debtOf(address(this)));
```

`canRebalance()` reverts when there is no excess credit. It does not return zero.

### Using This Guide <a href="#using-this-guide" id="using-this-guide"></a>

When reading Twyne documentation or code:

1. **Start with the concept** - Understand what the variable represents
2. **Check the context** - Different documents use different notation
3. **Note the units** - Basis points vs decimals, asset units vs USD
4. **Consider precision** - Implementation may rearrange formulas
5. **Follow the relationships** - Many variables are derived from others

This guide will be updated as new variables are introduced or naming conventions evolve. When in doubt, the Solidity implementation is the source of truth for how calculations are performed on-chain.
