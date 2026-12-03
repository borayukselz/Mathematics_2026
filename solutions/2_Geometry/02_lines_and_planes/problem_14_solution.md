### Exercise 14. Contrast: Intersection and Parallelism

#### Exercise Reminder
From the point $P = (0, 0, 1)$, two lines are drawn with direction vectors $\vec{v}_1 = (2, 1, -1)$ and $\vec{v}_2 = (2, 1, 0)$. For each line, analyze its position relative to the plane $z = 0$. For the intersecting line, find the intersection point; for the parallel line, explain how to recognize parallelism without solving an equation.

#### Result
1. Line 1 (direction $\vec{v}_1 = (2, 1, -1)$) intersects the plane $z = 0$ at $(2, 1, 0)$ (for $t = 1$).
2. Line 2 (direction $\vec{v}_2 = (2, 1, 0)$) is strictly parallel to the plane $z = 0$ and never intersects it.

#### Method
Compare each line's direction vector $\vec{v}$ with the normal vector $\vec{n} = (0, 0, 1)$ of the plane $z = 0$ using the dot product $\vec{v} \cdot \vec{n}$. If $\vec{v} \cdot \vec{n} \neq 0$, the line intersects the plane at one point; if $\vec{v} \cdot \vec{n} = 0$ and the starting point $P = (0, 0, 1)$ does not lie on $z = 0$ ($z = 1 \neq 0$), the line is parallel to the plane.

#### Solution
1. Identify the normal vector of the plane $\Pi: z = 0$:

$$\vec{n} = (0, 0, 1)$$

2. Analyze Line 1 through $P = (0, 0, 1)$ with direction vector $\vec{v}_1 = (2, 1, -1)$:

$$\vec{v}_1 \cdot \vec{n} = (2)(0) + (1)(0) + (-1)(1) = -1 \neq 0$$

Since $\vec{v}_1 \cdot \vec{n} \neq 0$, Line 1 intersects the plane $z = 0$ at a single point. Write its parametric coordinates:

$$x = 2t, \qquad y = t, \qquad z = 1 - t$$

Set $z = 0$ to find the intersection parameter $t$:

$$1 - t = 0 \implies t = 1$$

Substitute $t = 1$ to get the intersection point:

$$(x, y, z) = (2(1), 1, 1 - 1) = (2, 1, 0)$$

3. Analyze Line 2 through $P = (0, 0, 1)$ with direction vector $\vec{v}_2 = (2, 1, 0)$:

$$\vec{v}_2 \cdot \vec{n} = (2)(0) + (1)(0) + (0)(1) = 0$$

Since $P = (0, 0, 1)$ has $z$-coordinate $1 \neq 0$, the point is not on the plane $z = 0$, so Line 2 is strictly parallel to the plane.

4. Recognizing parallelism without solving an equation: The plane $z = 0$ is horizontal (constant height $z = 0$), and the direction vector $\vec{v}_2 = (2, 1, 0)$ has a $z$-component equal to $0$. A zero $z$-component means movement along Line 2 never changes height $z$; starting at height $z = 1$ above the plane, the line stays at constant height $z = 1$ forever and can never reach $z = 0$.

#### Verification
1. For Line 1 at $t = 1$, the point $(2, 1, 0)$ has $z = 0$ (lies on the plane) and equals $(0, 0, 1) + 1(2, 1, -1) = (2, 1, 0)$ (lies on Line 1).

2. For Line 2, every point on the line has coordinates $(2s, s, 1)$ for $s \in \mathbb{R}$. Since $z = 1 \neq 0$ for all $s \in \mathbb{R}$, no point of Line 2 satisfies $z = 0$.
