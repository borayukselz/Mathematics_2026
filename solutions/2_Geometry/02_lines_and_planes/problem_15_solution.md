### Exercise 15. Complete Classification of a Line Relative to a Plane

#### Exercise Reminder
Let $L: p + tv$ and $\Pi: n \cdot x = d$. State the conditions distinguishing the three cases—one intersection point, parallel with no common points, and the line contained in the plane—and illustrate each case with a simple numerical example.

#### Result
Substituting $x(t) = p + tv$ into $n \cdot x = d$ gives $(n \cdot v)t = d - n \cdot p$:
- One intersection point: $n \cdot v \neq 0$ (unique solution $t = \frac{d - n \cdot p}{n \cdot v}$).
- Parallel with no common points: $n \cdot v = 0$ and $n \cdot p \neq d$ (no solution).
- Line contained in the plane: $n \cdot v = 0$ and $n \cdot p = d$ (infinitely many solutions, all $t \in \mathbb{R}$).

#### Method
Substitute the parametric line representation $x(t) = p + tv$ into the scalar normal plane equation $n \cdot x = d$ using linearity of the dot product. Analyze the resulting linear equation $(n \cdot v)t = d - n \cdot p$ in the single variable $t \in \mathbb{R}$ according to whether its coefficient $n \cdot v$ and right-hand side $d - n \cdot p$ are zero or nonzero.

#### Solution
1. General algebraic criterion: Substitute $x = p + tv$ into $n \cdot x = d$:

$$n \cdot (p + tv) = d$$

$$n \cdot p + t(n \cdot v) = d$$

$$(n \cdot v)t = d - n \cdot p$$

This single linear equation in $t$ yields the complete classification:

- Case 1 (Unique intersection point): $n \cdot v \neq 0$. The direction vector $v$ is not orthogonal to the normal vector $n$, so the line crosses the plane at a single parameter value:

$$t = \frac{d - n \cdot p}{n \cdot v}$$

- Case 2 (Strictly parallel, no intersection): $n \cdot v = 0$ and $n \cdot p \neq d$. The line's direction is perpendicular to $n$ (parallel to $\Pi$), while the anchor point $p$ does not satisfy the plane equation, yielding $0 \cdot t = d - n \cdot p \neq 0$ (contradiction).

- Case 3 (Line contained in the plane): $n \cdot v = 0$ and $n \cdot p = d$. The direction $v$ is parallel to $\Pi$ and the anchor point $p$ lies in $\Pi$, yielding $0 \cdot t = 0$, which holds for every $t \in \mathbb{R}$.

2. Numerical example for Case 1 (One intersection point): Let $\Pi: x + y + z = 3$ with normal $n = (1, 1, 1)$ and $d = 3$, and let $L_1: (0, 0, 0) + t(1, 1, 1)$ with $p = (0, 0, 0)$ and $v = (1, 1, 1)$:

$$n \cdot v = (1)(1) + (1)(1) + (1)(1) = 3 \neq 0$$

$$t = \frac{3 - 0}{3} = 1$$

The unique intersection point is $(0, 0, 0) + 1(1, 1, 1) = (1, 1, 1)$.

3. Numerical example for Case 2 (Parallel with no common points): Keep $\Pi: x + y + z = 3$ with $n = (1, 1, 1)$ and $d = 3$, and take $L_2: (0, 0, 1) + t(1, -1, 0)$ with $p = (0, 0, 1)$ and $v = (1, -1, 0)$:

$$n \cdot v = (1)(1) + (1)(-1) + (1)(0) = 0$$

$$n \cdot p = (1)(0) + (1)(0) + (1)(1) = 1 \neq 3$$

Since $n \cdot v = 0$ and $n \cdot p \neq d$, $L_2$ is parallel to $\Pi$ with no intersection points.

4. Numerical example for Case 3 (Line contained in the plane): Keep $\Pi: x + y + z = 3$ with $n = (1, 1, 1)$ and $d = 3$, and take $L_3: (1, 1, 1) + t(1, -1, 0)$ with $p = (1, 1, 1)$ and $v = (1, -1, 0)$:

$$n \cdot v = (1)(1) + (1)(-1) + (1)(0) = 0$$

$$n \cdot p = (1)(1) + (1)(1) + (1)(1) = 3 = d$$

Since $n \cdot v = 0$ and $n \cdot p = d$, the entire line $L_3$ lies inside $\Pi$.

#### Verification
Verify all three numerical examples directly in the plane equation $x + y + z = 3$:
- Case 1: At $t = 1$, $L_1(1) = (1, 1, 1)$ gives $1 + 1 + 1 = 3$ (satisfied).
- Case 2: For any $t \in \mathbb{R}$, $L_2(t) = (t, -t, 1)$ gives $t + (-t) + 1 = 1 \neq 3$ (never satisfied).
- Case 3: For any $t \in \mathbb{R}$, $L_3(t) = (1 + t, 1 - t, 1)$ gives $(1 + t) + (1 - t) + 1 = 3$ (satisfied for all $t \in \mathbb{R}$).
