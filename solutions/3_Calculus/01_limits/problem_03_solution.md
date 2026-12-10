
# Exercise 3. A Square Root and Removing an Indeterminate Form

## Question

Compute the following limit:

$$
\lim_{n\to\infty}
\left(\sqrt{n^2+5n}-n\right)
$$

Use the conjugate expression and explain why this transformation removes the difficulty.

---

## Solution

### Step 1: Identify the indeterminate form

The given expression is:

$$
\lim_{n\to\infty}
\left(\sqrt{n^2+5n}-n\right)
$$

As n approaches infinity, both terms approach infinity.

Therefore, we obtain the indeterminate form:

$$
\infty-\infty
$$

We cannot calculate the limit directly, so we need to simplify the expression.

### Step 2: Multiply by the conjugate expression

The conjugate of the expression is:

$$
\sqrt{n^2+5n}+n
$$

We multiply and divide by this expression:

$$
=\lim_{n\to\infty}
\frac{(\sqrt{n^2+5n}-n)
(\sqrt{n^2+5n}+n)}
{\sqrt{n^2+5n}+n}
$$

### Step 3: Apply the difference of squares

Using the identity:

$$
(a-b)(a+b)=a^2-b^2
$$

We simplify the numerator:

$$
=\lim_{n\to\infty}
\frac{n^2+5n-n^2}
{\sqrt{n^2+5n}+n}
$$

Simplifying:

$$
=\lim_{n\to\infty}
\frac{5n}{\sqrt{n^2+5n}+n}
$$

### Step 4: Divide by n

We factor n² inside the square root:

$$
=\lim_{n\to\infty}
\frac{5n}{n\sqrt{1+\frac{5}{n}}+n}
$$

Since n is positive, we can divide the numerator and denominator by n:

$$
=\lim_{n\to\infty}
\frac{5}{\sqrt{1+\frac{5}{n}}+1}
$$

### Step 5: Calculate the limit

As n approaches infinity:

$$
\frac{5}{n}\to 0
$$

Substituting this value:

$$
=\frac{5}{\sqrt{1+0}+1}
$$

$$
=\frac{5}{1+1}
$$

$$
=\frac{5}{2}
$$

### Step 6: Explain why the conjugate works

The original expression has the indeterminate form infinity minus infinity.

Multiplying by the conjugate allows us to use the difference of squares identity.

This eliminates the square root difference in the numerator and produces a simpler expression.

After dividing by n, the limit becomes straightforward to calculate.

---

## Final Conclusion

The final result is:

$$
\boxed{
\lim_{n\to\infty}
\left(\sqrt{n^2+5n}-n\right)
=\frac{5}{2}
}
$$

The conjugate expression removes the indeterminate form by transforming the difference of two large terms into a simpler fraction.

Therefore, the limit is equal to 5/2.
