### Exercise 15. Recognition and Sketch Without a Given Name

#### Exercise Reminder

Consider the two equations:

$$
4x^2 + 9y^2 - 8x + 36y + 4 = 0,
$$

$$
4x^2 + y^2 = z^2.
$$

For the first equation, reduce it to canonical form, recognize the curve, give its most important features, and make a sketch.

For the second equation, do not begin by using a ready-made name for the surface. First describe the cross-sections $z = c$ and the cross-sections by the planes $x = 0$ and $y = 0$, paying attention to the different scales along the axes. Only then identify the surface and make a sketch.

---

#### Solution

> [!TIP]
> **Result.**
> - **First equation ($4x^2 + 9y^2 - 8x + 36y + 4 = 0$):**
>   - **Canonical form:** $\color{#4ade80}{\frac{(x - 1)^2}{9} + \frac{(y + 2)^2}{4} = 1}$.
>   - **Curve recognition:** $\color{#4ade80}{\text{Ellipse}}$ in $\mathbb{R}^2$ centered at $\color{#fbbf24}{C = (1, -2)}$.
>   - **Most important features:** Horizontal semimajor axis $\color{#38bdf8}{a = 3}$, vertical semiminor axis $\color{#38bdf8}{b = 2}$, horizontal vertices at $(-2, -2)$ and $(4, -2)$, vertical co-vertices at $(1, -4)$ and $(1, 0)$, focal distance $c_f = \sqrt{5}$, and foci at $(1 \pm \sqrt{5}, -2)$.
> - **Second equation ($4x^2 + y^2 = z^2$):**
>   - **Horizontal cross-sections $z = c$:** Single point $(0, 0, 0)$ for $c = 0$; **ellipses** $\color{#38bdf8}{\frac{x^2}{(c/2)^2} + \frac{y^2}{c^2} = 1}$ for $c \neq 0$, stretched twice as much along the $y$-axis (semiaxis $|c|$) as along the $x$-axis (semiaxis $\frac{|c|}{2}$).
>   - **Vertical traces:** Pair of steeper lines $\color{#fbbf24}{z = \pm 2x}$ (slope $\pm 2$) in the $xz$-plane ($y = 0$), and pair of $45^\circ$ lines $\color{#fbbf24}{z = \pm y}$ (slope $\pm 1$) in the $yz$-plane ($x = 0$).
>   - **Surface identification:** $\color{#4ade80}{\text{Elliptic double cone}}$ (right elliptic cone) with apex at $(0, 0, 0)$ opening along the $z$-axis.

<br>

**Main steps.**

1. **Reduce the first equation $4x^2 + 9y^2 - 8x + 36y + 4 = 0$ to canonical form:**
   - Group the $x$- and $y$-terms, factor out their leading coefficients, and move $4$ to the right-hand side:

$$
(4x^2 - 8x) + (9y^2 + 36y) = -4 \implies 4(x^2 - 2x) + 9(y^2 + 4y) = -4.
$$

   - Complete the square inside each parenthesis ($x^2 - 2x = (x - 1)^2 - 1$ and $y^2 + 4y = (y + 2)^2 - 4$):

$$
4(x^2 - 2x + 1) + 9(y^2 + 4y + 4) = -4 + 4(1) + 9(4) = 36
$$

$$
4(x - 1)^2 + 9(y + 2)^2 = 36.
$$

   - Divide both sides by $36$ to obtain the canonical form:

$$
\color{#4ade80}{\frac{(x - 1)^2}{9} + \frac{(y + 2)^2}{4} = 1.}
$$

2. **Recognize the first curve, list its key features, and describe its sketch:**
   - **Curve type:** Because both squared terms are positive with distinct denominators ($9 > 4$), the equation defines a shifted $\color{#4ade80}{\text{ellipse}}$.
   - **Center and semiaxes:** Center at $\color{#fbbf24}{C = (1, -2)}$, horizontal semimajor axis $\color{#38bdf8}{a = \sqrt{9} = 3}$, and vertical semiminor axis $\color{#38bdf8}{b = \sqrt{4} = 2}$.
   - **Vertices, co-vertices, and foci:**
     - **Major-axis vertices:** $(1 - 3, -2) = (-2, -2)$ and $(1 + 3, -2) = (4, -2)$.
     - **Minor-axis co-vertices:** $(1, -2 - 2) = (1, -4)$ and $(1, -2 + 2) = (1, 0)$, where the ellipse is tangent to the $x$-axis at $(1, 0)$.
     - **Foci:** $c_f = \sqrt{a^2 - b^2} = \sqrt{9 - 4} = \sqrt{5}$, so $F_1 = (1 - \sqrt{5}, -2)$ and $F_2 = (1 + \sqrt{5}, -2)$.
   - **Sketch description:** Plot the center $(1, -2)$ in the fourth quadrant, mark the four axis endpoints $(-2, -2)$, $(4, -2)$, $(1, -4)$, and $(1, 0)$, and draw a smooth horizontal oval inscribed in $[-2, 4] \times [-4, 0]$ that touches the $x$-axis from below at $(1, 0)$.

3. **Analyze the cross-sections of the second equation $4x^2 + y^2 = z^2$ (before naming the surface):**
   - **Horizontal slices $z = c$ (parallel to the $xy$-plane):**
     - For **$c = 0$:** $4x^2 + y^2 = 0$, whose only real solution is the single origin point $(0, 0, 0)$.
     - For **$c \neq 0$:** Dividing $4x^2 + y^2 = c^2$ by $c^2 > 0$ gives the canonical ellipse

$$
\color{#38bdf8}{\frac{x^2}{(c/2)^2} + \frac{y^2}{c^2} = 1,} \qquad z = c.
$$

   - Thus, every non-zero horizontal cross-section is an **ellipse** centered at $(0, 0, c)$ whose semiaxis along the $y$-axis is $\color{#fbbf24}{b(c) = |c|}$ while its semiaxis along the $x$-axis is half as large, $\color{#fbbf24}{a(c) = \frac{|c|}{2}}$ (aspect ratio $2 : 1$ elongated along $y$), growing linearly with $|c|$.
   - **Vertical slice by $x = 0$ (in the $yz$-plane):** Setting $x = 0$ yields $y^2 = z^2 \implies \color{#fbbf24}{z = \pm y}$, which is a pair of straight lines through $(0, 0, 0)$ with slopes $\pm 1$ ($45^\circ$ opening angle relative to the $z$-axis).
   - **Vertical slice by $y = 0$ (in the $xz$-plane):** Setting $y = 0$ yields $4x^2 = z^2 \implies \color{#fbbf24}{z = \pm 2x}$, which is a pair of steeper straight lines through $(0, 0, 0)$ with slopes $\pm 2$ (narrower opening in the $x$-direction because $x$ is scaled by $2$).

4. **Identify the second surface and describe its sketch:**
   - **Surface identification:** A surface formed by straight generator lines through a single apex $(0, 0, 0)$ whose parallel horizontal cross-sections are similar ellipses scaling linearly with height $|z|$ is an $\color{#4ade80}{\text{elliptic double cone}}$ (with axis along the $z$-axis).
   - **Sketch description:** Draw two symmetric conical nappes meeting at the apex $(0, 0, 0)$ and opening upward ($z > 0$) and downward ($z < 0$); make the cone visibly **narrower** in the $x$-direction (bounded by the steeper lines $z = \pm 2x$) and **twice as wide** in the $y$-direction (bounded by $z = \pm y$), with horizontal elliptical rims of half-width $\frac{|c|}{2}$ along $x$ and half-length $|c|$ along $y$.

<br>

> [!IMPORTANT]
> **Property / method used.** **Completing the square in $\mathbb{R}^2$ and anisotropic level-set/trace analysis in $\mathbb{R}^3$:** completing squares reveals translations and semiaxes of a shifted conic, while comparing $z = c$, $x = 0$, and $y = 0$ slices exposes directional scaling ($2x$ vs. $y$) and identifies an elliptic cone without relying on memorized templates.

<br>

> [!NOTE]
> **Mathematical verification.** Checking representative points on both loci confirms the equations and scaling:
> - **First equation:** Substituting the top co-vertex $(1, 0)$ gives $4(1)^2 + 9(0)^2 - 8(1) + 36(0) + 4 = 4 - 8 + 4 = 0$, and substituting the right vertex $(4, -2)$ gives $4(16) + 9(4) - 8(4) + 36(-2) + 4 = 64 + 36 - 32 - 72 + 4 = 0$.
> - **Second equation:** At height $z = 2$, the $x$-intercept $(1, 0, 2)$ satisfies $4(1)^2 + 0^2 = 4 = 2^2$ (semiaxis $1 = \frac{2}{2}$), while the $y$-intercept $(0, 2, 2)$ satisfies $4(0)^2 + 2^2 = 4 = 2^2$ (semiaxis $2$), confirming the $1 : 2$ directional scale ratio.
