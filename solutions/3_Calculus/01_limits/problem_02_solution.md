
# Exercise 2. Different Growth Rates

## Question

Compute the following limits:

$$
\lim_{n\to\infty}\frac{3n+1}{n^2+4}
$$

and

$$
\lim_{n\to\infty}\frac{2n^3-n}{5n^2+1}
$$

Compare the two cases and formulate a general observation about the degrees of the polynomials in the numerator and denominator.

---

## Solution

### Step 1: Solve the first limit

Given:

$$
\lim_{n\to\infty}\frac{3n+1}{n^2+4}
$$

The highest-degree term in the numerator is 3n, while the highest-degree term in the denominator is n².

We divide every term by n²:

$$
=\lim_{n\to\infty}
\frac{\frac{3}{n}+\frac{1}{n^2}}
{1+\frac{4}{n^2}}
$$

As n approaches infinity:

$$
\frac{3}{n}\to 0
$$

$$
\frac{1}{n^2}\to 0
$$

$$
\frac{4}{n^2}\to 0
$$

Therefore:

$$
=\frac{0+0}{1+0}
$$

$$
=0
$$

**Conclusion:**

The first limit is equal to zero because the degree of the numerator is smaller than the degree of the denominator.

---

### Step 2: Solve the second limit

Given:

$$
\lim_{n\to\infty}\frac{2n^3-n}{5n^2+1}
$$

The highest-degree term in the numerator is 2n³, while the highest-degree term in the denominator is 5n².

We divide every term by n²:

$$
=\lim_{n\to\infty}
\frac{2n-\frac{1}{n}}
{5+\frac{1}{n^2}}
$$

As n approaches infinity:

$$
\frac{1}{n}\to 0
$$

$$
\frac{1}{n^2}\to 0
$$

Therefore, the expression behaves like:

$$
=\lim_{n\to\infty}\frac{2n}{5}
$$

Since n increases without bound:

$$
=+\infty
$$

**Conclusion:**

The second limit approaches positive infinity because the degree of the numerator is greater than the degree of the denominator.

---

### Step 3: Compare the two cases

The two limits have different results because the degrees of their numerator and denominator are different.

**First limit:**

$$
\frac{3n+1}{n^2+4}
$$

- Numerator degree: 1
- Denominator degree: 2
- Result: 0

**Second limit:**

$$
\frac{2n^3-n}{5n^2+1}
$$

- Numerator degree: 3
- Denominator degree: 2
- Result: +∞

### Step 4: Formulate a general observation

For rational functions, the limit as n approaches infinity depends on the degrees of the numerator and denominator.

There are three main cases:

**Case 1: Numerator degree is smaller**

If the degree of the numerator is smaller than the degree of the denominator, the limit is:

$$
\boxed{0}
$$

**Case 2: Degrees are equal**

If both degrees are equal, the limit is the ratio of the leading coefficients.

$$
\boxed{\frac{\text{Leading coefficient of numerator}}
{\text{Leading coefficient of denominator}}}
$$

**Case 3: Numerator degree is greater**

If the degree of the numerator is greater than the degree of the denominator, the expression grows without bound in magnitude. Its sign depends on the leading coefficients and the powers involved.

---

## Final Conclusion

The first limit is:

$$
\boxed{
\lim_{n\to\infty}\frac{3n+1}{n^2+4}=0
}
$$

The second limit is:

$$
\boxed{
\lim_{n\to\infty}\frac{2n^3-n}{5n^2+1}=+\infty
}
$$

The general rule is that the polynomial with the higher degree grows faster as n approaches infinity.

Therefore, comparing the degrees of the numerator and denominator allows us to determine the behavior of rational sequences.
