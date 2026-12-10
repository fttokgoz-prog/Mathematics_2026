
# Exercise 13. Fundamental Trigonometric Limit

## Question

Using the fundamental trigonometric limit:

$$
\lim_{x\to 0}\frac{\sin x}{x}=1
$$

Compute the following limits:

$$
\lim_{x\to 0}\frac{\sin 5x}{x}
$$

and

$$
\lim_{x\to 0}\frac{\sin 2x}{\sin 3x}
$$

In each case, show how you reduce the expression to the fundamental limit.

---

## Solution

### Step 1: Solve the first limit

Given:

$$
\lim_{x\to 0}\frac{\sin 5x}{x}
$$

We want to transform the expression into the fundamental trigonometric limit.

We multiply and divide by 5:

$$
=\lim_{x\to 0}
5\cdot\frac{\sin 5x}{5x}
$$

Rearranging:

$$
=5\lim_{x\to 0}\frac{\sin 5x}{5x}
$$

Since 5x approaches zero as x approaches zero, we can apply the fundamental limit:

$$
=5\cdot 1
$$

Therefore:

$$
\boxed{5}
$$

### Step 2: Solve the second limit

Given:

$$
\lim_{x\to 0}\frac{\sin 2x}{\sin 3x}
$$

We multiply and divide by 2x and 3x:

$$
=\lim_{x\to 0}
\frac{\sin 2x}{2x}
\cdot
\frac{3x}{\sin 3x}
\cdot
\frac{2}{3}
$$

Rearranging:

$$
=\frac{2}{3}
\lim_{x\to 0}
\frac{\sin 2x}{2x}
\cdot
\frac{3x}{\sin 3x}
$$

Using the fundamental trigonometric limit:

$$
\lim_{x\to 0}\frac{\sin 2x}{2x}=1
$$

And:

$$
\lim_{x\to 0}\frac{3x}{\sin 3x}=1
$$

Therefore:

$$
=\frac{2}{3}\cdot 1\cdot 1
$$

$$
=\frac{2}{3}
$$

Thus:

$$
\boxed{\frac{2}{3}}
$$

### Step 3: Compare the two results

Both limits use the same fundamental trigonometric identity:

$$
\lim_{x\to 0}\frac{\sin x}{x}=1
$$

In the first case, the coefficient 5 remains outside the limit.

In the second case, the coefficients 2 and 3 produce the ratio 2/3.

This shows how different trigonometric limits can be reduced to one fundamental limit.

---

## Final Conclusion

The first limit is:

$$
\boxed{
\lim_{x\to 0}\frac{\sin 5x}{x}=5
}
$$

The second limit is:

$$
\boxed{
\lim_{x\to 0}\frac{\sin 2x}{\sin 3x}=\frac{2}{3}
}
$$

Both results are obtained using the fundamental trigonometric limit.

The main technique is to transform each expression into the form sin(u)/u, where u approaches zero.
