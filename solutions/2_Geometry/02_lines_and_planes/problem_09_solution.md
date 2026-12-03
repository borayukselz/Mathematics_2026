### Exercise 9. Distances

#### Exercise Reminder
Compute the distance from $P = (2, 3)$ to the line $3x + 4y - 10 = 0$ and the distance from $Q = (2, -1, 3)$ to the plane $2x - 2y + z - 4 = 0$. Compare the two formulas and explain their common connection with the normal direction.

#### Result
1. Distance from $P = (2, 3)$ to the line $3x + 4y - 10 = 0$: $d_1 = \frac{8}{5} = 1.6$.
2. Distance from $Q = (2, -1, 3)$ to the plane $2x - 2y + z - 4 = 0$: $d_2 = \frac{5}{3}$.

#### Method
Use the orthogonal projection distance formulas in $\mathbb{R}^2$ and $\mathbb{R}^3$:
- In $\mathbb{R}^2$, the distance from $(x_0, y_0)$ to $Ax + By + C = 0$ is $d = \frac{|Ax_0 + By_0 + C|}{\sqrt{A^2 + B^2}}$.
- In $\mathbb{R}^3$, the distance from $(x_0, y_0, z_0)$ to $Ax + By + Cz + D = 0$ is $d = \frac{|Ax_0 + By_0 + Cz_0 + D|}{\sqrt{A^2 + B^2 + C^2}}$.

#### Solution
1. Distance from $P = (2, 3)$ to the line $3x + 4y - 10 = 0$ (where $A = 3$, $B = 4$, $C = -10$):

$$d_1 = \frac{|3(2) + 4(3) - 10|}{\sqrt{3^2 + 4^2}}$$

$$d_1 = \frac{|6 + 12 - 10|}{\sqrt{9 + 16}} = \frac{|8|}{\sqrt{25}} = \frac{8}{5}$$

2. Distance from $Q = (2, -1, 3)$ to the plane $2x - 2y + z - 4 = 0$ (where $A = 2$, $B = -2$, $C = 1$, $D = -4$):

$$d_2 = \frac{|2(2) - 2(-1) + 1(3) - 4|}{\sqrt{2^2 + (-2)^2 + 1^2}}$$

$$d_2 = \frac{|4 + 2 + 3 - 4|}{\sqrt{4 + 4 + 1}} = \frac{|5|}{\sqrt{9}} = \frac{5}{3}$$

3. Comparison and connection with the normal direction: Both formulas have the exact same geometric origin—measuring the length of the orthogonal projection of a displacement vector $\vec{X_0 P}$ (from any point $X_0$ on the line or plane to the external point $P$) onto the unit normal vector $\hat{n} = \frac{\vec{n}}{\|\vec{n}\|}$:

$$d = \left|\vec{X_0 P} \cdot \frac{\vec{n}}{\|\vec{n}\|}\right|$$

In 2D, $\vec{n} = (A, B)$ is perpendicular to the line; in 3D, $\vec{n} = (A, B, C)$ is perpendicular to the plane. Evaluating the linear equation at the point gives $\vec{n} \cdot \vec{X_0 P}$, and dividing by $\|\vec{n}\|$ normalizes the direction so the result is the true Euclidean perpendicular distance.

#### Verification
1. For the 2D line, a unit normal vector is $\hat{n}_1 = \left(\frac{3}{5}, \frac{4}{5}\right)$. Moving from $P = (2, 3)$ by $-\frac{8}{5}\hat{n}_1$ gives the foot of the perpendicular:

$$F_1 = (2, 3) - \frac{8}{5}\left(\frac{3}{5}, \frac{4}{5}\right) = \left(\frac{26}{25}, \frac{43}{25}\right)$$

Checking $F_1$ in the line equation: $3\left(\frac{26}{25}\right) + 4\left(\frac{43}{25}\right) - 10 = \frac{78 + 172 - 250}{25} = 0$.

2. For the 3D plane, a unit normal vector is $\hat{n}_2 = \left(\frac{2}{3}, -\frac{2}{3}, \frac{1}{3}\right)$. Moving from $Q = (2, -1, 3)$ by $-\frac{5}{3}\hat{n}_2$ gives:

$$F_2 = (2, -1, 3) - \frac{5}{3}\left(\frac{2}{3}, -\frac{2}{3}, \frac{1}{3}\right) = \left(\frac{8}{9}, \frac{1}{9}, \frac{22}{9}\right)$$

Checking $F_2$ in the plane equation: $2\left(\frac{8}{9}\right) - 2\left(\frac{1}{9}\right) + \frac{22}{9} - 4 = \frac{16 - 2 + 22 - 36}{9} = 0$. Both distances are confirmed.
