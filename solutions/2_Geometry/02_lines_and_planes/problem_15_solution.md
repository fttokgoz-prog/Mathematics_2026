# Exercise 15. Complete Classification of a Line Relative to a Plane

## Question

Let:

$$
L:p+tv
$$

$$
\Pi:n\cdot x=d
$$

State the conditions distinguishing the three cases: one intersection point, parallel with no common points, and the line contained in the plane.

Then illustrate each case with your own simple numerical example.

## Solution

### Step 1: Substitute the line into the plane equation

The general equation of the plane is:

$$
n\cdot x=d
$$

The parametric equation of the line is:

$$
x=p+tv
$$

Substituting the line into the plane equation:

$$
n\cdot(p+tv)=d
$$

Using the distributive property of the dot product:

$$
n\cdot p+t(n\cdot v)=d
$$

This equation allows us to determine the relative position of the line and the plane.

### Step 2: Case 1 - One intersection point

If:

$$
n\cdot v\neq0
$$

The line intersects the plane at exactly one point.

We can calculate the parameter:

$$
t=\frac{d-n\cdot p}{n\cdot v}
$$

**Example:**

Consider the line:

$$
L:(x,y,z)=(0,0,0)+t(1,1,1)
$$

And the plane:

$$
\Pi:x+y+z=3
$$

The normal vector is:

$$
n=(1,1,1)
$$

Calculate the dot product:

$$
n\cdot v=1+1+1=3
$$

Since the result is not zero, the line intersects the plane at one point.

Substitute the parametric equations into the plane:

$$
t+t+t=3
$$

$$
3t=3
$$

$$
t=1
$$

The intersection point is:

$$
Q=(1,1,1)
$$

### Step 3: Case 2 - Parallel with no common points

If:

$$
n\cdot
