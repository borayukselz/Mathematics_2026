### Exercise 5. Relative Position of Two Lines

#### Exercise Reminder
Analyze the relative position of $L_1: (x, y, z) = (1, 1, 0) + t(1, 2, 1)$ and $L_2: (x, y, z) = (2, 0, 1) + s(0, 1, -1)$. If they intersect, find the intersection point; otherwise, determine whether they are parallel or skew and justify the classification.

#### Result
The lines $L_1$ and $L_2$ are skew lines (neither parallel nor intersecting).

#### Method
First compare the direction vectors $\vec{d}_1$ and $\vec{d}_2$ for scalar proportionality to test parallelism. If they are not parallel, equate the parametric coordinates $(x, y, z)$ of both lines to form a linear system in parameters $t$ and $s$; if the system has no consistent solution, the lines do not intersect and are classified as skew.

#### Solution
1. Identify the base points and direction vectors of $L_1$ and $L_2$:

$$L_1: P_1 = (1, 1, 0), \qquad \vec{d}_1 = (1, 2, 1)$$

$$L_2: P_2 = (2, 0, 1), \qquad \vec{d}_2 = (0, 1, -1)$$

2. Check for parallelism: suppose $\vec{d}_1 = k\vec{d}_2$ for some scalar $k \in \mathbb{R}$. Comparing the first components gives:

$$1 = k \cdot 0 = 0$$

This is impossible, so $\vec{d}_1$ and $\vec{d}_2$ are not scalar multiples of each other. Therefore, $L_1$ and $L_2$ are not parallel.

3. Check for intersection by equating the parametric coordinates of $L_1$ and $L_2$:

$$1 + t = 2$$

$$1 + 2t = s$$

$$0 + t = 1 - s$$

4. Solve for $t$ from the first equation and $s$ from the second equation:

$$1 + t = 2 \implies t = 1$$

$$s = 1 + 2(1) = 3$$

5. Substitute $t = 1$ and $s = 3$ into the third equation to test consistency:

$$1 = 1 - 3$$

$$1 = -2$$

Since $1 = -2$ is a contradiction, the system is inconsistent and the lines do not intersect. Because $L_1$ and $L_2$ are neither parallel nor intersecting, they are skew lines.

#### Verification
Evaluate $L_1$ at $t = 1$ and $L_2$ at $s = 3$:

$$L_1(1) = (1, 1, 0) + 1(1, 2, 1) = (2, 3, 1)$$

$$L_2(3) = (2, 0, 1) + 3(0, 1, -1) = (2, 3, -2)$$

While the $x$ and $y$ coordinates match at $(t, s) = (1, 3)$, the $z$ coordinates differ ($1 \neq -2$), confirming that the lines pass over/under each other without intersecting and are skew.
