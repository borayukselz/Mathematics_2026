### Exercise 6. From a Sequence to a Function — Limit at Infinity

#### Exercise Reminder

Compute

$$
\lim_{x \to \infty} \frac{3x^2 - x + 1}{5x^2 + 4x - 2}.
$$

Compare the method with Exercise 1. Explain what changes when moving from $n$ to a real variable $x$, and what stays the same.

---

#### Solution

> [!TIP]
> **Result.**
> - **Limit value:** $\color{#4ade80}{\lim_{x \to \infty} \frac{3x^2 - x + 1}{5x^2 + 4x - 2} = \frac{3}{5}}$.
> - **What stays the same vs. what changes:** The algebraic technique—dividing top and bottom by the dominant power $\color{#38bdf8}{x^2}$ so that lower-order terms vanish—is **identical** to Exercise 1; what changes is the **domain** (continuous real variable $x \in \mathbb{R}$ approaching $+\infty$ instead of discrete natural indices $n \in \mathbb{N}$).

<br>

**Main steps.**

1. **Identify the dominant (highest-degree) terms in the numerator and denominator:**
   - The numerator $3x^2 - x + 1$ has leading term $\color{#38bdf8}{3x^2}$ (degree $2$).
   - The denominator $5x^2 + 4x - 2$ has leading term $\color{#38bdf8}{5x^2}$ (degree $2$).

2. **Factor out $x^2$ from both the numerator and the denominator (for $x > 0$):**

$$
\frac{3x^2 - x + 1}{5x^2 + 4x - 2} = \frac{x^2\left(3 - \frac{1}{x} + \frac{1}{x^2}\right)}{x^2\left(5 + \frac{4}{x} - \frac{2}{x^2}\right)} = \frac{3 - \frac{1}{x} + \frac{1}{x^2}}{5 + \frac{4}{x} - \frac{2}{x^2}}.
$$

3. **Apply the limit laws as $x \to \infty$:**
   - Because $\lim_{x \to \infty} \frac{1}{x} = 0$ and $\lim_{x \to \infty} \frac{1}{x^2} = 0$, the numerator approaches $3 - 0 + 0 = 3$ and the denominator approaches $5 + 0 - 0 = 5 \neq 0$:

$$
\color{#4ade80}{\lim_{x \to \infty} \frac{3x^2 - x + 1}{5x^2 + 4x - 2} = \frac{3}{5}.}
$$

4. **Compare the method with Exercise 1 (discrete $n$ vs. continuous $x$):**
   - **What stays the same:**
     - Both limits present an $\color{#fbbf24}{\frac{\infty}{\infty}}$ indeterminate form of equal-degree quadratics.
     - Both rely on factoring out the highest power ($n^2$ in Exercise 1, $x^2$ here) and using $\frac{1}{n^k} \to 0$ / $\frac{1}{x^k} \to 0$ so only the ratio of leading coefficients survives.
   - **What changes:**
     - **Domain type:** In Exercise 1, $n$ takes only discrete positive integer values $n = 1, 2, 3, \dots$ (a sequence); here, $x$ varies continuously over all sufficiently large real numbers $x \in \mathbb{R}$.
     - **Definition & direction of infinity:** In sequence notation, $n \to \infty$ automatically means $n \to +\infty$ through integers. For real functions, $x \to \infty$ (meaning $x \to +\infty$) requires $x > M$ for all real $x$ beyond a threshold $M$—including all non-integer values—and in general for functions one must also distinguish $x \to +\infty$ from $x \to -\infty$ (though for even powers $x^2$, both directions yield $\frac{3}{5}$).

<br>

> [!IMPORTANT]
> **Property / method used.** **Dominant-term factoring for functions at infinity and the Bridge (Heine) Principle:** dividing by $x^2$ reduces the rational function limit to basic limits $\lim_{x \to \infty} x^{-k} = 0$, matching the sequence method across every sequence $x_n \to +\infty$.

<br>

> [!NOTE]
> **Mathematical verification.** Evaluating the function at a non-integer large input such as $x = 100.5$ confirms the continuous approach toward $\frac{3}{5} = 0.6$:
> - $3(100.5)^2 - 100.5 + 1 = 30\,300.75 - 99.5 = 30\,201.25$.
> - $5(100.5)^2 + 4(100.5) - 2 = 50\,501.25 + 400 = 50\,901.25$.
> - Ratio: $\frac{30\,201.25}{50\,901.25} \approx 0.59333 \approx 0.6$.
