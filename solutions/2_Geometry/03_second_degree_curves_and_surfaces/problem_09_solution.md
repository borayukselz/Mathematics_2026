### Exercise 8. Sphere

#### Exercise Reminder

Reduce

$$
x^2 + y^2 + z^2 - 4x + 2y - 6z - 2 = 0
$$

to canonical form. Find the center and radius. Give two points on the sphere and check them in the equation.

---

#### Solution

**Result.**
- **Canonical form:** $(x - 2)^2 + (y + 1)^2 + (z - 3)^2 = 16$
- **Center of the sphere:** $C = (2, -1, 3)$
- **Radius of the sphere:** $r = 4$
- **Two points on the sphere:** $P_1 = (6, -1, 3)$ and $P_2 = (2, -1, 7)$ (both satisfy both forms of the equation)

<br>

**Main steps.**

1. **Group the $x$-, $y$-, and $z$-terms and move the constant term to the right-hand side:**

$$
(x^2 - 4x) + (y^2 + 2y) + (z^2 - 6z) = 2.
$$

2. **Complete the square separately in $x$, $y$, and $z$:**
   - For $x^2 - 4x$: half of $-4$ is $-2$, and $(-2)^2 = 4$.
   - For $y^2 + 2y$: half of $+2$ is $+1$, and $1^2 = 1$.
   - For $z^2 - 6z$: half of $-6$ is $-3$, and $(-3)^2 = 9$.
   - Add $4 + 1 + 9 = 14$ to both sides:

$$
(x^2 - 4x + 4) + (y^2 + 2y + 1) + (z^2 - 6z + 9) = 2 + 4 + 1 + 9
$$

$$
(x - 2)^2 + (y + 1)^2 + (z - 3)^2 = 16.
$$

3. **Read off the center $(x_0, y_0, z_0)$ and radius $r$ from $(x - x_0)^2 + (y - y_0)^2 + (z - z_0)^2 = r^2$:**
   - Rewriting $(y + 1)^2$ as $(y - (-1))^2$ gives the center

$$
C = (x_0, y_0, z_0) = (2, -1, 3).
$$

   - Matching $r^2 = 16$ with $r > 0$ gives the radius

$$
r = \sqrt{16} = 4.
$$

4. **Construct two simple points on the sphere by shifting $r = 4$ units along a coordinate axis from $C = (2, -1, 3)$:**
   - **Point 1 (moving $4$ units in the $+x$ direction):** $P_1 = (2 + 4, -1, 3) = (6, -1, 3)$.
   - **Point 2 (moving $4$ units in the $+z$ direction):** $P_2 = (2, -1, 3 + 4) = (2, -1, 7)$.

5. **Check both points in both forms of the sphere equation:**
   - **Checking $P_1 = (6, -1, 3)$:**
     - **Canonical form:** $(6 - 2)^2 + (-1 + 1)^2 + (3 - 3)^2 = 4^2 + 0^2 + 0^2 = 16$ (holds).
     - **General form:** $(6)^2 + (-1)^2 + (3)^2 - 4(6) + 2(-1) - 6(3) - 2 = 36 + 1 + 9 - 24 - 2 - 18 - 2 = 0$ (holds).
   - **Checking $P_2 = (2, -1, 7)$:**
     - **Canonical form:** $(2 - 2)^2 + (-1 + 1)^2 + (7 - 3)^2 = 0^2 + 0^2 + 4^2 = 16$ (holds).
     - **General form:** $(2)^2 + (-1)^2 + (7)^2 - 4(2) + 2(-1) - 6(7) - 2 = 4 + 1 + 49 - 8 - 2 - 42 - 2 = 0$ (holds).

<br>

**Property / method used.** **Completing the square and Euclidean sphere equation in $\mathbb{R}^3$:** $(x - x_0)^2 + (y - y_0)^2 + (z - z_0)^2 = r^2$ describes the set of all points in three-dimensional space at distance $r$ from the center $(x_0, y_0, z_0)$.

<br>

**Mathematical verification.** Expanding the canonical form $(x - 2)^2 + (y + 1)^2 + (z - 3)^2 = 16$ recovers the original general equation identically:

$$
(x^2 - 4x + 4) + (y^2 + 2y + 1) + (z^2 - 6z + 9) = 16 \implies x^2 + y^2 + z^2 - 4x + 2y - 6z + 14 - 16 = 0 \implies x^2 + y^2 + z^2 - 4x + 2y - 6z - 2 = 0.
$$
