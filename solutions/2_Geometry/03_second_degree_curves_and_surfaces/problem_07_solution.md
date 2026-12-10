### Exercise 7. Classifying a Second-Degree Equation

#### Exercise Reminder

Determine the type of object described by:

1. $4x^2 + 9y^2 = 36$,
2. $x^2 - y^2 = 1$,
3. $x^2 - 4y = 0$,
4. $x^2 + y^2 + 1 = 0$.

In the last case, explain why there are no real points.

---

#### Solution

**Result.**
1. **$4x^2 + 9y^2 = 36$:** **Ellipse** centered at $(0, 0)$ with horizontal semimajor axis $a = 3$ and vertical semiminor axis $b = 2$ (canonical form $\frac{x^2}{9} + \frac{y^2}{4} = 1$).
2. **$x^2 - y^2 = 1$:** **Rectangular (equilateral) hyperbola** centered at $(0, 0)$ opening left and right with vertices at $(\pm 1, 0)$ and perpendicular asymptotes $y = \pm x$.
3. **$x^2 - 4y = 0$:** **Parabola** with vertex at $(0, 0)$, vertical axis of symmetry ($x = 0$), opening upward ($y \ge 0$), focus at $(0, 1)$, and directrix $y = -1$ (canonical form $x^2 = 4y$).
4. **$x^2 + y^2 + 1 = 0$:** **Empty set $\emptyset$ (imaginary circle)**—no real points $(x, y) \in \mathbb{R}^2$ satisfy the equation because $x^2 + y^2 \ge 0$ for all real $x, y$, making $x^2 + y^2 + 1 \ge 1 > 0$.

<br>

**Main steps.**

1. **Classify $4x^2 + 9y^2 = 36$:**
   - Divide both sides by $36$ to put the equation into canonical form:

$$
\frac{4x^2}{36} + \frac{9y^2}{36} = 1 \implies \frac{x^2}{9} + \frac{y^2}{4} = 1.
$$

   - Both quadratic terms $x^2$ and $y^2$ appear with positive signs and unequal positive denominators ($a^2 = 9 \neq 4 = b^2$), so the locus is an **ellipse** centered at $(0, 0)$ with semiaxes $a = 3$ and $b = 2$.

2. **Classify $x^2 - y^2 = 1$:**
   - Rewrite in canonical form with explicit denominators:

$$
\frac{x^2}{1^2} - \frac{y^2}{1^2} = 1.
$$

   - Because $x^2$ and $y^2$ have **opposite signs** and the right-hand side is nonzero ($1 \neq 0$), the locus is a **hyperbola** centered at $(0, 0)$ with vertices $(\pm 1, 0)$ and orthogonal asymptotes $y = \pm x$ (known as a rectangular or equilateral hyperbola since $a = b = 1$).

3. **Classify $x^2 - 4y = 0$:**
   - Isolate the squared term to match the canonical vertical parabola $x^2 = 4py$:

$$
x^2 = 4y.
$$

   - Only **one** variable is squared ($x^2$) while the other is linear ($4y$), which defines a **parabola** with vertex $(0, 0)$, symmetry axis $x = 0$, and focal parameter $p = 1 > 0$ (opening upward).

4. **Classify $x^2 + y^2 + 1 = 0$ and explain why no real points exist:**
   - Move the constant term to the right-hand side:

$$
x^2 + y^2 = -1.
$$

   - **Explanation for absence of real points:** For every pair of real numbers $(x, y) \in \mathbb{R}^2$, the squares of real numbers are always non-negative:

$$
x^2 \ge 0 \quad \text{and} \quad y^2 \ge 0 \implies x^2 + y^2 \ge 0.
$$

   - Adding $1$ gives $x^2 + y^2 + 1 \ge 1 > 0$ for all $(x, y) \in \mathbb{R}^2$. Therefore, $x^2 + y^2$ can never equal $-1$ in the real coordinate plane $\mathbb{R}^2$, and the solution set is the **empty set** $\emptyset$.

<br>

**Property / method used.** **Canonical conic classification and non-negativity of real squares in $\mathbb{R}^2$:** reducing each second-degree equation to standard form identifies elliptic ($\frac{x^2}{a^2} + \frac{y^2}{b^2} = 1$), hyperbolic ($\frac{x^2}{a^2} - \frac{y^2}{b^2} = 1$), parabolic ($x^2 = 4py$), and degenerate empty ($\frac{x^2}{a^2} + \frac{y^2}{b^2} = -1$) loci.

<br>

**Mathematical verification.** Testing sample points and bounds confirms each classification:
- **Equation 1:** $(3, 0)$ gives $4(9) + 9(0) = 36$, and $(0, 2)$ gives $4(0) + 9(4) = 36$.
- **Equation 2:** $(1, 0)$ gives $1^2 - 0^2 = 1$, and $(\sqrt{2}, 1)$ gives $2 - 1 = 1$.
- **Equation 3:** $(0, 0)$ gives $0 - 0 = 0$, and $(\pm 2, 1)$ gives $4 - 4(1) = 0$.
- **Equation 4:** The global minimum of $f(x, y) = x^2 + y^2 + 1$ over $\mathbb{R}^2$ occurs at $(0, 0)$ where $f(0, 0) = 1 > 0$, proving no real roots exist.
