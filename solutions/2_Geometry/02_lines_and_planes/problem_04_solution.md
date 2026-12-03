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

$$
\boxed{\vec{AB}=(-1,1,0)}
$$

Similarly:

$$
\vec{AC}=C-A
$$

$$
\vec{AC}=(0-1,0-0,1-0)
$$

$$
\boxed{\vec{AC}=(-1,0,1)}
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
\vec{n}=i(1\cdot1-0\cdot0)
-j((-1)\cdot1-0\cdot(-1))
+k((-1)\cdot0-1\cdot(-1))
$$

$$
\vec{n}=(1,1
