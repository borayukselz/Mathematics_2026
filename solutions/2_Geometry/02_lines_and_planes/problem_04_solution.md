### Exercise 4. Plane Through Three Points

#### Exercise Reminder
Find the equation of the plane passing through $A = (1, 0, 0)$, $B = (0, 1, 0)$, and $C = (0, 0, 1)$ by constructing two in-plane vectors, taking their cross product, and checking all three points.

#### Result
Plane equation: $x + y + z - 1 = 0$. In-plane vectors: $\vec{AB} = (-1, 1, 0)$ and $\vec{AC} = (-1, 0, 1)$. Normal vector: $\vec{n} = (1, 1, 1)$.

#### Method
Two non-collinear vectors $\vec{AB}$ and $\vec{AC}$ lying in the plane span the plane, and their cross product $\vec{n} = \vec{AB} \times \vec{AC}$ yields a normal vector orthogonal to the plane. Using point $A = (x_0, y_0, z_0)$ and $\vec{n} = (a, b, c)$, the plane equation is $a(x - x_0) + b(y - y_0) + c(z - z_0) = 0$.

#### Solution
1. Construct two vectors lying in the plane starting from $A = (1, 0, 0)$:

$$\vec{AB} = B - A = (0 - 1, 1 - 0, 0 - 0) = (-1, 1, 0)$$

$$\vec{AC} = C - A = (0 - 1, 0 - 0, 1 - 0) = (-1, 0, 1)$$

2. Compute the cross product $\vec{n} = \vec{AB} \times \vec{AC}$ component by component:

$$n_x = (1)(1) - (0)(0) = 1$$

$$n_y = -((-1)(1) - (0)(-1)) = 1$$

$$n_z = (-1)(0) - (1)(-1) = 1$$

$$\vec{n} = (1, 1, 1)$$

3. Substitute point $A = (1, 0, 0)$ and normal vector $\vec{n} = (1, 1, 1)$ into the plane equation:

$$1(x - 1) + 1(y - 0) + 1(z - 0) = 0$$

$$x + y + z - 1 = 0$$

#### Verification
Check orthogonality of $\vec{n}$ with both in-plane vectors:

$$\vec{n} \cdot \vec{AB} = (1)(-1) + (1)(1) + (1)(0) = 0$$

$$\vec{n} \cdot \vec{AC} = (1)(-1) + (1)(0) + (1)(1) = 0$$

Substitute $A = (1, 0, 0)$, $B = (0, 1, 0)$, and $C = (0, 0, 1)$ into $x + y + z - 1 = 0$:

$$1 + 0 + 0 - 1 = 0$$

$$0 + 1 + 0 - 1 = 0$$

$$0 + 0 + 1 - 1 = 0$$

All three points satisfy the plane equation.
