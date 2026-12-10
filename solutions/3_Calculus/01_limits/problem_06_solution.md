
# Exercise 6. From a Sequence to a Function — Limit at Infinity

## Question

Compute the following limit:

$$
\lim_{x\to\infty}
\frac{3x^2-x+1}{5x^2+4x-2}
$$

Compare the method with Exercise 1. Explain what changes when moving from n to a real variable x, and what stays the same.

---

## Solution

### Step 1: Identify the highest-degree terms

The given expression is:

$$
\lim_{x\to\infty}
\frac{3x^2-x+1}{5x^2+4x-2}
$$

The highest-degree term in the numerator is:

$$
3x^2
$$

The highest-degree term in the denominator is:

$$
5x^2
$$

Both polynomials have degree 2.

Therefore, the dominant terms are 3x² and 5x².

### Step 2: Divide by the highest power of x

We divide every term in the numerator and denominator by x²:

$$
=\lim_{x\to\infty}
\frac{3-\frac{1}{x}+\frac{1}{x^2}}
{5+\frac{4}{x}-\frac{2}{x^2}}
$$

### Step 3: Apply the limit

As x approaches infinity:

$$
\lim_{x\to\infty}\frac{1}{x}=0
$$

$$
\lim_{x\to\infty}\frac{1}{x^2}=0
$$

Substituting these values:

$$
=\frac{3-0+0}{5+0-0}
$$

$$
=\frac{3}{5}
$$

Therefore, the limit is:

$$
\boxed{\frac{3}{5}}
$$

### Step 4: Compare with Exercise 1

In Exercise 1, we calculated the limit of a sequence:

$$
\lim_{n\to\infty}
\frac{4n^2-3n+1}{2n^2+5n-7}=2
$$

In this exercise, we calculate the limit of a function:

$$
\lim_{x\to\infty}
\frac{3x^2-x+1}{5x^2+4x-2}
=\frac{3}{5}
$$

Both problems use the same method:

- Identify the highest-degree terms.
- Divide every term by the highest power.
- Let the remaining fractions approach zero.
- Calculate the ratio of the leading coefficients.

### Step 5: Explain what changes and what stays the same

**What changes:**

- In Exercise 1, n represents a natural number.
- In this exercise, x represents a real variable.
- A sequence is evaluated at discrete integer values, while a function can take continuous real values.

**What stays the same:**

- The dominant terms determine the limit.
- Lower-degree terms become insignificant as the variable approaches infinity.
- Dividing by the highest power simplifies the expression.
- The ratio of the leading coefficients determines the limit when the polynomial degrees are equal.

---

## Final Conclusion

The final result is:

$$
\boxed{
\lim_{x\to\infty}
\frac{3x^2-x+1}{5x^2+4x-2}
=\frac{3}{5}
}
$$

The method is the same as in Exercise 1. The main difference is that we use a real variable x instead of a natural number n.

In both cases, the highest-degree terms determine the behavior of the expression as the variable approaches infinity.
