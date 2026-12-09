# Lenders CLP Supply Rate

The **CLP Supply Rate** is the interest rate charged to borrowers for accessing the delegated borrowing power of Credit LPs. This rate is based on **utilization** — how much of the available CLP credit is currently reserved.

<div data-full-width="false"><figure><img src="../../.gitbook/assets/image (3).png" alt=""><figcaption><p>Sample interest rate curves with various variables</p></figcaption></figure></div>

Twyne uses a **curved interest rate model** defined by:

```
u = CLP / C_total_LP
```

Where:

* `CLP` = amount of delegated credit in use
* `C_total_LP` = total credit capacity provided by all CLPs
* `u` = utilization rate (from 0 to 1)

The interest rate is calculated as:

```
IR(u) = IR_min + a · u                 when u ≤ u_nl
IR(u) = IR_min + a · u + b · u^γ       when u > u_nl
```

With:

* `IR_min` = minimum interest rate (`minInterest` in the contract)
* `a` = linear parameter (`linearParameter`)
* `b` = polynomial parameter (`polynomialParameter`)
* `u_nl` = utilization above which the polynomial term applies (`nonlinearPoint`)
* `γ` = curvature exponent. It is fixed in the contract code: 12 in `IRMTwyneCurve` and 32 in `IRMTwyneCurveGamma32`

The whitepaper writes the same curve with a kink point. It uses a kink utilization `u₀`, a kink interest rate `IR₀`, and a maximum rate `IR_max` at full utilization. The contract parameters follow from them:

```
a = (IR₀ − IR_min) / u₀
b = IR_max − IR_min − a
```

#### Parameter Constraints

`a` and `b` are not free parameters. They follow from `IR_min`, `IR₀`, `u₀` and `IR_max`, and a valid curve obeys these rules:

| Constraint | Reason | Does the contract enforce it? |
| ---------- | ------ | ----------------------------- |
| `a + b = IR_max − IR_min` | The rate at full utilization is `IR_min + a + b`. It must be `IR_max` | No. It holds when `b` is computed from `a` as shown above |
| `a ≥ 0`, which is `IR₀ ≥ IR_min` | The rate must not decrease when utilization increases | Yes. The parameters are unsigned |
| `b > 0`, which is `IR₀ < IR_min + u₀ · (IR_max − IR_min)` | The kink must be below the straight line from `IR_min` to `IR_max`. If it is on the line, the curve is a straight line with no ramp | Yes. The constructor reverts when `b = 0` |
| `0 < u₀ ≤ 1` | `u₀` is a utilization | Not applicable. `u₀` is not a contract parameter |
| `0 < u_nl < 1` | The polynomial term must apply at full utilization | Yes. The constructor reverts |
| `b · u_nl^γ` is negligible. In practice, `u_nl` is well below `u₀` | The contract ignores the polynomial term at or below `u_nl` to save gas. The rate thus steps up by `b · u_nl^γ` at `u_nl` | No |
| `IR_min + a + b` is below the EVK limit | The Credit Vault is an Euler EVault. It caps the rate that an IRM returns at `MAX_ALLOWED_INTEREST_RATE` (1,000,000% APY) | The vault caps the rate. The IRM does not revert |

`IR_min`, `a` and `b` have 1e4 precision, so the smallest step is 0.01%. `u_nl` has 1e18 precision. To set the parameters, round `a` first. Then compute `b` from the rounded `a`, so that the rate at full utilization is exactly `IR_max`.

Two consequences of the formula:

* **`IR₀` is not exactly the rate at the kink.** It is the linear part at `u₀`. The rate at `u₀` is `IR₀ + b · u₀^γ`. With the parameters of the figure (`IR₀ = 10%`, `u₀ = 0.8`, `IR_max = 120%`, `IR_min = 0`), the rate at `u₀` is 17.39% for `γ = 12` and 10.09% for `γ = 32`. A larger exponent keeps the curve nearer to the linear-kink model.
* **The step at `u_nl` is small but not zero.** With the same parameters and `u_nl = 0.5`, the rate for `γ = 12` goes from 6.25% to 6.28% at `u_nl`. For `γ = 32`, the step is below 0.01%.

`IR(u)` is an annual rate before compounding. The contract converts it to a rate for each second, and the Credit Vault compounds it.

{% hint style="info" %}
The figure above shows sample curves for illustration. The IRM contracts use an exponent of 12 or 32, which gives a much sharper increase near full utilization. Each Credit Vault has its own parameters. You can read them from the IRM contract of the vault.
{% endhint %}

***

#### 📈 Model Behavior

* **Low utilization**: The interest rate increases linearly
* **High utilization**: The polynomial term makes the rate increase steeply toward the maximum
* Designed to be gas-efficient and easy to compute on-chain
* Adapted from Keom Protocol's curved IR model

This flexible design achieves similar effects to "kinked" models (like Compound) but avoids complex on-chain logic like PID controllers.
