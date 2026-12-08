### Exercise 10. Continuity of a Piecewise Function

## Question

Find $a$ so that

$$f(x)= \begin{cases} ax+1, & x<2, \\ x^2-1, & x\ge 2 \end{cases}$$

is continuous at $x=2$. Explicitly compare the left-hand limit, right-hand limit, and function value.

## Solution

A function is continuous at $x=2$ if and only if the left-hand limit, the right-hand limit, and the function value at $x=2$ are all equal.

1. **Left-hand limit** (using the $x < 2$ branch):

$$\lim_{x\to 2^-} f(x) = \lim_{x\to 2^-}(ax+1) = 2a+1$$

2. **Right-hand limit** (using the $x \ge 2$ branch):

$$\lim_{x\to 2^+} f(x) = \lim_{x\to 2^+}(x^2-1) = 2^2-1 = 3$$

3. **Function value at $x=2$** (using the $x \ge 2$ branch):

$$f(2) = 2^2-1 = 3$$

Setting the three quantities equal gives:

$$2a+1 = 3 \implies 2a = 2 \implies a = 1$$

Therefore, $f(x)$ is continuous at $x=2$ when $a=1$, since $\lim_{x\to 2^-}f(x) = \lim_{x\to 2^+}f(x) = f(2) = 3$.