### Problem 15. The Difference Quotient as a Check of the Derivative

## Question

Choose one function from the problem set and a point $x_0$ at which the derivative exists. Compute $f'(x_0)$ exactly, and then calculate

$$
\frac{f(x_0+h)-f(x_0)}{h}
$$

for $h=1$, $0.1$, and $0.01$. Compare the values with $f'(x_0)$ and explain why the difference quotient approaching a single number is consistent with the definition of the derivative, while a few computations do not replace a limit argument.

## Solution

Choose the function from Problem 10:

$$
f(x) = x^2 - 3x + 1
$$

at the point $x_0 = 2$.

**Exact derivative:** Using the power rule, $f'(x) = 2x - 3$, so:

$$
f'(2) = 2(2) - 3 = 1
$$

**Difference quotient values:** First note that $f(2) = 2^2 - 3(2) + 1 = -1$. Now evaluate $Q(h) = \frac{f(2+h) - f(2)}{h}$:

- For $h = 1$: $f(3) = 3^2 - 3(3) + 1 = 1$, so

$$
Q(1) = \frac{1 - (-1)}{1} = 2
$$

- For $h = 0.1$: $f(2.1) = (2.1)^2 - 3(2.1) + 1 = 4.41 - 6.3 + 1 = -0.89$, so

$$
Q(0.1) = \frac{-0.89 - (-1)}{0.1} = \frac{0.11}{0.1} = 1.1
$$

- For $h = 0.01$: $f(2.01) = (2.01)^2 - 3(2.01) + 1 = 4.0401 - 6.03 + 1 = -0.9899$, so

$$
Q(0.01) = \frac{-0.9899 - (-1)}{0.01} = \frac{0.0101}{0.01} = 1.01
$$

| $h$ | $f(2+h)$ | $\frac{f(2+h)-f(2)}{h}$ |
| :--- | :--- | :--- |
| $1$ | $1$ | $2$ |
| $0.1$ | $-0.89$ | $1.1$ |
| $0.01$ | $-0.9899$ | $1.01$ |

**Comparison and explanation:** As $h$ shrinks ($1 \to 0.1 \to 0.01$), the difference quotients ($2 \to 1.1 \to 1.01$) close in directly on the exact derivative $f'(2) = 1$. This is consistent with the definition $f'(2) = \lim_{h\to 0}\frac{f(2+h)-f(2)}{h}$, where secant slopes converge to the tangent slope.

However, a few numerical checks cannot replace a limit proof. Testing only three positive values of $h$ does not verify what happens for negative values ($h < 0$, where a corner could produce a completely different slope), nor does it rule out a jump, oscillation, or deviation at scales smaller than $h = 0.01$. Only an analytical limit argument proves convergence for all arbitrarily small nonzero $h$ from both sides.