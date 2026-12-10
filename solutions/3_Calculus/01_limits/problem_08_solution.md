### Exercise 8. A Square Root in a Function Limit

#### Exercise Reminder

Compute

$$
\lim_{x \to 4} \frac{\sqrt{x} - 2}{x - 4}
$$

by rationalizing the numerator. Compare the idea with Exercise 3 involving a sequence.

---

#### Solution

> [!TIP]
> **Result.**
> - **Limit value:** $\color{#4ade80}{\lim_{x \to 4} \frac{\sqrt{x} - 2}{x - 4} = \frac{1}{4}}$.
> - **Comparison with Exercise 3:** Both problems use the exact same conjugate identity $\color{#38bdf8}{(a - b)(a + b) = a^2 - b^2}$ to clear a square-root difference—in Exercise 3 to resolve an $\color{#fbbf24}{\infty - \infty}$ subtraction at infinity, and here to expose and cancel the hidden zero factor $\color{#fbbf24}{(x - 4)}$ in a $\color{#fbbf24}{\frac{0}{0}}$ indeterminate form at a finite point.

<br>

**Main steps.**

1. **Identify the indeterminate form at $x = 4$:**
   - Substituting $x = 4$ directly yields $\frac{\sqrt{4} - 2}{4 - 4} = \frac{2 - 2}{0} = \frac{0}{0}$, an $\color{#fbbf24}{\frac{0}{0}}$ indeterminate form because both $\sqrt{x} - 2$ and $x - 4$ vanish at $x = 4$.

2. **Rationalize the numerator by multiplying top and bottom by the conjugate $\sqrt{x} + 2$:**
   - For $x \ge 0$ and $x \neq 4$, the conjugate $\sqrt{x} + 2 \ge 2 > 0$ is strictly positive, so multiplying numerator and denominator by $\sqrt{x} + 2$ preserves equality and removes the radical from the numerator:

$$
\frac{\sqrt{x} - 2}{x - 4} = \frac{\left(\sqrt{x} - 2\right)\left(\sqrt{x} + 2\right)}{(x - 4)\left(\sqrt{x} + 2\right)} = \frac{(\sqrt{x})^2 - 2^2}{(x - 4)\left(\sqrt{x} + 2\right)} = \color{#38bdf8}{\frac{x - 4}{(x - 4)\left(\sqrt{x} + 2\right)}.}
$$

3. **Cancel the common factor $(x - 4)$ for $x \neq 4$ and evaluate the limit:**
   - Since $x \to 4$ considers only $x \neq 4$, we can cancel $(x - 4) \neq 0$:

$$
\frac{x - 4}{(x - 4)\left(\sqrt{x} + 2\right)} = \color{#38bdf8}{\frac{1}{\sqrt{x} + 2} \qquad (x \ge 0, \; x \neq 4).}
$$

   - Now the denominator is continuous and non-zero at $x = 4$, so direct substitution gives

$$
\color{#4ade80}{\lim_{x \to 4} \frac{\sqrt{x} - 2}{x - 4} = \lim_{x \to 4} \frac{1}{\sqrt{x} + 2} = \frac{1}{\sqrt{4} + 2} = \frac{1}{2 + 2} = \frac{1}{4}.}
$$

4. **Compare the algebraic idea with Exercise 3:**
   - **Shared algebraic mechanism:** Both exercises use $(a - b)(a + b) = a^2 - b^2$ to eliminate a difference involving a square root ($\sqrt{n^2 + 5n} - n$ in Exercise 3; $\sqrt{x} - 2$ here) and replace the minus sign with a harmless sum of positive terms ($\sqrt{n^2 + 5n} + n$ vs. $\sqrt{x} + 2$) in the denominator.
   - **Difference in indeterminate type and follow-up step:**
     - In **Exercise 3**, the limit is at $n \to \infty$ with type $\color{#fbbf24}{\infty - \infty}$; conjugation cancels the leading $n^2$ terms to produce $\frac{5n}{\sqrt{n^2 + 5n} + n}$ ($\frac{\infty}{\infty}$), which is then resolved by **dividing by $n$**.
     - In **Exercise 8**, the limit is at a finite point $x \to 4$ with type $\color{#fbbf24}{\frac{0}{0}}$; conjugation turns $\sqrt{x} - 2$ into $x - 4$, which is then resolved by **canceling the common factor $(x - 4)$** (equivalently viewing $x - 4 = (\sqrt{x} - 2)(\sqrt{x} + 2)$).

<br>

> [!IMPORTANT]
> **Property / method used.** **Conjugate rationalization of a radical numerator and punctured-neighborhood cancellation:** multiplying $\frac{\sqrt{x} - \sqrt{a}}{x - a}$ by $\frac{\sqrt{x} + \sqrt{a}}{\sqrt{x} + \sqrt{a}}$ removes the $\frac{0}{0}$ degeneracy and yields $\frac{1}{\sqrt{x} + \sqrt{a}}$ for $x \neq a$ (also recognizing the derivative $(\sqrt{x})'\big|_{x=4} = \frac{1}{2\sqrt{4}} = \frac{1}{4}$).

<br>

> [!NOTE]
> **Mathematical verification.** Evaluating $\frac{\sqrt{x} - 2}{x - 4}$ at points close to $4$ confirms convergence to $\frac{1}{4} = 0.25$:
> - For $x = 3.96$: $\frac{\sqrt{3.96} - 2}{3.96 - 4} \approx \frac{1.989975 - 2}{-0.04} = \frac{-0.010025}{-0.04} \approx 0.2506$.
> - For $x = 4.04$: $\frac{\sqrt{4.04} - 2}{4.04 - 4} \approx \frac{2.009975 - 2}{0.04} = \frac{0.009975}{0.04} \approx 0.2494$.
