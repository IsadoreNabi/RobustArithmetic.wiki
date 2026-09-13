# Elementary functions: two levels, a measured slack, a precision ladder

## Why there are two levels and not one

Elementary functions are provided at two levels, and the difference between them is a difference in **what can be proved**, not merely in speed.

The **fast** level evaluates over the system math library and widens the result by a declared slack. The **rigorous** level evaluates over `Rmpfr` through a directed-rounding bridge. When a verdict would otherwise fall inside the slack — that is, when the fast level cannot decide the question being asked — the package **escalates** through a ladder of precisions rather than returning a confident answer it cannot defend.

```r
ra_elem("exp", ra_interval(0, 1))
#> <ra_ivl[1]>
#> [0.9999999999999996, 2.7182818284590465]_com*
#> * measured provenance: fast-level slack, a declared convention over a measured error, not a theorem

ra_has_mpfr()
ra_elem("exp", ra_interval(0, 1), level = "rigorous")
#> <ra_ivl[1]>
#> [1, 2.7182818284590456]_com
ra_precision_ladder()
#> [1] 106 212 424 848
ra_elem_escalate("sin", ra_interval(1, 1),
                 function(iv) ra_wid(iv) < 2^-52)
#> <ra_escalation>
#> sin([1, 1]_com) = [0.8414709848078965, 0.8414709848078967]_com  [settled at 106 bits]
```

The asterisk is not decoration. It is the package refusing to let a measured convention pass for a theorem.

## The slack is measured, not assumed

A published accuracy figure for a math library does not certify what R computes, and the reason is not pedantry: **R does not reach the system libm along a single fixed path**. The evaluation route depends on how the call is made, so a bound taken from a vendor document may describe a routine that never runs. `ra_measure_library_error()` measures the error against the library that is actually installed, and `ra_slack()` reports the value in force.

```r
ra_slack("exp")
ra_environment_anchor()
```

`ra_environment_anchor()` matters because a slack is only valid for the environment it was measured in. Moving the package to another machine, another R build or another libm invalidates the measurement, and the anchor is what lets a later reader see that.

## The bridge to Rmpfr, and its one trap

The rigorous level rests on `Rmpfr` (Maechler, 2024) for multiple-precision arithmetic, with directed rounding supplied by the bridge rather than by `Rmpfr`'s arithmetic, whose operators do not take a rounding mode.

**The conversion back to double is directed, never naive.** Going through `as.numeric()` rounds to nearest and can underflow silently, which would turn a valid enclosure into an invalid one at the very last step. The bridge uses the directed conversion.

```r
if (ra_has_mpfr()) {
  e <- ra_enclose_mpfr(exp(Rmpfr::mpfr("1", 200L)))
  e$hi - e$lo
}
```

Without `Rmpfr` installed, the rigorous path **refuses by name**:

```r
ra_message_no_mpfr("the escalation of exp() to 212 bits")
```

It does not fall back to the fast level. A verified library that quietly downgrades its guarantee is worse than one that stops, because the caller keeps the result and loses the warning.

## Periodic functions

For the trigonometric functions the interesting question is not the endpoints but the **interior extrema**: whether the interval contains a critical point of `sin`/`cos` or a pole of `tan`. Those points are all of the form `q·π + k·(m·π)`, and `ra_periodic_frontier()` locates them rigorously.

A degenerate interval skips the search **by theorem**: no double is a pole, because every pole is irrational.

## References

Fousse, L., Hanrot, G., Lefèvre, V., Pélissier, P., & Zimmermann, P. (2007). MPFR: A multiple-precision binary floating-point library with correct rounding. *ACM Transactions on Mathematical Software, 33*(2), Article 13. https://doi.org/10.1145/1236463.1236468

Maechler, M. (2024). *Rmpfr: R MPFR — multiple precision floating-point reliable* (R package). Comprehensive R Archive Network. https://CRAN.R-project.org/package=Rmpfr

Muller, J.-M., Brisebarre, N., de Dinechin, F., Jeannerod, C.-P., Lefèvre, V., Melquiond, G., Revol, N., Stehlé, D., & Torres, S. (2018). *Handbook of floating-point arithmetic* (2nd ed.). Birkhäuser. https://doi.org/10.1007/978-3-319-76526-6

Rump, S. M. (2010). Verification methods: Rigorous results using floating-point arithmetic. *Acta Numerica, 19*, 287–449. https://doi.org/10.1017/S096249291000005X
