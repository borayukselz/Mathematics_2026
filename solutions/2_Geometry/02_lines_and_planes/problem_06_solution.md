### Exercise 6. Angle Between Planes

#### Exercise Reminder
Given the planes $\Pi_1: x + y + z = 1$ and $\Pi_2: x - y = 2$, use their normal vectors to decide whether the planes are parallel. If not, compute the angle between them and explain why the normal vectors alone are sufficient for this calculation.

#### Result
The planes $\Pi_1$ and $\Pi_2$ are not parallel; they are perpendicular with an angle of $\theta = 90^\circ$ (or $\frac{\pi}{2}$ radians) between them.

#### Method
A plane $Ax + By + Cz = D$ has normal vector $\vec{n} = (A, B, C)$. Two planes are parallel if and only if $\vec{n}_1$ and $\vec{n}_2$ are scalar multiples of each other. Otherwise, the acute angle $\theta \in [0^\circ, 90^\circ]$ between the planes equals the angle between their normal vectors, given by $\cos\theta = \frac{|\vec{n}_1 \cdot \vec{n}_2|}{\|\vec{n}_1\| \|\vec{n}_2\|}$.

#### Solution
1. Read the normal vectors from the equations of $\Pi_1$ and $\Pi_2$:

$$\Pi_1: x + y + z = 1 \implies \vec{n}_1 = (1, 1, 1)$$

$$\Pi_2: x - y = 2 \implies \vec{n}_2 = (1, -1, 0)$$

2. Check for parallelism: there is no scalar $k \in \mathbb{R}$ such that $(1, 1, 1) = k(1, -1, 0)$ because the third component of $\vec{n}_2$ is $0$ while $\vec{n}_1$ has $1$. Therefore, $\Pi_1$ and $\Pi_2$ are not parallel.

3. Compute the dot product $\vec{n}_1 \cdot \vec{n}_2$ and magnitudes $\|\vec{n}_1\|$, $\|\vec{n}_2\|$:

$$\vec{n}_1 \cdot \vec{n}_2 = (1)(1) + (1)(-1) + (1)(0) = 1 - 1 + 0 = 0$$

$$\|\vec{n}_1\| = \sqrt{1^2 + 1^2 + 1^2} = \sqrt{3}$$

$$\|\vec{n}_2\| = \sqrt{1^2 + (-1)^2 + 0^2} = \sqrt{2}$$

4. Compute the angle $\theta$ between the planes:

$$\cos\theta = \frac{|\vec{n}_1 \cdot \vec{n}_2|}{\|\vec{n}_1\| \|\vec{n}_2\|} = \frac{0}{\sqrt{3}\sqrt{2}} = 0$$

$$\theta = \arccos(0) = 90^\circ = \frac{\pi}{2}$$

5. Why normal vectors alone are sufficient: A normal vector uniquely determines the orientation (tilt) of a plane in 3D space, while the constant term $D$ only shifts the plane parallel to itself without changing its angle. Rotating one plane into the other rotates its normal vector by the exact same angle, so the angle between the planes is completely determined by $\vec{n}_1$ and $\vec{n}_2$.

#### Verification
Since $\vec{n}_1 \cdot \vec{n}_2 = 0$, the normal vectors are orthogonal ($\vec{n}_1 \perp \vec{n}_2$), which confirms the planes meet at a right angle of $90^\circ$.
