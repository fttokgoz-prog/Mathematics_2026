# Exercise 5. Relative Position of Two Lines

## Question

Analyze the position of the following two lines:

$$
L_1:(x,y,z)=(1,1,0)+t(1,2,1)
$$

$$
L_2:(x,y,z)=(2,0,1)+s(0,1,-1)
$$

If they intersect, give the intersection point. If not, determine whether they are parallel or skew. Justify the classification.

## Solution

### Step 1: Write the parametric equations

For the first line:

$$
L_1:
\begin{cases}
x=1+t\\
y=1+2t\\
z=t
\end{cases}
$$

For the second line:

$$
L_2:
\begin{cases}
x=2\\
y=s\\
z=1-s
\end{cases}
$$

### Step 2: Check whether the lines intersect

For an intersection, the coordinates of both lines must be equal.

Equating the x-coordinates:

$$
1+t=2
$$

$$
t=1
$$

Equating the y-coordinates:

$$
1+2t=s
$$

Substituting t = 1:

$$
1+2(1)=s
$$

$$
s=3
$$

Now check the z-coordinates.

For the first line:

$$
z=t=1
$$

For the second line:

$$
z=1-s=1-3=-2
$$

Since:

$$
1\neq -2
$$

The two lines do not intersect.

### Step 3: Check whether the lines are parallel

The direction vectors are:

$$
\vec{d_1}=(1,2,1)
$$

$$
\vec{d_2}=(0,1,-1)
$$

Two lines are parallel if their direction vectors are scalar multiples of each other.

Here, the first components are different (1 and 0), so the vectors cannot be scalar multiples.

Therefore, the lines are not parallel.

### Step 4: Determine their relative position

We have established that:

- The lines do not intersect.
- Their direction vectors are not scalar multiples.
- The lines are not parallel.

Therefore, the lines are skew lines.

### Final Answer

$$
\boxed{\text{The lines are skew.}}
$$

They do not intersect and are not parallel. They lie in different planes in three-dimensional space.
