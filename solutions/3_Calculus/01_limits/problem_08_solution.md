### Exercise 8. A Square Root in a Function Limit

## Question

Compute

$$\lim_{x\to 4}\frac{\sqrt{x}-2}{x-4}$$

by rationalizing the numerator. Compare the idea with Exercise 3 involving a sequence.

## Solution

Direct substitution gives the indeterminate form $\frac{0}{0}$. Multiply the numerator and denominator by the conjugate $\sqrt{x}+2$:

$$\begin{aligned} \lim_{x\to 4}\frac{\sqrt{x}-2}{x-4} &= \lim_{x\to 4}\frac{(\sqrt{x}-2)(\sqrt{x}+2)}{(x-4)(\sqrt{x}+2)} \\ &= \lim_{x\to 4}\frac{x-4}{(x-4)(\sqrt{x}+2)} \end{aligned}$$

For $x \neq 4$, cancel the common factor $x-4$:

$$\begin{aligned} \lim_{x\to 4}\frac{1}{\sqrt{x}+2} &= \frac{1}{\sqrt{4}+2} \\ &= \frac{1}{4} \end{aligned}$$

**Comparison with Exercise 3:** Both exercises use the exact same algebraic mechanism—multiplying by the conjugate to apply $(a-b)(a+b)=a^2-b^2$. In Exercise 3, this cleared the square root to resolve an $\infty - \infty$ form; here, it clears the square root to reveal and cancel the $x-4$ factor causing the $\frac{0}{0}$ form.