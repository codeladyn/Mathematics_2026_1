### Problem 3. The Product Rule — Why Is It Needed?

## Question

For

$$
f(x)=(x^2+1)e^x
$$

compute the derivative. Then compare the correct result with the incorrect idea

$$
f'(x)\stackrel{?}{=}(2x)e^x
$$

and explain which term is missing.

## Solution

Because $f(x)$ is the product of two functions, $u(x) = x^2 + 1$ and $v(x) = e^x$, we must apply the product rule $(uv)' = u'v + uv'$:

$$
\begin{aligned}
f'(x) &= (x^2 + 1)'e^x + (x^2 + 1)(e^x)' \\
&= 2xe^x + (x^2 + 1)e^x \\
&= (x^2 + 2x + 1)e^x \\
&= (x + 1)^2 e^x
\end{aligned}
$$

The incorrect formula $f'(x) \stackrel{?}{=} (2x)e^x$ assumes that the derivative of a product is simply the product of the derivatives ($u'v'$). Comparing it with the correct expansion $2xe^x + (x^2 + 1)e^x$ shows that the entire second term $(x^2 + 1)e^x$ is missing. That missing term represents the contribution to the rate of change coming from the second factor $e^x$ changing while the first factor $(x^2 + 1)$ stays fixed.