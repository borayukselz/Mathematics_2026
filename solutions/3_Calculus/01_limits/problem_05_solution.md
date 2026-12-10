### Exercise 5. The Classical Limit Leading to the Number $e$

#### Exercise Reminder

Compute

$$
\lim_{n \to \infty} \left(1 + \frac{1}{n}\right)^n.
$$

Calculate several values for increasing $n$ and compare the observed behavior with the value of the limit. Explain why a few values do not constitute a proof.

---

#### Solution

> [!TIP]
> **Result.**
> - **Limit value:** $\color{#4ade80}{\lim_{n \to \infty} \left(1 + \frac{1}{n}\right)^n = e \approx 2.718281828\ldots}$ (Euler's number).
> - **Observed numerical behavior:** The sequence $a_n = \left(1 + \frac{1}{n}\right)^n$ increases monotonically from $a_1 = 2$ toward $e \approx 2.71828$, approaching $e$ from below at a slow rate proportional to $\frac{e}{2n}$.
> - **Why finite samples are not a proof:** A limit describes asymptotic behavior for **all** arbitrarily large $n \to \infty$; finitely many terms cannot rule out later divergence, slower drift to a different number, or eventual oscillation beyond the tested range.

<br>

**Main steps.**

1. **Identify the indeterminate structure and the classical limit:**
   - As $n \to \infty$, the base $1 + \frac{1}{n} \to 1$ while the exponent $n \to +\infty$, creating a $\color{#fbbf24}{1^\infty}$ indeterminate form (the shrinking base pulls the value toward $1$, while the growing exponent pushes it upward).
   - By definition of Euler's number $e$ (proved rigorously via the Monotone Convergence Theorem by showing $a_n$ is strictly increasing and bounded above by $3$), the two competing effects balance at

$$
\color{#4ade80}{\lim_{n \to \infty} \left(1 + \frac{1}{n}\right)^n = e \approx 2.718281828459\ldots}
$$

2. **Compute several values of $a_n = \left(1 + \frac{1}{n}\right)^n$ for increasing $n$ and compare with $e$:**

| $n$ | Exact Expression $\left(1 + \frac{1}{n}\right)^n$ | Decimal Approximation | Difference from $e \approx 2.718282$ ($e - a_n$) |
| :--- | :--- | :--- | :--- |
| **$1$** | $(1 + 1)^1 = 2$ | $2.000000$ | $0.718282$ |
| **$2$** | $\left(\frac{3}{2}\right)^2 = \frac{9}{4}$ | $2.250000$ | $0.468282$ |
| **$5$** | $\left(\frac{6}{5}\right)^5 = \frac{7776}{3125}$ | $2.488320$ | $0.229962$ |
| **$10$** | $\left(\frac{11}{10}\right)^{10}$ | $2.593742$ | $0.124539$ |
| **$100$** | $\left(1.01\right)^{100}$ | $2.704814$ | $0.013468$ |
| **$1000$** | $\left(1.001\right)^{1000}$ | $2.716924$ | $0.001358$ |
| **$10\,000$** | $\left(1.0001\right)^{10\,000}$ | $2.718146$ | $0.000136$ |

   - **Comparison with $e$:** Every computed value satisfies $2 \le a_n < e$, and each tenfold increase in $n$ reduces the error $e - a_n$ by roughly a factor of $10$ (matching the asymptotic expansion $a_n = e - \frac{e}{2n} + O(n^{-2})$). Even at $n = 10\,000$, $a_n$ agrees with $e$ only to three decimal places ($2.7181\ldots$ vs. $2.71828\ldots$).

3. **Explain why computing a few values does not constitute a mathematical proof:**
   - **Infinitely many terms remain untested:** The formal definition $\lim_{n \to \infty} a_n = L$ requires that for **every** $\varepsilon > 0$ there exists $N \in \mathbb{N}$ such that $|a_n - L| < \varepsilon$ for **all** $n > N$. Checking $n = 1, 2, \dots, 10\,000$ verifies only a finite initial segment and says nothing with certainty about $n > 10\,000$.
   - **Misleading finite patterns (counterexamples):** Many sequences appear to stabilize over thousands of terms before changing behavior—for example, $x_n = \left(1 + \frac{1}{n}\right)^n + \frac{n}{10^{20}}$ looks identical to $\left(1 + \frac{1}{n}\right)^n$ for all $n \le 10^{12}$, yet $x_n \to +\infty$ as $n \to \infty$. Similarly, rounding errors in floating-point arithmetic eventually cause $\left(1 + \frac{1}{n}\right)^n$ on a computer to collapse to $1$ when $1/n$ falls below machine precision.
   - **Cannot identify the exact limit:** Numerical decimals such as $2.718146$ cannot distinguish the exact transcendental number $e$ from nearby rational numbers (such as $2.71828$ or $\frac{271828}{100000}$) without an analytic proof (binomial expansion, monotonicity, and boundedness).

<br>

> [!IMPORTANT]
> **Property / method used.** **Monotone Convergence Theorem and formal $\varepsilon$-$N$ definition of a sequence limit:** proving $a_n < a_{n+1}$ and $a_n < 3$ establishes existence of the limit $e$, whereas finite numerical evaluation serves only as heuristic evidence.

<br>

> [!NOTE]
> **Mathematical verification.** Using the Binomial Theorem for $n = 3$ confirms $a_3 < 3$:
>
> $$
> \left(1 + \frac{1}{3}\right)^3 = 1 + 3\left(\frac{1}{3}\right) + 3\left(\frac{1}{3}\right)^2 + \left(\frac{1}{3}\right)^3 = 1 + 1 + \frac{1}{3} + \frac{1}{27} = \frac{64}{27} \approx 2.3704 < e.
> $$
