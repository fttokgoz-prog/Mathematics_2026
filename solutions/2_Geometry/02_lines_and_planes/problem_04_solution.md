# Exercise 4. Plane Through Three Points

## Question

Find the equation of the plane through:

$$
A=(1,0,0)
$$

$$
B=(0,1,0)
$$

$$
C=(0,0,1)
$$

First construct two vectors lying in the plane, and then use the cross product. Check the resulting equation on all three points.

## Solution

### Step 1: Construct two vectors in the plane

Using the given points, we calculate two vectors:

$$
\vec{AB}=B-A
$$

$$
\vec{AB}=(0-1,1-0,0-0)
$$

Therefore:

$$
\vec{AB}=(-1,1,0)
$$

Similarly:

$$
\vec{AC}=C-A
$$

$$
\vec{AC}=(0-1,0-0,1-0)
$$

Therefore:

$$
\vec{AC}=(-1,0,1)
$$

### Step 2: Calculate the cross product

The cross product of these two vectors gives a normal vector to the plane.

$$
\vec{n}=\vec{AB}\times\vec{AC}
$$

Using the determinant:

$$
\vec{n}=
\begin{vmatrix}
i&j&k\\
-1&1&0\\
-1&0&1
\end{vmatrix}
$$

Expanding the determinant:

$$
\vec{n}
=i(1\cdot1-0\cdot0)
-j((-1)\cdot1-0\cdot(-1))
+k((-1)\cdot0-1\cdot(-1))
$$

Simplifying:

$$
\vec{n}=i+j+k
$$

Therefore, the normal vector is:

$$
n=(1,1,1)
$$

### Step 3: Find the plane equation

Using the point-normal equation with point A = (1, 0, 0):

$$
(x-1)+y+z=0
$$

Simplifying:

$$
x-1+y+z=0
$$

Therefore, the equation of the plane is:

$$
x+y+z=1
$$

### Step 4: Check all three points

For A = (1, 0, 0):

$$
1+0+0=1
$$

For B = (0, 1, 0):

$$
0+1+0=1
$$

For C = (0, 0, 1):

$$
0+0+1=1
$$

All three points satisfy the plane equation.

### Final Answer

Normal vector:

$$
n=(1,1,1)
$$

Plane equation:

$$
x+y+z=1
$$
