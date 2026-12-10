### Exercise 9. Ellipsoid and Its Cross-Sections

#### Exercise Reminder

Consider

$$
\frac{x^2}{9} + \frac{y^2}{4} + \frac{z^2}{16} = 1.
$$

Give the semiaxis lengths, describe the cross-section $z = 0$, and explain how the cross-sections $z = c$ change for $|c| < 4$.

---

#### Solution

**Result.**
- **Semiaxis lengths:** $a = 3$ (along the $x$-axis), $b = 2$ (along the $y$-axis), and $c_z = 4$ (along the $z$-axis).
- **Cross-section at $z = 0$:** The horizontal ellipse $\frac{x^2}{9} + \frac{y^2}{4} = 1$ in the $xy$-plane with semiaxes $3$ and $2$ (vertices at $(\pm 3, 0, 0)$ and $(0, \pm 2, 0)$).
- **Behavior of cross-sections $z = c$ for $|c| < 4$:** Every horizontal slice at height $z = c$ with $-4 < c < 4$ is a similar ellipse $\frac{x^2}{9\left(1 - c^2/16\right)} + \frac{y^2}{4\left(1 - c^2/16\right)} = 1$ with semiaxes $a(c) = 3\sqrt{1 - \frac{c^2}{16}}$ and $b(c) = 2\sqrt{1 - \frac{c^2}{16}}$; it is largest at the equator $c = 0$, shrinks symmetrically as $|c|$ increases toward $4$, and collapses to the single pole points $(0, 0, \pm 4)$ as $|c| \to 4^-$.

<br>

**Main steps.**

1. **Find the semiaxis lengths by comparing with $\frac{x^2}{a^2} + \frac{y^2}{b^2} + \frac{z^2}{c_z^2} = 1$:**
   - Matching denominators gives $a^2 = 9$, $b^2 = 4$, and $c_z^2 = 16$ (taking positive roots):

$$
a = \sqrt{9} = 3, \qquad b = \sqrt{4} = 2, \qquad c_z = \sqrt{16} = 4.
$$

   - The ellipsoid is centered at $(0, 0, 0)$ and inscribed in the bounding box $[-3, 3] \times [-2, 2] \times [-4, 4]$, longest along the $z$-axis.

2. **Describe the cross-section at $z = 0$ (the $xy$-trace):**
   - Setting $z = 0$ in $\frac{x^2}{9} + \frac{y^2}{4} + \frac{z^2}{16} = 1$ gives

$$
\frac{x^2}{9} + \frac{y^2}{4} = 1, \qquad z = 0.
$$

   - This is an **ellipse** centered at $(0, 0, 0)$ in the $xy$-plane with horizontal semimajor axis $3$ along the $x$-axis (intercepts $(\pm 3, 0, 0)$) and semiminor axis $2$ along the $y$-axis (intercepts $(0, \pm 2, 0)$).

3. **Derive the family of horizontal cross-sections $z = c$ for $|c| < 4$:**
   - Fix a plane $z = c$ with $|c| < 4$ (so $0 \le \frac{c^2}{16} < 1$) and move $\frac{c^2}{16}$ to the right-hand side:

$$
\frac{x^2}{9} + \frac{y^2}{4} = 1 - \frac{c^2}{16}.
$$

   - Because $1 - \frac{c^2}{16} > 0$, divide both sides by $1 - \frac{c^2}{16}$ to obtain the canonical ellipse equation in the plane $z = c$:

$$
\frac{x^2}{9\left(1 - \frac{c^2}{16}\right)} + \frac{y^2}{4\left(1 - \frac{c^2}{16}\right)} = 1.
$$

   - Thus, the cross-section at height $z = c$ is an **ellipse** centered at $(0, 0, c)$ with varying semiaxes

$$
a(c) = 3\sqrt{1 - \frac{c^2}{16}} \qquad \text{and} \qquad b(c) = 2\sqrt{1 - \frac{c^2}{16}}.
$$

4. **Explain how the cross-sections $z = c$ change as $c$ varies across $(-4, 4)$:**
   - **Maximum size at $c = 0$:** When $c = 0$, the scale factor $\sqrt{1 - \frac{c^2}{16}}$ reaches its maximum value $1$, giving the largest equatorial ellipse with semiaxes $a(0) = 3$ and $b(0) = 2$.
   - **Symmetric contraction as $|c|$ increases:** Because $c$ enters only through $c^2$, the slices at $z = +c$ and $z = -c$ are congruent. As $|c|$ increases from $0$ toward $4$, the factor $\sqrt{1 - \frac{c^2}{16}}$ decreases strictly from $1$ to $0$, shrinking both semiaxes proportionally while keeping their aspect ratio constant:

$$
\frac{a(c)}{b(c)} = \frac{3}{2} \quad \text{for all } |c| < 4.
$$

   - **Degeneration at the poles $|c| = 4$:** As $|c| \to 4^-$, $a(c) \to 0$ and $b(c) \to 0$, so the ellipses pinch down to the single North and South Pole points $(0, 0, 4)$ and $(0, 0, -4)$ (and for $|c| > 4$, $1 - \frac{c^2}{16} < 0$, so the cross-section is empty).

<br>

**Property / method used.** **Slicing method (level-set cross-sections) for quadric surfaces in $\mathbb{R}^3$:** intersecting $\frac{x^2}{a^2} + \frac{y^2}{b^2} + \frac{z^2}{c_z^2} = 1$ with horizontal planes $z = c$ ($|c| < c_z$) produces a family of homothetic ellipses scaled by $\sqrt{1 - c^2/c_z^2}$.

<br>

**Mathematical verification.** Testing a midpoint slice $z = c = \pm 2\sqrt{3}$ gives $\frac{c^2}{16} = \frac{12}{16} = \frac{3}{4}$, so the cross-section is $\frac{x^2}{9/4} + \frac{y^2}{1} = 1$ with semiaxes $a(c) = \frac{3}{2}$ and $b(c) = 1$; substituting the vertex $\left(\frac{3}{2}, 0, 2\sqrt{3}\right)$ back into the 3D equation confirms it lies on the ellipsoid:

$$
\frac{(3/2)^2}{9} + \frac{0^2}{4} + \frac{(2\sqrt{3})^2}{16} = \frac{9/4}{9} + 0 + \frac{12}{16} = \frac{1}{4} + \frac{3}{4} = 1.
$$
