
# Exercise 11. Two Similar Surfaces

## Question

Compare the following surfaces:

$$
x^2+y^2-z^2=1
$$

and

$$
x^2+y^2-z^2=-1
$$

For several values z = c, check whether the cross-section exists and what its radius is. Based on this, describe qualitatively the difference between the surfaces and make sketches.

---

## Solution

### Part 1: Analyze the first surface

Given equation:

$$
x^2+y^2-z^2=1
$$

### Step 1: Find the cross-section at z = c

We substitute z = c into the equation:

$$
x^2+y^2-c^2=1
$$

Rearranging:

$$
x^2+y^2=1+c^2
$$

This equation represents a circle.

Its radius is:

$$
r=\sqrt{1+c^2}
$$

Since 1 + c² is always positive, the cross-section exists for every real value of c.

### Step 2: Check several values of c

**Case 1: c = 0**

$$
x^2+y^2=1
$$

$$
r=\sqrt{1}=1
$$

The radius is 1.

**Case 2: c = 1**

$$
x^2+y^2=2
$$

$$
r=\sqrt{2}
$$

The radius is √2.

**Case 3: c = 2**

$$
x^2+y^2=5
$$

$$
r=\sqrt{5}
$$

The radius is √5.

**Case 4: c = -2**

$$
x^2+y^2=5
$$

$$
r=\sqrt{5}
$$

The radius is also √5.

### Step 3: Describe the first surface

Important features:

- Surface: Hyperboloid of one sheet
- Axis: Z-axis
- Cross-sections: Circles
- Minimum radius: 1
- Minimum radius occurs at z = 0
- The radius increases as |z| increases.

**Sketch:**

A connected three-dimensional surface with a narrow middle section at z = 0, becoming wider in both upward and downward directions.

**Conclusion:**

The first equation represents a hyperboloid of one sheet because circular cross-sections exist for every real value of z.

---

### Part 2: Analyze the second surface

Given equation:

$$
x^2+y^2-z^2=-1
$$

### Step 1: Find the cross-section at z = c

We substitute z = c:

$$
x^2+y^2-c^2=-1
$$

Rearranging:

$$
x^2+y^2=c^2-1
$$

This equation represents a circle only when the right-hand side is non-negative.

Therefore:

$$
c^2-1\geq 0
$$

$$
c^2\geq 1
$$

$$
|c|\geq 1
$$

The radius is:

$$
r=\sqrt{c^2-1}
$$

### Step 2: Check several values of c

**Case 1: c = 0**

$$
x^2+y^2=-1
$$

There are no real solutions because the sum of two squares cannot be negative.

**Case 2: c = 1**

$$
x^2+y^2=0
$$

$$
r=0
$$

The cross-section is a single point at the origin of the XY-plane.

**Case 3: c = 2**

$$
x^2+y^2=3
$$

$$
r=\sqrt{3}
$$

The cross-section is a circle with radius √3.

**Case 4: c = -2**

$$
x^2+y^2=3
$$

$$
r=\sqrt{3}
$$

The cross-section is also a circle with radius √3.

### Step 3: Describe the second surface

Important features:

- Surface: Hyperboloid of two sheets
- Axis: Z-axis
- Cross-sections: Circles for |c| > 1
- Boundary points: z = 1 and z = -1
- No real cross-sections for |c| < 1
- The radius increases as |z| increases beyond 1.

**Sketch:**

Two separate parts of a three-dimensional surface, one above z = 1 and the other below z = -1. Both parts become wider as they move away from the center.

**Conclusion:**

The second equation represents a hyperboloid of two sheets because there are no real cross-sections between z = -1 and z = 1.

---

### Part 3: Compare the two surfaces

The main difference between the surfaces is the existence of their horizontal cross-sections.

**First surface:**

$$
x^2+y^2-z^2=1
$$

- Circular cross-sections exist for every real value of z.
- The smallest circle has radius 1 at z = 0.
- The surface is connected.
- It represents a hyperboloid of one sheet.

**Second surface:**

$$
x^2+y^2-z^2=-1
$$

- Circular cross-sections exist only when |z| > 1.
- At z = ±1, the cross-section is a single point.
- There are no real cross-sections when |z| < 1.
- The surface consists of two separate parts.
- It represents a hyperboloid of two sheets.

---

## Final Conclusion

The first equation represents a hyperboloid of one sheet:

$$
x^2+y^2-z^2=1
$$

Its circular cross-sections exist for every real value of z, with radius:

$$
r=\sqrt{1+z^2}
$$

The second equation represents a hyperboloid of two sheets:

$$
x^2+y^2-z^2=-1
$$

Its circular cross-sections exist only when |z| ≥ 1, with radius:

$$
r=\sqrt{z^2-1}
$$

The main difference is that the first surface is connected, while the second surface consists of two separate parts.
