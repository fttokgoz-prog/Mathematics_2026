
# Exercise 7. Limit at a Point and Canceling a Factor

## Question

Compute the following limit:

$$
\lim_{x\to 3}\frac{x^2-4x+3}{x-3}
$$

Explain why the value of the function at x = 3 is not needed to compute the limit.

---

## Solution

### Step 1: Identify the indeterminate form

The given expression is:

$$
\lim_{x\to 3}\frac{x^2-4x+3}{x-3}
$$

First, we substitute x = 3 into the numerator and denominator:

$$
\frac{3^2-4(3)+3}{3-3}
$$

$$
=\frac{9-12+3}{0}
$$

$$
=\frac{0}{0}
$$

This is an indeterminate form, so we need to simplify the expression before calculating the limit.

### Step 2: Factor the numerator

We factor the quadratic expression:

$$
x^2-4x+3
$$

We look for two numbers whose product is 3 and whose sum is -4.

These numbers are -1 and -3.

Therefore:

$$
x^2-4x+3=(x-1)(x-3)
$$

Substituting this into the original expression:

$$
=\lim_{x\to 3}
\frac{(x-1)(x-3)}{x-3}
$$

### Step 3: Cancel the common factor

We cancel the common factor (x - 3):

$$
=\lim_{x\to 3}(x-1)
$$

This simplification is valid for x ≠ 3, which is sufficient for calculating the limit.

### Step 4: Calculate the limit

Now we substitute x = 3:

$$
=3-1
$$

$$
=2
$$

Therefore:

$$
\boxed{
\lim_{x\to 3}\frac{x^2-4x+3}{x-3}=2
}
$$

### Step 5: Explain why the function value at x = 3 is not needed

The original function is:

$$
f(x)=\frac{x^2-4x+3}{x-3}
$$

At x = 3, the denominator becomes zero.

Therefore, the original function is undefined at this point.

However, the limit describes the behavior of the function as x approaches 3, not necessarily its value at x = 3.

After simplification:

$$
f(x)=x-1,\quad x\neq 3
$$

As x approaches 3, the function approaches 2 from both sides.

Therefore, the limit exists even though the original function is undefined at x = 3.

---

## Final Conclusion

The final result is:

$$
\boxed{
\lim_{x\to 3}\frac{x^2-4x+3}{x-3}=2
}
$$

The numerator can be factored and the common factor (x - 3) can be canceled.

The function is undefined at x = 3, but its limit still exists because the function approaches 2 as x approaches 3.

This shows that the limit depends on the behavior of the function near a point, not necessarily on its actual value at that point.
