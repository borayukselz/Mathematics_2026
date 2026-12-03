### Exercise 1. Line Through Two Points

#### Exercise Reminder
Find the parametric and general equations of the line passing through $A = (1, 2)$ and $B = (4, -1)$. Identify a direction vector and a normal vector, and verify that both points satisfy the obtained equation.

#### Result
Parametric form: $x = 1 + 3t$, $y = 2 - 3t$ ($t \in \mathbb{R}$). General form: $x + y - 3 = 0$. Direction vector: $\vec{d} = (3, -3)$. Normal vector: $\vec{n} = (1, 1)$.

#### Method
A line through two points is defined by a base point and a direction vector $\vec{d} = B - A$. In 2D, the general line equation $Ax + By + C = 0$ has normal vector $\vec{n} = (A, B)$ orthogonal to $\vec{d}$.

#### Solution
1. Compute the direction vector from $A = (1, 2)$ to $B = (4, -1)$:

$$\vec{d} = B - A = (4 - 1, -1 - 2) = (3, -3)$$

2. Write the parametric form using point $A = (1, 2)$ and direction vector $\vec{d} = (3, -3)$:

$$x = 1 + 3t$$

$$y = 2 - 3t$$

3. Eliminate the parameter $t$ to obtain the general form:

$$t = \frac{x - 1}{3}$$

$$t = \frac{2 - y}{3}$$

$$\frac{x - 1}{3} = \frac{2 - y}{3}$$

$$x - 1 = 2 - y$$

$$x + y - 3 = 0$$

4. Read a normal vector directly from the coefficients of $x$ and $y$ in $x + y - 3 = 0$:

$$\vec{n} = (1, 1)$$

#### Verification
Check orthogonality of $\vec{d}$ and $\vec{n}$:

$$\vec{d} \cdot \vec{n} = 3(1) + (-3)(1) = 3 - 3 = 0$$

Substitute $A = (1, 2)$ into $x + y - 3 = 0$:

$$1 + 2 - 3 = 0$$

Substitute $B = (4, -1)$ into $x + y - 3 = 0$:

$$4 + (-1) - 3 = 0$$

Both points satisfy the equation.

---

### Exercise 2. A Line in Space

#### Exercise Reminder
Given the line $L: (x, y, z) = (2, -1, 3) + t(1, 2, -2)$, state a point on the line and its direction vector, check whether $P = (4, 3, -1)$ lies on $L$, and find the point for $t = -1$.

#### Result
Point on $L$: $(2, -1, 3)$. Direction vector: $(1, 2, -2)$. Point $P = (4, 3, -1)$ lies on $L$ at $t = 2$. For $t = -1$, the point is $(1, -3, 5)$.

#### Method
A parametric line equation in $\mathbb{R}^3$ has the form $\vec{r}(t) = \vec{r}_0 + t\vec{d}$. A point lies on $L$ if and only if a single value of $t$ satisfies all three coordinate equations simultaneously.

#### Solution
1. From $L: (x, y, z) = (2, -1, 3) + t(1, 2, -2)$, identify the base point and direction vector:

$$P_0 = (2, -1, 3)$$

$$\vec{d} = (1, 2, -2)$$

2. Test $P = (4, 3, -1)$ in each coordinate equation:

$$4 = 2 + t \implies t = 2$$

$$3 = -1 + 2t \implies t = 2$$

$$-1 = 3 - 2t \implies t = 2$$

Since $t = 2$ works for all three coordinates, $P = (4, 3, -1)$ lies on $L$.

3. Evaluate the line equation at $t = -1$:

$$(x, y, z) = (2, -1, 3) + (-1)(1, 2, -2)$$

$$(x, y, z) = (2 - 1, -1 - 2, 3 + 2) = (1, -3, 5)$$

#### Verification
Substitute $t = 2$ back into $L$:

$$(2, -1, 3) + 2(1, 2, -2) = (2 + 2, -1 + 4, 3 - 4) = (4, 3, -1) = P$$

This confirms $P$ lies on $L$ and $(1, -3, 5)$ is the point at $t = -1$.

---

### Exercise 3. Plane Through a Point with a Given Normal Vector

#### Exercise Reminder
Find the equation of the plane passing through $P = (1, -2, 3)$ perpendicular to $\vec{n} = (2, 1, -1)$. Check the result by substituting $P$ and explain the role of the normal vector.

#### Result
Plane equation: $2x + y - z + 3 = 0$. The normal vector $\vec{n} = (2, 1, -1)$ determines the orientation of the plane in 3D space.

#### Method
A plane passing through $P_0 = (x_0, y_0, z_0)$ with normal vector $\vec{n} = (a, b, c)$ satisfies $\vec{n} \cdot (\vec{r} - \vec{r}_0) = 0$, which gives $a(x - x_0) + b(y - y_0) + c(z - z_0) = 0$.

#### Solution
1. Substitute $P = (1, -2, 3)$ and $\vec{n} = (2, 1, -1)$ into the point-normal plane equation:

