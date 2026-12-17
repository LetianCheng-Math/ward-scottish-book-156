# Geometric tangent planes and a sharp regularity criterion

**Letian Cheng** · Research draft · 17 December 2026

[Eight-page paper](paper.pdf) · [LaTeX source](paper.tex) · [Proof notes and scope](NOTES.md)

On **23 March 1937**, A. J. Ward asked whether a surface with a geometric tangent plane at every point always admits coordinates with two independent partial derivatives except over a set of surface area zero. The original question appears on [page 43 of the Scottish Book](https://www.osti.gov/servlets/purl/7218289#page=49).

## A proposed negative answer

Theorem A constructs a topological sphere with a **unique, continuously varying tangent plane everywhere**. On a set occupying more than 99% of its area, every continuous curve in the sphere that has a two-sided velocity at such a point must have velocity zero there. The fraction can be made arbitrarily close to one. Removing one point away from this set gives a surface parametrized by the plane.

This rules out every continuous reparametrization of the kind Ward asks for. The obstruction applies to the two coordinate curves separately, even if one only asks for partial derivatives.

## What restores regular coordinates?

Let $P_p$ denote the plane at $p$, translated to the origin. Suppose the orthogonal projections onto these planes vary locally by at most $C\omega(|p-q|)$ in operator norm, for a continuous nondecreasing concave modulus $\omega$ that vanishes only at zero.

| Condition | Result proposed in the paper |
| --- | --- |
| $\int_0^1 dt/\omega(t)<\infty$ | A counterexample exists with this modulus. |
| $\int_0^1 dt/\omega(t)=\infty$ | Every such parametrized surface has local regular graphs and admits a regular $C^1$ reparametrization. |

The threshold is sharp as a guarantee for the whole class. A single counterexample can satisfy every Hölder exponent below one. At log-Lipschitz continuity the positive theorem applies.

## Reading the paper

- Pages 2–5 give the obstruction and the counterexample, independently of the converse.
- Pages 5–7 develop the converse using planar level sets and uniqueness for ordinary differential equations.
- Page 8 gives the logarithmic family of examples and references.

The [Functor Foundation entry](https://github.com/Functor-Foundation/scottish-book/blob/3b3f0b51282389a4199d029e2d7769605f7503fe/FormalConjectures/ScottishBook/156.lean) records the problem and its interpretations. It explicitly cautions that the later literature status is uncertain. The draft proposes an unconditional solution and a separate sharp regularity result. Both await independent review. There is no claim of priority or Lean verification.

Run `pdflatex paper.tex` twice with TikZ and TeX Gyre Termes available. The distributed PDF includes running headers and page numbers added after typesetting.
