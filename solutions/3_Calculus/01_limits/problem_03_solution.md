### Exercise 3. A Square Root and Removing an Indeterminate Form

## Question

Compute

$$\lim_{n\to\infty}\left(\sqrt{n^2+5n}-n\right).$$

Use the conjugate expression and explain why this transformation removes the difficulty.

## Solution

Direct evaluation yields the indeterminate form $\infty - \infty$. Multiply and divide by the conjugate expression $\sqrt{n^2+5n}+n$:

$$\begin{aligned} \sqrt{n^2+5n}-n &= \left(\sqrt{n^2+5n}-n\right)\cdot\frac{\sqrt{n^2+5n}+n}{\sqrt{n^2+5n}+n} \\ &= \frac{(n^2+5n)-n^2}{\sqrt{n^2+5n}+n} \\ &= \frac{5n}{\sqrt{n^2+5n}+n} \end{aligned}$$

Factor $n$ out of the denominator (since $n > 0$, $\sqrt{n^2}=n$) and simplify:

$$\begin{aligned} \lim_{n\to\infty}\frac{5n}{n\left(\sqrt{1+\frac{5}{n}}+1\right)} &= \lim_{n\to\infty}\frac{5}{\sqrt{1+\frac{5}{n}}+1} \\ &= \frac{5}{\sqrt{1+0}+1} \\ &= \frac{5}{2} \end{aligned}$$

Multiplying by the conjugate removes the difficulty because the identity $(a-b)(a+b)=a^2-b^2$ eliminates the square root and cancels the competing $n^2$ terms in the numerator, while turning the subtraction into an addition in the denominator.