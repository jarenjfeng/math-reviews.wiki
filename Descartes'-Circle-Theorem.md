**Descartes' Circle Theorem** (also called the *kissing circle theorem*) is a formula that relates the sizes of four circles that are all mutually tangent to each other. 

First stated by René Descartes in 1643, the theorem is most elegantly expressed not in terms of radii, but in terms of **curvature**.

### 1. Curvature (The "Bend")

As we discussed earlier, the curvature (\(k\)) of a circle is the reciprocal of its radius (\(r\)):


$$
\[
k = \frac{1}{r}
\]
$$

A small circle has a large curvature (it bends a lot), while a large circle has a small curvature. A straight line can be thought of as a circle with infinite radius, so its curvature is **zero**.

### 2. The Formula

For four mutually tangent circles with curvatures \(k_1, k_2, k_3,\) and \(k_4\), Descartes' theorem states:

$$
(k_1 + k_2 + k_3 + k_4)^2 = 2(k_1^2 + k_2^2 + k_3^2 + k_4^2)
$$

If you know the curvatures of three circles (\(k_1, k_2, k_3\)), you can solve for the fourth (\(k_4\)) using this version of the formula:

\[
k_4 = k_1 + k_2 + k_3 \pm 2\sqrt{k_1 k_2 + k_2 k_3 + k_1 k_3}
\]

The \(\pm\) sign gives you **two possible answers**: one for a small circle that fits in the gap between the three circles, and another for a large circle that surrounds all three of them.

---

### Example 1: Three Equal Circles

Imagine you have three identical circles, each with a radius of 1. 

- Since \(r = 1\), the curvature of each is \(k = 1/1 = 1\).
- So, \(k_1 = 1\), \(k_2 = 1\), and \(k_3 = 1\).

Plug these into the formula to find \(k_4\):

\[
k_4 = (1 + 1 + 1) \pm 2\sqrt{(1)(1) + (1)(1) + (1)(1)}
\]
\[
k_4 = 3 \pm 2\sqrt{3}
\]

- **The positive solution** (\(k_4 = 3 + 2\sqrt{3} \approx 6.464\)): This is the small circle that fits snugly in the gap between the three original circles. Its radius is \(r_4 = 1/6.464 \approx 0.155\).
- **The negative solution** (\(k_4 = 3 - 2\sqrt{3} \approx -0.464\)): This is the large circle that wraps around and is internally tangent to all three original circles. The **negative** curvature signifies that it contains the other circles inside it. Its radius is \(r_4 = 1/0.464 \approx 2.155\).

---

### Example 2: A Line and Two Circles

Things get simpler when one of the "circles" is actually a straight line. 

Imagine two circles of radius 1 are sitting on a flat table, touching each other and the table. We want to find the radius of a smaller circle that fits in the gap between them and the table.

- The table is a straight line, so its curvature is \(k_1 = 0\).
- The two large circles have radius 1, so \(k_2 = 1\) and \(k_3 = 1\).

Using the formula:

$$
k_4 = (0 + 1 + 1) \pm 2\sqrt{(0)(1) + (1)(1) + (0)(1)}
\]
\[
k_4 = 2 \pm 2\sqrt{1} = 2 \pm 2
$$

This gives two solutions:

- \(k_4 = 2 + 2 = 4\) (radius \(r_4 = 1/4 = 0.25\))
- \(k_4 = 2 - 2 = 0\) (which is just the table/line itself)

So, the small circle that fits between the two circles and the table has a radius of **0.25**.

---

### Key Takeaways

- **Curvature is key**: The theorem only works cleanly when you use curvature (\(k = 1/r\)), not radius directly.
- **Two answers**: There are always two circles tangent to any three given mutually tangent circles (one small, one large).
- **Negative curvature**: A negative curvature means the circle surrounds the others.
- **Lines have zero curvature**: This allows the theorem to work for problems involving circles and straight lines.

If you have a specific set of three circles in mind, I can help you calculate the fourth!