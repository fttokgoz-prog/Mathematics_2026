
# Exercise 12. Exponential Function Limit

## Question

Compute the following limit:

$$
\lim_{x\to 0}(1+3x)^{1/x}
$$

Connect the result with the limit from Exercise 5 and show the appropriate transformation.

---

## Solution

### Step 1: Identify the classical limit

The given expression is:

$$
\lim_{x\to 0}(1+3x)^{1/x}
$$

We use the classical limit from Exercise 5:

$$
\lim_{t\to 0}(1+t)^{1/t}=e
$$

Our goal is to transform the given expression into this standard form.

### Step 2: Introduce a substitution

We set:

$$
t=3x
$$

Therefore:

$$
x=\frac{t}{3}
$$

As x approaches zero, t also approaches zero.

Substituting into the original expression:

$$
\lim_{t\to 0}
(1+t)^{3/t}
$$

### Step 3: Rewrite the exponent

Using the exponent rule:

$$
a^{3/t}=(a^{1/t})^3
$$

We obtain:

$$
=\lim_{t\to 0}
\left((1+t)^{1/t}\right)^3
$$

### Step 4: Apply the classical limit

From Exercise 5, we know that:

$$
\lim_{t\to 0}(1+t)^{1/t}=e
$$

Therefore:

$$
=\left(\lim_{t\to 0}(1+t)^{1/t}\right)^3
$$

Substituting the value:

$$
=e^3
$$

### Step 5: State the final result

The required limit is:

$$
\boxed{
\lim_{x\to 0}(1+3x)^{1/x}=e^3
}
$$

Numerically:

$$
e^3\approx 20.0855
$$

---

## Final Conclusion

The final result is:

$$
\boxed{e^3}
$$

We used the substitution t = 3x to transform the original expression into the classical limit from Exercise 5.

The important observation is that the coefficient 3 inside the parentheses becomes the exponent of e.

Therefore, the limit is equal to e³.
