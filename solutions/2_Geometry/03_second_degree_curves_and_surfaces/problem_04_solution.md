### Exercise 4. Parabola

#### Exercise Reminder

For

$$
y^2 = 12x,
$$

identify the vertex, axis of symmetry, and opening direction. Find points on the parabola for $x = 3$ and use them to make a sketch.

---

#### Solution

**Result.**
- **Vertex:** $V = (0, 0)$
- **Axis of symmetry:** The $x$-axis ($y = 0$)
- **Opening direction:** Opens to the **right** (toward $+x$, for $x \ge 0$)
- **Points on the parabola at $x = 3$:** $P_1 = (3, 6)$ and $P_2 = (3, -6)$ (also the endpoints of the latus rectum, since the focal parameter is $p = 3$ and the focus is $F = (3, 0)$)

<br>

**Main steps.**

1. **Identify the vertex, axis of symmetry, and opening direction by comparing $y^2 = 12x$ with the canonical form $y^2 = 4px$:**
   - **Vertex:** No horizontal or vertical shifts are present ($h = 0, k = 0$), so the vertex is at the origin $V = (0, 0)$.
   - **Axis of symmetry:** Because $y$ appears only squared ($y^2 = (-y)^2$), replacing $y$ with $-y$ leaves the equation unchanged; hence the curve is symmetric across the **$x$-axis** ($y = 0$).
   - **Opening direction:** Matching $4p = 12$ gives $p = 3 > 0$. Since $y^2 = 12x \ge 0$ for all real $y$, we must have $x \ge 0$, so the parabola opens to the **right** (along the positive $x$-axis), with focus at $F = (p, 0) = (3, 0)$ and directrix $x = -p = -3$.

2. **Find the points on the parabola corresponding to $x = 3$:**
   - Substitute $x = 3$ into $y^2 = 12x$:

$$
y^2 = 12(3) = 36 \implies y = \pm\sqrt{36} = \pm 6.
$$

   - This yields the two symmetric points $P_1 = (3, 6)$ and $P_2 = (3, -6)$.

3. **Use the vertex and the points $(3, \pm 6)$ to sketch the parabola:**
   - Plot the vertex at $V = (0, 0)$ and the two symmetric points $P_1 = (3, 6)$ and $P_2 = (3, -6)$ (along with optional intermediate points such as $\left(\frac{3}{4}, \pm 3\right)$).
   - Draw a smooth U-shaped curve starting vertically tangent to the $y$-axis at $(0, 0)$, opening rightward, and passing symmetrically through $(3, 6)$ in the first quadrant and $(3, -6)$ in the fourth quadrant.

<br>

**Property / method used.** **Canonical horizontal parabola in $\mathbb{R}^2$:** $y^2 = 4px$ represents a parabola with vertex $(0, 0)$, axis of symmetry $y = 0$, focus $(p, 0)$, and directrix $x = -p$, opening right when $p > 0$ and left when $p < 0$.

<br>

**Mathematical verification.** Checking both the direct equation substitution and the geometric focus–directrix definition $d(P, F) = d(P, \text{directrix})$ for $F = (3, 0)$, directrix $x = -3$, and $P_1 = (3, 6)$ confirms the points:

$$
(\pm 6)^2 = 36 = 12(3),
$$

$$
d(P_1, F) = \sqrt{(3 - 3)^2 + (6 - 0)^2} = \sqrt{0 + 36} = 6 = 3 - (-3) = d(P_1, \{x = -3\}).
$$
