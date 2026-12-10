
# Exercise 15. Recognition and Sketch Without a Given Name

## Question

Consider the two equations:

$$
4x^2+9y^2-8x+36y+4=0
$$

$$
4x^2+y^2=z^2
$$

For the first equation, reduce it to canonical form, recognize the curve, give its most important features, and make a sketch.

For the second equation, first describe the cross-sections z = c, x = 0, and y = 0, paying attention to the different scales along the axes. Then identify the surface and make a sketch.

---

## Solution

### Part 1: Analyze the First Equation

Given equation:

$$
4x^2+9y^2-8x+36y+4=0
$$

### Step 1: Group the terms

First, we group the terms containing x and y:

$$
4(x^2-2x)+9(y^2+4y)+4=0
$$

### Step 2: Complete the square

For the x terms:

$$
\left(\frac{-2}{2}\right)^2=1
$$

For the y terms:

$$
\left(\frac{4}{2}\right)^2=4
$$

We complete the square:

$$
4(x^2-2x+1)+9(y^2+4y+4)
$$

$$
+4-4-36=0
$$

Rewriting as perfect squares:

$$
4(x-1)^2+9(y+2)^2=36
$$

### Step 3: Convert to canonical form

We divide both sides by 36:

$$
\boxed{
\frac{(x-1)^2}{9}+
\frac{(y+2)^2}{4}=1
}
$$

This is the canonical form of an ellipse.

### Step 4: Find the important features

The standard form of an ellipse is:

$$
\frac{(x-h)^2}{a^2}+
\frac{(y-k)^2}{b^2}=1
$$

Comparing both equations:

$$
h=1,\quad k=-2
$$

$$
a^2=9 \Rightarrow a=3
$$

$$
b^2=4 \Rightarrow b=2
$$

Important features:

- Curve: Ellipse
- Center: (1, -2)
- Horizontal semi-axis: 3
- Vertical semi-axis: 2
- Major axis length: 6
- Minor axis length: 4
- Major axis: Horizontal

The vertices are:

$$
(-2,-2),\quad (4,-2)
$$

The endpoints of the minor axis are:

$$
(1,0),\quad (1,-4)
$$

### Step 5: Describe the sketch

The ellipse is centered at (1, -2).

It extends:

- 3 units to the left and right from the center.
- 2 units up and down from the center.

The ellipse is stretched more along the X-axis.

**Sketch:**

A horizontally stretched ellipse centered at (1, -2), passing through the four endpoints of its major and minor axes.

**Conclusion:**

The first equation represents a shifted ellipse because both squared variables have positive coefficients and different denominators.

---

### Part 2: Analyze the Second Equation

Given equation:

$$
4x^2+y^2=z^2
$$

### Step 1: Find the cross-section when z = c

We substitute z = c into the equation:

$$
4x^2+y^2=c^2
$$

We divide by c² for c ≠ 0:

$$
\frac{x^2}{c^2/4}+
\frac{y^2}{c^2}=1
$$

This represents an ellipse.

Its semi-axis lengths are:

$$
a_x=\frac{|c|}{2}
$$

$$
a_y=|c|
$$

Important observations:

- If c = 0, the cross-section is a single point at the origin.
- If c ≠ 0, the cross-section is an ellipse.
- The ellipse is stretched more along the Y-axis.
- Both semi-axis lengths increase as |c| increases.

### Step 2: Find the cross-section when x = 0

We substitute x = 0:

$$
4(0)^2+y^2=z^2
$$

$$
y^2=z^2
$$

Taking the square root:

$$
y=\pm z
$$

This represents two straight lines in the YZ-plane.

### Step 3: Find the cross-section when y = 0

We substitute y = 0:

$$
4x^2+(0)^2=z^2
$$

$$
4x^2=z^2
$$

Taking the square root:

$$
z=\pm 2x
$$

This represents two straight lines in the XZ-plane.

The slopes are different from those in the YZ-plane because the coefficient of x² is 4.

### Step 4: Identify the surface

Based on the cross-sections, we can identify the surface.

Important features:

- Surface: Elliptic double cone
- Vertex: (0, 0, 0)
- Axis: Z-axis
- Horizontal cross-sections: Ellipses
- Vertical cross-sections: Two intersecting straight lines
- X semi-axis of each horizontal section: |c|/2
- Y semi-axis of each horizontal section: |c|

The surface opens in both positive and negative Z directions.

### Step 5: Explain the different scales along the axes

The equation is:

$$
4x^2+y^2=z^2
$$

The coefficient of x² is 4, while the coefficient of y² is 1.

Therefore, the horizontal cross-sections have different semi-axis lengths:

$$
a_x=\frac{|c|}{2}
$$

$$
a_y=|c|
$$

This means that the surface is wider along the Y-axis than along the X-axis.

**Sketch:**

An elliptic double cone with its vertex at the origin, opening upward and downward along the Z-axis. Its horizontal cross-sections are ellipses, wider along the Y-axis.

**Conclusion:**

The second equation describes an elliptic double cone because its horizontal cross-sections are ellipses and its vertical cross-sections are pairs of straight lines.

---

## Final Comparison

| Feature | First Equation | Second Equation |
|---|---|---|
| Surface | Ellipse | Elliptic double cone |
| Center / Vertex | (1, -2) | (0, 0, 0) |
| Main orientation | Horizontal | Z-axis |
| Cross-sections | Ellipse | Ellipses |
| Important property | Shifted center | Different scales along X and Y |

## Final Conclusion

The first equation represents a shifted ellipse with center (1, -2), horizontal semi-axis 3, and vertical semi-axis 2.

The second equation represents an elliptic double cone with vertex at the origin and axis along the Z-axis.

Its horizontal cross-sections are ellipses with different semi-axis lengths, while its vertical cross-sections are pairs of straight lines.

The coefficients of the squared variables determine the different scales and orientation of the surfaces.
