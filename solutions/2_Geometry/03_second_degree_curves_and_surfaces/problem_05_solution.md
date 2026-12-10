### Exercise 5. Hyperbola and Asymptotes

#### Exercise Reminder

For

$$
\frac{x^2}{16} - \frac{y^2}{9} = 1,
$$

find the intercepts with the $x$-axis, the asymptotes, and make a sketch. Explain why the asymptotes describe the behavior of the curve far from the center.

---

#### Solution

**Result.**
- **$x$-axis intercepts (vertices):** $(-4, 0)$ and $(4, 0)$ (no $y$-axis intercepts)
- **Asymptotes:** $y = \frac{3}{4}x$ and $y = -\frac{3}{4}x$ (written compactly as $y = \pm\frac{3}{4}x$)
- **Asymptotic behavior far from the center:** As $|x| \to \infty$, the constant $1$ on the right-hand side becomes negligible compared to $\frac{x^2}{16}$, so $\frac{x^2}{16} - \frac{y^2}{9} \approx 0$ and the hyperbola approaches the pair of lines $y = \pm\frac{3}{4}x$.

<br>

**Main steps.**

1. **Identify the canonical parameters $a$ and $b$ from $\frac{x^2}{a^2} - \frac{y^2}{b^2} = 1$:**
   - Comparing $\frac{x^2}{16} - \frac{y^2}{9} = 1$ with $\frac{x^2}{a^2} - \frac{y^2}{b^2} = 1$ gives $a^2 = 16 \implies a = 4$ and $b^2 = 9 \implies b = 3$.

2. **Find the intercepts with the $x$-axis (and note the absence of $y$-intercepts):**
   - Set $y = 0$ in the equation:

$$
\frac{x^2}{16} - \frac{0^2}{9} = 1 \implies \frac{x^2}{16} = 1 \implies x^2 = 16 \implies x = \pm 4.
$$

   - Thus, the $x$-axis intercepts (the vertices of the hyperbola) are $(-4, 0)$ and $(4, 0)$.
   - (Setting $x = 0$ gives $-\frac{y^2}{9} = 1 \implies y^2 = -9$, which has no real solutions, confirming the curve never crosses the $y$-axis.)

3. **Find the equations of the asymptotes:**
   - Replacing $1$ by $0$ in the canonical equation $\frac{x^2}{16} - \frac{y^2}{9} = 0$ factors into two lines through the center $(0, 0)$:

$$
\left(\frac{x}{4} - \frac{y}{3}\right)\left(\frac{x}{4} + \frac{y}{3}\right) = 0 \implies y = \pm\frac{3}{4}x.
$$

4. **Sketch description of the hyperbola:**
   - Draw the central rectangle bounded by $x = \pm 4$ and $y = \pm 3$, and extend its two diagonals to obtain the dashed asymptotes $y = \frac{3}{4}x$ and $y = -\frac{3}{4}x$.
   - Plot the vertices $(-4, 0)$ and $(4, 0)$, then draw two smooth symmetric branches opening to the left ($x \le -4$) and right ($x \ge 4$), each tangent to the vertical sides of the rectangle at $(\pm 4, 0)$ and approaching the asymptotes $y = \pm\frac{3}{4}x$ without ever crossing them.

5. **Explain why the asymptotes describe the curve far from the center:**
   - Solving $\frac{x^2}{16} - \frac{y^2}{9} = 1$ explicitly for $y$ in terms of $x$ (for $|x| \ge 4$) gives:

$$
\frac{y^2}{9} = \frac{x^2}{16} - 1 = \frac{x^2}{16}\left(1 - \frac{16}{x^2}\right) \implies y = \pm\frac{3}{4}|x|\sqrt{1 - \frac{16}{x^2}}.
$$

   - Far from the center $(0, 0)$, $|x|$ is very large, so $\frac{16}{x^2} \to 0$ and $\sqrt{1 - \frac{16}{x^2}} \to 1$. More precisely, the vertical gap between the upper-right branch and the line $y = \frac{3}{4}x$ shrinks to zero as $x \to +\infty$:

$$
\frac{3}{4}x - \frac{3}{4}\sqrt{x^2 - 16} = \frac{3}{4} \cdot \frac{x^2 - (x^2 - 16)}{x + \sqrt{x^2 - 16}} = \frac{12}{x + \sqrt{x^2 - 16}} \xrightarrow{x \to +\infty} 0.
$$

   - Because the hyperbola stays strictly inside the wedge $|y| < \frac{3}{4}|x|$ while the distance to the lines $y = \pm\frac{3}{4}x$ vanishes as $|x| \to \infty$, the asymptotes govern the global direction and linear growth of both branches at large distances.

<br>

**Property / method used.** **Canonical horizontal hyperbola and asymptotic linear approximation in $\mathbb{R}^2$:** for $\frac{x^2}{a^2} - \frac{y^2}{b^2} = 1$, vertices lie at $(\pm a, 0)$ and the degenerate conic $\frac{x^2}{a^2} - \frac{y^2}{b^2} = 0$ yields the asymptotes $y = \pm\frac{b}{a}x$, to which the curve converges as $|x| \to \infty$.

<br>

**Mathematical verification.** Evaluating the hyperbola at a large value such as $x = 20$ gives $y = \pm\frac{3}{4}\sqrt{400 - 16} = \pm\frac{3}{4}\sqrt{384} \approx \pm 14.6969$, which lies just below the asymptote value $\pm\frac{3}{4}(20) = \pm 15$ by only $0.3031$ units, confirming convergence toward $y = \pm\frac{3}{4}x$.
