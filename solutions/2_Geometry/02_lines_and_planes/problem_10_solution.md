# Exercise 10. Projection of a Point onto a Plane

## Question

Find the orthogonal projection of P = (2, 1, 3) onto the plane x + y + z = 3, and then find the reflection of P across this plane. Check that the midpoint of the segment joining the point and its reflection lies on the plane.

## Solution

### Step 1: Identify the given information

The given point is:

$$
P=(2,1,3)
$$

The plane equation is:

$$
x+y+z=3
$$

The normal vector of the plane is:

$$
n=(1,1,1)
$$

### Step 2: Find the orthogonal projection

We use the orthogonal projection formula:

$$
H=P-\frac{n\cdot P-d}{|n|^2}n
$$

Where d = 3.

First, calculate the dot product:

$$
n\cdot P=1(2)+1(1)+1(3)
$$

$$
n\cdot P=6
$$

Now calculate the squared magnitude of the normal vector:

$$
|n|^2=1^2+1^2+1^2
$$

$$
|n|^2=3
$$

Substitute these values into the formula:

$$
H=(2,1,3)-\frac{6-3}{3}(1,1,1)
$$

$$
H=(2,1,3)-(1,1,1)
$$

Therefore, the orthogonal projection is:

$$
H=(1,0,2)
$$

### Step 3: Find the reflection of P across the plane

The projection point H is the midpoint between the original point and its reflection.

We use the formula:

$$
P'=2H-P
$$

Substituting the coordinates:

$$
P'=2(1,0,2)-(2,1,3)
$$

$$
P'=(2,0,4)-(2,1,3)
$$

Therefore, the reflection point is:

$$
P'=(0,-1,1)
$$

### Step 4: Check that the midpoint lies on the plane

The midpoint formula is:

$$
M=\frac{P+P'}{2}
$$

Substituting the coordinates:

$$
M=\frac{(2,1,3)+(0,-1,1)}{2}
$$

$$
M=\frac{(2,0,4)}{2}
$$

Therefore:

$$
M=(1,0,2)
$$

Now substitute the midpoint into the plane equation:

$$
x+y+z=3
$$

$$
1+0+2=3
$$

$$
3=3
$$

The midpoint satisfies the plane equation.

### Final Answer

The orthogonal projection of P onto the plane is:

$$
H=(1,0,2)
$$

The reflection of P across the plane is:

$$
P'=(0,-1,1)
$$

The midpoint is:

$$
M=(1,0,2)
$$

Since the midpoint satisfies the plane equation, the result is correct.
