
# Exercise 14 - A Zero-over-Zero Limit with Trigonometry

## Question

Compute the following limit:

$$
\lim_{x\to 0}\frac{1-\cos x}{x^2}
$$

Justify the result without using L'Hôpital's rule, using a trigonometric identity and the fundamental limit.

---

## Solution

### Step 1: Identify the indeterminate form

The given expression is:

$$
\lim_{x\to 0}\frac{1-\cos x}{x^2}
$$

Substituting x = 0:

$$
=\frac{1-\cos 0}{0^2}
$$

Since cos 0 = 1:

$$
=\frac{1-1}{0}
$$

$$
=\frac{0}{0}
$$

This is an indeterminate form, so we need to simplify the expression.

### Step 2: Apply the trigonometric identity

We use the following trigonometric identity:

$$
1-\cos x=2\sin^2\left(\frac{x}{2}\right)
$$

Substituting this identity into the original expression:

$$
=\lim_{x\to 0}
\frac{2\sin^2(x/2)}{x^2}
$$

### Step 3: Rewrite the expression

We rearrange the expression to obtain the fundamental trigonometric limit:

$$
=2\lim_{x\to 0}
\left(\frac{\sin(x/2)}{x}\right)^2
$$

We multiply and divide by 2 inside the fraction:

$$
=2\lim_{x\to 0}
\left(
\frac{1}{2}
\cdot
\frac{\sin(x/2)}{x/2}
\right)^2
$$

Simplifying:

$$
=\frac{1}{2}
\lim_{x\to 0}
\left(\frac{\sin(x/2)}{x/2}\right)^2
$$

### Step 4: Apply the fundamental trigonometric limit

We know that:

$$
\lim_{u\to 0}\frac{\sin u}{u}=1
$$

Since x/2 approaches zero when x approaches zero:

$$
\lim_{x\to 0}
\frac{\sin(x/2)}{x/2}=1
$$

Therefore:

$$
=\frac{1}{2}\cdot 1^2
$$

$$
=\frac{1}{2}
$$

### Step 5: Explain why L'Hôpital's rule is not needed

The indeterminate form can be simplified using the trigonometric identity:

$$
1-\cos x=2\sin^2\left(\frac{x}{2}\right)
$$

After this transformation, the expression becomes the fundamental trigonometric limit.

Therefore, we can calculate the result using known trigonometric identities without applying L'Hôpital's rule.

---

## Final Conclusion

The final result is:

$$
\boxed{
\lim_{x\to 0}\frac{1-\cos x}{x^2}
=\frac{1}{2}
}
$$

The result is obtained by using the trigonometric identity and the fundamental trigonometric limit.

No use of L'Hôpital's rule is necessary.
