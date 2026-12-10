### Exercise 6. Shifted Ellipse

#### Exercise Reminder

Reduce

$$
4x^2 + 9y^2 - 16x + 18y - 11 = 0
$$

to canonical form. Give the center and semiaxis lengths. Check that substituting the coordinates of the center into the left-hand side gives a value consistent with the form you obtained.

---

#### Solution

**Result.**
- **Canonical form:** $\frac{(x - 2)^2}{9} + \frac{(y + 1)^2}{4} = 1$
- **Center of the ellipse:** $C = (2, -1)$
- **Semiaxis lengths:** horizontal semimajor axis $a = 3$ and vertical semiminor axis $b = 2$
- **Center substitution check:** Substituting $C = (2, -1)$ into the left-hand side of $4x^2 + 9y^2 - 16x + 18y - 11 = 0$ yields $-36$, which equals $-1$ times the right-hand side constant ($36$) prior to dividing by $36$, confirming that the squared terms vanish identically at $(2, -1)$.

<br>

**Main steps.**

1. **Group the $x$-terms and $y$-terms, factor out their leading coefficients, and move the constant term to the right-hand side:**

$$
(4x^2 - 16x) + (9y^2 + 18y) = 11
$$

$$
4(x^2 - 4x) + 9(y^2 + 2y) = 11.
$$

2. **Complete the square separately inside each parenthesis:**
   - Inside $(x^2 - 4x)$: half of $-4$ is $-2$, and $(-2)^2 = 4$. Adding $4$ inside adds $4 \cdot 4 = 16$ to the left-hand side.
   - Inside $(y^2 + 2y)$: half of $+2$ is $+1$, and $1^2 = 1$. Adding $1$ inside adds $9 \cdot 1 = 9$ to the left-hand side.

$$
4(x^2 - 4x + 4) + 9(y^2 + 2y + 1) = 11 + 16 + 9
$$

$$
4(x - 2)^2 + 9(y + 1)^2 = 36.
$$

3. **Divide both sides by $36$ to obtain the canonical form:**

$$
\frac{4(x - 2)^2}{36} + \frac{9(y + 1)^2}{36} = \frac{36}{36}
$$

$$
\frac{(x - 2)^2}{9} + \frac{(y + 1)^2}{4} = 1.
$$

4. **Read off the center $(h, k)$ and semiaxis lengths $a$ and $b$:**
   - Comparing $\frac{(x - 2)^2}{9} + \frac{(y - (-1))^2}{4} = 1$ with $\frac{(x - h)^2}{a^2} + \frac{(y - k)^2}{b^2} = 1$:
     - **Center:** $C = (h, k) = (2, -1)$.
     - **Semiaxis lengths:** $a^2 = 9 \implies a = 3$ (horizontal semimajor axis) and $b^2 = 4 \implies b = 2$ (vertical semiminor axis).

5. **Check consistency by substituting the center $C = (2, -1)$ into the original left-hand side:**
   - Evaluate $L(x, y) = 4x^2 + 9y^2 - 16x + 18y - 11$ at $(x, y) = (2, -1)$:

$$
L(2, -1) = 4(2)^2 + 9(-1)^2 - 16(2) + 18(-1) - 11 = 16 + 9 - 32 - 18 - 11 = -36.
$$

   - **Why this is consistent:** From step 2, the original left-hand side is algebraically identical to

$$
4x^2 + 9y^2 - 16x + 18y - 11 = 4(x - 2)^2 + 9(y + 1)^2 - 36.
$$

   - At the center $(x, y) = (2, -1)$, both squared terms $(x - 2)^2$ and $(y + 1)^2$ vanish, leaving $4(0) + 9(0) - 36 = -36$. Dividing by $36$ shows that $\frac{(x - 2)^2}{9} + \frac{(y + 1)^2}{4} = 0 \neq 1$ at the center, confirming $(2, -1)$ is the symmetry center inside the ellipse rather than a point on the curve.

<br>

**Property / method used.** **Completing the square and translation of axes in $\mathbb{R}^2$:** shifting coordinates via $X = x - 2$ and $Y = y + 1$ transforms $4x^2 + 9y^2 - 16x + 18y - 11 = 0$ into the centered canonical ellipse $\frac{X^2}{3^2} + \frac{Y^2}{2^2} = 1$.

<br>

**Mathematical verification.** Testing the horizontal vertex $(2 + 3, -1) = (5, -1)$ and vertical co-vertex $(2, -1 + 2) = (2, 1)$ in both equations confirms that the shifted ellipse satisfies the original equation:
- At $(5, -1)$: $\frac{(5 - 2)^2}{9} + \frac{(-1 + 1)^2}{4} = 1$ and $4(5)^2 + 9(-1)^2 - 16(5) + 18(-1) - 11 = 100 + 9 - 80 - 18 - 11 = 0$.
- At $(2, 1)$: $\frac{(2 - 2)^2}{9} + \frac{(1 + 1)^2}{4} = 1$ and $4(2)^2 + 9(1)^2 - 16(2) + 18(1) - 11 = 16 + 9 - 32 + 18 - 11 = 0$.