$$2(x - 1) + 1(y - (-2)) - 1(z - 3) = 0$$

2. Expand and simplify:

$$2x - 2 + y + 2 - z + 3 = 0$$

$$2x + y - z + 3 = 0$$

3. Role of the normal vector: $\vec{n} = (2, 1, -1)$ is perpendicular to every direction vector lying in the plane, fixing the plane's tilt/orientation in space while $P$ fixes its position.

#### Verification
Substitute $P = (1, -2, 3)$ into $2x + y - z + 3 = 0$:

$$2(1) + (-2) - (3) + 3 = 2 - 2 - 3 + 3 = 0$$

The equation holds at point $P$.

---

### Exercise 4. Plane Through Three Points

#### Exercise Reminder
Find the equation of the plane passing through $A = (1, 0, 0)$, $B = (0, 1, 0)$, and $C = (0, 0, 1)$ by constructing two in-plane vectors, taking their cross product, and checking all three points.

#### Result
Plane equation: $x + y + z - 1 = 0$. In-plane vectors: $\vec{AB} = (-1, 1, 0)$ and $\vec{AC} = (-1, 0, 1)$. Normal vector: $\vec{n} = (1, 1, 1)$.

#### Method
Two non-collinear vectors $\vec{AB}$ and $\vec{AC}$ in the plane span the plane, and their cross product $\vec{n} = \vec{AB} \times \vec{AC}$ gives a normal vector orthogonal to the plane.

#### Solution
1. Construct two vectors lying in the plane from $A = (1, 0, 0)$:

$$\vec{AB} = B - A = (0 - 1, 1 - 0, 0 - 0) = (-1, 1, 0)$$

$$\vec{AC} = C - A = (0 - 1, 0 - 0, 1 - 0) = (-1, 0, 1)$$

2. Compute the cross product to find a normal vector:

$$\vec{n} = \vec{AB} \times \vec{AC}$$

$$n_x = (1)(1) - (0)(0) = 1$$

$$n_y = -((-1)(1) - (0)(-1)) = 1$$

$$n_z = (-1)(0) - (1)(-1) = 1$$

$$\vec{n} = (1, 1, 1)$$

3. Use point $A = (1, 0, 0)$ and $\vec{n} = (1, 1, 1)$ to write the plane equation:

$$1(x - 1) + 1(y - 0) + 1(z - 0) = 0$$

$$x + y + z - 1 = 0$$

#### Verification
Substitute $A = (1, 0, 0)$:

$$1 + 0 + 0 - 1 = 0$$

Substitute $B = (0, 1, 0)$:

$$0 + 1 + 0 - 1 = 0$$

Substitute $C = (0, 0, 1)$:

$$0 + 0 + 1 - 1 = 0$$

All three points satisfy the plane equation.

---

### Exercise 5. Relative Position of Two Lines

#### Exercise Reminder
Analyze the relative position of $L_1: (x, y, z) = (1, 1, 0) + t(1, 2, 1)$ and $L_2: (x, y, z) = (2, 0, 1) + s(0, 1, -1)$, state the intersection point if they intersect, or classify them as parallel or skew with justification.

#### Result
The lines $L_1$ and $L_2$ are skew lines (neither parallel nor intersecting).

#### Method
Compare direction vectors $\vec{d}_1$ and $\vec{d}_2$ for scalar proportionality (parallelism). If not parallel, equate coordinates $(x, y, z)$ to solve for parameters $t$ and $s$; if no single $(t, s)$ pair satisfies all three equations, the lines are skew.

#### Solution
1. Identify base points and direction vectors:

$$L_1: (1, 1, 0) + t(1, 2, 1), \qquad \vec{d}_1 = (1, 2, 1)$$

$$L_2: (2, 0, 1) + s(0, 1, -1), \qquad \vec{d}_2 = (0, 1, -1)$$

2. Check parallelism: there is no scalar $k$ with $(1, 2, 1) = k(0, 1, -1)$ because the first component of $\vec{d}_2$ is $0$ while $\vec{d}_1$ has $1$. Thus, $L_1$ and $L_2$ are not parallel.

3. Equate the parametric coordinates of $L_1$ and $L_2$:

$$1 + t = 2$$

$$1 + 2t = s$$

$$0 + t = 1 - s$$

4. Solve from the first two equations:

$$1 + t = 2 \implies t = 1$$

$$s = 1 + 2(1) = 3$$

5. Substitute $t = 1$ and $s = 3$ into the third equation:

$$1 = 1 - 3 \implies 1 = -2$$

Since $1 = -2$ is false, no intersection point exists. Because the lines are neither parallel nor intersecting, they are skew.

#### Verification
At $t = 1$, $L_1$ gives point $(2, 3, 1)$, while $L_2$ at $s = 3$ gives $(2, 3, -2)$. Since $(2, 3, 1) \neq (2, 3, -2)$ and the direction vectors are non-proportional, the lines are confirmed to be skew.
