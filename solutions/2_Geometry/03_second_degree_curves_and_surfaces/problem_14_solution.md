### Exercise 14. Cone and Cylinder

#### Exercise Reminder

Compare

$$
x^2 + y^2 = z^2
$$

and

$$
x^2 + y^2 = 4.
$$

For each surface, describe the cross-sections $z = c$, $x = 0$, and $y = 0$, make a sketch, and explain why the radius of the cross-section depends on $z$ in the first case but is constant in the second.

---

#### Solution

**Result.**
- **$x^2 + y^2 = z^2$ (Right Circular Double Cone):**
  - **$z = c$ cross-sections:** Circle $x^2 + y^2 = c^2$ of radius $r(c) = |c|$ for $c \neq 0$, and single apex point $(0, 0, 0)$ for $c = 0$.
  - **$x = 0$ trace:** Pair of intersecting lines $z = \pm y$ in the $yz$-plane.
  - **$y = 0$ trace:** Pair of intersecting lines $z = \pm x$ in the $xz$-plane.
  - **Shape:** Double cone with apex at $(0, 0, 0)$ expanding linearly upward and downward along the $z$-axis.
- **$x^2 + y^2 = 4$ (Right Circular Cylinder):**
  - **$z = c$ cross-sections:** Circle $x^2 + y^2 = 4$ of constant radius $r(c) = 2$ for every $c \in \mathbb{R}$.
  - **$x = 0$ trace:** Pair of parallel vertical lines $y = \pm 2$ in the $yz$-plane.
  - **$y = 0$ trace:** Pair of parallel vertical lines $x = \pm 2$ in the $xz$-plane.
  - **Shape:** Infinite vertical tube of constant radius $2$ centered along the $z$-axis.
- **Why the radius depends on $z$ in the cone but is constant in the cylinder:** In $x^2 + y^2 = z^2$, the variable $z$ explicitly couples to the radial distance $\sqrt{x^2 + y^2} = |z|$ so the cross-section grows linearly with $|z|$; in $x^2 + y^2 = 4$, $z$ does not appear in the equation (coefficient $0$), making the surface translationally invariant along the $z$-axis with fixed radius $2$.

<br>

**Main steps.**

1. **Analyze the cross-sections and sketch of $x^2 + y^2 = z^2$ (Double Cone):**
   - **Horizontal cross-sections $z = c$:** Substituting $z = c$ gives $x^2 + y^2 = c^2$. For $c \neq 0$, this is a **circle** centered at $(0, 0, c)$ with radius $r(c) = \sqrt{c^2} = |c|$; at $c = 0$, it collapses to the single apex point $(0, 0, 0)$.
   - **Vertical trace $x = 0$ (in the $yz$-plane):** Setting $x = 0$ gives $y^2 = z^2 \implies z = \pm y$, which is a pair of perpendicular lines intersecting at $(0, 0, 0)$ at $45^\circ$ angles to the axes.
   - **Vertical trace $y = 0$ (in the $xz$-plane):** Setting $y = 0$ gives $x^2 = z^2 \implies z = \pm x$, again a pair of perpendicular lines intersecting at $(0, 0, 0)$.
   - **Sketch description:** Draw two symmetric conical nappes meeting point-to-point at the vertex $(0, 0, 0)$ along the $z$-axis, bounded by straight diagonal generator lines at $45^\circ$ and horizontal circular cross-sections whose radii widen linearly with $|z|$.

2. **Analyze the cross-sections and sketch of $x^2 + y^2 = 4$ (Circular Cylinder):**
   - **Horizontal cross-sections $z = c$:** Substituting $z = c$ leaves $x^2 + y^2 = 4$ unchanged, which is a **circle** centered at $(0, 0, c)$ with constant radius $r(c) = \sqrt{4} = 2$ for every $c \in \mathbb{R}$.
   - **Vertical trace $x = 0$ (in the $yz$-plane):** Setting $x = 0$ gives $y^2 = 4 \implies y = \pm 2$, a pair of parallel vertical lines spaced $4$ units apart.
   - **Vertical trace $y = 0$ (in the $xz$-plane):** Setting $y = 0$ gives $x^2 = 4 \implies x = \pm 2$, a pair of parallel vertical lines spaced $4$ units apart.
   - **Sketch description:** Draw a vertical hollow cylinder centered on the $z$-axis with straight vertical side walls at distance $2$ from the axis and congruent horizontal circles of radius $2$ at every height $z = c$.

3. **Explain why the radius depends on $z$ in $x^2 + y^2 = z^2$ but is constant in $x^2 + y^2 = 4$:**
   - **Linear radial coupling in the cone:** Rewriting $x^2 + y^2 = z^2$ in terms of the radial distance $\rho = \sqrt{x^2 + y^2}$ from the $z$-axis gives $\rho = |z|$. Because $z$ appears directly on the right-hand side, moving away from the plane $z = 0$ forces the horizontal distance from the $z$-axis to scale proportionally to $|z|$ ($r(z) = |z|$).
   - **Translational invariance in the cylinder:** In $x^2 + y^2 = 4$, the coordinate $z$ is absent ($x^2 + y^2 + 0 \cdot z^2 = 4$). Thus, if $(x, y, z_0)$ lies on the surface, then $(x, y, z)$ lies on the surface for **every** $z \in \mathbb{R}$—geometrically, translating the base circle $x^2 + y^2 = 4$ vertically along the $z$-axis preserves its radius $r = 2$ at every height.

<br>

**Property / method used.** **Cylindrical radial projection $\rho = \sqrt{x^2 + y^2}$ and coordinate-trace analysis in $\mathbb{R}^3$:** expressing a rotationally symmetric surface as $\rho = f(z)$ distinguishes a linear cone ($\rho = |z|$) from a $z$-invariant cylinder ($\rho = 2$).

<br>

**Mathematical verification.** Checking the cross-sections at $z = 0$ and $z = \pm 3$ confirms the difference in radial scaling:
- For $x^2 + y^2 = z^2$: at $z = 0$, $x^2 + y^2 = 0 \implies r = 0$ (apex); at $z = \pm 3$, $x^2 + y^2 = 9 \implies r = 3$.
- For $x^2 + y^2 = 4$: at both $z = 0$ and $z = \pm 3$, $x^2 + y^2 = 4 \implies r = 2$.
