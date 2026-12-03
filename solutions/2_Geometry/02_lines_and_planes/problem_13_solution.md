### Exercise 13. Closest Point on a Plane

#### Exercise Reminder
Find the point on the plane $x + 2y + 2z = 4$ closest to $P = (3, 0, 0)$, give the distance between them, and verify that the segment joining the two points is perpendicular to the plane.

#### Result
Closest point on the plane: $Q = \left(\frac{28}{9}, \frac{2}{9}, \frac{2}{9}\right)$. Distance: $d = \frac{1}{3}$.

#### Method
The closest point $Q$ on a plane $\Pi$ to an external point $P$ is the orthogonal projection of $P$ onto $\Pi$. Construct the normal line through $P$ in the direction of the plane's normal vector $\vec{n}$, intersect it with $\Pi$ to find $Q$, and compute the Euclidean distance $\|P - Q\|$.

#### Solution
1. Read the normal vector of the plane $\Pi: x + 2y + 2z = 4$:

$$\vec{n} = (1, 2, 2)$$

2. Write the parametric equation of the normal line passing through $P = (3, 0, 0)$ along $\vec{n} = (1, 2, 2)$:

$$x = 3 + t$$

$$y = 2t$$

$$z = 2t$$

3. Substitute these parametric coordinates into the plane equation $x + 2y + 2z = 4$ to find $t$:

$$(3 + t) + 2(2t) + 2(2t) = 4$$

$$3 + t + 4t + 4t = 4$$

$$3 + 9t = 4$$

$$9t = 1 \implies t = \frac{1}{9}$$

4. Substitute $t = \frac{1}{9}$ back into the line equation to find the closest point $Q$:

$$Q = \left(3 + \frac{1}{9}, 2\left(\frac{1}{9}\right), 2\left(\frac{1}{9}\right)\right) = \left(\frac{28}{9}, \frac{2}{9}, \frac{2}{9}\right)$$

5. Compute the distance $d$ from $P = (3, 0, 0)$ to $Q = \left(\frac{28}{9}, \frac{2}{9}, \frac{2}{9}\right)$:

$$\vec{PQ} = Q - P = \left(\frac{28}{9} - 3, \frac{2}{9} - 0, \frac{2}{9} - 0\right) = \left(\frac{1}{9}, \frac{2}{9}, \frac{2}{9}\right)$$

$$d = \|\vec{PQ}\| = \sqrt{\left(\frac{1}{9}\right)^2 + \left(\frac{2}{9}\right)^2 + \left(\frac{2}{9}\right)^2} = \sqrt{\frac{1 + 4 + 4}{81}} = \sqrt{\frac{9}{81}} = \frac{3}{9} = \frac{1}{3}$$

#### Verification
1. Check that $Q = \left(\frac{28}{9}, \frac{2}{9}, \frac{2}{9}\right)$ lies on the plane $x + 2y + 2z = 4$:

$$\frac{28}{9} + 2\left(\frac{2}{9}\right) + 2\left(\frac{2}{9}\right) = \frac{28 + 4 + 4}{9} = \frac{36}{9} = 4$$

2. Check that the segment vector $\vec{PQ}$ is parallel to $\vec{n} = (1, 2, 2)$, meaning the segment is perpendicular to the plane:

$$\vec{PQ} = \left(\frac{1}{9}, \frac{2}{9}, \frac{2}{9}\right) = \frac{1}{9}(1, 2, 2) = \frac{1}{9}\vec{n}$$

3. Cross-check the distance using the point-to-plane distance formula:

$$d = \frac{|1(3) + 2(0) + 2(0) - 4|}{\sqrt{1^2 + 2^2 + 2^2}} = \frac{|3 - 4|}{\sqrt{9}} = \frac{1}{3}$$

All conditions are verified.
