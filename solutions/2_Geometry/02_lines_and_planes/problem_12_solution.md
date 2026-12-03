### Exercise 12. Intersection Line of Two Planes

#### Exercise Reminder
Find a parametric equation of the line that is the intersection of the planes $x + y + z = 3$ and $x - y + z = 1$. Find its direction vector in two ways—from the system of equations and from the cross product of the normal vectors—and compare the results.

#### Result
Parametric equation of the intersection line: $(x, y, z) = (2, 1, 0) + t(-1, 0, 1)$, $t \in \mathbb{R}$. Both methods yield collinear direction vectors: $(-1, 0, 1)$ from solving the system (with $z = t$) and $(2, 0, -2) = -2(-1, 0, 1)$ from the cross product $\vec{n}_1 \times \vec{n}_2$.

#### Method
- Algebraic approach: Solve the $2 \times 3$ linear system formed by the two plane equations by expressing two variables in terms of one free parameter $t$; the coefficients of $t$ form a direction vector $\vec{d}_1$.
- Geometric approach: Because the intersection line lies in both planes, it is orthogonal to both normal vectors $\vec{n}_1$ and $\vec{n}_2$, so $\vec{d}_2 = \vec{n}_1 \times \vec{n}_2$ gives a direction vector.

#### Solution
1. Solve the system of equations algebraically:

$$x + y + z = 3$$

$$x - y + z = 1$$

Add the two equations to eliminate $y$:

$$2x + 2z = 4 \implies x + z = 2 \implies x = 2 - z$$

Subtract the second equation from the first to solve for $y$:

$$(x + y + z) - (x - y + z) = 3 - 1$$

$$2y = 2 \implies y = 1$$

2. Set $z = t$ ($t \in \mathbb{R}$) as the free parameter to obtain the parametric equation of the line:

$$x = 2 - t$$

$$y = 1$$

$$z = t$$

In vector form:

$$(x, y, z) = (2, 1, 0) + t(-1, 0, 1)$$

From this parametric representation, the algebraic direction vector is:

$$\vec{d}_1 = (-1, 0, 1)$$

3. Compute the direction vector geometrically using the cross product of the normal vectors $\vec{n}_1 = (1, 1, 1)$ and $\vec{n}_2 = (1, -1, 1)$:

$$\vec{d}_2 = \vec{n}_1 \times \vec{n}_2$$

$$d_{2x} = (1)(1) - (1)(-1) = 1 + 1 = 2$$

$$d_{2y} = -((1)(1) - (1)(1)) = 0$$

$$d_{2z} = (1)(-1) - (1)(1) = -1 - 1 = -2$$

$$\vec{d}_2 = (2, 0, -2)$$

4. Comparison of the two results: Both vectors represent the exact same line direction because they are scalar multiples of each other:

$$\vec{d}_2 = (2, 0, -2) = -2(-1, 0, 1) = -2\vec{d}_1$$

The difference in sign and magnitude simply reflects the arbitrary choice of parameter orientation and scaling ($z = t$ versus $z = -2s$).

#### Verification
Substitute the general parametric point $(x, y, z) = (2 - t, 1, t)$ into both plane equations:

$$(2 - t) + 1 + t = 3 \implies 3 = 3$$

$$(2 - t) - 1 + t = 1 \implies 1 = 1$$

Check orthogonality of $\vec{d}_1 = (-1, 0, 1)$ with both normal vectors:

$$\vec{d}_1 \cdot \vec{n}_1 = (-1)(1) + (0)(1) + (1)(1) = 0$$

$$\vec{d}_1 \cdot \vec{n}_2 = (-1)(1) + (0)(-1) + (1)(1) = 0$$

Both plane equations and orthogonality conditions are satisfied.
