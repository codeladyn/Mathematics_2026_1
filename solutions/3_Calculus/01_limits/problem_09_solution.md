### Exercise 9. One-Sided Limits and an Asymptote

## Question

Analyze the left-hand and right-hand limits of

$$f(x)=\frac{1}{x-2}$$

as $x\to 2$. Does the two-sided limit exist? Interpret the result on a sketch of the graph and identify the vertical asymptote.

## Solution

- **Left-hand limit ($x \to 2^-$):** When $x$ approaches $2$ from values less than $2$, the denominator $x-2$ is negative and approaches $0$. Dividing $1$ by a tiny negative number yields arbitrarily large negative values:

$$\lim_{x\to 2^-}\frac{1}{x-2} = -\infty$$

- **Right-hand limit ($x \to 2^+$):** When $x$ approaches $2$ from values greater than $2$, the denominator $x-2$ is positive and approaches $0$. Dividing $1$ by a tiny positive number yields arbitrarily large positive values:

$$\lim_{x\to 2^+}\frac{1}{x-2} = +\infty$$

- **Two-sided limit:** Because the left-hand and right-hand limits disagree (and neither is a finite number), the two-sided limit $\lim_{x\to 2}\frac{1}{x-2}$ **does not exist**.
- **Vertical asymptote:** The vertical line $x = 2$ is a vertical asymptote of the graph.

**Sketch:**

```text
               y
               ^     |
               |     | (x -> 2+, f(x) -> +inf)
               |     | |
               |     | |
               |     |  \
               |     |   '.
  -------------+-----+-----'----------> x
        '.     |     | (x = 2: vertical asymptote)
          \    |     |
           |   |     |
           |   |     |
    (x -> 2-,  |     |
   f(x) -> -inf)     |
```