# Exercise 1. Line Through Two Points

## Question

Find the equation of the line through A = (1, 2) and B = (4, -1) in parametric and general form. Identify a direction vector and an example of a normal vector. Check that both points satisfy the equation you obtain.

## Solution

### Step 1: Find the direction vector

We calculate the direction vector using the two given points:

$$
\vec{AB}=B-A
$$

$$
\vec{AB}=(4-1,-1-2)
$$

$$
\boxed{\vec{d}=(3,-3)}
$$

### Step 2: Find the parametric equation

Using point A = (1, 2) and direction vector (3, -3):

$$
\begin{cases}
x=1+3t\\
y=2-3t
\end{cases}
$$

This is the parametric equation of the line.

### Step 3: Find the general equation

A normal vector must be perpendicular to the direction vector.

One possible normal vector is:

$$
\vec{n}=(1,1)
$$

Using the point-normal equation:

$$
1(x-1)+1(y-2)=0
$$

Simplifying:

$$
x-1+y-2=0
$$

$$
\boxed{x+y-3=0}
$$

### Step 4: Check both points

For A = (1, 2):

$$
1+2-3=0
$$

For B = (4, -1):

$$
4+(-1)-3=0
$$

Both points satisfy the equation.

### Final Answer

- Direction vector: (3, -3)
- Normal vector: (1, 1)
- Parametric form:

$$
\boxed{
\begin{cases}
x=1+3t\\
y=2-3t
\end{cases}
}
$$

- General form:

$$
\boxed{x+y-3=0}
$$
