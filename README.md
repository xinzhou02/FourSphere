# Yau’s Four Sphere Conjecture

## Existence of four embedded minimal spheres in S³ with an arbitrary metric

We prove that for every smooth Riemannian metric on the 3-sphere S³, there are **at least four distinct embedded minimal 2-spheres**.

[Read the paper (PDF)](four-embedded-minimal-spheres.pdf) · [View the LaTeX source (.tex)](four-embedded-minimal-spheres.tex)

## Stacking minimal two-spheres at a degenerate maximum

Let Σ be a smooth, closed, embedded, two-sided minimal 2-sphere in a Riemannian 3-manifold. Suppose its first stability eigenvalue is zero and it *expands on both sides*, meaning that each side admits a local foliation whose leaves have mean curvature vectors pointing strictly away from Σ.

For every sufficiently large integer *n*, the proposed construction joins *n* sheets near Σ with *n* − 1 catenoidal necks, one between each consecutive pair. The result is a single embedded minimal 2-sphere in the original metric. As *n* increases, these spheres converge to Σ in Hausdorff distance while their areas grow without bound. Thus every neighborhood of Σ contains **infinitely many distinct embedded minimal 2-spheres**.

[Read the working proof (PDF)](sphere-stacks.pdf) · *The argument awaits independent verification.*

### Connection to the Four Sphere Conjecture

Suppose a smooth metric on S³ admitted at most three distinct embedded minimal 2-spheres. The min–max argument in the first paper would then yield a stable minimal 2-sphere that expands on both sides (Setting 3.11 and Lemma 6.7). Stability rules out a negative first eigenvalue, and a positive one would force contraction on both sides (Lemma 3.3). The first eigenvalue must therefore be zero.

In this non-generic case, stacking offers an alternative proof. The auxiliary metric used in the min–max argument agrees with the original metric near this sphere (Proposition 3.1). Since the construction is local, it would produce infinitely many distinct embedded minimal 2-spheres in the original metric, contradicting the assumption of at most three.

## Acknowledgments

We thank Ziyang Qin for helping us prepare this repository.
