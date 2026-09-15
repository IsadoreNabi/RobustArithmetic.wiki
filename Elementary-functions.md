# Elementary functions: two levels, a correctly rounded kernel, a precision ladder

## Why there are two levels and not one

Elementary functions are provided at two levels, and the difference between them is a difference in **what can be proved**, not merely in speed.

The **fast** level evaluates fifteen functions with correctly rounded CORE-MATH kernels compiled into the package (Sibidanov, Zimmermann & Glondu, 2022), and the square root with the hardware operation, and widens the result by a declared slack. The **rigorous** level evaluates over `Rmpfr` through a directed-rounding bridge. When a verdict would otherwise fall inside the slack — that is, when the fast level cannot decide the question being asked — the package **escalates** through a ladder of precisions rather than returning a confident answer it cannot defend.

```r
ra_elem("exp", ra_interval(0, 1))
#> <ra_ivl[1]>
#> [0.9999999999999997, 2.718281828459046]_com*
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

## Why the kernel travels with the package

A published accuracy figure for a math library does not certify what R computes, because **R does not reach the platform's math library along a single fixed path**. On Windows, for instance, `R.dll` imports some elementary functions from the C runtime and compiles others in from the mingw-w64 library, which evaluates them with x87 extended-precision instructions and publishes no error bound for them. A slack derived for one library would not certify another.

The fast level therefore does not use the platform's library at all. The CORE-MATH kernels return the correctly rounded result, whose error is at most half a unit in the last place, and the two operations they depend on, `fma` and `roundeven`, come from a header of the package rather than from the platform: the FMA instruction where the compiler guarantees it, and otherwise the `fma` of musl with an exact final scaling. The slack follows from that bound by a pre-registered formula, `ceiling(2e + 1)` with `e = 0.5`, which gives **two outward steps** for all sixteen functions:

```r
ra_slack("exp")
#> [1] 2
```

The provenance stays **measured**: correct rounding of the included kernels is verified numerically, against MPFR on millions of hard cases and on every platform the package is checked on, rather than established here as a theorem for each kernel. `ra_measure_library_error()` measures the included route against MPFR on the machine at hand.

## Safeguards

At load, 128 sentinels, eight hard cases per function with values computed independently with MPFR, are compared bit for bit with the included evaluator. `ra_fast_level_status()` reports whether the fast level is degraded and why:

```r
ra_fast_level_status()$degraded
#> [1] FALSE
```

If the fast level is degraded, the first affected result emits a single warning of class `ra_fast_level_unsafe` and is recomputed at the rigorous level, with `theorem` provenance; without `Rmpfr`, each affected evaluation fails with an error of that class. A healthy session prints no startup message.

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

Sibidanov, A., Zimmermann, P., & Glondu, S. (2022). The CORE-MATH project. In *2022 IEEE 29th Symposium on Computer Arithmetic (ARITH)* (pp. 26–34). IEEE. https://doi.org/10.1109/ARITH54963.2022.00014
