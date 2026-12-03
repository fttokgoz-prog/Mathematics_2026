# Exercise 11. Plane Containing a Line and a Point

## Question

Find the equation of the plane containing the line:

$$
(x,y,z)=(1,0,2)+t(1,1,-1)
$$

and the point:

$$
P=(0,2,1)
$$

Check that both the entire line and the point lie in the plane you obtain.

## Solution

### Step 1: Identify the given information

A point on the line is:

$$
A=(1,0,2)
$$

The direction vector of the line is:

$$
d=(1,1,-1)
$$

The additional point is:

$$
P=(0,2,1)
$$

### Step 2: Construct a second vector

We calculate a vector from point A to point P:

$$
\vec{AP}=P-A
$$

$$
\vec{AP}=(0-1,2-0,1-2)
$$

Therefore:

$$
\vec{AP}=(-1,2,-1)
$$

Now we have two vectors lying in the plane:

$$
d=(1,1,-1)
$$

$$
\vec{AP}=(-1,2,-1)
$$

### Step 3: Calculate the cross product

The cross product of these two vectors gives a normal vector to the plane.

$$
n=d\times\vec{AP}
$$

Using the determinant:

$$
n=
\begin{vmatrix}
i&j&k\\
1&1&-1\\
-1&2&-1
\end{vmatrix}
$$

Expanding the determinant:

$$
n=i(1(-1)-(-1)(2))
$$

$$
-j(1(-1)-(-1)(-1))
$$

$$
+k(1(2)-1(-1))
$$

Simplifying:

$$
n=i+2j+3k
$$

Therefore, the normal vector is:

$$
n=(1,2,3)
$$

### Step 4: Find the plane equation

Using the point-normal equation with point A = (1, 0, 2):

$$
1(x-1)+2(y-0)+3(z-2)=0
$$

Expanding:

$$
x-1+2y+3z-6=0
$$

Simplifying:

$$
x+2y+3z-7=0
$$

### Step 5: Check that the entire line lies in the plane

The parametric equations of the line are:

$$
x=1+t
$$

$$
y=t
$$

$$
z=2-t
$$

Substitute these expressions into the plane equation:

$$
(1+t)+2t+3(2-t)-7=0
$$

Simplifying:

$$
1+t+2t+6-3t-7=0
$$

$$
0=0
$$

Therefore, every point on the line satisfies the plane equation.

### Step 6: Check the given point

The given point is:

$$
P=(0,2,1)
$$

Substitute its coordinates into the plane equation:

$$
0+2(2)+3(1)-7=0
$$

$$
0+4+3-7=0
$$

$$
0=0
$$

Therefore, the point P also lies in the plane.

### Final Answer

The normal vector is:

$$
n=(1,2,3)
$$

The equation of the plane is:

$$
x+2y+3z-7=0
$$

Both the entire line and the given point lie in this plane.
