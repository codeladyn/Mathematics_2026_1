### Exercise 15. Observation Versus Proof

## Question

Choose one sequence and one function from this set. For the sequence, compute several values for increasingly large $n$. For the function, prepare a table of values with arguments approaching the limit point from the left and right. Sketch the behavior of both objects.

Compare the observation with the analytical result and explain why a finite number of calculations or a sketch does not constitute a proof that the limit exists.

## Solution

**1. Sequence from Exercise 1:** $a_n = \frac{4n^2-3n+1}{2n^2+5n-7}$ (analytical limit: $2$)

| $n$ | $a_n$ |
| :--- | :--- |
| $10$ | $\frac{371}{243} \approx 1.527$ |
| $100$ | $\frac{39701}{20493} \approx 1.937$ |
| $1000$ | $\frac{3997001}{2004993} \approx 1.994$ |
| $10000$ | $\frac{399970001}{200049993} \approx 1.9994$ |

**Sketch of $a_n$ approaching $2$:**

```text
  a_n
   ^
 2 + - - - - - - - - - - - - - - - - (limit = 2)
   |                 .   .   .   .
   |          .
 1 +   .
   |
   +---+------+------+-------+-----> n
      10     100   1000   10000
```

**2. Function from Exercise 7:** $f(x) = \frac{x^2-4x+3}{x-3}$ as $x \to 3$ (analytical limit: $2$; undefined at $x=3$)

| $x$ (from left) | $f(x)$ | $x$ (from right) | $f(x)$ |
| :--- | :--- | :--- | :--- |
| $2.5$ | $1.5$ | $3.5$ | $2.5$ |
| $2.9$ | $1.9$ | $3.1$ | $2.1$ |
| $2.99$ | $1.99$ | $3.01$ | $2.01$ |
| $2.999$ | $1.999$ | $3.001$ | $2.001$ |

**Sketch of $f(x)$ near $x = 3$:**

```text
   y
   ^
 3 |              /
   |             /
 2 | - - - - - -o  <- open hole at (3,2); limit = 2
   |           /|
 1 |          / |
   |         /  |
   +--------+---+----> x
            2   3
```

**Comparison and explanation:** Both numerical tables and sketches visually agree with the analytical limit of $2$. However, a finite list of calculations or a sketch can never prove that a limit exists. A table only inspects finitely many points—for a sequence, the terms could change direction or diverge beyond the largest $n$ checked; for a function, wild oscillations or a jump could happen closer to $x=3$ than the table tests. Likewise, a drawing has limited visual resolution and cannot distinguish a limit of $2$ from $2.000001$. Only an analytical argument proves what happens for all arbitrarily large $n$ or arbitrarily close $x$.