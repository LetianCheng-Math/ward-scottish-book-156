# Proof notes and scope

## What is being tested

Ward's condition says that each secant to the surface from a fixed point makes a vanishing angle with a plane as the other endpoint approaches the point. This controls which directions may occur. It does not require the surface to realize every direction of the plane. In particular one must distinguish this question from regularity results that assume the entire tangent cone is a plane, such as [Ghomi and Howard, Theorem 1.1](https://arxiv.org/abs/1005.2761).

The exceptional set is measured on the surface. A large exceptional parameter set could have a small image. The argument constructs a single obstruction on the image, independent of any proposed system of coordinates.

## Checking the counterexample

1. **Boundary access.** The Riemann map has finite Dirichlet integral. At each scale use circular arcs inside the disk to cut off short boundary intervals. The sum of squares of the lengths of their images tends to zero. Along a subsequence, almost every boundary point for planar area lies far from its corresponding crosscut relative to the crosscut's length. All paths starting at that point must cross it. The null set is chosen before the paths, which is essential for handling every parametrization.
2. **Two-sided derivatives.** If a path through such a point has a nonzero two-sided derivative, its two outgoing branches have opposite unit directions. In the doubled surface those directions would be horizontal, so their planar projections contradict the common-direction conclusion of Lemma 1. With one-sided parameters any two nonzero outgoing velocities are parallel, still precluding rank two.
3. **Area and tangency.** The four-corner construction uses a variant of the Lance–Thomas curve described by [Nasso and Volčič, Section 5](https://doi.org/10.1007/s00013-022-01704-6). The curve itself has positive planar area. The lower area density of the closed region at every boundary point precludes a second tangent plane. On doubling, the boundary is counted once, and the two open sheets together have arbitrarily small area compared with it.
4. **Comparison across sheets.** The derivative of the height is bounded by a constant times the modulus of its own height. The ambient distance between points on different sheets is at least the sum of their heights. An estimate restricted to one sheet would miss precisely this comparison.

## Checking the converse

- The given parametrization is only assumed continuous and injective. Its restriction to a compact parameter disk is an embedding. Projection to the chosen plane has finite fibers there, since an accumulating fiber would give vertical secants.
- A turn on an arc in a slice might be surrounded by further turns. The nested-interval argument in Lemma 3 extracts a turn with two monotone sides or produces an infinite fiber. The former violates the divergent-integral uniqueness estimate.
- In Lemma 4, projection is used to show local connectedness of each compact level component before invoking arcwise connectedness. The polygonal approximation then rules out components trapped in the parameter disk's interior. These steps supply whole crossing arcs, not just a uniqueness assertion about graphs that might fail to exist.
- The conclusion about regular graphs is local on the **parameter domain**. Passing from this atlas to one global parametrization uses Whitney smoothing and [Hatcher's Theorem B](https://arxiv.org/abs/1312.3518). The negative answer does not depend on either theorem.

## Historical limits

The problem is dated in [Ulam's translation](https://www.osti.gov/servlets/purl/7218289#page=49) and the [Banach archive index](https://kielich.amu.edu.pl/Stefan_Banach/e-scottish-book.html). Ward's [1948 article](https://doi.org/10.1112/plms/s2-50.6.409) concerns surface parametrization. The [historical note in the Formal Conjectures file](https://github.com/Functor-Foundation/scottish-book/blob/3b3f0b51282389a4199d029e2d7769605f7503fe/FormalConjectures/ScottishBook/156.lean) describes a single-point criterion. The article's full text was unavailable in this search, and no assertion about its entire contents is needed for either proof.

The search did not locate an earlier claim resolving Problem 156. This records the scope of the search as of 17 December 2026. It does not establish priority.
