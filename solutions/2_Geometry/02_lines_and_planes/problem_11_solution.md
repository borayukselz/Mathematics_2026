### Exercise 11. Plane Containing a Line and a Point

#### Exercise Reminder
Find the equation of the plane containing the line $(x, y, z) = (1, 0, 2) + t(1, 1, -1)$ and the point $P = (0, 2, 1)$. Verify that both the entire line and the point lie in the obtained plane.

#### Result
Plane equation: $x + 2y + 3z - 7 = 0$.

#### Method
A plane containing a line $L: P_0 + t\vec{d}$ and an external point $P$ is spanned by two linearly independent in-plane vectors: the line's direction vector $\vec{d}$ and the connecting vector $\vec{P_0 P} = P - P_0$. Taking their cross product $\vec{n} = \vec{d} \times \vec{P_0 P}$ gives a normal vector to the plane.

#### Solution
1. Extract a base point $P_0$ and direction vector $\vec{d}$ from the line $(x, y, z) = (1, 0, 2) + t(1, 1, -1)$:

$$P_0 = (1, 0, 2), \qquad \vec{d} = (1, 1, -1)$$

2. Construct a second linearly independent vector lying in the plane from $P_0 = (1, 0, 2)$ to $P = (0, 2, 1)$:

$$\vec{P_0 P} = P - P_0 = (0 - 1, 2 - 0, 1 - 2) = (-1, 2, -1)$$

3. Compute the normal vector $\vec{n} = \vec{d} \times \vec{P_0 P}$ component by component:

$$n_x = (1)(-1) - (-1)(2) = -1 + 2 = 1$$

$$n_y = -((1)(-1) - (-1)(-1)) = -(-1 - 1) = 2$$

$$n_z = (1)(2) - (1)(-1) = 2 + 1 = 3$$

$$\vec{n} = (1, 2, 3)$$

4. Write the plane equation using point $P_0 = (1, 0, 2)$ and normal vector $\vec{n} = (1, 2, 3)$:

$$1(x - 1) + 2(y - 0) + 3(z - 2) = 0$$

$$x - 1 + 2y + 3z - 6 = 0$$

$$x + 2y + 3z - 7 = 0$$

#### Verification
1. Substitute $P = (0, 2, 1)$ into $x + 2y + 3z - 7 = 0$:

$$0 + 2(2) + 3(1) - 7 = 4 + 3 - 7 = 0$$

Thus, $P$ lies in the plane.

2. Substitute the general parametric point $(x, y, z) = (1 + t, t, 2 - t)$ of the line into $x + 2y + 3z - 7 = 0$:

$$(1 + t) + 2(t) + 3(2 - t) - 7 = 0$$

$$1 + t + 2t + 6 - 3t - 7 = 0$$

$$0 = 0$$

Because the identity holds for every $t \in \mathbb{R}$, the entire line lies in the plane.
