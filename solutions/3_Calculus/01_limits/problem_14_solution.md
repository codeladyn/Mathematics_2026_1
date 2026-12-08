### Exercise 14. A $0/0$ Limit with Trigonometry

## Question

Compute

$$\lim_{x\to 0}\frac{1-\cos x}{x^2}.$$

Justify the result without using l'Hôpital's rule, using a trigonometric identity and the fundamental limit.

## Solution

Multiply the numerator and denominator by $1+\cos x$ and apply the Pythagorean identity $1-\cos^2 x = \sin^2 x$:

$$\begin{aligned} \frac{1-\cos x}{x^2} &= \frac{(1-\cos x)(1+\cos x)}{x^2(1+\cos x)} \\ &= \frac{1-\cos^2 x}{x^2(1+\cos x)} \\ &= \frac{\sin^2 x}{x^2(1+\cos x)} \\ &= \left(\frac{\sin x}{x}\right)^2\cdot\frac{1}{1+\cos x} \end{aligned}$$

Now take the limit as $x \to 0$ using $\lim_{x\to 0}\frac{\sin x}{x} = 1$ and $\lim_{x\to 0}\cos x = 1$:

$$\begin{aligned} \lim_{x\to 0}\frac{1-\cos x}{x^2} &= \left(\lim_{x\to 0}\frac{\sin x}{x}\right)^2\cdot\frac{1}{1+\lim_{x\to 0}\cos x} \\ &= 1^2\cdot\frac{1}{1+1} \\ &= \frac{1}{2} \end{aligned}$$