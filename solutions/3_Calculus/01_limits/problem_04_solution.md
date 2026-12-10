### Exercise 4. Powers and Oscillation

#### Exercise Reminder

Analyze

$$
\left(\frac{2}{3}\right)^n, \qquad \left(\frac{3}{2}\right)^n, \qquad (-1)^n, \qquad \frac{(-1)^n}{n}.
$$

For each sequence, describe the type of behavior and justify your answer.

---

#### Solution

> [!TIP]
> **Result.**
> - **$\left(\frac{2}{3}\right)^n$:** $\color{#4ade80}{\text{Convergent to } 0}$ (strictly decreasing positive geometric sequence with $|r| = \frac{2}{3} < 1$).
> - **$\left(\frac{3}{2}\right)^n$:** $\color{#fbbf24}{\text{Divergent to } +\infty}$ (strictly increasing unbounded geometric sequence with $r = \frac{3}{2} > 1$).
> - **$(-1)^n$:** $\color{#fbbf24}{\text{Divergent by bounded oscillation}}$ (alternates indefinitely between $-1$ and $1$, having two distinct subsequential limits).
> - **$\frac{(-1)^n}{n}$:** $\color{#4ade80}{\text{Convergent to } 0}$ (oscillates in sign around $0$, but its amplitude $\frac{1}{n} \to 0$ squeezes the sequence to $0$).

<br>

**Main steps.**

1. **Analyze the four sequences side by side:**

| Sequence $a_n$ | First Four Terms ($n = 1, 2, 3, 4$) | Monotonicity / Sign Pattern | Behavior & Limit |
| :--- | :--- | :--- | :--- |
| **$\left(\frac{2}{3}\right)^n$** | $\frac{2}{3}, \, \frac{4}{9}, \, \frac{8}{27}, \, \frac{16}{81}$ | Strictly decreasing, positive ($a_n > 0$) | **Convergent:** $\lim_{n \to \infty} \left(\frac{2}{3}\right)^n = 0$ |
| **$\left(\frac{3}{2}\right)^n$** | $\frac{3}{2}, \, \frac{9}{4}, \, \frac{27}{8}, \, \frac{81}{16}$ | Strictly increasing, positive ($a_n > 0$) | **Divergent:** $\lim_{n \to \infty} \left(\frac{3}{2}\right)^n = +\infty$ |
| **$(-1)^n$** | $-1, \, 1, \, -1, \, 1$ | Non-monotonic, bounded ($-1 \le a_n \le 1$) | **Divergent (oscillating):** no limit |
| **$\frac{(-1)^n}{n}$** | $-1, \, \frac{1}{2}, \, -\frac{1}{3}, \, \frac{1}{4}$ | Non-monotonic, alternating sign | **Convergent:** $\lim_{n \to \infty} \frac{(-1)^n}{n} = 0$ |

2. **Justify each behavior rigorously:**
   - **Sequence 1: $a_n = \left(\frac{2}{3}\right)^n$.**
     - Since the common ratio satisfies $0 < r = \frac{2}{3} < 1$, multiplying by $\frac{2}{3}$ shrinks each term by one-third ($a_{n+1} = \frac{2}{3}a_n < a_n$).
     - Writing $\frac{3}{2} = 1 + \frac{1}{2}$ and applying Bernoulli's inequality $(1 + h)^n \ge 1 + nh$ with $h = \frac{1}{2} > 0$ gives

$$
0 < \left(\frac{2}{3}\right)^n = \frac{1}{(1 + \frac{1}{2})^n} \le \frac{1}{1 + \frac{n}{2}}.
$$

   - Since $\lim_{n \to \infty} \frac{1}{1 + n/2} = 0$, the Squeeze Theorem proves $\color{#4ade80}{\lim_{n \to \infty} \left(\frac{2}{3}\right)^n = 0}$.
   - **Sequence 2: $b_n = \left(\frac{3}{2}\right)^n$.**
     - Since the base satisfies $r = \frac{3}{2} = 1 + \frac{1}{2} > 1$, Bernoulli's inequality yields

$$
\left(\frac{3}{2}\right)^n = \left(1 + \frac{1}{2}\right)^n \ge 1 + \frac{n}{2}.
$$

   - Because $1 + \frac{n}{2} \to +\infty$ as $n \to \infty$, $b_n$ grows without upper bound, so $\color{#fbbf24}{\lim_{n \to \infty} \left(\frac{3}{2}\right)^n = +\infty}$.
   - **Sequence 3: $c_n = (-1)^n$.**
     - Evaluating along even and odd indices extracts two constant subsequences with different limits:

$$
c_{2k} = (-1)^{2k} = 1 \to 1, \qquad c_{2k+1} = (-1)^{2k+1} = -1 \to -1.
$$

   - Because every subsequence of a convergent sequence must converge to the same limit, $(-1)^n$ has **no limit**; it remains bounded in $[-1, 1]$ while $\color{#fbbf24}{\text{oscillating indefinitely}}$ between $-1$ and $1$.
   - **Sequence 4: $d_n = \frac{(-1)^n}{n}$.**
     - Although the sign alternates between positive (even $n$) and negative (odd $n$), the magnitude $|d_n| = \frac{1}{n}$ decays to $0$:

$$
-\frac{1}{n} \le \frac{(-1)^n}{n} \le \frac{1}{n} \qquad \text{for all } n \ge 1.
$$

   - Since $\lim_{n \to \infty} \left(-\frac{1}{n}\right) = 0$ and $\lim_{n \to \infty} \frac{1}{n} = 0$, the Squeeze Theorem guarantees $\color{#4ade80}{\lim_{n \to \infty} \frac{(-1)^n}{n} = 0}$. Oscillation alone does not prevent convergence as long as the oscillation amplitude shrinks to zero.

<br>

> [!IMPORTANT]
> **Property / method used.** **Geometric-sequence convergence criterion ($|r| < 1$ vs. $r > 1$), Subsequence Divergence Test, and the Squeeze Theorem:** comparing $-|a_n| \le a_n \le |a_n|$ shows that an oscillating sequence converges to $0$ if and only if $|a_n| \to 0$.

<br>

> [!NOTE]
> **Mathematical verification.** Checking $n = 100$ and $n = 101$ confirms all four behaviors:
> - $(2/3)^{100} \approx 2.46 \times 10^{-18} \approx 0$, whereas $(3/2)^{100} \approx 4.07 \times 10^{17}$ (huge and growing).
> - $(-1)^{100} = 1$ vs. $(-1)^{101} = -1$ (constant jump of $2$), whereas $\frac{(-1)^{100}}{100} = 0.01$ and $\frac{(-1)^{101}}{101} \approx -0.0099$ (both within $0.01$ of $0$).
