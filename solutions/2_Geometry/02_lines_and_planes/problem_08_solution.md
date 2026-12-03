### Exercise 8. Intersection Point of a Line and a Plane

#### Exercise Reminder
Find the intersection point of the line $(x, y, z) = (1, 0, 2) + t(1, 2, -1)$ with the plane $x + y + z = 4$, and verify the result by substituting it into both descriptions.

#### Result
The line intersects the plane at the unique point $P = \left(\frac{3}{2}, 1, \frac{3}{2}\right)$ (corresponding to parameter $t = \frac{1}{2}$).

#### Method
Write the parametric coordinates $(x(t), y(t), z(t))$ of the line and substitute them into the Cartesian equation of the plane $Ax + By + Cz = D$. Solving the resulting linear equation for $t$ yields the parameter value at the intersection, which is then substituted back into the line equation to obtain the point.

#### Solution
1. Express the line $(x, y, z) = (1, 0, 2) + t(1, 2, -1)$ in parametric form:

$$x = 1 + t$$

$$y = 2t$$

$$z = 2 - t$$

2. Substitute $x$, $y$, and $z$ into the plane equation $x + y + z = 4$:

$$(1 + t) + (2t) + (2 - t) = 4$$

3. Combine like terms and solve for $t$:

$$3 + 2t = 4$$

$$2t = 1$$

$$t = \frac{1}{2}$$

4. Substitute $t = \frac{1}{2}$ back into the parametric equations of the line to find the intersection point:

$$x = 1 + \frac{1}{2} = \frac{3}{2}$$

$$y = 2\left(\frac{1}{2}\right) = 1$$

$$z = 2 - \frac{1}{2} = \frac{3}{2}$$

Thus, the intersection point is $P = \left(\frac{3}{2}, 1, \frac{3}{2}\right)$.

#### Verification
1. Check in the plane equation $x + y + z = 4$:

$$\frac{3}{2} + 1 + \frac{3}{2} = 3 + 1 = 4$$

2. Check in the line equation $(x, y, z) = (1, 0, 2) + t(1, 2, -1)$ at $t = \frac{1}{2}$:

$$(1, 0, 2) + \frac{1}{2}(1, 2, -1) = \left(1 + \frac{1}{2}, 0 + 1, 2 - \frac{1}{2}\right) = \left(\frac{3}{2}, 1, \frac{3}{2}\right)$$

Both descriptions are satisfied at $P = \left(\frac{3}{2}, 1, \frac{3}{2}\right)$.
