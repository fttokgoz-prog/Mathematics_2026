
# Exercise 9. One-Sided Limits and an Asymptote

## Question

Analyze the left-hand and right-hand limits of the function:

$$
f(x)=\frac{1}{x-2}
$$

as x approaches 2.

Does the two-sided limit exist? Interpret the result on a sketch of the graph and identify the vertical asymptote.

---

## Solution

### Step 1: Identify the function

The given function is:

$$
f(x)=\frac{1}{x-2}
$$

The denominator becomes zero when:

$$
x-2=0
$$

$$
x=2
$$

Therefore, the function is undefined at x = 2.

### Step 2: Calculate the left-hand limit

We approach x = 2 from the left side.

In this case, x is slightly smaller than 2.

Therefore:

$$
x-2<0
$$

As x approaches 2 from the left, the denominator approaches zero through negative values.

Thus:

$$
\boxed{
\lim_{x\to2^-}\frac{1}{x-2}=-\infty
}
$$

The function decreases without bound.

### Step 3: Calculate the right-hand limit

Now we approach x = 2 from the right side.

In this case, x is slightly greater than 2.

Therefore:

$$
x-2>0
$$

As x approaches 2 from the right, the denominator approaches zero through positive values.

Thus:

$$
\boxed{
\lim_{x\to2^+}\frac{1}{x-2}=+\infty
}
$$

The function increases without bound.

### Step 4: Determine the two-sided limit

For a two-sided limit to exist, the left-hand and right-hand limits must be equal.

We obtained:

$$
\lim_{x\to2^-}f(x)=-\infty
$$

$$
\lim_{x\to2^+}f(x)=+\infty
$$

Since the two one-sided limits are different, the two-sided limit does not exist.

Therefore:

$$
\boxed{
\lim_{x\to2}\frac{1}{x-2}
\text{ does not exist}
}
$$

### Step 5: Identify the vertical asymptote

A vertical asymptote occurs where the function approaches positive or negative infinity.

Since the denominator becomes zero at x = 2, and the function tends to infinity in magnitude near this point, the vertical asymptote is:

$$
\boxed{x=2}
$$

Important features:

- Function: f(x) = 1/(x - 2)
- Undefined point: x = 2
- Left-hand limit: -∞
- Right-hand limit: +∞
- Vertical asymptote: x = 2
- Two-sided limit: Does not exist

### Step 6: Describe the graph

The graph has two separate branches.

- For x < 2, the graph is below the X-axis and approaches negative infinity near x = 2.
- For x > 2, the graph is above the X-axis and approaches positive infinity near x = 2.
- Both branches approach the vertical line x = 2.
- As x moves far away from 2, the function approaches zero.

**Sketch:**

A hyperbola shifted 2 units to the right, with a vertical asymptote at x = 2 and a horizontal asymptote at y = 0.

---

## Final Conclusion

The left-hand and right-hand limits are:

$$
\boxed{
\lim_{x\to2^-}f(x)=-\infty
}
$$

$$
\boxed{
\lim_{x\to2^+}f(x)=+\infty
}
$$

Since these limits are not equal, the two-sided limit does not exist.

The function has a vertical asymptote at:

$$
\boxed{x=2}
$$

This example shows how one-sided limits help us understand the behavior of a function near a vertical asymptote.
