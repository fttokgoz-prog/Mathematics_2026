# Exercise 14. Contrast: Intersection and Parallelism

## Question

From the point P = (0, 0, 1), two lines are drawn with direction vectors:

$$
v_1=(2,1,-1)
$$

$$
v_2=(2,1,0)
$$

For each line, analyze its position relative to the plane z = 0.

For the line that intersects the plane, find the intersection point. For the other line, explain how you can recognize parallelism without solving an equation.

## Solution

### Step 1: Identify the given information

The starting point of both lines is:

$$
P=(0,0,1)
$$

The given plane is:

$$
\Pi:z=0
$$

The normal vector of the plane is:

$$
n=(0,0,1)
$$

The two direction vectors are:

$$
v_1=(2,1,-1)
$$

$$
v_2=(2,1,0)
$$

### Step 2: Analyze the first line

The first line has the direction vector:

$$
v_1=(2,1,-1)
$$

Its parametric equation is:

$$
L_1:(x,y,z)=(0,0,1)+t(2,1,-1)
$$

Therefore:

$$
\begin{cases}
x=2t\\
y=t\\
z=1-t
\end{cases}
$$

To find the intersection with the plane z = 0, we set:

$$
1-t=0
$$

Solving:

$$
t=1
$$

Now substitute t = 1 into the parametric equations:

$$
x=2(1)=2
$$

$$
y=1
$$

$$
z=1-1=0
$$

Therefore, the intersection point is:

$$
Q=(2,1,0)
$$

The first line intersects the plane at exactly one point.

### Step 3: Analyze the second line

The second line has the direction vector:

$$
v_2=(2,1,0)
$$

Its parametric equation is:

$$
L_2:(x,y,z)=(0,0,1)+t(2,1,0)
$$

Therefore:

$$
\begin{cases}
x=2t\\
y=t\\
z=1
\end{cases}
$$

The z-coordinate is always equal to 1, regardless of the value of t.

The plane has the equation:

$$
z=0
$$

Therefore, the second line never intersects the plane.

### Step 4: Explain how parallelism can be recognized

The normal vector of the plane is:

$$
n=(0,0,1)
$$
