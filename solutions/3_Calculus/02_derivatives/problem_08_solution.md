### Problem 8. Two Exponential Functions

## Question

For

$$
f(x)=e^{2x-3}+5^x
$$

compute the derivative. Explain why the factor $2$ appears in the first term and why $\ln 5$ appears in the second.

## Solution

Differentiate each term using the sum rule:
- For $e^{2x-3}$, apply the chain rule with outer function $e^u$ and inner function $u = 2x - 3$ (whose derivative is $2$).
- For $5^x$, apply the exponential rule $(a^x)' = a^x \ln a$.

$$
f'(x) = 2e^{2x-3} + 5^x \ln 5
$$

**Why the two factors appear:**
- The factor **$2$** in the first term comes from the **chain rule**, because the exponent $2x - 3$ grows twice as fast as $x$.
- The factor **$\ln 5$** in the second term comes from changing the base from $5$ to the natural base $e$: writing $5^x = e^{x\ln 5}$ and applying the chain rule gives $(e^{x\ln 5})' = e^{x\ln 5} \cdot \ln 5 = 5^x \ln 5$. Only base $e$ has a derivative equal to itself with a scaling factor of $\ln e = 1$; any other base $a$ introduces the conversion factor $\ln a$.