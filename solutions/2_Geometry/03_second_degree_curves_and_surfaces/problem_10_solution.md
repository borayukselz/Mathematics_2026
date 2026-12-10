### Exercise 10. Paraboloids

#### Exercise Reminder

Compare

$$
z = x^2 + y^2
$$

and

$$
z = x^2 - y^2.
$$

For each surface, describe the cross-sections $x = 0$, $y = 0$, and $z = c$, then make a qualitative sketch.

---

#### Solution

**Result.**
- **$z = x^2 + y^2$ (Elliptic / Circular Paraboloid):**
  - **$x = 0$ trace:** $z = y^2$ (upward-opening parabola in the $yz$-plane, vertex $(0, 0, 0)$).
  - **$y = 0$ trace:** $z = x^2$ (upward-opening parabola in the $xz$-plane, vertex $(0, 0, 0)$).
  - **$z = c$ level sets:** Circle $x^2 + y^2 = c$ of radius $\sqrt{c}$ for $c > 0$, single origin point $(0, 0, 0)$ for $c = 0$, and empty $\emptyset$ for $c < 0$.
  - **Global shape:** An upward-opening bowl (cup) with global minimum at $(0, 0, 0)$ lying entirely in the half-space $z \ge 0$.
- **$z = x^2 - y^2$ (Hyperbolic Paraboloid):**
  - **$x = 0$ trace:** $z = -y^2$ (downward-opening parabola in the $yz$-plane, vertex $(0, 0, 0)$).
  - **$y = 0$ trace:** $z = x^2$ (upward-opening parabola in the $xz$-plane, vertex $(0, 0, 0)$).
  - **$z = c$ level sets:** Hyperbola $x^2 - y^2 = c$ opening along the $x$-axis for $c > 0$, pair of intersecting lines $y = \pm x$ for $c = 0$, and hyperbola $y^2 - x^2 = -c$ opening along the $y$-axis for $c < 0$.
  - **Global shape:** A saddle surface (Pringle-chip shape) with a saddle point at $(0, 0, 0)$, curving upward along the $x$-direction and downward along the $y$-direction.

<br>

**Main steps.**

1. **Analyze the cross-sections of $z = x^2 + y^2$ (Circular Paraboloid):**
   - **Vertical trace $x = 0$ (in the $yz$-plane):** Setting $x = 0$ yields

$$
z = y^2, \qquad x = 0,
$$

     which is a standard parabola with vertex $(0, 0, 0)$ opening **upward** along the $+z$-axis.
   - **Vertical trace $y = 0$ (in the $xz$-plane):** Setting $y = 0$ yields

$$
z = x^2, \qquad y = 0,
$$

     which is an identical parabola with vertex $(0, 0, 0)$ opening **upward** along the $+z$-axis.
   - **Horizontal cross-sections $z = c$ (parallel to the $xy$-plane):** Setting $z = c$ gives $x^2 + y^2 = c$:
     - For **$c > 0$:** a **circle** centered at $(0, 0, c)$ with radius $r(c) = \sqrt{c}$, widening smoothly as $c$ increases.
     - For **$c = 0$:** $x^2 + y^2 = 0$, which collapses to the single vertex point $(0, 0, 0)$.
     - For **$c < 0$:** $x^2 + y^2 = c < 0$ has no real solutions, so the cross-section is **empty** ($\emptyset$).
   - **Qualitative sketch description ($z = x^2 + y^2$):** Draw a smooth, rotationally symmetric upward-opening bowl resting at the origin $(0, 0, 0)$, formed by rotating the parabola $z = x^2$ around the $+z$-axis, with horizontal circular rims of radius $\sqrt{c}$ at each height $z = c > 0$.

2. **Analyze the cross-sections of $z = x^2 - y^2$ (Hyperbolic Paraboloid):**
   - **Vertical trace $x = 0$ (in the $yz$-plane):** Setting $x = 0$ yields

$$
z = -y^2, \qquad x = 0,
$$

     which is a parabola with vertex $(0, 0, 0)$ opening **downward** along the $-z$-axis.
   - **Vertical trace $y = 0$ (in the $xz$-plane):** Setting $y = 0$ yields

$$
z = x^2, \qquad y = 0,
$$

     which is a parabola with vertex $(0, 0, 0)$ opening **upward** along the $+z$-axis.
   - **Horizontal cross-sections $z = c$ (parallel to the $xy$-plane):** Setting $z = c$ gives $x^2 - y^2 = c$:
     - For **$c > 0$:** a **hyperbola** $x^2 - y^2 = c$ with vertices at $(\pm\sqrt{c}, 0, c)$ opening left and right along the $x$-direction.
     - For **$c = 0$:** $x^2 - y^2 = 0 \implies (x - y)(x + y) = 0$, giving two **intersecting straight lines** $y = x$ and $y = -x$ in the plane $z = 0$ that cross at $(0, 0, 0)$.
     - For **$c < 0$:** rewriting as $y^2 - x^2 = |c|$ gives a **hyperbola** with vertices at $(0, \pm\sqrt{|c|}, c)$ opening front and back along the $y$-direction.
   - **Qualitative sketch description ($z = x^2 - y^2$):** Draw a three-dimensional saddle centered at $(0, 0, 0)$: along the $x$-axis the surface curves upward like a valley ($z = x^2$), while along the $y$-axis it arches downward like a ridge ($z = -y^2$), so the origin is simultaneously a local minimum in the $x$-direction and a local maximum in the $y$-direction.

3. **Direct side-by-side comparison:**
   - **Sign of $y^2$:** Changing $+y^2$ to $-y^2$ reverses the vertical curvature in the $yz$-plane from upward ($z = y^2$) to downward ($z = -y^2$).
   - **Horizontal slices:** Circular level curves ($x^2 + y^2 = c \ge 0$) turn into hyperbolic level curves ($x^2 - y^2 = c \in \mathbb{R}$) separated by the cross lines $y = \pm x$ at $z = 0$.
   - **Extrema vs. saddle:** $z = x^2 + y^2$ is bounded below ($z \ge 0$) with a global minimum at $(0, 0, 0)$, whereas $z = x^2 - y^2$ takes all real values ($z \in (-\infty, \infty)$) and has a saddle point at $(0, 0, 0)$.

<br>

**Property / method used.** **Coordinate-plane traces and horizontal level-set analysis in $\mathbb{R}^3$:** intersecting $z = f(x, y)$ with $x = 0$, $y = 0$, and $z = c$ reveals principal curvatures along the coordinate axes and distinguishes elliptic paraboloids (same-sign quadratic terms) from hyperbolic paraboloids (opposite-sign quadratic terms).

<br>

**Mathematical verification.** Evaluating both surfaces along the diagonal lines $y = \pm x$ and along the coordinate axes confirms the geometric contrast:
- For $z = x^2 + y^2$: along $y = \pm x$, $z = 2x^2 \ge 0$, confirming the surface stays strictly above the $xy$-plane except at $(0, 0, 0)$.
- For $z = x^2 - y^2$: along $y = \pm x$, $z = x^2 - x^2 = 0$, confirming that two entire straight lines lie flat on the surface inside the plane $z = 0$ while $(1, 0, 1)$ lies above and $(0, 1, -1)$ lies below.
****
