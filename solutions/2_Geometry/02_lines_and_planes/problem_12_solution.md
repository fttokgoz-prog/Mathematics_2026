# Exercise 12. Intersection Line of Two Planes

## Question

Find a parametric equation of the line that is the intersection of:

$$
x+y+z=3
$$

$$
x-y+z=1
$$

Find its direction vector in two ways: from the system of equations and from the cross product of the normal vectors. Compare the results.

## Solution

### Step 1: Identify the normal vectors

The first plane is:

$$
\Pi_1:x+y+z=3
$$

Its normal vector is:

$$
n_1=(1,1,1)
$$

The second plane is:

$$
\Pi_2:x-y+z=1
$$

Its normal vector is:

$$
n_2=(1,-1,1)
$$

### Step 2: Find the intersection line from the system of equations

We have the following system:

$$
x+y+z=3
$$

$$
x-y+z=1
$$

Subtract the second equation from the first:

$$
2y=2
$$

Therefore:

$$
y=1
$$

Substitute y = 1 into the first equation:

$$
x+1+z=3
$$

Simplifying:

$$
x+z=2
$$

Let x = t. Then:

$$
z=2-t
$$

Therefore, the parametric equations are:

$$
\begin{cases}
x=t\\
y=1\\
z=2-t
\end{cases}
$$

The intersection line is:

$$
L:(x,y,z)=(0,1,2)+t(1,0,-1)
$$

The direction vector is:

$$
d_1=(1,0,-1)
$$

### Step 3: Find the direction vector using the cross product

The direction vector of the intersection line can also be found by calculating the cross product of the two normal vectors.

$$
d_2=n_1\times n_2
$$

Using the determinant:

$$
d_2=
\begin{vmatrix}
i&j&k\\
1&1&1\\
1&-1&1
\end{vmatrix}
$$

Expanding the determinant:

$$
d_2=i(1\cdot1-1\cdot(-1))
$$

$$
-j(1\cdot1-1\cdot1)
$$

$$
+k(1\cdot(-1)-1\cdot1)
$$

Simplifying:

$$
d_2=2i+0j-2k
$$

Therefore:

$$
d_2=(2,0,-2)
$$

Dividing by 2 gives:

$$
d_2=(1,0,-1)
$$

### Step 4: Compare the results

From the system of equations, we obtained:

$$
d_1=(1,0,-1)
$$

From the cross product, we obtained:

$$
d_2=(1,0,-1)
$$

Both methods give the same direction vector.

Therefore, the results are consistent.

### Step 5: Check the intersection line

The parametric equation is:

$$
L:(x,y,z)=(t,1,2-t)
$$

Substitute into the first plane:

$$
t+1+(2-t)=3
$$

$$
3=3
$$

Substitute into the second plane:

$$
t-1+(2-t)=1
$$

$$
1=1
$$

The line satisfies both plane equations.

### Final Answer

The parametric equation of the intersection line is:

$$
L:(x,y,z)=(0,1,2)+t(1,0,-1)
$$

The direction vector is:

$$
d=(1,0,-1)
$$

Both methods produce the same direction vector, and the line lies in both planes.
