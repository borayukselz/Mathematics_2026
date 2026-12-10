### Exercise 11. Two Similar Surfaces

#### Exercise Reminder

Compare

$$
x^2 + y^2 - z^2 = 1
$$

and

$$
x^2 + y^2 - z^2 = -1.
$$

For several values $z = c$, check whether the cross-section exists and what its radius is. Based on this, describe qualitatively the difference between the surfaces and make sketches.

---

#### Solution

**Result.**
- **$x^2 + y^2 - z^2 = 1$ (Hyperboloid of One Sheet):**
  - **Horizontal cross-sections $z = c$:** A circle $x^2 + y^2 = 1 + c^2$ of radius $r(c) = \sqrt{1 + c^2}$ exists for **all** real heights $c \in \mathbb{R}$, reaching a minimum waist radius $r(0) = 1$ at $z = 0$ and widening without bound as $|c| \to \infty$.
  - **Qualitative shape:** A single, connected, smooth hourglass-shaped tube open at both ends with a narrowest circular neck of radius $1$ in the $xy$-plane.
- **$x^2 + y^2 - z^2 = -1$ (Hyperboloid of Two Sheets):**
  - **Horizontal cross-sections $z = c$:** No real cross-section exists for $|c| < 1$; at $c = \pm 1$, the slice collapses to the two vertex points $(0, 0, \pm 1)$ of radius $r(\pm 1) = 0$; for $|c| > 1$, a circle $x^2 + y^2 = c^2 - 1$ of radius $r(c) = \sqrt{c^2 - 1}$ exists and widens as $|c| \to \infty$.
  - **Qualitative shape:** Two completely disconnected, bowl-like sheets separated by the empty gap $-1 < z < 1$, one opening upward from its vertex at $(0, 0, 1)$ and the other opening downward from its vertex at $(0, 0, -1)$.

<br>

**Main steps.**

1. **Rewrite each surface at height $z = c$ in the circular form $x^2 + y^2 = r(c)^2$:**
   - **Surface 1 ($x^2 + y^2 - z^2 = 1$):**

$$
x^2 + y^2 = 1 + c^2.
$$

   - Since $1 + c^2 \ge 1 > 0$ for every $c \in \mathbb{R}$, a circular slice of radius $r_1(c) = \sqrt{1 + c^2}$ **always exists**.
   - **Surface 2 ($x^2 + y^2 - z^2 = -1$):**

$$
x^2 + y^2 = c^2 - 1.
$$

   - A real circle exists if and only if $c^2 - 1 \ge 0 \iff |c| \ge 1$, in which case its radius is $r_2(c) = \sqrt{c^2 - 1}$; for $|c| < 1$, $c^2 - 1 < 0$ and the slice is **empty** ($\emptyset$).

2. **Evaluate the existence and radius of cross-sections for representative values of $z = c$:**

| Height $z = c$ | Surface 1: $x^2 + y^2 = 1 + c^2$ | Surface 2: $x^2 + y^2 = c^2 - 1$ |
| :--- | :--- | :--- |
| **$c = 0$** | Circle of radius $r_1(0) = \sqrt{1} = 1$ | **Does not exist** ($x^2 + y^2 = -1 < 0$, empty $\emptyset$) |
| **$c = \pm \frac{1}{2}$** | Circle of radius $r_1\left(\pm\frac{1}{2}\right) = \sqrt{\frac{5}{4}} = \frac{\sqrt{5}}{2} \approx 1.12$ | **Does not exist** ($x^2 + y^2 = -\frac{3}{4} < 0$, empty $\emptyset$) |
| **$c = \pm 1$** | Circle of radius $r_1(\pm 1) = \sqrt{2} \approx 1.41$ | **Single point** $(0, 0, \pm 1)$ of radius $r_2(\pm 1) = 0$ |
| **$c = \pm 2$** | Circle of radius $r_1(\pm 2) = \sqrt{5} \approx 2.24$ | Circle of radius $r_2(\pm 2) = \sqrt{3} \approx 1.73$ |
| **$c = \pm 3$** | Circle of radius $r_1(\pm 3) = \sqrt{10} \approx 3.16$ | Circle of radius $r_2(\pm 3) = \sqrt{8} = 2\sqrt{2} \approx 2.83$ |

3. **Describe qualitatively the geometric difference between the two surfaces:**
   - **Connectivity (one piece vs. two pieces):** Because $r_1(c) = \sqrt{1 + c^2} \ge 1$ never vanishes, $x^2 + y^2 - z^2 = 1$ forms **one continuous connected surface** (a hyperboloid of one sheet). Conversely, because $c^2 - 1 < 0$ for $-1 < z < 1$, the plane band between $z = -1$ and $z = 1$ contains zero points of $x^2 + y^2 - z^2 = -1$, splitting it into **two disconnected sheets** (a hyperboloid of two sheets).
   - **Behavior near the origin:** Surface 1 wraps around the $z$-axis at a minimum distance of $1$ unit (the throat circle $x^2 + y^2 = 1$ at $z = 0$), whereas Surface 2 never touches the $xy$-plane and instead intersects the $z$-axis perpendicularly at the two vertices $(0, 0, 1)$ and $(0, 0, -1)$.
   - **Asymptotic cone at large heights:** For large $|c|$, both $\sqrt{1 + c^2} \approx |c|$ and $\sqrt{c^2 - 1} \approx |c|$, so far from the origin both surfaces hug the same asymptotic double cone $x^2 + y^2 = z^2$—Surface 1 from the **outside** ($r_1(c) > |c|$) and Surface 2 from the **inside** ($r_2(c) < |c|$).

4. **Qualitative sketch descriptions:**
   - **Sketch of $x^2 + y^2 - z^2 = 1$ (Hyperboloid of One Sheet):** Draw a vertical, rotationally symmetric hourglass or cooling-tower silhouette centered along the $z$-axis; highlight its narrowest circular waist of radius $1$ in the plane $z = 0$, flaring smoothly outward in both the $+z$ and $-z$ directions with hyperbolic side profiles ($x^2 - z^2 = 1$ in the $xz$-plane).
   - **Sketch of $x^2 + y^2 - z^2 = -1$ (Hyperboloid of Two Sheets):** Draw two separate, symmetric cup-like caps along the $z$-axis with an empty gap between $z = -1$ and $z = 1$: the upper sheet starts at the rounded bottom vertex $(0, 0, 1)$ and opens upward, while the lower sheet starts at the rounded top vertex $(0, 0, -1)$ and opens downward, with hyperbolic side profiles ($z^2 - x^2 = 1$ in the $xz$-plane).

<br>

**Property / method used.** **Horizontal level-set slicing and rotational symmetry around the $z$-axis in $\mathbb{R}^3$:** writing $x^2 + y^2 = f(z)$ determines the domain of valid heights ($f(z) \ge 0$) and the circular cross-section radius $r(z) = \sqrt{f(z)}$ at each height $z$.

<br>

**Mathematical verification.** Taking vertical cross-sections in the $xz$-plane ($y = 0$) confirms the hyperbolic profiles and vertex locations of both surfaces:
- For $x^2 + y^2 - z^2 = 1$ at $y = 0$: $x^2 - z^2 = 1$, a hyperbola opening horizontally with vertices at $(\pm 1, 0, 0)$.
- For $x^2 + y^2 - z^2 = -1$ at $y = 0$: $z^2 - x^2 = 1$, a hyperbola opening vertically with vertices at $(0, 0, \pm 1)$ and no points for $-1 < z < 1$.
