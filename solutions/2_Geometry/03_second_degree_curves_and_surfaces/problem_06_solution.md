
# Exercise 6. Shifted Ellipse

## Question

Reduce the following equation to canonical form:

$$
4x^2+9y^2-16x+18y-11=0
$$

Give the center and semi-axis lengths. Check that substituting the coordinates of the center into the left-hand side gives a value consistent with the form you obtained.

---

## Solution

### Step 1: Group the terms

First, we group the terms containing x and y:

$$
4(x^2-4x)+9(y^2+2y)-11=0
$$

### Step 2: Complete the square

For the x terms, we take half of the coefficient of x and square it:

$$
\left(\frac{-4}{2}\right)^2=4
$$

For the y terms:

$$
\left(\frac{2}{2}\right)^2=1
$$

We complete the square inside both parentheses:

$$
4(x^2-4x+4)+9(y^2+2y+1)-11
$$

Since we added 4 and 1 inside the parentheses, we must also account for their coefficients:

$$
4(x-2)^2+9(y+1)^2-16-9-11=0
$$

Simplifying:

$$
4(x-2)^2+9(y+1)^2=36
$$

### Step 3: Convert to canonical form

We divide both sides by 36:

$$
\frac{4(x-2)^2}{36}+
\frac{9(y+1)^2}{36}=1
$$

Simplifying the denominators:

$$
\boxed{
\frac{(x-2)^2}{9}+
\frac{(y+1)^2}{4}=1
}
$$

This is the canonical form of the ellipse.

### Step 4: Find the center and semi-axis lengths

The standard form of a shifted ellipse is:

$$
\frac{(x-h)^2}{a^2}+
\frac{(y-k)^2}{b^2}=1
$$

Comparing both equations:

$$
h=2,\quad k=-1
$$

$$
a^2=9 \Rightarrow a=3
$$

$$
b^2=4 \Rightarrow b=2
$$

Important features:

- Center: (2, -1)
- Horizontal semi-axis: 3
- Vertical semi-axis: 2
- Major axis: Horizontal
- Minor axis: Vertical

### Step 5: Check the center in the original equation

We substitute the center (2, -1) into the left-hand side of the original equation:

$$
4(2)^2+9(-1)^2-16(2)+18(-1)-11
$$

$$
=16+9-32-18-11
$$

$$
=-36
$$

The result is -36.

This is consistent with the completed-square form:

$$
4(x-2)^2+9(y+1)^2=36
$$

At the center (2, -1), both squared terms become zero:

$$
4(0)^2+9(0)^2=0
$$

Therefore, the equation gives:

$$
0=36
$$

when evaluated at the center, which means the center is not on the ellipse. The value -36 in the original equation is consistent with the transformed equation.

### Step 6: Describe the sketch

The ellipse is centered at (2, -1).

It extends:

- 3 units to the left and right from the center.
- 2 units up and down from the center.

The four vertices are:

$$
(-1,-1),\quad (5,-1)
$$

$$
(2,1),\quad (2,-3)
$$

**Sketch:**

An ellipse centered at (2, -1), stretched horizontally, with its major axis parallel to the X-axis.

---

## Final Conclusion

The canonical form of the given equation is:

$$
\boxed{
\frac{(x-2)^2}{9}+
\frac{(y+1)^2}{4}=1
}
$$

Its important features are:

- Center: (2, -1)
- Horizontal semi-axis: 3
- Vertical semi-axis: 2
- Major axis: Horizontal

The equation represents a shifted ellipse because its center is not at the origin. The larger denominator is under the x-term, so the ellipse is stretched horizontally.
