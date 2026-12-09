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

The whitepaper writes the same curve with a kink point. It uses an interest rate `IR₀` at the kink utilization `u₀`, and a maximum rate `IR_max` at full utilization. The parameters correspond as follows:

```
a = (IR₀ − IR_min) / u₀
b = IR_max − IR_min − a
```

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
