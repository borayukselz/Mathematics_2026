### Exercise 2. Circle by Completing the Square

#### Exercise Reminder

Reduce

$$
x^2 + y^2 - 6x + 4y - 3 = 0
$$

to canonical form. Find the center and radius, then substitute two simple points from the circle into both forms of the equation.

---

#### Solution

**Result.**
- **Canonical form:** $(x - 3)^2 + (y + 2)^2 = 16$
- **Center of the circle:** $C = (3, -2)$
- **Radius of the circle:** $r = 4$
- **Two simple test points on the circle:** $P_1 = (7, -2)$ and $P_2 = (3, 2)$ (both satisfy both forms of the equation)

<br>

**Main steps.**

1. **Group the $x$-terms and $y$-terms and move the constant term to the right-hand side:**

$$
(x^2 - 6x) + (y^2 + 4y) = 3.
$$

2. **Complete the square separately in $x$ and in $y$:**
   - For $x^2 - 6x$: take half of $-6$, which is $-3$, and add $(-3)^2 = 9$ to both sides.
   - For $y^2 + 4y$: take half of $+4$, which is $+2$, and add $2^2 = 4$ to both sides.

$$
(x^2 - 6x + 9) + (y^2 + 4y + 4) = 3 + 9 + 4
$$

$$
(x - 3)^2 + (y + 2)^2 = 16.
$$

3. **Read off the center $(h, k)$ and radius $r$ from the canonical form $(x - h)^2 + (y - k)^2 = r^2$:**
   - Rewriting $(y + 2)^2$ as $(y - (-2))^2$ gives the center

$$
C = (h, k) = (3, -2).
$$

   - Matching $r^2 = 16$ with $r > 0$ gives the radius

$$
r = \sqrt{16} = 4.
$$

4. **Choose two simple points on the circle by moving $r = 4$ units horizontally and vertically from $C = (3, -2)$:**
   - **Point 1 (moving $4$ units right):** $P_1 = (3 + 4, -2) = (7, -2)$.
   - **Point 2 (moving $4$ units up):** $P_2 = (3, -2 + 4) = (3, 2)$.

5. **Substitute $P_1 = (7, -2)$ and $P_2 = (3, 2)$ into both forms of the equation:**
   - **Testing $P_1 = (7, -2)$:**
     - **Canonical form:** $(7 - 3)^2 + (-2 + 2)^2 = 4^2 + 0^2 = 16$ (holds).
     - **General form:** $(7)^2 + (-2)^2 - 6(7) + 4(-2) - 3 = 49 + 4 - 42 - 8 - 3 = 0$ (holds).
   - **Testing $P_2 = (3, 2)$:**
     - **Canonical form:** $(3 - 3)^2 + (2 + 2)^2 = 0^2 + 4^2 = 16$ (holds).
     - **General form:** $(3)^2 + (2)^2 - 6(3) + 4(2) - 3 = 9 + 4 - 18 + 8 - 3 = 0$ (holds).

<br>

**Property / method used.** **Completing the square and Euclidean distance characterization in $\mathbb{R}^2$:** rewriting $x^2 + y^2 + Dx + Ey + F = 0$ as $(x - h)^2 + (y - k)^2 = r^2$ identifies the locus of points at constant Euclidean distance $r = \sqrt{(x - h)^2 + (y - k)^2}$ from the center $(h, k)$.

<br>

**Mathematical verification.** Expanding the canonical form $(x - 3)^2 + (y + 2)^2 = 16$ algebraically recovers the original general equation identically:

$$
(x^2 - 6x + 9) + (y^2 + 4y + 4) = 16 \implies x^2 + y^2 - 6x + 4y + 13 - 16 = 0 \implies x^2 + y^2 - 6x + 4y - 3 = 0.
$$
