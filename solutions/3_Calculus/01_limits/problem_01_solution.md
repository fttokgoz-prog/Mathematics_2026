
# Exercise 1. Dominant Terms in a Sequence

## Question

Compute the following limit:

$$
\lim_{n\to\infty}
\frac{4n^2-3n+1}{2n^2+5n-7}
$$

Explain why the highest-degree terms determine the result.

---

## Solution

### Step 1: Identify the highest-degree terms

First, we examine the numerator and denominator.

The numerator is:

$$
4n^2-3n+1
$$

The denominator is:

$$
2n^2+5n-7
$$

The highest-degree term in both expressions is n².

Therefore, the dominant terms are:

- Numerator: 4n²
- Denominator: 2n²

### Step 2: Divide by the highest power of n

We divide every term in the numerator and denominator by n²:

$$
\lim_{n\to\infty}
\frac{4-\frac{3}{n}+\frac{1}{n^2}}
{2+\frac{5}{n}-\frac{7}{n^2}}
$$

### Step 3: Apply the limit

As n approaches infinity, the following terms approach zero:

$$
\lim_{n\to\infty}\frac{1}{n}=0
$$

$$
\lim_{n\to\infty}\frac{1}{n^2}=0
$$

Substituting these values:

$$
=\frac{4-0+0}{2+0-0}
$$

$$
=\frac{4}{2}
$$

$$
=2
$$

### Step 4: Explain the dominant terms

For very large values of n, the terms with the highest degree grow much faster than the lower-degree terms.

Therefore:

- The terms -3n and 5n become insignificant compared to n².
- The constant terms 1 and -7 become insignificant as well.
- Only the leading coefficients determine the final result.

The limit can therefore be calculated directly using the ratio of the leading coefficients:

$$
\frac{4}{2}=2
$$

---

## Final Conclusion

The final result is:

$$
\boxed{
\lim_{n\to\infty}
\frac{4n^2-3n+1}{2n^2+5n-7}=2
}
$$

The highest-degree terms determine the result because they dominate the behavior of the numerator and denominator as n approaches infinity.

Therefore, the limit is equal to the ratio of the leading coefficients, which is 2.
