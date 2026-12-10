
# Exercise 4. Powers and Oscillation

## Question

Analyze the following sequences:

$$
\left(\frac{2}{3}\right)^n,\quad
\left(\frac{3}{2}\right)^n,\quad
(-1)^n,\quad
\frac{(-1)^n}{n}
$$

For each sequence, describe the type of behavior and justify your answer.

---

## Solution

### Step 1: Analyze the first sequence

Given sequence:

$$
a_n=\left(\frac{2}{3}\right)^n
$$

Since the base is between 0 and 1:

$$
0<\frac{2}{3}<1
$$

As n approaches infinity, the powers become smaller and smaller.

Therefore:

$$
\lim_{n\to\infty}\left(\frac{2}{3}\right)^n=0
$$

Important features:

- Behavior: Convergent
- Limit: 0
- The sequence is positive and decreasing.
- The terms approach zero.

**Conclusion:**

The first sequence converges to zero because its base is between 0 and 1.

---

### Step 2: Analyze the second sequence

Given sequence:

$$
a_n=\left(\frac{3}{2}\right)^n
$$

Since the base is greater than 1:

$$
\frac{3}{2}>1
$$

The powers increase as n increases.

Therefore:

$$
\lim_{n\to\infty}\left(\frac{3}{2}\right)^n=+\infty
$$

Important features:

- Behavior: Divergent
- Limit: +∞
- The sequence is positive and increasing.
- The terms grow without bound.

**Conclusion:**

The second sequence diverges to positive infinity because its base is greater than 1.

---

### Step 3: Analyze the third sequence

Given sequence:

$$
a_n=(-1)^n
$$

The value of the sequence alternates between -1 and 1.

For even values of n:

$$
(-1)^{2k}=1
$$

For odd values of n:

$$
(-1)^{2k+1}=-1
$$

Therefore, the sequence continues to alternate between two values.

Important features:

- Behavior: Oscillating
- Values: -1 and 1
- The sequence is bounded.
- The sequence does not approach a single value.

Therefore:

$$
\lim_{n\to\infty}(-1)^n
$$

does not exist.

**Conclusion:**

The third sequence is divergent because it oscillates between -1 and 1 without approaching a single limit.

---

### Step 4: Analyze the fourth sequence

Given sequence:

$$
a_n=\frac{(-1)^n}{n}
$$

The numerator alternates between -1 and 1, while the denominator increases without bound.

We can rewrite the absolute value:

$$
|a_n|=\frac{1}{n}
$$

As n approaches infinity:

$$
\lim_{n\to\infty}\frac{1}{n}=0
$$

Therefore, even though the signs alternate, the absolute values become smaller and smaller.

Using the squeeze theorem:

$$
-\frac{1}{n}\leq
\frac{(-1)^n}{n}
\leq\frac{1}{n}
$$

Since both bounds approach zero:

$$
\lim_{n\to\infty}\frac{(-1)^n}{n}=0
$$

Important features:

- Behavior: Convergent with oscillation
- Limit: 0
- The sequence alternates between positive and negative values.
- The absolute values decrease towards zero.

**Conclusion:**

The fourth sequence converges to zero because its oscillations become smaller as n increases.

---

### Step 5: Compare the four sequences

| Sequence | Behavior | Limit |
|---|---|---|
| (2/3)ⁿ | Convergent | 0 |
| (3/2)ⁿ | Diverges to infinity | +∞ |
| (-1)ⁿ | Oscillating and divergent | Does not exist |
| (-1)ⁿ/n | Oscillating and convergent | 0 |

### Step 6: General observations

The behavior of these sequences depends on the base and the presence of an alternating sign.

- If 0 < a < 1, then aⁿ approaches zero.
- If a > 1, then aⁿ grows without bound.
- If the sequence alternates between two fixed values, it may not have a limit.
- If an alternating sequence has terms whose absolute values approach zero, it can still converge to zero.

---

## Final Conclusion

The four sequences demonstrate different types of behavior:

1. (2/3)ⁿ converges to zero.
2. (3/2)ⁿ diverges to positive infinity.
3. (-1)ⁿ oscillates and has no limit.
4. (-1)ⁿ/n oscillates but converges to zero.

The important observation is that oscillation does not always prevent convergence. A sequence can alternate between positive and negative values and still converge if the absolute values approach zero.
