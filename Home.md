# RobustArithmetic

**Verified interval arithmetic and rigorous enclosures for R, with correctly rounded elementary kernels.** Version 0.2.0.

Every operation in this package returns an **enclosure**: an interval that provably contains the exact real result. Not an estimate of it, not an error bar around it. If the true answer is a real number `y`, then `y` lies inside the returned interval, and that is a theorem about the code rather than an observation about a sample of inputs.

The guarantee is deliberately narrow, and the narrowness is the design. An enclosure that contains the answer may still be wide, and a wide enclosure is honest but not useful. Throughout the package the two properties are kept apart and reported apart: **validity** is never traded for **tightness**, and where a result cannot be tightened the package says so instead of narrowing it.

That discipline reaches the printed line too. `ra_add(ra_interval(1, 2), ra_interval(3, 4))` prints
`[3.9999999999999995, 6.000000000000001]` and not `[4, 6]`, because the interval it computed is the
first one and not the second: the endpoints are rounded **away** from each other so that the
decimals on the page contain the doubles underneath. A printed enclosure that does not enclose is
the one kind of error this package cannot afford to make.

## Pages

- **[The kernel](Kernel)** — the interval type, decorations, outward rounding, extended division.
- **[Elementary functions](Elementary-functions)** — the two levels, the correctly rounded kernel that travels with the package, its slack and safeguards, the precision ladder.
- **[Expressions and roots](Expressions-and-roots)** — natural and centered extensions, the interval Newton operator, the paving engine and its abstention.
- **[Fixed points on R^n](Fixed-point-certificates)** — the ball certificate, Brouwer and Banach separated, the two assemblers.
- **[Standards conformance](Standards-conformance)** — what is covered of IEEE Std 1788.1-2017 and what is not, including what the printed form of an interval guarantees.
- **[References](References)** — the full list, APA 7.

## Installation

```r
# install.packages("remotes")
remotes::install_github("IsadoreNabi/RobustArithmetic")
```

The package contains C code, so installing from source needs a C compiler (on Windows, Rtools). `Rmpfr` is a suggested dependency, not a required one. Without it the fast level works and the rigorous level refuses **by name** rather than silently degrading to the fast one — which is the behaviour a verified library owes its caller.

## The three commitments

**One. A refusal certifies nothing.** The hypotheses behind every certificate here are *sufficient and not necessary*. There is no test of exclusion in this package and no word of demonstrated absence. A map this package declines to certify may still have a fixed point in the ball; a root the solver does not report may still exist inside a box the budget never reached. What the package proves, it proves; what it declines, it declines without claiming the opposite.

**Two. The failure mode is a named abstention with its budget printed.** A subdivision loop that runs out of budget does not return the roots it happened to find as though the search had been exhaustive. It says it stopped and says what it spent. An abstention is information; a silently truncated answer is not.

**Three. Provenance travels with the number.** Every interval carries whether its bound rests on a theorem or on a measured convention. The fast level of the elementary functions is a *declared convention over a measured error*, and results that pass through it are marked as such — because a bound whose status the caller cannot see is a bound the caller cannot use responsibly.

## Why outward rounding is arithmetic and not a mode switch

R offers no way to change the processor's rounding mode, and changing it would not be a local act in any case: it is per-thread state of the processor, so it would govern every floating-point operation executed afterwards on that thread, inside this package or anywhere else. Outward rounding is therefore obtained arithmetically, from the predecessor and successor formulas of Rump, Zimmermann, Boldo and Melquiond (2009), which are valid under round-to-nearest and need no change to the environment.

```r
library(RobustArithmetic)
ra_pred(1)   # the largest double strictly below 1
ra_succ(1)   # the smallest double strictly above 1
```

## Quality gates

- Test suite with every gate enabled: **0 failing, 0 errors, 2 declared skips**, over 16 files; also with R built without long doubles and without `Rmpfr`.
- `R CMD check --as-cran`: **Status: OK** on three local configurations (system R; R without long doubles, with and without `Rmpfr`); with remote incoming checks, **1 NOTE**, the feasibility note.
- Real platforms: 27 check runs through GitHub Actions (the rhub workflow and a workflow that checks correct rounding against `Rmpfr` on each machine), including Windows, macOS on arm64 and Intel, Linux on x86_64 and arm64, sanitizers, valgrind and rchk.
- 60 exported functions.

## References

Rump, S. M. (2010). Verification methods: Rigorous results using floating-point arithmetic. *Acta Numerica, 19*, 287–449. https://doi.org/10.1017/S096249291000005X

Rump, S. M., Zimmermann, P., Boldo, S., & Melquiond, G. (2009). Computing predecessor and successor in rounding to nearest. *BIT Numerical Mathematics, 49*(2), 419–431. https://doi.org/10.1007/s10543-009-0218-z

Sibidanov, A., Zimmermann, P., & Glondu, S. (2022). The CORE-MATH project. In *2022 IEEE 29th Symposium on Computer Arithmetic (ARITH)* (pp. 26–34). IEEE. https://doi.org/10.1109/ARITH54963.2022.00014
