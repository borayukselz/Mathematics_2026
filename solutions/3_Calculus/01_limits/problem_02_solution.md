### Exercise 2. Different Growth Rates

#### Exercise Reminder

Compute

$$
\lim_{n \to \infty} \frac{3n + 1}{n^2 + 4}, \qquad \lim_{n \to \infty} \frac{2n^3 - n}{5n^2 + 1}.
$$

Compare the two cases and formulate a general observation about the degrees of the polynomials in the numerator and denominator.

---

#### Solution

> [!TIP]
> **Result.**
> - **First limit (denominator grows faster):** $\color{#4ade80}{\lim_{n \to \infty} \frac{3n + 1}{n^2 + 4} = 0}$.
> - **Second limit (numerator grows faster):** $\color{#4ade80}{\lim_{n \to \infty} \frac{2n^3 - n}{5n^2 + 1} = +\infty}$ (the sequence diverges to positive infinity).
> - **General degree rule for rational sequences $\frac{P(n)}{Q(n)}$ with $\deg P = p$ and $\deg Q = q$:**
>   - If $\color{#38bdf8}{p < q}$: $\color{#4ade80}{\lim_{n \to \infty} \frac{P(n)}{Q(n)} = 0}$.
>   - If $\color{#38bdf8}{p = q}$: $\color{#4ade80}{\lim_{n \to \infty} \frac{P(n)}{Q(n)} = \frac{a_p}{b_q}}$ (ratio of leading coefficients).
>   - If $\color{#38bdf8}{p > q}$: $\color{#4ade80}{\lim_{n \to \infty} \frac{P(n)}{Q(n)} = \pm\infty}$ (sign given by $\operatorname{sgn}(a_p / b_q)$).

<br>

**Main steps.**

1. **Compute the first limit $\lim_{n \to \infty} \frac{3n + 1}{n^2 + 4}$:**
   - The numerator has degree $p = 1$ and the denominator has degree $q = 2$, so the highest power overall is $\color{#38bdf8}{n^2}$.
   - Divide both the numerator and denominator by $n^2$ (for $n \ge 1$):

$$
\frac{3n + 1}{n^2 + 4} = \frac{\frac{3}{n} + \frac{1}{n^2}}{1 + \frac{4}{n^2}}.
$$

   - Taking the limit as $n \to \infty$ (using $\lim_{n \to \infty} \frac{1}{n} = 0$ and $\lim_{n \to \infty} \frac{1}{n^2} = 0$) gives

$$
\color{#4ade80}{\lim_{n \to \infty} \frac{3n + 1}{n^2 + 4} = \frac{0 + 0}{1 + 0} = 0.}
$$

2. **Compute the second limit $\lim_{n \to \infty} \frac{2n^3 - n}{5n^2 + 1}$:**
   - The numerator has degree $p = 3$ and the denominator has degree $q = 2$, so the highest power in the denominator is $\color{#38bdf8}{n^2}$ (while the numerator has $\color{#fbbf24}{n^3}$).
   - Factor out $n^2$ from both the numerator and denominator:

$$
\frac{2n^3 - n}{5n^2 + 1} = \frac{n^2 \left(2n - \frac{1}{n}\right)}{n^2 \left(5 + \frac{1}{n^2}\right)} = \frac{2n - \frac{1}{n}}{5 + \frac{1}{n^2}}.
$$

   - As $n \to \infty$, the numerator $2n - \frac{1}{n} \to +\infty$ while the denominator $5 + \frac{1}{n^2} \to 5 > 0$, so the ratio grows without bound:

$$
\color{#4ade80}{\lim_{n \to \infty} \frac{2n^3 - n}{5n^2 + 1} = +\infty.}
$$

3. **Compare the two cases and state the general polynomial-degree rule:**
   - **Comparison:** In the first sequence, the quadratic denominator $n^2 + 4$ grows faster than the linear numerator $3n + 1$ (asymptotically $\frac{3n}{n^2} = \frac{3}{n} \to 0$), pulling the fraction down to $0$. In the second sequence, the cubic numerator $2n^3 - n$ outpaces the quadratic denominator $5n^2 + 1$ (asymptotically $\frac{2n^3}{5n^2} = \frac{2}{5}n \to +\infty$), driving the fraction to $+\infty$.
   - **General observation:** For any rational sequence $\frac{P(n)}{Q(n)} = \frac{a_p n^p + \dots + a_0}{b_q n^q + \dots + b_0}$ ($a_p, b_q \neq 0$), the asymptotic behavior is governed solely by $\frac{a_p}{b_q} n^{p - q}$:
     - When $\color{#38bdf8}{p < q}$, the exponent $p - q < 0$ makes $n^{p - q} \to 0$, so the limit is $\color{#4ade80}{0}$.
     - When $\color{#38bdf8}{p = q}$, the powers cancel ($n^0 = 1$), so the limit is the finite constant $\color{#4ade80}{\frac{a_p}{b_q}}$.
     - When $\color{#38bdf8}{p > q}$, the exponent $p - q > 0$ makes $|n^{p - q}| \to \infty$, so the sequence diverges to $\color{#4ade80}{+\infty}$ (if $a_p / b_q > 0$) or $\color{#4ade80}{-\infty}$ (if $a_p / b_q < 0$).

<br>

> [!IMPORTANT]
> **Property / method used.** **Asymptotic degree comparison for rational sequences:** dividing by the highest power of $n$ in the denominator isolates the net growth power $n^{p - q}$ and resolves $\frac{\infty}{\infty}$ forms cleanly.

<br>

> [!NOTE]
> **Mathematical verification.** Evaluating both sequences at $n = 100$ confirms the opposite asymptotic trends:
> - First sequence at $n = 100$: $\frac{3(100) + 1}{100^2 + 4} = \frac{301}{10\,004} \approx 0.0301$ (approaching $0$).
> - Second sequence at $n = 100$: $\frac{2(100^3) - 100}{5(100^2) + 1} = \frac{1\,999\,900}{50\,001} \approx 39.997 \approx \frac{2}{5}(100)$ (growing linearly toward $+\infty$).
