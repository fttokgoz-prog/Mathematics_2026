# Exercise 13. Closest Point on a Plane

## Question

Find the point on the plane:

$$
x+2y+2z=4
$$

closest to:

$$
P=(3,0,0)
$$

Give the distance and check that the segment joining the two points is perpendicular to the plane.

## Solution

### Step 1: Identify the given information

The given point is:

$$
P=(3,0,0)
$$

The plane equation is:

$$
x+2y+2z=4
$$

The normal vector of the plane is:

$$
n=(1,2,2)
$$

### Step 2: Find the closest point on the plane

The closest point is the orthogonal projection of P onto the plane.

We use the projection formula:

$$
H=P-\frac{n\cdot P-d}{|n|^2}n
$$

Where d = 4.

First, calculate the dot product:

$$
n\cdot P=1(3)+2(0)+2(0)
$$

$$
n\cdot P=3
$$

Now calculate the squared magnitude of the normal vector:

$$
|n|^2=1^2+2^2+2^2
$$

$$
|n|^2=9
$$

Substitute these values into the formula:

$$
H=(3,0,0)-\frac{3-4}{9}(1,2,2)
$$

$$
H=(3,0,0)+\frac{1}{9}(1,2,2)
$$

Therefore:

$$
H=\left(\frac{28}{9},\frac{2}{9},\frac{2}{9}\right)
$$

### Step 3: Calculate the distance

We use the point-to-plane distance formula:

$$
d=\frac{|Ax_0+By_0+Cz_0+D|}{\sqrt{A^2+B^2+C^2}}
$$

From the plane equation:

$$
A=1,\quad B=2,\quad C=2,\quad D=-4
$$

Substituting the coordinates of P:

$$
d=\frac{|1(3)+2(0)+2(0)-4|}{\sqrt{1^2+2^2+2^2}}
$$

Simplifying:

$$
d=\frac{|3-4|}{\sqrt{9}}
$$

$$
d=\frac{1}{3}
$$

Therefore, the shortest distance is:

$$
d=\frac{1}{3}
$$

### Step 4: Check that the closest point lies on the plane

The closest point is:

$$
H=\left(\frac{28}{9},\frac{2}{9},\frac{2}{9}\right)
$$

Substitute its coordinates into the plane equation:

$$
\frac{28}{9}+2\left(\frac{2}{9}\right)+2\left(\frac{2}{9}\right)=4
$$

$$
\frac{28+4+4}{9}=4
$$

$$
\frac{36}{9}=4
$$

$$
4=4
$$

Therefore, the point H lies on the plane.

### Step 5: Check that the segment is perpendicular to the plane

We calculate the vector from P to H:

$$
\vec{PH}=H-P
$$

$$
\vec{PH}=
\left(\frac{28}{9}-3,\frac{2}{9},\frac{2}{9}\right)
$$

$$
\vec{PH}=\left(\frac{1}{9},\frac{2}{9},\frac{2}{9}\right)
$$

The normal vector of the plane is:

$$
n=(1,2,2)
$$

We can see that:

$$
\vec{PH}=\frac{1}{9}n
$$

Therefore, the segment joining P and H is parallel to the normal vector and perpendicular to the plane.

### Final Answer

The closest point on the plane is:

$$
H=\left(\frac{28}{9},\frac{2}{9},\frac{2}{9}\right)
$$

The shortest distance is:

$$
d=\frac{1}{3}
$$

The segment joining P and H is perpendicular to the plane because its direction vector is a scalar multiple of the normal vector.
