### Exercise 1. Recognizing Curves from Canonical Form

#### Exercise Reminder

Recognize the curves

$$
x^2 + y^2 = 9,
$$

$$
\frac{x^2}{16} + \frac{y^2}{9} = 1,
$$

$$
y^2 = 8x,
$$

$$
\frac{x^2}{9} - \frac{y^2}{4} = 1.
$$

For each one, identify the most important features and make a sketch. Explain which parts of the equation let you recognize the type of curve.

---

#### Solution

**Result.**
1. **$x^2 + y^2 = 9$:** **Circle** centered at $(0, 0)$ with radius $r = 3$.
2. **$\frac{x^2}{16} + \frac{y^2}{9} = 1$:** **Ellipse** centered at $(0, 0)$ with horizontal semimajor axis $a = 4$, vertical semiminor axis $b = 3$, and foci at $(\pm\sqrt{7}, 0)$.
3. **$y^2 = 8x$:** **Parabola** with vertex $(0, 0)$, horizontal symmetry axis $y = 0$, opening right, focus at $(2, 0)$, and directrix $x = -2$.
4. **$\frac{x^2}{9} - \frac{y^2}{4} = 1$:** **Hyperbola** centered at $(0, 0)$ opening left and right, vertices at $(\pm 3, 0)$, foci at $(\pm\sqrt{13}, 0)$, and asymptotes $y = \pm\frac{2}{3}x$.

<br>

**Main steps.**

1. **Analyze $x^2 + y^2 = 9$ (Circle):**
   - **Canonical comparison:** Matches $(x - h)^2 + (y - k)^2 = r^2$ with $(h, k) = (0, 0)$ and $r^2 = 9 \implies r = 3$.
   - **Key features:** Center at $(0, 0)$; radius $r = 3$; axis intercepts at $(\pm 3, 0)$ and $(0, \pm 3)$; domain $[-3, 3]$ and range $[-3, 3]$.
   - **Sketch description:** A symmetric round loop centered at the origin passing through $(3, 0)$, $(0, 3)$, $(-3, 0)$, and $(0, -3)$.

2. **Analyze $\frac{x^2}{16} + \frac{y^2}{9} = 1$ (Ellipse):**
   - **Canonical comparison:** Matches $\frac{x^2}{a^2} + \frac{y^2}{b^2} = 1$ with $a^2 = 16 \implies a = 4$ and $b^2 = 9 \implies b = 3$. Since $a > b$, the major axis lies along the $x$-axis.
   - **Key features:** Center at $(0, 0)$; vertices at $(\pm 4, 0)$ and co-vertices at $(0, \pm 3)$; focal distance $c = \sqrt{a^2 - b^2} = \sqrt{16 - 9} = \sqrt{7}$, placing foci at $(\pm\sqrt{7}, 0)$; eccentricity $e = \frac{c}{a} = \frac{\sqrt{7}}{4}$.
   - **Sketch description:** A horizontally elongated oval centered at $(0, 0)$ bounded by the rectangle $[-4, 4] \times [-3, 3]$, passing through $(\pm 4, 0)$ and $(0, \pm 3)$.

3. **Analyze $y^2 = 8x$ (Parabola):**
   - **Canonical comparison:** Matches $y^2 = 4px$ with $4p = 8 \implies p = 2 > 0$.
   - **Key features:** Vertex at $(0, 0)$; axis of symmetry along the $x$-axis ($y = 0$); opens to the right ($x \ge 0$ since $y^2 \ge 0$); focus at $(p, 0) = (2, 0)$; directrix $x = -p = -2$; latus rectum endpoints at $(2, \pm 4)$.
   - **Sketch description:** A U-shaped curve opening rightward from its vertex at $(0, 0)$, symmetric across the $x$-axis, passing through $(2, 4)$ and $(2, -4)$.

4. **Analyze $\frac{x^2}{9} - \frac{y^2}{4} = 1$ (Hyperbola):**
   - **Canonical comparison:** Matches $\frac{x^2}{a^2} - \frac{y^2}{b^2} = 1$ with $a^2 = 9 \implies a = 3$ and $b^2 = 4 \implies b = 2$.
   - **Key features:** Center at $(0, 0)$; transverse axis along the $x$-axis with vertices at $(\pm 3, 0)$ (no $y$-intercepts); focal distance $c = \sqrt{a^2 + b^2} = \sqrt{9 + 4} = \sqrt{13}$, giving foci at $(\pm\sqrt{13}, 0)$; asymptotes $y = \pm\frac{b}{a}x = \pm\frac{2}{3}x$.
   - **Sketch description:** Two symmetric open branches facing left ($x \le -3$) and right ($x \ge 3$), turning around vertices $(-3, 0)$ and $(3, 0)$ and approaching the dashed diagonal lines $y = \pm\frac{2}{3}x$ as $|x| \to \infty$.

5. **Explain which parts of the equation identify the curve type:**
   - **Degrees of $x$ and $y$:** Only **one** variable is squared ($y^2$) while the other is linear ($8x$), immediately identifying a **parabola** ($y^2 = 8x$); when **both** $x^2$ and $y^2$ appear, the curve is a central conic (circle, ellipse, or hyperbola).
   - **Relative signs of the $x^2$ and $y^2$ terms:** When both $x^2$ and $y^2$ have the **same sign** (both positive on the left-hand side), the curve is bounded (circle or ellipse); when they have **opposite signs** ($+$ on $x^2$ and $-$ on $y^2$), the curve is unbounded with two branches, identifying a **hyperbola** ($\frac{x^2}{9} - \frac{y^2}{4} = 1$).
   - **Equality vs. inequality of coefficients / denominators:** When both quadratic terms have the same sign, **equal** coefficients ($1 \cdot x^2 + 1 \cdot y^2 = 9$) yield isotropic symmetry in all directions—a **circle**—whereas **unequal** positive denominators ($16 \neq 9$) stretch the axes differently, yielding an **ellipse** ($\frac{x^2}{16} + \frac{y^2}{9} = 1$).

<br>

**Property / method used.** **Classification of canonical quadratic equations in $\mathbb{R}^2$:** comparing the degrees and signs of the quadratic terms $Ax^2 + Cy^2 + Dx + Ey + F = 0$ distinguishes parabolic ($AC = 0$), elliptic/circular ($AC > 0$, with $A = C$ for a circle and $A \neq C$ for an ellipse), and hyperbolic ($AC < 0$) geometries.

<br>

**Mathematical verification.** Substituting characteristic points into each canonical equation confirms that all identified features satisfy their respective equations:
- **Circle:** $(3)^2 + (0)^2 = 9$ and $(0)^2 + (-3)^2 = 9$.
- **Ellipse:** $\frac{(\pm 4)^2}{16} + \frac{0^2}{9} = 1$ and $\frac{0^2}{16} + \frac{(\pm 3)^2}{9} = 1$.
- **Parabola:** $(\pm 4)^2 = 16 = 8(2)$, confirming $(2, \pm 4)$ lie on $y^2 = 8x$.
- **Hyperbola:** $\frac{(\pm 3)^2}{9} - \frac{0^2}{4} = 1 - 0 = 1$, and for large $x$, $\frac{y^2}{x^2} = \frac{4}{9}\left(1 - \frac{9}{x^2}\right) \to \frac{4}{9}$, confirming $y \to \pm\frac{2}{3}x$.
