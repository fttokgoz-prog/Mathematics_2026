
# Exercise 11. An n-th Root

## Question

Compute the following limit:

$$
\lim_{n\to\infty}\sqrt[n]{5^n+2^n}
$$

Explain which term dominates and why the transformation looks different from the case of a quotient of polynomials.

---

## Solution

### Step 1: Identify the dominant term

The given expression is:

$$
\sqrt[n]{5^n+2^n}
$$

We compare the two exponential terms:

$$
5^n \quad \text{and} \quad 2^n
$$

Since 5 is greater than 2, the term 5ⁿ grows faster than 2ⁿ.

Therefore, 5ⁿ is the dominant term as n approaches infinity.

### Step 2: Factor out the dominant term

We factor 5ⁿ from the expression:

$$
\sqrt[n]{5^n\left(1+\frac{2^n}{5^n}\right)}
$$

Using the properties of exponents:

$$
=\sqrt[n]{5^n\left(1+\left(\frac{2}{5}\right)^n\right)}
$$

Now we separate the nth root:

$$
=5\sqrt[n]{1+\left(\frac{2}{5}\right)^n}
$$

### Step 3: Analyze the smaller term

Since:

$$
0<\frac{2}{5}<1
$$

We know that:

$$
\lim_{n\to\infty}\left(\frac{2}{5}\right)^n=0
$$

Therefore, the expression inside the root approaches:

$$
1+0=1
$$

### Step 4: Calculate the limit

Using the squeeze theorem:

$$
1\leq 1+\left(\frac{2}{5}\right)^n\leq 2
$$

Taking the nth root:

$$
1\leq
\sqrt[n]{1+\left(\frac{2}{5}\right)^n}
\leq\sqrt[n]{2}
$$

As n approaches infinity:

$$
\lim_{n\to\infty}1=1
$$

$$
\lim_{n\to\infty}\sqrt[n]{2}=1
$$

Therefore, by the squeeze theorem:

$$
\lim_{n\to\infty}
\sqrt[n]{1+\left(\frac{2}{5}\right)^n}=1
$$

Returning to the original expression:

$$
=5\cdot 1
$$

$$
\boxed{5}
$$

### Step 5: Explain why the dominant term matters

The term 5ⁿ grows much faster than 2ⁿ because its base is larger.

When we factor out 5ⁿ, the remaining expression approaches 1 after taking the nth root.

This means that the dominant exponential term determines the final result.

### Step 6: Compare with a quotient of polynomials

In a quotient of polynomials, we usually divide the numerator and denominator by the highest power of the variable.

For example, the dominant terms determine the ratio of the leading coefficients.

In this exercise, the method is different because the expression contains exponential terms and an nth root.

Instead, we factor out the dominant exponential term and use the properties of roots and exponents.

---

## Final Conclusion

The final result is:

$$
\boxed{
\lim_{n\to\infty}\sqrt[n]{5^n+2^n}=5
}
$$

The term 5ⁿ dominates because its base is greater than the base of 2ⁿ.

After factoring out 5ⁿ, the remaining expression approaches 1 under the nth root.

Therefore, the limit is equal to 5.
