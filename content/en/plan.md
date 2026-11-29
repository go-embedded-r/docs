---
title: "Plan"
weight: 10
description: "The milestones: M0, M1 and M2 are done (v0.7.0), M3 (base R) is in progress, M4 to M8 are planned."
---

<!-- From the README and docs/m3-plan.md of go-embedded-r/r on main (status table). Change those first, then here. -->

**Status: in development.** M0, M1 and M2 are done, released as
[v0.7.0](https://github.com/go-embedded-r/r/releases/tag/v0.7.0) of
[go-embedded-r/r](https://github.com/go-embedded-r/r); M3 started in v0.8.0 and the current release is
[v0.34.1](https://github.com/go-embedded-r/r/releases/tag/v0.34.1) (slices
1 to 3 were v0.3.0 to v0.5.0, whose regex v0.6.0 replaced with a port of TRE; slice 2 was v0.3.0; v0.4.0 makes the `Eval`
limits bounded by default, see [Eval API]({{< relref "eval-api" >}}); the parser was
[v0.1.0](https://github.com/go-embedded-r/r/releases/tag/v0.1.0), deparse
[v0.2.0](https://github.com/go-embedded-r/r/releases/tag/v0.2.0)). The plan is
[`bib/r.md`](https://github.com/go-scikit/roadmap/blob/main/bib/r.md) of
[go-scikit/roadmap](https://github.com/go-scikit/roadmap). Every stage is
checked against the pinned GNU R 4.6.2, never against expectations written by
hand.

| Milestone | Contents | State |
| --- | --- | --- |
| M0 oracle harness | `internal/oracle`, `cmd/roracle`, `rds` (serialization reader and writer), golden files | **done** |
| M1 parser | `syntax`: lexer, parser, AST with source map, tokens, R's parse errors, `deparse`, `TopLevelNames` | **done** |
| M2 evaluator | `eval`: values, environments, promises, closures, control flow, replacement functions, subsetting, attributes, S3 dispatch, conditions, printing, the `Eval` API with limits; 175 of the 210 primitives (the other 35 refused with an explanatory error) and 110 base closures, environments as values, the apply family, character functions, regular expressions (a port of TRE, [go-embedded-r/tre](https://github.com/go-embedded-r/tre)), the math group, factors, matching, collation | **done, slices 1 to 4** (v0.7.0); see [Evaluator]({{< relref "evaluator" >}}), [Regular expressions]({{< relref "regex" >}}) and [Eval API]({{< relref "eval-api" >}}) |
| M3 base R | the rest of what `library(base)` exports, rewritten clean room; 82.1 % of base's 1 362 exports agree with R 4.6.2 at v0.28.0 (1 118; 82.1 % at v0.27.0 (1 118); 81.6 % at v0.26.0 (1 111); 81.1 % at v0.25.0 (1 105); 79.1 % at v0.24.0 (1 077); 75.8 % at v0.23.0 (1 033); 69.2 % at v0.22.0; 66.7 % at v0.20.0 and v0.21.0; 66.4 % at v0.19.0; 63.8 % at v0.18.0; 57.4 % at v0.17.0; 48.4 % at v0.16.0; 43.4 % at v0.15.0; 40.8 % at v0.14.0 and v0.14.1; 37.7 % at v0.13.0, 33.9 % at v0.12.0, 26.4 % at v0.11.0, 24.4 % at v0.10.0, 23.3 % at v0.9.0, 22.2 % at v0.8.0, 19.8 % at v0.7.0, 14.4 % at v0.6.0); slices 5 to 23 done (vectors, strings, conditions and the call stack, environments and namespaces, dates and times, connections and files, matrices, arrays and grouping, complex and raw types with expression vectors and binary connections, data frames and table, `summary`, `all.equal`, group methods and function objects, version numbers, dates and times, `strwrap`, `pretty`, `dput`, `by`, `file.info`, formulas and `terms`, `model.frame`, `aggregate`, `str`, `rowsum`, `Vectorize`, `warnings`, readers and writers of tables, `xtabs`, descriptive statistics bound to go-statistics/stats, `pchisq`, `qchisq`, the `summary.table` test, linear algebra on go-ndarray, `qr`, `rcond`, the contrasts, `model.matrix`, `ftable`, `ecdf`, `poly`, `read.fwf`, `choose`, `findInterval`, `encodeString`, `lchoose`, `abbreviate`, `agrep`, the locale family) | **ended at slice 23** (v0.25.0); see [M3 plan / base coverage]({{< relref "m3-plan" >}}) |
| M4 numerics | `.Random.seed` streams, special functions, d/p/q/r of `stats`, optimisers and `integrate`, bound to go-numerics, go-statistics and go-ndarray with a stated error bound per slice; slices 24 to 31 and the upstream gaps in [M4 plan / numerics]({{< relref "m4-plan" >}}) | **done, slices 24 to 32b** (M4 is complete, with no refusal left): slice 32b (`optim(method = "SANN")`, `nlm`, `nlminb`) done, v0.34.0, and patch v0.34.1; slice 31 (`integrate`) done, v0.33.0; slice 30 (`optim`, `optimHess`, `constrOptim`; `SANN`, `nlm` and `nlminb` were refused until v0.34.0) done, v0.32.0; slice 29 (`optimize`, `uniroot`, `polyroot`) done, v0.31.0; slice 28 (the `r*` samplers, `.Random.seed` identical to R's) done, v0.30.0; slice 27 (discrete, rank and studentized-range d/p/q) done, v0.29.0; slice 26 (continuous d/p/q) done, v0.28.0; slice 25 (special functions) done, v0.27.0; slice 24 (random streams) done, v0.26.0 |
| M5 to M8 | graphics, notebook bridge, WebAssembly playground, CRAN ports | **planned** |

Nothing in the M4 to M8 row exists yet. The README's table groups M3 to M8 as
"base, stats, regex, graphics, notebook bridge, wasm playground, CRAN ports"; the
split of M4 onwards is not assigned subject by subject there, and this page does
not assign it either.

## Known gaps of M1

- the effect of `#line` directives on the line numbers of later errors;
- `parse(file=)` encoding options;
- an invalid UTF-8 input is parsed as R's lexer does, and for such text R
  cannot produce parse data, so its tokens are not compared;
- numeric constants that deparse differently on some platforms: see
  [Deparse]({{< relref "deparse" >}}).

See [The parser]({{< relref "parser" >}}) for the parity measurements.
