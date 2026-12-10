
# Exercise 15. Observation Versus Proof

## Question

Choose one sequence and one function from this set.

For the sequence, compute several values for increasingly large n.

For the function, prepare a table of values with arguments approaching the limit point from the left and right. Sketch the behavior of both objects.

Compare the observation with the analytical result and explain why a finite number of calculations or a sketch does not constitute a proof that the limit exists.

---

## Solution

### Part 1: Analyze a Sequence

We choose the following sequence from Exercise 4:

$$
a_n=\left(\frac{2}{3}\right)^n
$$

### Step 1: Calculate several values

We substitute different values of n into the sequence.

For n = 1:

$$
a_1=\left(\frac{2}{3}\right)^1
=0.666667
$$

For n = 2:

$$
a_2=\left(\frac{2}{3}\right)^2
=0.444444
$$

For n = 3:

$$
a_3=\left(\frac{2}{3}\right)^3
=0.296296
$$

For n = 5:

$$
a_5=\left(\frac{2}{3}\right)^5
\approx 0.131687
$$

For n = 10:

$$
a_{10}=\left(\frac{2}{3}\right)^{10}
\approx 0.017342
$$

For n = 20:

$$
a_{20}=\left(\frac{2}{3}\right)^{20}
\approx 0.000301
$$

### Step 2: Prepare a table of values

| n | a(n) |
|---|---:|
| 1 | 0.666667 |
| 2 | 0.444444 |
| 3 | 0.296296 |
| 5 | 0.131687 |
| 10 | 0.017342 |
| 20 | 0.000301 |

The table shows that the values become smaller as n increases.

### Step 3: Determine the analytical limit

The sequence is:

$$
a_n=\left(\frac{2}{3}\right)^n
$$

Since the base is between zero and one:

$$
0<\frac{2}{3}<1
$$

We know that powers of a number between zero and one approach zero.

Therefore:

$$
\boxed{
\lim_{n\to\infty}
\left(\frac{2}{3}\right)^n=0
}
$$

### Step 4: Describe the sketch

The graph consists of discrete points that decrease as n increases.

The points approach the horizontal axis without reaching it.

The horizontal asymptote is:

$$
y=0
$$

**Conclusion:**

The sequence is decreasing and converges to zero.

---

## Part 2: Analyze a Function

We choose the following function from Exercise 9:

$$
f(x)=\frac{1}{x-2}
$$

We investigate its behavior as x approaches 2 from the left and right.

### Step 1: Calculate values approaching from the left

We choose values slightly smaller than 2.

For x = 1.9:

$$
f(1.9)=\frac{1}{1.9-2}
=-10
$$

For x = 1.99:

$$
f(1.99)=\frac{1}{1.99-2}
=-100
$$

For x = 1.999:

$$
f(1.999)=\frac{1}{1.999-2}
=-1000
$$

### Step 2: Calculate values approaching from the right

We choose values slightly greater than 2.

For x = 2.1:

$$
f(2.1)=\frac{1}{2.1-2}
=10
$$

For x = 2.01:

$$
f(2.01)=\frac{1}{2.01-2}
=100
$$

For x = 2.001:

$$
f(2.001)=\frac{1}{2.001-2}
=1000
$$

### Step 3: Prepare a table of values

| x | f(x) | Direction |
|---|---:|---|
| 1.9 | -10 | Left |
| 1.99 | -100 | Left |
| 1.999 | -1000 | Left |
| 2.001 | 1000 | Right |
| 2.01 | 100 | Right |
| 2.1 | 10 | Right |

The table shows that the function decreases without bound from the left and increases without bound from the right.

### Step 4: Calculate the one-sided limits

From the left side:

$$
\boxed{
\lim_{x\to 2^-}\frac{1}{x-2}
=-\infty
}
$$

From the right side:

$$
\boxed{
\lim_{x\to 2^+}\frac{1}{x-2}
=+\infty
}
$$

Since the two one-sided limits are different, the two-sided limit does not exist.

$$
\boxed{
\lim_{x\to 2}\frac{1}{x-2}
\text{ does not exist}
}
$$

### Step 5: Describe the sketch

The graph has two separate branches.

- The left branch is below the horizontal axis.
- The right branch is above the horizontal axis.
- Both branches approach the vertical line x = 2.
- The vertical asymptote is x = 2.
- The horizontal asymptote is y = 0.

**Conclusion:**

The function has a vertical asymptote at x = 2 and its two-sided limit does not exist.

---

## Part 3: Compare Observation and Analytical Results

We compare the sequence and the function.

**Sequence:**

$$
a_n=\left(\frac{2}{3}\right)^n
$$

- Its values decrease as n increases.
- The numerical table suggests convergence to zero.
- The analytical calculation proves that its limit is zero.

**Function:**

$$
f(x)=\frac{1}{x-2}
$$

- From the left, the function approaches negative infinity.
- From the right, the function approaches positive infinity.
- The two-sided limit does not exist.

### Step 6: Explain why observation is not proof

Numerical calculations and sketches are useful because they help us understand the behavior of mathematical objects.

However, they do not constitute a mathematical proof.

There are several reasons:

1. A table contains only a finite number of values.
2. A sequence may behave differently for values that have not been calculated.
3. A graph cannot show every possible point of a function.
4. Numerical approximations cannot guarantee that a limit exists.
5. A mathematical proof must establish the behavior for all sufficiently large n or for all x sufficiently close to the limit point.

Therefore, observations help us develop intuition, while analytical arguments establish mathematical results.

---

## Final Conclusion

For the selected sequence:

$$
\boxed{
\lim_{n\to\infty}
\left(\frac{2}{3}\right)^n=0
}
$$

For the selected function:

$$
\boxed{
\lim_{x\to 2}\frac{1}{x-2}
\text{ does not exist}
}
$$

The sequence converges to zero, while the function has different infinite behaviors from the left and right.

This exercise demonstrates that numerical observations and sketches help us understand limits, but only mathematical proofs can establish their existence or non-existence.
