### Exercise 10. Projection of a Point onto a Plane

#### Exercise Reminder
Find the orthogonal projection of $P = (2, 1, 3)$ onto the plane $x + y + z = 3$, and then find the reflection of $P$ across this plane. Check that the midpoint of the segment joining $P$ and its reflection lies on the plane.

#### Result
Orthogonal projection: $P_{\text{proj}} = (1, 0, 2)$. Reflection across the plane: $P' = (0, -1, 1)$. The midpoint $(1, 0, 2)$ lies on the plane $x + y + z = 3$.

#### Method
Construct the line passing through $P$ in the direction of the plane's normal vector $\vec{n}$, given by $\vec{r}(t) = P + t\vec{n}$. Intersecting this line with the plane yields parameter $t_0$ and the orthogonal projection $P_{\text{proj}} = P + t_0\vec{n}$. Since $P_{\text{proj}}$ is the midpoint between $P$ and its reflection $P'$, the reflection is $P' = P + 2t_0\vec{n} = 2P_{\text{proj}} - P$.

#### Solution
1. Read the normal vector of the plane $\Pi: x + y + z = 3$:

$$\vec{n} = (1, 1, 1)$$

2. Write the parametric equation of the line through $P = (2, 1, 3)$ along $\vec{n} = (1, 1, 1)$:

$$x = 2 + t$$

$$y = 1 + t$$

$$z = 3 + t$$

3. Substitute these coordinates into the plane equation $x + y + z = 3$ to find $t_0$:

$$(2 + t) + (1 + t) + (3 + t) = 3$$

$$6 + 3t = 3$$

$$3t = -3$$

$$t_0 = -1$$

4. Compute the orthogonal projection $P_{\text{proj}}$ by substituting $t_0 = -1$ into the line equation:

$$P_{\text{proj}} = (2 + (-1), 1 + (-1), 3 + (-1)) = (1, 0, 2)$$

5. Compute the reflection $P'$ across the plane using $t = 2t_0 = -2$ (or $P' = 2P_{\text{proj}} - P$):

$$P' = (2, 1, 3) + 2(-1)(1, 1, 1) = (2 - 2, 1 - 2, 3 - 2) = (0, -1, 1)$$

#### Verification
1. Check that $P_{\text{proj}} = (1, 0, 2)$ lies on the plane $x + y + z = 3$:

$$1 + 0 + 2 = 3$$

2. Check that the vector $\vec{P_{\text{proj}} P} = (2 - 1, 1 - 0, 3 - 2) = (1, 1, 1)$ is parallel to $\vec{n} = (1, 1, 1)$ (so the projection is orthogonal).

3. Compute the midpoint $M$ of the segment joining $P = (2, 1, 3)$ and its reflection $P' = (0, -1, 1)$:

$$M = \left(\frac{2 + 0}{2}, \frac{1 + (-1)}{2}, \frac{3 + 1}{2}\right) = (1, 0, 2)$$

Substitute $M = (1, 0, 2)$ into $x + y + z = 3$:

$$1 + 0 + 2 = 3$$

The midpoint coincides with $P_{\text{proj}}$ and lies on the plane.
