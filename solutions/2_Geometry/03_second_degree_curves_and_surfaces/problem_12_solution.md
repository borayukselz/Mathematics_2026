### Exercise 12. Recognizing a Surface from Cross-Sections

#### Exercise Reminder

A certain surface has the following properties:
- the cross-section $z = 0$ is a point,
- for $z > 0$, the cross-sections $z = \mathrm{const}$ are circles with increasing radius,
- vertical cross-sections through the $Oz$ axis are parabolas.

Propose a simple equation for such a surface and justify your choice.

---

#### Solution

**Result.**
- **Proposed surface equation:** $z = x^2 + y^2$ (more generally, any upward-opening circular paraboloid $z = k(x^2 + y^2)$ with $k > 0$).
- **Geometric identification:** Circular paraboloid with vertex at the origin $(0, 0, 0)$ opening upward along the $+z$-axis.

<br>

**Main steps.**

1. **Translate the horizontal cross-section properties ($z = \mathrm{const}$) into algebraic constraints:**
   - **Circular cross-sections centered on the $Oz$ axis:** For any fixed height $z = c > 0$, the horizontal slice is a circle centered at $(0, 0, c)$, which has the form

$$
x^2 + y^2 = r(c)^2,
$$

     where $r(c) > 0$ is the radius at height $z = c$.
   - **Single point at $z = 0$:** When $c = 0$, the circle shrinks to a single point at the origin $(0, 0, 0)$, requiring $r(0) = 0$ (and no real points for $c < 0$).
   - **Increasing radius for $z > 0$:** As $c$ increases above $0$, $r(c)^2$ must be a strictly increasing function of $c$ vanishing at $c = 0$.

2. **Use the vertical cross-section property through the $Oz$ axis to determine the exact dependence of $r(c)^2$ on $z$:**
   - Every vertical plane containing the $Oz$ axis can be written in cylindrical angle $\theta$ as $x = s\cos\theta$, $y = s\sin\theta$, where $s \in \mathbb{R}$ is the signed horizontal distance from the $Oz$ axis ($s^2 = x^2 + y^2$).
   - On the surface, $s^2 = r(z)^2$. For this vertical trace in the $(s, z)$-plane to be a **parabola** with vertex at $(0, 0)$ opening upward along $+z$, $z$ must be proportional to $s^2$:

$$
z = k s^2 = k(x^2 + y^2) \qquad (k > 0).
$$

   - Choosing the simplest scale factor $k = 1$ gives the canonical circular paraboloid

$$
z = x^2 + y^2.
$$

3. **Justify that $z = x^2 + y^2$ satisfies all three stated properties:**
   - **Property 1 ($z = 0$ is a point):** Setting $z = 0$ gives $x^2 + y^2 = 0$, whose unique real solution in $\mathbb{R}^3$ is the single origin point $(0, 0, 0)$.
   - **Property 2 ($z = c > 0$ are circles with increasing radius):** Setting $z = c > 0$ gives $x^2 + y^2 = c$, a circle centered at $(0, 0, c)$ of radius $r(c) = \sqrt{c}$. Because $\sqrt{c}$ is strictly increasing for $c > 0$, the circular cross-sections widen steadily as $z$ increases.
   - **Property 3 (vertical cross-sections through $Oz$ are parabolas):** Intersecting $z = x^2 + y^2$ with any vertical plane through the $Oz$ axis—for example $y = 0$ (giving $z = x^2$), $x = 0$ (giving $z = y^2$), or any rotated plane $x = s\cos\theta, \, y = s\sin\theta$ (giving $z = s^2(\cos^2\theta + \sin^2\theta) = s^2$)—always yields an upward-opening parabola with vertex at $(0, 0, 0)$.

<br>

**Property / method used.** **Surface reconstruction from level sets and axial traces in $\mathbb{R}^3$:** rotational symmetry around the $z$-axis implies $z = f(x^2 + y^2)$, and parabolic vertical traces $z = k s^2$ uniquely select the linear relationship $f(u) = ku$ ($k > 0$).

<br>

**Mathematical verification.** Checking a tilted vertical plane through the $Oz$ axis, such as $y = 2x$, confirms rotational invariance and parabolic profile: substituting $y = 2x$ into $z = x^2 + y^2$ yields $z = x^2 + 4x^2 = 5x^2$, which is an upward-opening parabola with vertex $(0, 0, 0)$, while at height $z = 9$ the horizontal slice $x^2 + y^2 = 9$ is a circle of radius $3 > \sqrt{4} = 2$ (at $z = 4$).
