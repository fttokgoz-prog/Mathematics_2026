# Exercise 6. Angle Between Planes

## Question

Given:

$$
\Pi_1:x+y+z=1
$$

$$
\Pi_2:x-y=2
$$

First use the normal vectors to decide whether the planes are parallel. If not, compute the angle between them and explain why the normal vectors alone are enough for this calculation.

## Solution

### Step 1: Identify the normal vectors

The normal vector of a plane can be obtained from the coefficients of x, y and z.

For the first plane:

$$
\Pi_1:x+y+z=1
$$

The normal vector is:

$$
n_1=(1,1,1)
$$

For the second plane:

$$
\Pi_2:x-y=2
$$

The normal vector is:

$$
n_2=(1,-1,0)
$$

### Step 2: Check whether the planes are parallel

Two planes are parallel if their normal vectors are scalar multiples of each other.

Here:

$$
n_1=(1,1,1)
$$

$$
n_2=(1,-1,0)
$$

These vectors are not scalar multiples of each other.

Therefore, the planes are not parallel.

### Step 3: Calculate the angle between the planes

We use the dot product formula:

$$
\cos\theta=
\frac{|n_1\cdot n_2|}
{|n_1|\cdot|n_2|}
$$

First, calculate the dot product:

$$
n_1\cdot n_2
=1(1)+1(-1)+1(0)
$$

$$
=1-1+0=0
$$

Now calculate the magnitudes:

$$
|n_1|=\sqrt{1^2+1^2+1^2}
$$

$$
|n_1|=\sqrt{3}
$$

For the second vector:

$$
|n_2|=\sqrt{1^2+(-1)^2+0^2}
$$

$$
|n_2|=\sqrt{2}
$$

Substitute into the formula:

$$
\cos\theta=\frac{|0|}{\sqrt{3}\cdot\sqrt{2}}
$$

$$
\cos\theta=0
$$

Therefore:

$$
\theta=\cos^{-1}(0)
$$

$$
\theta=90^\circ
$$

### Step 4: Explain why normal vectors are enough

The normal vector is perpendicular to its plane and determines its orientation in space.

The angle between two planes can be calculated using the angle between their normal vectors. Therefore, we do not need to find the intersection line to calculate the angle.

### Final Answer

The planes are not parallel.

The angle between the two planes is:

$$
\theta=90^\circ
$$

Therefore, the planes are perpendicular.
