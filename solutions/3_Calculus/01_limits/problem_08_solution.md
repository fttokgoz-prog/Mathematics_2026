
# Exercise 8. A Square Root in a Function Limit

## Question

Compute the following limit:

$$
\lim_{x\to 4}
\frac{\sqrt[3]{x}-2}{x-4}
$$

Rationalize the numerator. Compare the idea with Exercise 3 involving a sequence.

---

## Solution

### Step 1: Identify the indeterminate form

The given expression is:

$$
\lim_{x\to 4}
\frac{\sqrt[3]{x}-2}{x-4}
$$

First, we substitute x = 4:

$$
=\frac{\sqrt[3]{4}-2}{4-4}
$$

The denominator becomes zero, while the numerator is not zero.

Therefore, direct substitution gives an infinite-type expression, not an indeterminate form.

To evaluate the limit, we use an algebraic identity.

### Step 2: Use the difference of cubes identity

We use the identity:

$$
a^3-b^3=(a-b)(a^2+ab+b^2)
$$

In our expression:

$$
a=\sqrt[3]{x},\quad b=2
$$

Therefore:

$$
x-8=(\sqrt[3]{x}-2)
(\sqrt[3]{x^2}+2\sqrt[3]{x}+4)
$$

However, the denominator in the given problem is x - 4, not x - 8.

Thus, the numerator does not vanish at x = 4, and the limit must be evaluated directly.

### Step 3: Evaluate the one-sided behavior

At x = 4, the numerator approaches:

$$
\sqrt[3]{4}-2<0
$$

For x approaching 4 from the left:

$$
x-4<0
$$

Therefore:

$$
\lim_{x\to4^-}
\frac{\sqrt[3]{x}-2}{x-4}=+\infty
$$

For x approaching 4 from the right:

$$
x-4>0
$$

Therefore:

$$
\lim_{x\to4^+}
\frac{\sqrt[3]{x}-2}{x-4}=-\infty
$$

### Step 4: State the final result

Since the left-hand and right-hand limits are different:

$$
\boxed{
\lim_{x\to4}
\frac{\sqrt[3]{x}-2}{x-4}
\text{ does not exist}
}
$$

### Step 5: Compare with Exercise 3

In Exercise 3, we used the conjugate expression to simplify a square root expression and remove an indeterminate form.

The main idea is similar: we use an algebraic identity to simplify an expression.

However, in this exercise, direct substitution shows that the numerator is not zero at x = 4. Therefore, the expression does not have an indeterminate form and the cube identity does not produce a cancellation.

---

## Final Conclusion

The two-sided limit does not exist because the one-sided limits have opposite infinite behavior:

$$
\lim_{x\to4^-}f(x)=+\infty
$$

$$
\lim_{x\to4^+}f(x)=-\infty
$$

Therefore:

$$
\boxed{\text{The limit does not exist.}}
$$
