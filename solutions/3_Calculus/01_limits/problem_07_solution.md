### Exercise 7. Limit at a Point and Canceling a Factor

#### Exercise Reminder

Compute

$$
\lim_{x \to 3} \frac{x^2 - 4x + 3}{x - 3}.
$$

Explain why the value of the function at $x = 3$ is not needed to compute the limit.

---

#### Solution

> [!TIP]
> **Result.**
> - **Limit value:** $\color{#4ade80}{\lim_{x \to 3} \frac{x^2 - 4x + 3}{x - 3} = 2}$.
> - **Why $f(3)$ is not needed:** The limit $\lim_{x \to 3} f(x)$ depends strictly on values of $f(x)$ for $\color{#38bdf8}{x \neq 3}$ arbitrarily close to $3$; on any punctured neighborhood $0 < |x - 3| < \delta$, the factor $x - 3 \neq 0$ cancels cleanly to leave $x - 1$, regardless of whether $f(3)$ is undefined (as here) or assigned any arbitrary value.

<br>

**Main steps.**

1. **Check the form at $x = 3$ and factor the quadratic numerator:**
   - Substituting $x = 3$ directly gives $\frac{3^2 - 4(3) + 3}{3 - 3} = \frac{0}{0}$, an $\color{#fbbf24}{\frac{0}{0}}$ indeterminate form because $x = 3$ is a root of both numerator and denominator.
   - Factor $x^2 - 4x + 3$ into linear factors:

$$
x^2 - 4x + 3 = \color{#38bdf8}{(x - 3)(x - 1).}
$$

2. **Simplify the rational expression for $x \neq 3$:**
   - Because the limit process as $x \to 3$ considers only points with $x \neq 3$, we have $x - 3 \neq 0$ and can safely divide numerator and denominator by $(x - 3)$:

$$
\frac{x^2 - 4x + 3}{x - 3} = \frac{(x - 3)(x - 1)}{x - 3} = \color{#38bdf8}{x - 1 \qquad (x \neq 3).}
$$

3. **Compute the limit using the simplified polynomial:**
   - Since $\frac{x^2 - 4x + 3}{x - 3}$ agrees with the continuous polynomial $g(x) = x - 1$ everywhere except at $x = 3$, both functions share the exact same limit as $x \to 3$:

$$
\color{#4ade80}{\lim_{x \to 3} \frac{x^2 - 4x + 3}{x - 3} = \lim_{x \to 3} (x - 1) = 3 - 1 = 2.}
$$

4. **Explain why the value of the function at $x = 3$ is not needed:**
   - **Definition of a limit at a point:** In the formal $\varepsilon$-$\delta$ definition of $\lim_{x \to 3} f(x) = L$, the condition $0 < |x - 3| < \delta$ explicitly **excludes** $x = 3$ (the strict inequality $0 < |x - 3|$ forbids $x = 3$).
   - **Geometric interpretation (removable hole):** The graph of $f(x) = \frac{x^2 - 4x + 3}{x - 3}$ is the straight line $y = x - 1$ with a single missing point ("hole") at $(3, 2)$ because division by zero leaves $f(3)$ undefined. As $x$ approaches $3$ from either side ($x \to 3^-$ or $x \to 3^+$), the points $(x, f(x))$ on the line approach the height $y = 2$ regardless of what happens at $x = 3$ itself.

<br>

> [!IMPORTANT]
> **Property / method used.** **Polynomial factoring and the Punctured-Neighborhood Limit Theorem:** if $f(x) = g(x)$ for all $x \neq a$ in an open interval around $a$, then $\lim_{x \to a} f(x) = \lim_{x \to a} g(x)$ whenever the latter exists, independent of $f(a)$.

<br>

> [!NOTE]
> **Mathematical verification.** Evaluating $f(x) = \frac{x^2 - 4x + 3}{x - 3}$ at points just to the left and right of $3$ confirms convergence to $2$:
> - For $x = 2.99$: $\frac{(2.99)^2 - 4(2.99) + 3}{2.99 - 3} = \frac{8.9401 - 11.96 + 3}{-0.01} = \frac{-0.0199}{-0.01} = 1.99$.
> - For $x = 3.01$: $\frac{(3.01)^2 - 4(3.01) + 3}{3.01 - 3} = \frac{9.0601 - 12.04 + 3}{0.01} = \frac{0.0201}{0.01} = 2.01$.
