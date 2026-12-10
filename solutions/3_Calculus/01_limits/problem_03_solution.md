### Exercise 3. A Square Root and Removing an Indeterminate Form

#### Exercise Reminder

Compute

$$
\lim_{n \to \infty} \left(\sqrt{n^2 + 5n} - n\right).
$$

Use the conjugate expression and explain why this transformation removes the difficulty.

---

#### Solution

> [!TIP]
> **Result.**
> - **Limit value:** $\color{#4ade80}{\lim_{n \to \infty} \left(\sqrt{n^2 + 5n} - n\right) = \frac{5}{2}}$.
> - **Why conjugation removes the difficulty:** Multiplying and dividing by the conjugate $\color{#38bdf8}{\sqrt{n^2 + 5n} + n}$ cancels the leading $n^2$ terms in the numerator via $(a - b)(a + b) = a^2 - b^2$, converting the unstable $\color{#fbbf24}{\infty - \infty}$ subtraction into a stable $\color{#4ade80}{\frac{\infty}{\infty}}$ fraction of positive terms.

<br>

**Main steps.**

1. **Identify the indeterminate form:**
   - As $n \to \infty$, both $\sqrt{n^2 + 5n} \to +\infty$ and $n \to +\infty$, yielding an $\color{#fbbf24}{\infty - \infty}$ indeterminate form whose limit cannot be read off directly.

2. **Multiply and divide by the conjugate expression $\sqrt{n^2 + 5n} + n$:**
   - Since $\sqrt{n^2 + 5n} + n > 0$ for all $n \ge 1$, multiplying numerator and denominator by the conjugate preserves equality and eliminates the square-root subtraction:

$$
\sqrt{n^2 + 5n} - n = \frac{\left(\sqrt{n^2 + 5n} - n\right)\left(\sqrt{n^2 + 5n} + n\right)}{\sqrt{n^2 + 5n} + n} = \frac{(n^2 + 5n) - n^2}{\sqrt{n^2 + 5n} + n} = \color{#38bdf8}{\frac{5n}{\sqrt{n^2 + 5n} + n}.}
$$

3. **Factor out the dominant term $n$ from the numerator and denominator (for $n \ge 1$):**
   - Inside the square root, factor out $n^2$ using $\sqrt{n^2} = n$ (since $n > 0$):

$$
\frac{5n}{\sqrt{n^2\left(1 + \frac{5}{n}\right)} + n} = \frac{5n}{n\sqrt{1 + \frac{5}{n}} + n} = \frac{5n}{n\left(\sqrt{1 + \frac{5}{n}} + 1\right)} = \color{#38bdf8}{\frac{5}{\sqrt{1 + \frac{5}{n}} + 1}.}
$$

4. **Evaluate the limit as $n \to \infty$ and explain why the difficulty vanished:**
   - Using $\lim_{n \to \infty} \frac{5}{n} = 0$ and continuity of the square root gives

$$
\color{#4ade80}{\lim_{n \to \infty} \left(\sqrt{n^2 + 5n} - n\right) = \frac{5}{\sqrt{1 + 0} + 1} = \frac{5}{1 + 1} = \frac{5}{2}.}
$$

   - **Why conjugation works:** Before conjugation, two growing quantities of nearly equal magnitude ($\sqrt{n^2 + 5n} \approx n + \frac{5}{2}$) were subtracted, hiding the secondary $\frac{5}{2}$ term inside cancelling leading terms. Conjugation algebraically removes the cancelling $n^2$ terms in the numerator while changing the minus sign to a plus sign in the denominator ($\sqrt{n^2 + 5n} + n \approx 2n$), where positive terms reinforce rather than cancel.

<br>

> [!IMPORTANT]
> **Property / method used.** **Conjugate rationalization and dominant-term factoring:** multiplying $\sqrt{A} - B$ by $\frac{\sqrt{A} + B}{\sqrt{A} + B}$ converts an $\infty - \infty$ difference into an $\frac{\infty}{\infty}$ quotient resolvable by dividing by $n$.

<br>

> [!NOTE]
> **Mathematical verification.** Evaluating $\sqrt{n^2 + 5n} - n$ for large $n$ confirms convergence to $\frac{5}{2} = 2.5$:
> - For $n = 100$: $\sqrt{10\,500} - 100 \approx 102.4695 - 100 = 2.4695$.
> - For $n = 10\,000$: $\sqrt{100\,050\,000} - 10\,000 \approx 10\,002.4997 - 10\,000 = 2.4997$, approaching $2.5$ from below.
