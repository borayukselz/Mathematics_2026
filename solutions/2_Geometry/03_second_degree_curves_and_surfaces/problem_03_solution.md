### Exercise 3. Ellipse

#### Exercise Reminder

For

$$
\frac{x^2}{25} + \frac{y^2}{9} = 1,
$$

find the semiaxis lengths, the intercepts with the coordinate axes, and make a sketch. Explain along which axis the ellipse is more stretched and how this is visible in the equation.

---

#### Solution

**Result.**
- **Semiaxis lengths:** horizontal semimajor axis $a = 5$ (along the $x$-axis) and vertical semiminor axis $b = 3$ (along the $y$-axis).
- **Coordinate axis intercepts:**
  - **$x$-intercepts (vertices):** $(-5, 0)$ and $(5, 0)$
  - **$y$-intercepts (co-vertices):** $(0, -3)$ and $(0, 3)$
- **Direction of greater stretch:** The ellipse is more stretched along the **$x$-axis (horizontally)** because the denominator under $x^2$ ($25 = 5^2$) is larger than the denominator under $y^2$ ($9 = 3^2$).

<br>

**Main steps.**

1. **Identify the semiaxis lengths by comparing with the canonical form $\frac{x^2}{a^2} + \frac{y^2}{b^2} = 1$:**
   - Matching denominators gives $a^2 = 25$ and $b^2 = 9$ (with $a, b > 0$):

$$
a = \sqrt{25} = 5, \qquad b = \sqrt{9} = 3.
$$

   - Thus, the total horizontal width (major axis length) is $2a = 10$ and the total vertical height (minor axis length) is $2b = 6$.

2. **Find the intercepts with the $x$-axis and $y$-axis:**
   - **$x$-intercepts (set $y = 0$):**

$$
\frac{x^2}{25} + \frac{0^2}{9} = 1 \implies \frac{x^2}{25} = 1 \implies x^2 = 25 \implies x = \pm 5,
$$

   - Hence the $x$-intercepts are $(-5, 0)$ and $(5, 0)$.
   - **$y$-intercepts (set $x = 0$):**

$$
\frac{0^2}{25} + \frac{y^2}{9} = 1 \implies \frac{y^2}{9} = 1 \implies y^2 = 9 \implies y = \pm 3,
$$

   - Hence the $y$-intercepts are $(0, -3)$ and $(0, 3)$.

3. **Sketch description of the ellipse:**
   - Plot the center at $(0, 0)$, the horizontal vertices at $(-5, 0)$ and $(5, 0)$, and the vertical co-vertices at $(0, -3)$ and $(0, 3)$.
   - Draw a smooth, symmetric closed oval inscribed in the bounding box $[-5, 5] \times [-3, 3]$, widest along the $x$-axis and symmetric across both coordinate axes, with foci on the $x$-axis at $(\pm c, 0) = (\pm\sqrt{25 - 9}, 0) = (\pm 4, 0)$.

4. **Explain along which axis the ellipse is more stretched and how it appears in the equation:**
   - **Stretched axis:** The ellipse is stretched farther along the **$x$-axis** (half-width $5$ vs. half-height $3$).
   - **Visibility in the equation:** In $\frac{x^2}{25} + \frac{y^2}{9} = 1$, the term $\frac{x^2}{25} = \left(\frac{x}{5}\right)^2$ divides $x$ by $5$, whereas $\frac{y^2}{9} = \left(\frac{y}{3}\right)^2$ divides $y$ by $3$. Because $x$ must reach $\pm 5$ to make $\left(\frac{x}{5}\right)^2 = 1$ while $y$ only needs to reach $\pm 3$ to make $\left(\frac{y}{3}\right)^2 = 1$, the larger denominator ($25 > 9$) directly corresponds to the axis with the larger stretch.

<br>

**Property / method used.** **Canonical axis-aligned ellipse representation in $\mathbb{R}^2$:** $\frac{x^2}{a^2} + \frac{y^2}{b^2} = 1$ is obtained by scaling the unit circle $u^2 + v^2 = 1$ via $x = au$ and $y = bv$, so the larger denominator directly identifies the major-axis direction and semimajor length.

<br>

**Mathematical verification.** Substituting an intermediate point on the curve—for instance $x = 4$, which yields $\frac{16}{25} + \frac{y^2}{9} = 1 \implies \frac{y^2}{9} = \frac{9}{25} \implies y = \pm\frac{9}{5}$—and checking the focal distance property $PF_1 + PF_2 = 2a$ with $F_1 = (-4, 0)$ and $F_2 = (4, 0)$ at $P = \left(4, \frac{9}{5}\right)$ confirms the geometry:

$$
PF_1 + PF_2 = \sqrt{(4 - (-4))^2 + \left(\frac{9}{5} - 0\right)^2} + \sqrt{(4 - 4)^2 + \left(\frac{9}{5} - 0\right)^2} = \sqrt{64 + \frac{81}{25}} + \frac{9}{5} = \frac{41}{5} + \frac{9}{5} = \frac{50}{5} = 10 = 2a.
$$
