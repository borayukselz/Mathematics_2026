### Exercise 13. Intersection of a Sphere and a Plane

#### Exercise Reminder

Given the sphere

$$
x^2 + y^2 + z^2 = 25
$$

and the plane $z = 3$, find the equation of the intersection curve and its radius. Then describe what happens for $z = c$ depending on $c$.

---

#### Solution

**Result.**
- **Equation of the intersection curve at $z = 3$:** The circle $x^2 + y^2 = 16$ in the horizontal plane $z = 3$, centered at $(0, 0, 3)$.
- **Radius of the intersection circle at $z = 3$:** $r = 4$.
- **Behavior of the intersection $z = c$ depending on $c \in \mathbb{R}$:**
  - **$|c| < 5$ ($-5 < c < 5$):** A horizontal circle $x^2 + y^2 = 25 - c^2$ centered at $(0, 0, c)$ with radius $r(c) = \sqrt{25 - c^2}$ (largest at $c = 0$, where $r(0) = 5$ is a great circle).
  - **$|c| = 5$ ($c = 5$ or $c = -5$):** The plane is tangent to the sphere, intersecting at a single pole point, $(0, 0, 5)$ or $(0, 0, -5)$, of radius $r(\pm 5) = 0$.
  - **$|c| > 5$ ($c < -5$ or $c > 5$):** The plane misses the sphere completely, so the intersection is empty ($\emptyset$).

<br>

**Main steps.**

1. **Find the intersection of the sphere $x^2 + y^2 + z^2 = 25$ with the plane $z = 3$:**
   - Substitute $z = 3$ into the sphere equation:

$$
x^2 + y^2 + 3^2 = 25 \implies x^2 + y^2 + 9 = 25 \implies x^2 + y^2 = 16.
$$

   - Together with the plane equation $z = 3$, this defines a **circle** centered at $(0, 0, 3)$ in the plane $z = 3$.

2. **Determine the radius of the intersection circle at $z = 3$:**
   - Comparing $x^2 + y^2 = 16$ with the standard circle equation $x^2 + y^2 = r^2$ (with $r > 0$) gives

$$
r = \sqrt{16} = 4.
$$

3. **Analyze the general intersection with a horizontal plane $z = c$ for any $c \in \mathbb{R}$:**
   - Substituting $z = c$ into $x^2 + y^2 + z^2 = 25$ yields

$$
x^2 + y^2 = 25 - c^2, \qquad z = c.
$$

   - The nature of the solution set depends on the sign of the right-hand side $25 - c^2$:
     - **Case 1: $|c| < 5$ (so $25 - c^2 > 0$).** The plane cuts through the interior of the sphere (of radius $R = 5$), producing a **circle** centered at $(0, 0, c)$ with radius $r(c) = \sqrt{25 - c^2}$. At $c = 0$ (the equatorial $xy$-plane), $r(0) = 5$ achieves its maximum (a great circle); as $|c|$ increases from $0$ toward $5$, $r(c)$ decreases monotonically toward $0$.
     - **Case 2: $|c| = 5$ (so $25 - c^2 = 0$).** The equation becomes $x^2 + y^2 = 0$, which has the unique real solution $x = 0, \, y = 0$. Thus, the planes $z = 5$ and $z = -5$ are **tangent planes** touching the sphere at the single North and South Pole points $(0, 0, 5)$ and $(0, 0, -5)$ (a degenerate circle of radius $r = 0$).
     - **Case 3: $|c| > 5$ (so $25 - c^2 < 0$).** Since $x^2 + y^2 \ge 0$ for all $(x, y) \in \mathbb{R}^2$, the equation $x^2 + y^2 = 25 - c^2 < 0$ has no real solutions, meaning the plane lies strictly outside the sphere and the intersection is **empty** ($\emptyset$).

<br>

**Property / method used.** **Right-triangle Pythagorean relation for sphere–plane intersections in $\mathbb{R}^3$:** a plane at perpendicular distance $|c|$ from the center of a sphere of radius $R$ intersects it (when $|c| \le R$) in a circle of radius $r = \sqrt{R^2 - c^2}$.

<br>

**Mathematical verification.** Checking the Pythagorean relation $r^2 + c^2 = R^2$ for $R = 5$ and $c = 3$ gives $4^2 + 3^2 = 16 + 9 = 25 = R^2$, and substituting a point on the intersection circle such as $(4, 0, 3)$ into the sphere equation confirms $(4)^2 + (0)^2 + (3)^2 = 16 + 0 + 9 = 25$.
