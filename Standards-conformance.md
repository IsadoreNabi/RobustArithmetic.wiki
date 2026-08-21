# Standards conformance

## Why conformance is not claimed

**Conformance with IEEE Std 1788.1-2017 is not claimed**, and the reason is the standard's own. Its subclause 1.5 makes conformance a list of requirements that an implementation *shall* satisfy, with **no partial grade to claim**. A package that satisfied most of the list and advertised itself as conforming would be making a statement the standard does not license.

What this package does instead is state, **measured one requirement at a time**, what it follows and what it does not. That statement lives in the package documentation, in the `DESCRIPTION`, and here.

## What is covered

- The **interval type** and the **decoration system** of clause 5.
- **22 of the 39** arithmetic operations of Table 4.1.
- The **seven** numeric functions of Table 4.3.

```r
ra_operator_table("functions")
ra_operator_table("operators")
ra_operator_table("excluded")
ra_verify_operator_table()
```

`ra_operator_table()` prints the coverage **as data** rather than as prose, and `ra_verify_operator_table()` checks the claim against the code. A coverage claim written only in a vignette is a claim nothing can falsify; one that a verifier reads off the code is a claim that goes stale loudly.

## What is not covered

- The **cancellative** operations.
- The **interval comparison relations**.
- The **text input** of subclause 6.8.2 — `textToInterval` and, with it, the interval literals of 6.6 as an *input* syntax. Text is produced; it is not read back.
- The **interchange representation** of subclause 7.3.
- The **tightest accuracy** that subclause 6.5.2 requires of the basic operations — here the results are one unit in the last place wider at each end.

## What the text output guarantees

The **text output** of subclause 6.8.3 *is* covered, by `ra_interval_to_text()` and by the printing
of every interval. The criterion is the one subclause 6.6.2 fixes and not a weaker one that
resembles it: the value of the literal `[l, u]` is the **mathematical** interval `[l, u]`, the
decimals read exactly — not the doubles they happen to round to. So the lower endpoint is rounded
**down** and the upper endpoint **up**, each to the fewest digits that carry the proof.

The distinction matters, and it is easy to miss. The shortest decimal string that reads back to the
identical double looks like it must contain the interval, and does not: for the double
`0.1 + 5e-17` that string is `0.10000000000000006`, whose exact value lies **below** the endpoint.
It passes the round trip and fails the standard.

Tightness is left implementation-defined by 6.8.3, and what this implementation defines is stated
rather than left to be discovered: **the value of the string is contained in `[ra_pred(lo),
ra_succ(hi)]`**, so converting an interval to text never costs more than one operation of the
arithmetic costs. Numbers that are decimals exactly — `-2.5`, `3.75`, `1e-3`, every power of two —
print as themselves, at their own length.

The **uncertain form** `m?r` of 6.6.2 is not emitted, and no conversion specifier selects it.

## The tightness shortfall

The last item of the list above is the one worth dwelling on: it is a *tightness* shortfall and not a *validity* shortfall. The enclosures still contain the exact result; they are one ulp wider at each end than the standard's tightest requirement. Reporting the two properties separately is the discipline the whole package rests on.

## A note on the standard's own structure

The simplified standard (IEEE Std 1788.1-2017) has **no partial-conformance grade**, and its clause 6 ends at subclause 6.8 — which is why the list above cites 6.5.2 and 6.8 and no further. It is a simplification of the full IEEE Std 1788-2015, whose flavours and decoration system it narrows to the set-based flavour used here.

## References

IEEE. (2015). *IEEE standard for interval arithmetic* (IEEE Std 1788-2015). Institute of Electrical and Electronics Engineers. https://doi.org/10.1109/IEEESTD.2015.7140721

IEEE. (2018). *IEEE standard for interval arithmetic (simplified)* (IEEE Std 1788.1-2017). Institute of Electrical and Electronics Engineers. https://doi.org/10.1109/IEEESTD.2018.8277144

IEEE. (2019). *IEEE standard for floating-point arithmetic* (IEEE Std 754-2019). Institute of Electrical and Electronics Engineers. https://doi.org/10.1109/IEEESTD.2019.8766229

Revol, N. (2017). Introduction to the IEEE 1788-2015 standard for interval arithmetic. In A. Abate & S. Boldo (Eds.), *Numerical software verification* (pp. 14–21). Springer. https://doi.org/10.1007/978-3-319-63501-9_2
