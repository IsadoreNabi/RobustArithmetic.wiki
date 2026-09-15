# The kernel: intervals, decorations, outward rounding

## The interval type

Intervals are represented in the **inf-sup** (endpoint) form of the set-based flavour of the interval standard: a lower endpoint, an upper endpoint, and a decoration.

```r
x <- ra_interval(1, 2)
y <- ra_interval(3, 4)
ra_add(x, y)   # [3.9999999999999995, 6.000000000000001]_com
ra_mul(x, y)   # [2.9999999999999995, 8.000000000000002]_com
```

**Those endpoints are not a printing defect, and they are the whole point.**
The sum of `[1, 2]` and `[3, 4]` is not `[4, 6]`: it is `[4, 6]` widened by one
unit in the last place at each end, because that is what makes the enclosure
provable without touching the processor's rounding mode. The interval that the
package computes has always been that one. What changed in the printing is that
it now says so: the pair of decimals on the page **contains** the pair of
doubles underneath, read exactly, as subclause 6.8.3 requires. Rounding each
endpoint to nearest — which is what every printing default in R does — showed
`[4, 6]`, an interval *narrower* than the one held, and therefore a claim the
object does not support.

A number that is a decimal exactly still prints as itself: `ra_interval(-2.5,
3.75)` prints `[-2.5, 3.75]_com`, at the same length as before. The digits
appear only where something is owed.

Accessors: `ra_inf()`, `ra_sup()`, `ra_mid()`, `ra_rad()`, `ra_wid()`, `ra_mag()`, `ra_mig()`. Set operations: `ra_hull()`, `ra_intersect()`. Predicates: `ra_is_empty()`, `ra_is_entire()`, `ra_is_nai()`. Special values: `ra_empty()`, `ra_entire()`, `ra_nai()`.

## Decorations, and the one correction worth knowing

The decoration records what is known about the operation that produced the interval, in the sense of clause 5 of the standard. The ladder runs `com` → `dac` → `def` → `trv` → `ill`.

**A domain error is `trv`, not `ill`.** This is a correction the standard itself forced: `ill` is reserved for a Not-an-Interval, that is, for an *invalid construction* and its propagation. Evaluating `log([-1, 2])` or `1/[-1, 1]` is not an invalid construction — it is a well-formed operation on part of whose input the function is undefined, and the strongest decoration that survives is `trv`.

```r
ra_elem("log", ra_interval(-1, 2))   # decorated trv, not ill
ra_div(ra_interval(1, 1), ra_interval(-1, 1))
```

`ra_dec()` and `ra_set_dec()` read and set the decoration; `ra_prov()` reads the provenance, which is a separate axis and answers whether the bound rests on a theorem or on a measured convention.

## Outward rounding without touching the rounding mode

The endpoints of a computed interval are rounded **outward**, so an enclosure can only grow and never silently shrink past the true result.

R cannot change the processor's rounding mode, and doing so would not be a local act: it is per-thread processor state and would govern every subsequent floating-point operation on that thread, in this package or anywhere else. The package therefore obtains outward rounding **arithmetically**, through the predecessor and successor formulas of Rump, Zimmermann, Boldo and Melquiond (2009), which are valid under round-to-nearest.

```r
ra_pred(1); ra_succ(1)
ra_round_out(0.1, 0.2)
```

The formulas hold for every finite argument **outside a narrow strip** around the subnormal threshold, and the exceptional arguments are not sampled — they are enumerated: the eight doubles at `2^-1022` and `2^-1021` and their negatives. That is why the corresponding assertion in the test suite is structural rather than statistical.

## Extended division

Dividing by an interval that contains zero is where a naive implementation quietly returns nonsense. The mathematically correct answer is a *pair* of intervals, and the package returns the pair.

```r
ra_div_extended(ra_interval(1, 2), ra_interval(-1, 1))
#> $first
#> <ra_ivl[1]>
#> [-Inf, -0.9999999999999998]_trv
#>
#> $second
#> <ra_ivl[1]>
#> [0.9999999999999998, Inf]_trv
#>
```

This is what makes the interval Newton operator usable on intervals straddling a critical point, which is the situation the operator exists for (Hansen & Walster, 2004; Neumaier, 1990).

## Safeguards

`ra_sentinels()` and `ra_check_sentinels()` expose the 128 sentinels that are compared bit for bit with the included elementary-function evaluator at load, and `ra_fast_level_status()` reports whether the fast level is degraded and why. The fast level does not depend on the platform's math library, so there is no environment to anchor a slack to: see [Elementary functions](Elementary-functions).

## References

Hansen, E., & Walster, G. W. (2004). *Global optimization using interval analysis* (2nd ed.). Marcel Dekker.

IEEE. (2018). *IEEE standard for interval arithmetic (simplified)* (IEEE Std 1788.1-2017). Institute of Electrical and Electronics Engineers. https://doi.org/10.1109/IEEESTD.2018.8277144

Neumaier, A. (1990). *Interval methods for systems of equations*. Cambridge University Press. https://doi.org/10.1017/CBO9780511526473

Rump, S. M., Zimmermann, P., Boldo, S., & Melquiond, G. (2009). Computing predecessor and successor in rounding to nearest. *BIT Numerical Mathematics, 49*(2), 419–431. https://doi.org/10.1007/s10543-009-0218-z
