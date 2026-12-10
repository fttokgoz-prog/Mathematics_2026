
# Exercise 10. Continuity of a Piecewise Function

## Question

Find a so that the following function is continuous at x = 2:

$$
f(x)=
\begin{cases}
ax+1, & x<2\\
x^2-1, & x\geq 2
\end{cases}
$$

Explicitly compare the left-hand limit, right-hand limit, and function value.

---

## Solution

### Step 1: Understand the continuity condition

A function is continuous at x = 2 if the following three conditions are satisfied:

1. The left-hand limit exists.
2. The right-hand limit exists.
3. Both limits are equal to the function value at x = 2.

Therefore, the continuity condition is:

$$
\lim_{x\to 2}f(x)=f(2)
$$

Both one-sided limits must also be equal.

### Step 2: Calculate the left-hand limit

For x < 2, the function is:

$$
f(x)=ax+1
$$

We calculate the left-hand limit:

$$
\lim_{x\to 2^-}(ax+1)
$$

Substituting x = 2:

$$
=2a+1
$$

Therefore:

$$
\boxed{\lim_{x\to 2^-}f(x)=2a+1}
$$

### Step 3: Calculate the right-hand limit

For x ≥ 2, the function is:

$$
f(x)=x^2-1
$$

We calculate the right-hand limit:

$$
\lim_{x\to 2^+}(x^2-1)
$$

Substituting x = 2:

$$
=2^2-1
$$

$$
=4-1=3
$$

Therefore:

$$
\boxed{\lim_{x\to 2^+}f(x)=3}
$$

### Step 4: Find the function value at x = 2

Since x = 2 belongs to the second part of the function, we use:

$$
f(x)=x^2-1
$$

Substituting x = 2:

$$
f(2)=2^2-1
$$

$$
f(2)=4-1=3
$$

Therefore:

$$
\boxed{f(2)=3}
$$

### Step 5: Find the value of a

For the function to be continuous, the left-hand limit must equal the right-hand limit.

$$
2a+1=3
$$

Subtracting 1 from both sides:

$$
2a=2
$$

Dividing both sides by 2:

$$
\boxed{a=1}
$$

### Step 6: Verify continuity

We substitute a = 1 into the left-hand limit:

$$
\lim_{x\to 2^-}f(x)=2(1)+1=3
$$

The right-hand limit is:

$$
\lim_{x\to 2^+}f(x)=3
$$

The function value is:

$$
f(2)=3
$$

Comparing all three values:

$$
\boxed{
\lim_{x\to 2^-}f(x)
=
\lim_{x\to 2^+}f(x)
=
f(2)=3
}
$$

All three values are equal, so the function is continuous at x = 2.

---

## Final Conclusion

The required value of the parameter is:

$$
\boxed{a=1}
$$

For this value:

- Left-hand limit: 3
- Right-hand limit: 3
- Function value: 3

Since the left-hand limit, right-hand limit, and function value are equal, the continuity condition is satisfied.

Therefore, the function is continuous at x = 2 when a = 1.
