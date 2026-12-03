### Exercise 7. A Line Relative to a Plane

#### Exercise Reminder
For the line $L: (x, y, z) = (1, 1, 0) + t(1, -1, 0)$ and the plane $\Pi: x + y + z = 2$, determine whether the line intersects the plane at one point, is parallel to it, or lies in it. Explain the role of the dot product of the direction vector and the normal vector.

#### Result
The line $L$ lies completely inside the plane $\Pi$.

#### Method
Extract the line's direction vector $\vec{d}$ and base point $P_0$, and the plane's normal vector $\vec{n}$. Compute $\vec{d} \cdot \vec{n}$: if $\vec{d} \cdot \vec{n} \neq 0$, the line intersects the plane at a single point; if $\vec{d} \cdot \vec{n} = 0$, the line is either strictly parallel to $\Pi$ (when $P_0 \notin \Pi$) or lies inside $\Pi$ (when $P_0 \in \Pi$).

#### Solution
1. Identify the base point and direction vector of $L$, and the normal vector of $\Pi$:

$$L: P_0 = (1, 1, 0), \qquad \vec{d} = (1, -1, 0)$$

$$\Pi: x + y + z = 2 \implies \vec{n} = (1, 1, 1)$$

2. Compute the dot product $\vec{d} \cdot \vec{n}$:

$$\vec{d} \cdot \vec{n} = (1)(1) + (-1)(1) + (0)(1) = 1 - 1 + 0 = 0$$

Since $\vec{d} \cdot \vec{n} = 0$, the direction vector $\vec{d}$ is perpendicular to the normal vector $\vec{n}$, meaning $L$ is parallel to or contained in $\Pi$.

3. Check whether the base point $P_0 = (1, 1, 0)$ satisfies the plane equation $x + y + z = 2$:

$$1 + 1 + 0 = 2$$

Since $P_0 \in \Pi$ and $\vec{d} \perp \vec{n}$, every point of $L$ lies in $\Pi$.

4. Role of the dot product $\vec{d} \cdot \vec{n}$: The normal vector $\vec{n}$ is perpendicular to the plane, so $\vec{d} \cdot \vec{n} = 0$ tests whether the line's direction has zero component perpendicular to the plane (i.e., moves parallel to the plane). Once $\vec{d} \cdot \vec{n} = 0$ holds, testing a single point $P_0$ distinguishes between a disjoint parallel line ($P_0 \notin \Pi$) and a line contained in the plane ($P_0 \in \Pi$).

#### Verification
Substitute the general parametric point $(x, y, z) = (1 + t, 1 - t, 0)$ of $L$ into the equation of $\Pi$:

$$(1 + t) + (1 - t) + 0 = 2$$

$$2 = 2$$

The identity holds for all $t \in \mathbb{R}$, confirming that the entire line $L$ lies in $\Pi$.
