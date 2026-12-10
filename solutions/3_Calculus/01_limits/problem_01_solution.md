### Exercise 1. Dominant Terms in a Sequence

#### Exercise Reminder

Compute

$$
\lim_{n \to \infty} \frac{4n^2 - 3n + 1}{2n^2 + 5n - 7}.
$$

Explain why the highest-degree terms determine the result.

---

#### Solution

> [!TIP]
> **Result.**
> - **Limit value:** $\color{#4ade80}{\lim_{n \to \infty} \frac{4n^2 - 3n + 1}{2n^2 + 5n - 7} = 2}$.
> - **Why the highest-degree terms determine the result:** Dividing both the numerator and denominator by the highest power $\color{#38bdf8}{n^2}$ turns every lower-degree term into a multiple of $\color{#fbbf24}{\frac{1}{n}}$ or $\color{#fbbf24}{\frac{1}{n^2}}$, which vanishes as $n \to \infty$, leaving only the ratio of the leading coefficients $\color{#4ade80}{\frac{4}{2} = 2}$.

<br>

**Main steps.**

1. **Identify the highest-degree (dominant) terms in the numerator and denominator:**
   - In the numerator $4n^2 - 3n + 1$, the highest power of $n$ is $\color{#38bdf8}{4n^2}$ (degree $2$).
   - In the denominator $2n^2 + 5n - 7$, the highest power of $n$ is $\color{#38bdf8}{2n^2}$ (degree $2$).

2. **Factor out $n^2$ from both the numerator and the denominator (for $n \ge 1$):**

$$
\frac{4n^2 - 3n + 1}{2n^2 + 5n - 7} = \frac{n^2 \left(4 - \frac{3}{n} + \frac{1}{n^2}\right)}{n^2 \left(2 + \frac{5}{n} - \frac{7}{n^2}\right)} = \frac{4 - \frac{3}{n} + \frac{1}{n^2}}{2 + \frac{5}{n} - \frac{7}{n^2}}.
$$

3. **Apply the limit laws as $n \to \infty$:**
   - Since $\lim_{n \to \infty} \frac{1}{n} = 0$ and $\lim_{n \to \infty} \frac{1}{n^2} = 0$, all lower-order terms vanish:

$$
\lim_{n \to \infty} \left(4 - \frac{3}{n} + \frac{1}{n^2}\right) = 4 - 0 + 0 = 4, \qquad \lim_{n \to \infty} \left(2 + \frac{5}{n} - \frac{7}{n^2}\right) = 2 + 0 - 0 = 2.
$$

   - Because the denominator limit is non-zero ($2 \neq 0$), the quotient rule for limits gives

$$
\color{#4ade80}{\lim_{n \to \infty} \frac{4n^2 - 3n + 1}{2n^2 + 5n - 7} = \frac{4}{2} = 2.}
$$

4. **Explain conceptually why the highest-degree terms govern the limit:**
   - As $n$ becomes very large, $n^2$ grows much faster than $n$ and constants ($1$).
   - Specifically, the relative error between the full polynomial and its leading term shrinks to zero: $\frac{4n^2 - 3n + 1}{4n^2} = 1 - \frac{3}{4n} + \frac{1}{4n^2} \to 1$ and $\frac{2n^2 + 5n - 7}{2n^2} = 1 + \frac{5}{2n} - \frac{7}{2n^2} \to 1$.
   - Hence, for large $n$, the fraction behaves asymptotically like $\frac{4n^2}{2n^2} = 2$, so only the leading terms survive in the limit.

<br>

> [!IMPORTANT]
> **Property / method used.** **Dominant-term factoring and algebraic limit laws for sequences:** dividing numerator and denominator by the highest power $n^k$ resolves the $\frac{\infty}{\infty}$ indeterminate form into a quotient of convergent sequences with non-zero denominator limit.

<br>

> [!NOTE]
> **Mathematical verification.** Evaluating the sequence at $n = 100$ and $n = 1000$ confirms rapid convergence toward $2$:
> - For $n = 100$: $\frac{4(10\,000) - 300 + 1}{2(10\,000) + 500 - 7} = \frac{39\,701}{20\,493} \approx 1.9373$.
> - For $n = 1000$: $\frac{4\,000\,000 - 3000 + 1}{2\,000\,000 + 5000 - 7} = \frac{3\,997\,001}{2\,004\,993} \approx 1.9935$, approaching $2$ from below.
