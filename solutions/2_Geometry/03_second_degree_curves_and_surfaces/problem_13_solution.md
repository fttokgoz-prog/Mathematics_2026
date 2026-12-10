
# Exercise 13. Intersection of a Sphere and a Plane

## Question

Given the sphere:

$$
x^2+y^2+z^2=25
$$

and the plane z = 3, find the equation of the intersection curve and its radius. Then describe what happens for z = c depending on c.

---

## Solution

### Step 1: Identify the sphere

The given equation is:

$$
x^2+y^2+z^2=25
$$

The standard form of a sphere is:

$$
(x-a)^2+(y-b)^2+(z-c)^2=r^2
$$

Comparing both equations:

- Center: (0, 0, 0)
- Radius: r = √25 = 5

Therefore, the sphere is centered at the origin with radius 5.

### Step 2: Find the intersection with the plane z = 3

We substitute z = 3 into the sphere equation:

$$
x^2+y^2+3^2=25
$$

Simplifying:

$$
x^2+y^2+9=25
$$

$$
x^2+y^2=16
$$

This equation represents a circle in the plane z = 3.

### Step 3: Find the radius of the intersection circle

The standard equation of a circle is:

$$
x^2+y^2=r^2
$$

Comparing the equations:

$$
r^2=16
$$

$$
r=\sqrt{16}=4
$$

Important features:

- Intersection curve: Circle
- Plane: z = 3
- Center: (0, 0, 3)
- Radius: 4

**Conclusion:**

The intersection of the sphere and the plane z = 3 is a circle with radius 4 and center (0, 0, 3).

### Step 4: Analyze the cross-sections z = c

Now we replace z with a general constant c:

$$
x^2+y^2+c^2=25
$$

Rearranging:

$$
x^2+y^2=25-c^2
$$

This equation describes the intersection between the sphere and a horizontal plane z = c.

The radius of the circle is:

$$
r=\sqrt{25-c^2}
$$

There are three possible cases:

**Case 1: |c| < 5**

$$
25-c^2>0
$$

The intersection is a circle with positive radius:

$$
r=\sqrt{25-c^2}
$$

**Case 2: |c| = 5**

$$
25-c^2=0
$$

The intersection consists of a single point.

These points are:

$$
(0,0,5),\quad (0,0,-5)
$$

**Case 3: |c| > 5**

$$
25-c^2<0
$$

There are no real solutions because the sum of two squares cannot be negative.

Therefore, the plane does not intersect the sphere.

### Step 5: Describe the sketch

The sphere has its center at the origin and radius 5.

The plane z = 3 cuts through the upper part of the sphere, creating a circular intersection.

The radius of the intersection circle is 4.

As the horizontal plane moves closer to the top or bottom of the sphere, the intersection circle becomes smaller.

**Sketch:**

A sphere centered at the origin with a horizontal plane at z = 3. The intersection is a circle of radius 4.

---

## Final Conclusion

The intersection of the sphere and the plane z = 3 is:

$$
\boxed{x^2+y^2=16}
$$

The radius of the intersection circle is:

$$
\boxed{r=4}
$$

For a general plane z = c:

$$
x^2+y^2=25-c^2
$$

- If |c| < 5, the intersection is a circle.
- If |c| = 5, the intersection is a single point.
- If |c| > 5, there is no real intersection.

The radius decreases as the plane moves away from the center of the sphere towards either end.
