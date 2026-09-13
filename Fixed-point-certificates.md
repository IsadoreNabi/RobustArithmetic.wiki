# Fixed points on R^n: a certificate that is a scalar inequality

## The design, and why it is not interval linear algebra

The interval Newton machinery of the previous page is **univariate by contract**. For fixed points of maps on `R^n` this package takes a different route, and the route is the whole point of the design: **the entire certificate reduces to a scalar inequality**.

A fixed point in `R^n` is therefore certified without interval matrices, without factorisations and without an interval spectral decomposition. The norm collapses the dimension into **three numbers**, and the caller may bound those three by any means they can defend — Gershgorin discs, Weyl's inequality, a closed-form spectrum, or a hand derivation.

```r
ra_ball_certificate(rho = 0.2, lipschitz = 0.5)
#> fixed point certificate over a ball in the unspecified norm
#>   confinement : certified by the lipschitz route, radius 0.40000000000000013
#>   contraction : certified, the fixed point is unique in the ball
#>   the centre is within 0.40000000000000014 of it
#>   bounds used : rho 0.20000000000000002, L 0.5, image not given
#>   provenance  : theorem
```

The three inputs are: `rho`, an upper bound on the residual at the centre, `‖Φ(c) − c‖`; `lipschitz`, an upper bound on a Lipschitz constant of `Φ` **over the ball**; and `image_radius`, an optional upper bound on `sup ‖Φ(x) − c‖` over the ball.

## Two theorems, kept apart

Confinement and contraction are certified **separately**, and the object says which theorem decided the verdict, because they are not the same statement.

- **Confinement** — the map carries the closed ball into itself — gives **existence** by Brouwer's theorem (Granas & Dugundji, 2003) and says nothing about what happens inside.
- **Contraction** adds **uniqueness and convergence** by the Banach fixed point theorem.

```r
ra_ball_certificate(rho = 0.24, lipschitz = 1.6, radius = 0.4, image_radius = 0.4)
#> fixed point certificate over a ball in the unspecified norm
#>   confinement : certified by the image route, radius 0.4
#>   contraction : not certified, so what happens inside is not claimed
#>   reason      : L = 1.6000000000000001 is not below one, so there is no contraction.
#>   bounds used : rho 0.24, L 1.6000000000000001, image 0.40000000000000003
#>   provenance  : theorem
```

**The two kinds of number on this card are rounded in opposite directions, on
purpose.** `radius` *identifies* the ball that was certified — and confinement
of one ball implies confinement of no other, larger or smaller — so it is
reproduced: the decimal shown reads back to the very same binary64 number.
Every other figure *bounds* an unknown — the distance to the fixed point, the
three premises — so each is rounded in the direction that keeps its sentence
true. A bound printed short would claim a tighter certificate than the one that
was earned.

That call is confined but not contractive, and it exists to show why the two routes are not redundant. Through the Lipschitz route the triangle inequality gives `‖Φ(x) − c‖ ≤ L·r + ρ`, so `L·r + ρ ≤ r` suffices — but with a positive residual that **forces** `L < 1`, which is Banach's hypothesis. The **image route** needs no Lipschitz constant at all, and is genuinely weaker than contraction. Without it, a package claiming to certify the two separately would be emitting the same certificate under two names.

## The two responsibilities that cannot be delegated

**The norm.** The three bounds must be measured in the *same* norm, and the package cannot check that. The label travels with the object and the responsibility is the caller's. Mixing norms silently is a failure mode indistinguishable, at run time, from a valid certificate.

**The ball, not the centre.** The Lipschitz constant must hold over the **whole ball**. A caller who bounds the derivative at the centre alone receives a certificate that means nothing, and no arithmetic can detect it. In one dimension the package closes that loop itself:

```r
ra_certify_fixed_point(quote(cos(x)), centre = 0.75, radius = 0.25)
```

`ra_certify_fixed_point()` derives *both* bounds over the ball from the expression, so the univariate door cannot be misused in that way.

## Rounding that makes an affirmative verdict provable

Every comparison is evaluated with the rounding that makes a *yes* provable: the left side of the confinement test rounds up and the right side rounds down, and the minimal radius divides an upward-rounded residual by a downward-rounded `1 − L`. When `L` is within an ulp of one that denominator can round to zero; the certificate is then **withheld with its reason**, never returned as an infinite radius.

The inequality `r ≥ ρ/(1 − L)` is used rather than re-evaluating `L·r + ρ ≤ r` in floating point, because the latter rounds its left side up twice and refuses cases that hold with equality. Measured: `ρ = 0.2`, `L = 0.5`, `r = 0.4` satisfy the inequality **exactly** in doubles, and two successors break it. Such a refusal is conservative and therefore not unsound — but it is a false negative on the boundary, which is what makes a certificate look weaker than its theorem.

## The two assemblers

Building the three scalars in the matrix case does not require factorising anything.

```r
ra_gershgorin(matrix(c(2, 0.1, 0.1, 3), 2, 2))
#> <ra_ivl[1]>
#> [1.8999999999999996, 3.1000000000000006]_com

ra_spectral_sum(ra_interval(1, 2), ra_interval(0.5, 0.7))
#> <ra_ivl[1]>
#> [1.4999999999999997, 2.700000000000001]_com
```

`ra_gershgorin()` encloses the spectrum from the matrix entries (Gershgorin's circle theorem; Horn & Johnson, 2013, §6.1). `ra_spectral_sum()` bounds a spectral quantity of a sum from bounds on its terms, which is Weyl's inequality (Horn & Johnson, 2013, §4.3) in the form a caller actually needs. Together they let the three scalars be assembled over a purely **scalar** arithmetic substrate.

## A refusal certifies nothing

The hypotheses are sufficient and not necessary, and there is no test of exclusion here. A map this file declines to certify may still have a fixed point in the ball. Nothing is claimed about the basin of attraction outside the ball, about periodic orbits, or about what happens inside a confined ball that is not a contraction. This is a **declared non-objective**, not an omission.

## References

Granas, A., & Dugundji, J. (2003). *Fixed point theory*. Springer. https://doi.org/10.1007/978-0-387-21593-8

Horn, R. A., & Johnson, C. R. (2013). *Matrix analysis* (2nd ed.). Cambridge University Press. https://doi.org/10.1017/CBO9781139020411

Neumaier, A. (1990). *Interval methods for systems of equations*. Cambridge University Press. https://doi.org/10.1017/CBO9780511526473

Rump, S. M. (2010). Verification methods: Rigorous results using floating-point arithmetic. *Acta Numerica, 19*, 287–449. https://doi.org/10.1017/S096249291000005X
