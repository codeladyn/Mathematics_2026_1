### Exercise 4. Powers and Oscillation

## Question

Analyze

$$\left(\frac{2}{3}\right)^n,\qquad \left(\frac{3}{2}\right)^n,\qquad (-1)^n,\qquad \frac{(-1)^n}{n}.$$

For each sequence, describe the type of behavior and justify your answer.

## Solution

1. **$\left(\frac{2}{3}\right)^n$ — Converges to $0$:**
   This is a geometric sequence with ratio $r = \frac{2}{3}$. Because $\vert{}r\vert{} < 1$, multiplying repeatedly by $\frac{2}{3}$ shrinks the terms toward $0$:

$$\lim_{n\to\infty}\left(\frac{2}{3}\right)^n = 0$$

2. **$\left(\frac{3}{2}\right)^n$ — Diverges to $+\infty$:**
   This is a geometric sequence with ratio $r = \frac{3}{2} > 1$. Each term is $1.5$ times the previous one, so the sequence grows without bound:

$$\lim_{n\to\infty}\left(\frac{3}{2}\right)^n = +\infty$$

3. **$(-1)^n$ — Diverges by oscillation:**
   The terms alternate permanently between $-1$ (for odd $n$) and $1$ (for even $n$). Since the sequence never settles near a single value, the limit does not exist.

4. **$\frac{(-1)^n}{n}$ — Converges to $0$ (damped oscillation):**
   The signs alternate, but the size of the terms shrinks toward $0$. For every $n \ge 1$:

$$-\frac{1}{n} \le \frac{(-1)^n}{n} \le \frac{1}{n}$$

   Since both $-\frac{1}{n} \to 0$ and $\frac{1}{n} \to 0$ as $n \to \infty$, the squeeze theorem guarantees that:

$$\lim_{n\to\infty}\frac{(-1)^n}{n} = 0$$