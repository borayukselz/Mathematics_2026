### Exercise 1. Line Through Two Points

**1. Direction Vector ($\vec{d}$):**

Using points $A = (1, 2)$ and $B = (4, -1)$, we find:

$$\vec{d} = \vec{AB} = B - A = (4 - 1, -1 - 2) = (3, -3)$$

*(Note: We can also simplify this direction vector to $\vec{v} = (1, -1)$ by dividing by $3$.)*

**2. Parametric Form:**

Using point $A = (1, 2)$ and $\vec{d} = (3, -3)$, with $t \in \mathbb{R}$:

$$x = 1 + 3t, \qquad y = 2 - 3t$$

**3. General Form & Normal Vector ($\vec{n}$):**

From the parametric equations, solve for $t$:

$$t = \frac{x - 1}{3} \quad \text{and} \quad t = \frac{2 - y}{3}$$

Equating the two expressions:

$$\frac{x - 1}{3} = \frac{2 - y}{3} \implies x - 1 = 2 - y \implies x + y - 3 = 0$$

From the general form $Ax + By + C = 0$, a **normal vector** is directly read from the coefficients of $x$ and $y$:

$$\vec{n} = (1, 1)$$

*(Notice that $\vec{d} \cdot \vec{n} = 3(1) + (-3)(1) = 0$, confirming they are perpendicular.)*

**4. Verification:**

* **For $A = (1, 2)$:** $1 + 2 - 3 = 0 \implies 0 = 0$ (Satisfied)
* **For $B = (4, -1)$:** $4 + (-1) - 3 = 0 \implies 0 = 0$ (Satisfied)

---

### Exercise 2. A Line in Space

Given $L: (x, y, z) = (2, -1, 3) + t(1, 2, -2)$:

**1. Point and Direction Vector:**

* **Point on the line:** $P_0 = (2, -1, 3)$
* **Direction vector:** $\vec{d} = (1, 2, -2)$

**2. Check whether $P = (4, 3, -1)$ lies on $L$:**

Substitute the coordinates of $P$ into the parametric equations of $L$:

$$4 = 2 + t \implies t = 2$$

$$3 = -1 + 2t \implies 2t = 4 \implies t = 2$$

$$-1 = 3 - 2t \implies -2t = -4 \implies t = 2$$

Since all three coordinates yield the exact same parameter value ($t = 2$), **$P = (4, 3, -1)$ lies on the line $L$**.

**3. Point corresponding to $t = -1$:**

Substitute $t = -1$ into the equation:

$$(x, y, z) = (2, -1, 3) + (-1)(1, 2, -2) = (2 - 1, -1 - 2, 3 + 2) = (1, -3, 5)$$

The corresponding point is **$(1, -3, 5)$**.

---

### Exercise 3. Plane Through a Point with a Given Normal Vector

**1. Equation of the Plane:**

The general equation of a plane with normal vector $\vec{n} = (a, b, c)$ passing through $P_0 = (x_0, y_0, z_0)$ is:

$$a(x - x_0) + b(y - y_0) + c(z - z_0) = 0$$

Substituting $P = (1, -2, 3)$ and $\vec{n} = (2, 1, -1)$:

$$2(x - 1) + 1(y - (-2)) - 1(z - 3) = 0$$

$$2x - 2 + y + 2 - z + 3 = 0$$

$$2x + y - z + 3 = 0$$

**2. Verification:**

Substitute $P = (1, -2, 3)$ into the plane equation:

$$2(1) + (-2) - (3) + 3 = 2 - 2 - 3 + 3 = 0$$

The equation holds true.

**3. Role of the Normal Vector:**

The normal vector $\vec{n} = (2, 1, -1)$ is orthogonal (perpendicular) to every vector lying inside the plane. Geometrically, it uniquely fixes the orientation (tilt) of the plane in 3D space, while the given point $P$ anchors its specific position.

---

### Exercise 4. Plane Through Three Points

Given $A = (1, 0, 0)$, $B = (0, 1, 0)$, and $C = (0, 0, 1)$:

**1. Two Vectors Lying in the Plane:**

$$\vec{AB} = B - A = (0 - 1, 1 - 0, 0 - 0) = (-1, 1, 0)$$

$$\vec{AC} = C - A = (0 - 1, 0 - 0, 1 - 0) = (-1, 0, 1)$$

**2. Normal Vector via Cross Product:**

$$\vec{n} = \vec{AB} \times \vec{AC} = \begin{vmatrix} \mathbf{i} & \mathbf{j} & \mathbf{k} \\ -1 & 1 & 0 \\ -1 & 0 & 1 \end{vmatrix} = \mathbf{i}(1 - 0) - \mathbf{j}(-1 - 0) + \mathbf{k}(0 - (-1)) = (1, 1, 1)$$

**3. Equation of the Plane:**

Using point $A = (1, 0, 0)$ and $\vec{n} = (1, 1, 1)$:

$$1(x - 1) + 1(y - 0) + 1(z - 0) = 0 \implies x + y + z - 1 = 0$$

**4. Verification on All Three Points:**

* **For $A = (1, 0, 0)$:** $1 + 0 + 0 - 1 = 0$ (Satisfied)
* **For $B = (0, 1, 0)$:** $0 + 1 + 0 - 1 = 0$ (Satisfied)
* **For $C = (0, 0, 1)$:** $0 + 0 + 1 - 1 = 0$ (Satisfied)

---

### Exercise 5. Relative Position of Two Lines

Given:

* $L_1: (x, y, z) = (1, 1, 0) + t(1, 2, 1)$ with direction vector $\vec{d_1} = (1, 2, 1)$
* $L_2: (x, y, z) = (2, 0, 1) + s(0, 1, -1)$ with direction vector $\vec{d_2} = (0, 1, -1)$

**1. Check for Parallelism:**

Compare $\vec{d_1} = (1, 2, 1)$ and $\vec{d_2} = (0, 1, -1)$. Since there is no scalar $k$ such that $\vec{d_1} = k\vec{d_2}$ (the first component of $\vec{d_2}$ is $0$ while $\vec{d_1}$'s is $1$), the direction vectors are not proportional. Therefore, the lines are **not parallel**.

**2. Check for Intersection:**

Set the parametric coordinates of $L_1$ and $L_2$ equal to each other:

$$1 + t = 2 \quad (1)$$

$$1 + 2t = s \quad (2)$$

$$t = 1 - s \quad (3)$$

From equation (1):

$$t = 2 - 1 = 1$$

Substitute $t = 1$ into equation (2):

$$s = 1 + 2(1) = 3$$

Now test $t = 1$ and $s = 3$ in equation (3):

$$1 = 1 - 3 \implies 1 = -2 \quad \text{(Contradiction)}$$

The system is inconsistent, meaning the lines **do not intersect**.

**3. Classification:**

Because $L_1$ and $L_2$ are neither parallel nor intersecting, they are **skew lines** (they lie in different, non-intersecting planes in $\mathbb{R}^3$).
