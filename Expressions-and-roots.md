# Expressions and roots

## The dependency problem, and the two extensions

Evaluating an expression by substituting an interval for each occurrence of the variable — the **natural extension** — is valid but often loose, because each occurrence is treated as if it varied independently of the others. This is the dependency problem, and it is the central obstacle of interval analysis (Moore, Kearfott, & Cloud, 2009).

```r
ra_eval_natural(quote(x^2 - x), list(x = ra_interval(0, 1)))
#> <ra_ivl[1]>
#> [-1.0000000000000003, 1.0000000000000005]_com

ra_enclose_expr(quote(x^2 - x), ra_interval(0, 1))
#> <ra_ivl[1]>
#> [-0.7500000000000008, 0.25000000000000073]_com
```

The second enclosure is substantially tighter, although the exact range is `[-0.25, 0]`. `ra_enclose_expr()` does not commit to one method: it intersects the enclosures produced by the **natural**, **mean value** (centered), and **monotonicity** routes because none of them dominates. The centered form wins on narrow intervals and loses on wide ones, and a monotonicity argument, when it applies, makes both moot by reducing the range to the endpoints.

```r
ra_enclose_expr(quote(x^2 - x), ra_interval(0, 1),
                methods = c("natural", "mean_value", "monotonic"),
                level = "rigorous")
ra_check_expr(quote(x^2 - x))
```

`ra_check_expr()` is the door that refuses an expression the engine cannot handle, **by name**, instead of evaluating something adjacent to it.

## Roots: the interval Newton operator

`ra_solve()` finds roots of a univariate expression over a box.

```r
ra_solve(quote(x^2 - 2), ra_interval(0, 2))
#> <ra_paving> roots of x^2 - 2 over [0, 2]_com
#>   verdict provenance: theorem
#>   unique roots: 1
#>     [1.4142135623730947, 1.4142135623730956]_trv  unique
#>   not excludable: 0
#>   absence demonstrated over the rest of the window (0 excluded boxes, theorem provenance)
#>   budget: 2 of 10000 boxes
```

The certified root prints as a pair and not as a single number because it *is*
a pair: an enclosure of `sqrt(2)` two units in the last place wide. The printed
decimals contain it; rounding them to nearest would have shown `[1.414214,
1.414214]`, which does not contain `sqrt(2)` at all.

The engine is the **Hansen–Sengupta** operator (Hansen & Sengupta, 1981; Hansen & Walster, 2004) with extended division and epsilon-inflated candidate verification, driven by a subdivision (paving) loop. `ra_newton_step()` exposes one step of it.

**The solver is univariate by contract.** `ra_newton_step()` stops on an argument of length other than one rather than doing something plausible in higher dimensions. For fixed points on `R^n` the package takes a different route entirely — see [Fixed points on R^n](Fixed-point-certificates).

## The three words, and the one that is not there

For each box the paving returns one of: a **unique** root (existence and uniqueness, by theorem), a box **not excludable** (nothing proved either way), or **exclusion** (no root there, demonstrated).

There is no fourth word meaning *there is definitely no root anywhere else*, unless the paving actually covered the window — and when it did not, it says so:

**The failure mode is a named abstention with its budget printed.** When `max_boxes` runs out, the loop declares that it stopped and reports what it spent. It does **not** return the roots found so far as though the search had been exhaustive. This matters more than any tightness result in the package: a silently truncated root set is indistinguishable, at the call site, from a complete one.

```r
ra_solve(quote(sin(x)), ra_interval(-20, 20), max_boxes = 50L)
```

## Monotonicity as a verification target

`ra_verify_monotonicity()` is an instrument aimed at the package's **own** elementary functions: it sweeps the declared monotonicity classes and checks that the implementation respects them. Turning the instrument on its own product, rather than only on an external reference, is what distinguishes a test of the library from a test of the thing the library was compared against.

## References

Hansen, E., & Sengupta, S. (1981). Bounding solutions of systems of equations using interval analysis. *BIT Numerical Mathematics, 21*(2), 203–211. https://doi.org/10.1007/BF01933165

Hansen, E., & Walster, G. W. (2004). *Global optimization using interval analysis* (2nd ed.). Marcel Dekker.

Moore, R. E., Kearfott, R. B., & Cloud, M. J. (2009). *Introduction to interval analysis*. Society for Industrial and Applied Mathematics. https://doi.org/10.1137/1.9780898717716

Neumaier, A. (1990). *Interval methods for systems of equations*. Cambridge University Press. https://doi.org/10.1017/CBO9780511526473
