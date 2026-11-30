---
title: "Evaluator"
weight: 27
description: "M2, package eval: the design choices, slices 1 to 4 (175 of 210 primitives and 110 base closures, 7 025 goldens at v0.28.0), judged by the oracle; M2 is complete, and M3 has added a base library, strings, conditions, environments, namespaces and dates and times."
---

<!-- From the README of go-embedded-r/r on main (v0.12.1) and its docs/m2-design.md. Change the repository's README and design first, then here. -->

**Status: M2 is complete (slices 1 to 4)**, in
[v0.7.0](https://github.com/go-embedded-r/r/releases/tag/v0.7.0)
([pull request 12](https://github.com/go-embedded-r/r/pull/12), 2026-11-07):
175 of R's 210 primitives and 110 base closures, 1 154 of 1 154 goldens at
that release. The
other 35 primitives are **refused with an error that says why**
(`eval.Unsupported`, listed by `go run ./cmd/rparity missing`, not counted as
implemented): the complex and raw types, S4, formulas and expression vectors,
foreign calls (`.C`, `.Call`, `.External*`, `.Fortran`, `lazyLoadDBfetch`),
`.Internal`, and the tracing and debugging primitives. M3, base R, has started:
see [M3 plan / base coverage]({{< relref "m3-plan" >}}).

Later releases, all 2026-11-07: v0.7.1
([pull request 13](https://github.com/go-embedded-r/r/pull/13)) takes tre v0.1.1
and streams the `sub`/`gsub` loop (`BenchmarkGsubGroup`, 20 000 lines: 247k to 87k
allocations per operation, 9.0 to 4.6 MB per operation; the timing against R is
deferred because of machine load, so no speed is claimed). v0.8.0 (slice 5)
starts the base library: our own R in `eval/baselib/*.R` (BSD, clean room) plus
Go natives, **1 202 of 1 202 goldens**, vector fuzz 18 000 of 18 000, base
coverage 22.2 %. v0.8.1
([pull request 16](https://github.com/go-embedded-r/r/pull/16)) takes tre v0.1.3.
v0.8.2 ([pull request 18](https://github.com/go-embedded-r/r/pull/18)) makes
arithmetic, comparison and `&`/`|` on two arrays with different dims raise R's
`non-conformable arrays`, and an array against a longer vector raise `dims
[product n] do not match the length of object [m]` (zero-length arrays are fine,
as in R); it also keeps dimnames padding in step (both were FuzzEval crashers).
v0.9.0 and v0.9.1 (slice 6) add the string and format functions. v0.10.0 (slice 7)
adds restarts and the call stack, **1 302 of 1 302 goldens**, base coverage 24.4 %
(23.3 % at v0.9.0). v0.11.0
([pull request 27](https://github.com/go-embedded-r/r/pull/27), 2026-11-08, slice
8) adds environments and a one-namespace model: **1 570 of 1 570 goldens**, env
fuzz 15 000 of 15 000, base coverage 26.4 % (360 of 1 362). Slices 6 to 8 are
described below. v0.12.0 (2026-11-08,
[pull request 28](https://github.com/go-embedded-r/r/pull/28), slice 9) adds dates
and times: **2 022 of 2 022 goldens**, base coverage 33.9 % (462 of 1 362).
v0.12.1 ([pull request 29](https://github.com/go-embedded-r/r/pull/29)) marks the
goldens that were recorded on macOS as platform goldens and reproduces how R
computes `%s`; the README then counts 2 028 goldens, 9 of them macOS-only.
v0.12.2 ([pull request 30](https://github.com/go-embedded-r/r/pull/30)) adds the
clean-room similarity gate and rewrites `datetime.R`, `vectors.R` and
`conditions.R` without changing behaviour; see [Clean room]({{< relref "clean-room" >}}).
v0.13.0 ([pull request 33](https://github.com/go-embedded-r/r/pull/33), slice 10)
adds connections and files: **2 356 goldens**, base coverage 37.7 % (513 of 1 362);
v0.13.1 ([pull request 34](https://github.com/go-embedded-r/r/pull/34)) is its
security audit. See [Files and connections]({{< relref "files-and-connections" >}}).
v0.14.0 (slice 11, [pull request 35](https://github.com/go-embedded-r/r/pull/35))
adds matrices, arrays and grouping (`apply`, `sweep`, `scale`, `aperm`, `split`,
`tapply`, `rle`, `rownames`/`colnames`, and the printing they need): 351 new
goldens, base coverage 40.8 % (556 of 1 362). v0.14.1
([pull request 36](https://github.com/go-embedded-r/r/pull/36), with the fix of
[pull request 37](https://github.com/go-embedded-r/r/pull/37)) makes `rle`,
`inverse.rle` and the arithmetic of `scale.default` Go natives after their blind
R drafts failed the clean-room gate: **2 737 goldens**. See
[Clean room]({{< relref "clean-room" >}}).
v0.15.0 (slice 12, [pull request 38](https://github.com/go-embedded-r/r/pull/38))
adds the complex and raw types, expression vectors (`expression`,
`parse(text =)`, `str2lang`, `eval`) and binary connections: 307 new goldens,
**3 048 in all**, base coverage 43.4 % (591 of 1 362), **183 of the 210 primitives**
with 27 still refused (S4, formulas, foreign calls, `.Internal`, tracing). Nothing
was written in R: the slice is Go natives. See
[Files and connections]({{< relref "files-and-connections" >}}) for the binary connections.

## Data frames and `table` (v0.16.0)

v0.16.0 (slice 14, [pull request 40](https://github.com/go-embedded-r/r/pull/40))
adds data frames: `data.frame`, `as.data.frame`, their extraction and replacement
methods, `merge`, `split`, `subset`, `transform`, `table`, `cut`, `addNA`,
`expand.grid`, `interaction`, `cbind`/`rbind`, compact `row.names`, `make.names`,
printing and formatting. Part is R in `eval/baselib` (`dataframe.R`, `dfmethods.R`,
`table.R`) and part Go natives; five first drafts failed the clean-room gate and
became natives, see [Clean room]({{< relref "clean-room" >}}). 241 new goldens,
**3 289 in all**, now sharded under `testdata/golden/eval/`; base coverage 48.4 %
(659 of 1 362). The data-frame fuzz mode (seeds 13, 21, 22, 23; about 2 970
programs each) found 0 differences, and `FuzzEval` ran 6.4 million executions
without a crasher.

Divergences: `summary` of a data frame or table, `Ops`/`Math`/`Summary` of data
frames, `aggregate`, `by`, `stack`, `within`, `ftable`, `xtabs`, and matrix and
list columns are not in this release; `df[i, "missing"]` errors where R answers
`NULL`; a long error call breaks its lines differently from R's.

## `summary`, `all.equal` and group methods (v0.17.0)

v0.17.0 (slice 15, [pull request 41](https://github.com/go-embedded-r/r/pull/41))
takes the deferred base functions that need no shared engine, chosen by
`rparity basecov` (its `--list-pure` list of closures that call no missing
`.Internal`): `summary` (default, factor, matrix, data frame) and its printing,
`format.pval`, `all.equal` (all methods), `isSymmetric`, `formals`, `body<-`,
`as.function`, `sys.parent`, the `Ops`, `Math` and `Summary` group methods of
factors and data frames, `within`, `hexmode` and `octmode`, `AsIs`, the date and
time `diff`, `range`, `split`, `length<-` and `xtfrm` methods, the condition
methods, `.Deprecated` and `.Defunct`. It adds 444 goldens, **3 733 in all**;
basecov goes from 659 to 782 of 1 362 (48.4 % to 57.4 %).

Behaviour changes: `attributes()` lists attributes in the order they were set, as
R 4.6 does; `zapsmall` rounds digits like R; `as.difftime` stores doubles.

Divergences: `formals` returns a list, not a pairlist; `mean(x, trim =)` of an
inexact sum can differ in the last bit; `Vectorize` is not tested (the oracle
cannot return it). Still deferred: `strwrap`, `pretty`, `kronecker`,
`dput`/`dget`/`dump`, `print.rle`, `seq.POSIXt`, `round`, `trunc` and `cut` of
dates, `by`, `file.info`, `scan`, `numeric_version`, `summary` of dates and
tables.

## Version numbers, dates and times, text and `by` (v0.18.0, v0.18.1)

v0.18.0 (slice 16, [pull request 45](https://github.com/go-embedded-r/r/pull/45))
takes what slice 15 deferred, in the order of `rparity basecov`: the version
numbers (`numeric_version`, `package_version`, `R_system_version`,
`getRversion`, `R.version`, `compareVersion`), the dates and times (`seq.POSIXt`,
`round`, `trunc` and `cut` of `Date` and `POSIXt`, `summary` of dates, times and
differences), `strwrap`, `pretty`, `kronecker` and `%x%`, `print.rle`, `dput`,
`dget`, `dump` and the options of `deparse`, `by`, `file.info` and its relatives,
the marks of `format`, `formatC` and `prettyNum`, and a few small closures. It
adds 765 goldens, **4 498 in all**; basecov goes from 782 to 869 of 1 362 (57.4 %
to 63.8 %). The slice 16 fuzz mode (seeds 41, 42, 43, 44; 3 000 programs each)
found 0 differences, and `FuzzEval` ran 3.4 million executions without a crasher.

Clean room: no R file failed at its first draft except `cut.Date` and
`cut.POSIXt`, converted to Go natives per the rule in v0.18.1
([pull request 46](https://github.com/go-embedded-r/r/pull/46)); v0.18.0 had
reworked the R draft until it passed, which the rule does not allow. See
[Clean room]({{< relref "clean-room" >}}).

Divergences: the oracle's arm64 build fuses `from + i * by` into one rounding and
its amd64 build does not, so ten snippets (the `pretty` and
`seq(length.out =)` ones) are compared within 8 units in the last place; `pretty`
follows the parameters the help page documents but is not a copy of R's
algorithm; `file.info` reports uid and gid 0 and the owner `root` for every file;
`print.rle` writes the `str` line for numbers, text, logicals and raw vectors
only; `sort_by` of a formula is not supported; `R.version` is the one of the
oracle's platform. Still deferred: `scan`, `read.table` and the readers of utils,
`summary` of tables (`pchisq`), formulas (`~`), `Vectorize`, `chkDots`,
`warnings`, `rowsum`, `jitter` and `sample`, `str`, `stack` and `unstack`
(utils), `aggregate` (stats), `array2DF`, the `[`, `[[` and `$<-` methods of
`POSIXlt`, the remaining `as.data.frame` methods.

## Formulas, `terms`, model frames, `aggregate` and `str` (v0.19.0)

v0.19.0 (slice 17, [pull request 47](https://github.com/go-embedded-r/r/pull/47))
opens formulas and what they allow: the `~` primitive, `terms`, the model frame,
`aggregate`, `stack`, `unstack`, `sort_by` with a formula; then, without
formulas, `str`, `rowsum`, `warnings`, `Vectorize`, `chkDots`, `array2DF`, the
`[`, `[[`, `[<-`, `[[<-` and `$<-` methods of `POSIXlt` and the remaining
`as.data.frame` methods. It adds 767 goldens, **5 265 in all**; basecov goes from
869 to 905 of 1 362 (63.8 % to 66.4 %), and 184 of the 210 primitives are
implemented (`~` is no longer refused). A search of 2 253 repositories of the
fleet found no formula parser, so the term algebra is written here, from
`?terms.object`, `?formula` and the oracle; `terms.formula` is a Go native.
The slice 17 fuzz mode (seeds 41, 42, 43, 44; 3 000 programs each) ends with 0
differences, and `FuzzEval` ran 4.1 million executions without a crasher after
a first run found and fixed `format.pval(0, c)`.

Clean room: the first drafts that failed the gate became Go natives, not
reworked: `model.frame.default`, `.MFclass`, `model.response` and
`get_all_vars` (longest exact run 80 of `formula17.R` against `models.R`),
`rowsum.default` and `rowsum.data.frame` (53 against `rowsum.R`), and `unname`
(48 against `unname.R`). See [Clean room]({{< relref "clean-room" >}}).

Bounds: a formula that expands to 2^20 terms or has 100 000 terms is refused
(`the formula expands to more than 65536 terms`), as is `aggregate` over 10^8
groups (`too many groups`) and the other 2^40-element cases of
`eval/bomb_slice17_test.go`.

Divergences: the oracle refuses to print what `str` shows of a list, a data
frame, a named vector, a matrix with dimnames, a formula or a function, and
refuses what `Vectorize` returns, so those are checked by Go tests, not by
goldens; `print` of a formula made in a function writes `<environment>` for the
address R prints; `terms` does not replace `poly` or `ns` in `predvars`, ignores
`neg.out` and warns on `abb`; `update` has no method but the formula;
`summary.warnings` and `format.warnings` are not written; the matrix and list
columns that `aggregate` builds (`FUN = range`) are not printed. Still
deferred: `scan`, `read.table`, `read.csv`, `read.delim`, `xtabs`, `ftable`,
`model.matrix` and the contrasts (slice 13 is blocked on linear algebra),
`summary` of tables, `median`, `var`, `quantile` and the other statistics of
the stats package, `serialize` and `unserialize`, the distributions and the
random number generators (shared engines).

## Table readers and writers, `xtabs` and statistics (v0.20.0)

v0.20.0 (slice 18, [pull request 49](https://github.com/go-embedded-r/r/pull/49))
adds the readers and writers of tables, `xtabs`, and the descriptive statistics.
Readers (Go natives, on the session's file system, `Options.FileRoot` and text
connections): `scan`, `read.table`, `read.csv`, `read.csv2`, `read.delim`,
`read.delim2`, `count.fields`, `type.convert`. Writers: `write.table`,
`write.csv`, `write.csv2`. `xtabs` (formula and data, a response or a `cbind` of
responses, `subset`, `na.action`, `addNA`, `exclude`, `drop.unused.levels`) and
`print.xtabs` are R; `summary.table` and `print.summary.table` are Go natives.
Statistics: `median`, `var`, `sd`, `cov`, `cor` (Pearson, Spearman, Kendall; the
five `use` modes), `quantile` (the nine types), `fivenum`, `IQR`, `mad`,
`weighted.mean`. They were first written here, because go-numerics has no
statistics kernel (slice 19 binds go-statistics/stats where it holds the bound);
each states an error bound asserted against math/big: `var` within 4u relative,
`cov` within 4u of the sum of the absolute products, `cor` within 8u absolute,
quantile types 4 to 9 within 4u of the larger neighbour, `median` and `fivenum`
within 2u, `weighted.mean` within 4u (u = 2^-53). R's own results differ from the
exact ones in the last bits (a quantile of values that cancel differs by up to 64
units in the last place); the fuzz compares them within 128 ulp and counts them.

It adds 537 goldens; basecov goes from 905 to 908 of 1 362 (66.7 %, most of the
new functions being utils or stats, not base); 184 of the 210 primitives. The
slice 18 fuzz mode (seeds 41, 42, 43, 44; 1 600 programs each) ends with 0
differences. Clean room: the first draft `xtabs18.R` failed the gate, and its
`summary.table` and `print.summary.table` became Go natives, see
[Clean room]({{< relref "clean-room" >}}). Bounds: a line of 240 000 fields, a
header that wide, a quote that never closes, 2^31 rows, more rows than
`MaxVector` and a table too large for `MaxFileBytes` are refused.

Divergences: `ftable` is deferred; `ecdf` is not
written; the numbers are parsed correctly rounded, R's own parser can differ in
the last bit beyond 15 digits (`numerals`); `type.convert` takes more than 15
significant digits as a loss; `quantile` of dates is supported for types 1 to 3
only, of unordered factors it refuses; `mad(x, low = TRUE)` of an empty vector
answers `NA` where R fails. The timing against R is not measured (the load was
50): open item go-embedded-r/r#48. Still deferred: `ftable`, `ecdf`, `read.fwf`,
`pchisq` and the test in `summary.table`, `model.matrix` (slice 13).

## Statistics on go-statistics, `pchisq` and `summary.table` (v0.21.0)

v0.21.0 (slice 19, [pull request 50](https://github.com/go-embedded-r/r/pull/50))
moves the statistics onto
[go-statistics/stats](https://github.com/go-statistics/stats) v0.1.1
(BSD-3-Clause) wherever it holds the bound slice 18 states, and finishes
`summary.table`. Bound to go-statistics: the ranks (`stats.RankData`), the tau-b
of `cor(method = "kendall")`, and `pchisq` and `qchisq` (central and non-central,
`lower.tail`, `log.p`, recycling, `NaNs produced`; `df = 0` is the point mass at
0). Compared against math/big: `Var` is 6e7 times over our 4u on `1e12 + U(0,1)`;
`Pearsonr` is 2e4 times over 8u on the same data; `Quantile` types 5 to 9, the
default 7 among them, are 18 to 24 times over; `Kendalltau` is within 0.25 of 8u;
`RankData` is exact.

Kept here, as gaps in go-statistics (the upstream issues are
go-statistics/stats#24 to #27): `var` and the covariance (a compensated kernel,
4u of the result; there is no covariance function at all), Pearson `cor` (8u
absolute), `quantile` types 5 to 9 and the R fuzz of types 2 and 3,
`weighted.mean` (4u of the sum of the absolute products), the signed pair count
of Kendall (`cov(method = "kendall")`), `fivenum`, `mad` (R's constant, `low`,
`high`, a centre and `na.rm`), `IQR`, the non-central chi-squared with `df = 0`,
and `qchisq` with `log.p`. Median and quantile are also slower than ours at 10^6
doubles (see go-embedded-r/r#48), so they were not bound.

`summary.table` now computes the statistic, `parameter`, `approx.ok` and
`p.value` of a table of several factors, and `print.summary.table` writes
`Test for independence of all factors`, the `Chisq`, `df` and `p-value` line and
the warning about the approximation as R does; `round` rounds a `digits` that is
not an integer to the nearest one, as R does.

Gates: 36 new goldens, **5 838 in all** (5 802 at v0.20.0), all agreeing with R
4.6.2; `pchisq` is closer to the exact value than R's (`pchisq(2, 3)`: exact
0.42759329552912018, ours 0.4275932955291202, R's 0.4275932955291213), so those
goldens compare 10 significant digits, 9 and 8 for the non-central ones; the
slice 18 fuzz mode (seeds 41 to 44) ends with 0 differences; `govulncheck` finds
nothing. The minimal program (`NewSession`, one `Eval`) grows from 10 334 742 to
11 127 917 bytes for `GOOS=js` (+7.7 %).

Divergences: `qchisq` of a `log.p` below -745; a non-central `df = 0`; `ftable`,
`ecdf` and `read.fwf` stay deferred. The timing against R is open item
go-embedded-r/r#48.

## Linear algebra on go-ndarray, contrasts and `model.matrix` (v0.22.0)

v0.22.0 (slice 20, [pull request 51](https://github.com/go-embedded-r/r/pull/51))
is the linear algebra that the plan called slice 13, and `model.matrix`.
[go-ndarray](https://github.com/go-ndarray/ndarray) v0.44.0 (BSD-3-Clause,
package `linalg`, NumPy-shaped, row-major) is what the plan waited for.

Bound to go-ndarray (R's layer only: the call shapes, the defaults, the
dimnames, the result lists and the messages; a matrix is copied between
column-major and row-major once on each side): `solve`, `det` and
`determinant`, `chol`, `svd` and `La.svd`, `eigen` and `norm`.

Written here, because go-ndarray has no equivalent: `qr` is LINPACK's `dqrdc2`
(Householder with limited pivoting: a column whose norm falls under `tol` times
its first is moved to the end, which is `rank`) with `qr.qy`, `qr.qty`,
`qr.coef` (`NA` for the columns past the rank), `qr.fitted` and `qr.resid`, and
`LAPACK = TRUE` is dgeqp3's column pivoting; `qr.Q`, `qr.R`, `qr.X`, `qr.solve`,
`solve.qr`, `is.qr` and `as.qr`; `backsolve` and `forwardsolve`; `chol(pivot =
TRUE)` and `chol2inv`; `rcond`, `kappa` and `.kappa_tri`, where `rcond` is
dgecon's estimate, not the exact value.

Contrasts and `model.matrix` (R, over the `terms` of slice 17):
`contr.treatment`, `contr.sum`, `contr.helmert`, `contr.SAS`, `contr.poly`,
`contrasts` and `contrasts<-`, and `model.matrix.default` for a formula, a
`terms` object or a model frame.

Bounds, stated against math/big (the residual of each result formed at 300 bits,
the infinity norm, u = 2^-53): `solve`, `chol`, `qr`, `svd` and `eigen` each have
one, and go-ndarray holds every bound it was asked; none is missed. Its gaps are
functions R needs that it lacks (LU factors, a condition estimator, a pivoted QR
and `dqrdc2`, `dormqr`, `dtrtrs`, a pivoted Cholesky), and the README lists them
for its owner.

Gates: 257 new goldens, **6 095 in all** (5 838 at v0.21.0); basecov goes from
908 to 943 of 1 362 (69.2 %); `go test ./...` and `GOOS=wasip1` under wazero
pass; `govulncheck` finds nothing; the slice 20 fuzz mode (seeds 41 to 44) ends
with 0 differences. The minimal program (`NewSession`, one `Eval`) grows by
13.2 % for `GOOS=js` and for `wasip1`.

Divergences: the signs of singular vectors of a wide matrix and of eigenvectors
of a symmetric matrix can differ from R's; `kappa` with the default norm is an
estimate that differs from R's; `qr` of a complex matrix, `svd`, `chol` and
`chol2inv` of complex matrices, and `poly` are deferred, so
`model.matrix(~ poly(x, 2))` is too. The timing against R is deferred (the load
was too high): open item go-embedded-r/r#48.

## `ftable`, `ecdf`, `poly`, `read.fwf` and the S3 methods they leave (v0.23.0)

v0.23.0 (slice 21, [pull request 53](https://github.com/go-embedded-r/r/pull/53))
closes the stretch that slices 19 and 20 deferred. The R is in
`eval/baselib/slice21a.R` to `slice21d.R`, the Go natives in `eval/slice21.go`.

Added: `ftable` (`ftable.default`, `ftable.formula`, `format`, `print`,
`as.table`, `as.matrix`, `as.data.frame`); `ecdf` with `summary`, `quantile`,
`knots` and `print`; `poly` and `predict.poly`, so `model.matrix(~ poly(x, 2))`
works; `read.fwf`; `formatDL`; the `srcfile` family (`open`, `close`,
`summary`); the methods of `factor`, `noquote`, `table`, `listof`, `simple.list`
and `POSIXlt`; `.rowSums`, `.colSums`, `.rowMeans`, `.colMeans`, `.row` and
`.col`; `pairlist` and `as.pairlist`, `regmatches<-`, `gregexec`,
`merge.default` and `split<-.data.frame`; the restart accessors, hooks and task
callbacks, `traceback`, `withAutoprint`, `srcref`, `print.function` and
`write.dcf`. `regmatches(invert = NA)` gives `NA` for an `NA` input and
`is.pairlist` is true of a pairlist.

Bounds, asserted against math/big (u = 2^-53): `ecdf` has |rel| <= u (worst
0.923 u); `poly` has the infinity norms of `Z'Z - I` and `Z'1` at most 64 n u
(worst 0.0126 of it); `predict.poly` reproduces the basis to 4 u; the raw powers
are within 8 u.

Gates: 421 new goldens in six shards, **6 516 in all** (6 095 at v0.22.0; each
shard far under 512 KiB); basecov goes from 943 to 1 033 of 1 362 (75.8 %);
`go test ./...` and `GOOS=wasip1` under wazero pass; `govulncheck` finds
nothing; the slice 21 fuzz mode (seeds 41 to 44, 2 000 programs each) ends with
0 differences. `FuzzEval` found a crasher (`qr(,)`, an empty `tol` read as a
scalar: an index panic in slice 20 code) that now fails with `invalid 'tol'
argument`; its input is in the corpus and every other scalar read of that shape
is fixed. `FuzzReadFwf` (60 s, corpus committed) found none. The bomb tests
(`eval/bomb_slice21_test.go`) are refused before any allocation. The minimal
program grows from 12 592 818 to 12 675 374 bytes for `GOOS=js` (+0.66 %).

Divergences: the `ecdf` quantile differs from R in the last bit; `poly`'s
`norm2` differs by about 3 ulp; the order of the attributes after arithmetic on
a matrix carrying `assign` differs from R's (pre-existing); `sys.status` counts
frames differently from the oracle harness; `ecdf` of a non-numeric value is
refused with R's "zero non-NA points" (R may succeed on numeric-looking
strings); `read.fwf` with `widths` as a list is refused. Deferred: package,
namespace, DLL and autoload machinery, `sample` and `jitter`, `trace` and
`untrace`, `plot`. The timing against R is deferred (the 1-minute load was 53
against a limit of 8): open item go-embedded-r/r#48.

## Small functions that need no host: `choose`, `findInterval`, `encodeString` (v0.24.0)

v0.24.0 (slice 22, [pull request 54](https://github.com/go-embedded-r/r/pull/54))
is the stretch of small functions that need no host. The Go natives are in
`eval/slice22.go`, the R in `eval/baselib/slice22a.R` and `slice22b.R`.

Added: `charmatch` and `char.expand`; `findInterval` (`left.open`,
`rightmost.closed`, `all.inside`); `choose`; `numToBits` and `numToInts`;
`encodeString` (quote, width, `NA` width, justify, `na.encode`); `format.info`;
`sort.int` and `sort.list`; `rapply`, `asplit`, `drop`, `max.col`, `callCC`,
`args`, `comment` and `comment<-`, `.mapply`, `.makeMessage`, `Sys.getpid`,
`R.Version`, `reg.finalizer` and `remove`; the assignment methods of `POSIXct`
and `difftime` (the units are converted); `as.data.frame.ts`,
`as.data.frame.model.matrix`, `as.character.factor` and the `Dlist` methods; and
the line wrap of `try()` (the call and the message go on two lines when 14 plus
their widths pass 75). `format.data.frame` shows a matrix column as one column
per matrix column.

Bound: `choose` is correctly rounded for k up to 1000 (math/big;
`TestChooseAgainstBig`: worst relative error 0 against 2^-53) and held to 1e-9
above that, where it goes through the gamma function.

Gates: 162 new goldens in two shards, **6 678 in all** (6 516 at v0.23.0), all
agreeing with R 4.6.2; basecov goes from 1 033 to 1 077 of 1 362 (79.1 %; the
walker now also counts `pkg::name` as a use); `go test ./...` and `GOOS=wasip1`
under wazero pass; `govulncheck` finds nothing; the slice 22 fuzz mode (seeds 41
to 46, 1 600 programs each) ends with 0 differences, after finding three
(`encodeString` of an `NA` without quote, `findInterval(all.inside = TRUE)` over
one knot, and the text for an invalid `digits` of `format.info`); `FuzzEval`
(60 s, 721 128 executions) found no crasher. The mutation sweep of
`eval/slice22.go` ended with all 7 refusals held. The bomb tests
(`eval/bomb_slice22_test.go`) are refused under a memory limit. The minimal
program grows from 12 675 374 to 12 914 489 bytes for `GOOS=js` (+1.9 %).

Divergences: `max.col` with `ties.method = "random"` refuses ties; `args` of a Go
builtin is `NULL`; `choose` is exact where R's product loop can differ in the
last bit (`choose(60, 30) == 118264581564861424` is `FALSE` in R); `sort.int`
with `partial` is refused; `t.default` unclasses its argument. Deferred:
`lchoose`, `abbreviate`, `balancePOSIXlt`, `.invokeRestart`, the locale family,
the host-dependent functions, the debugger family and the internal helpers of
unknown semantics. The timing against R is deferred (the 1-minute load was above
25 against a limit of 8): open item go-embedded-r/r#48.

## What slice 22 deferred: `lchoose`, `abbreviate`, `agrep`, the locale family (v0.25.0)

v0.25.0 (slice 23, [pull request 55](https://github.com/go-embedded-r/r/pull/55))
finishes what slice 22 deferred and does not need a host. The Go natives are in
`eval/slice23.go`, the R in `eval/baselib/slice23a.R` and `slice23b.R`.

Added: `lchoose`; `abbreviate` (`minlength`, `use.classes`, `dot`, `strict`,
`named`); `agrep` and `agrepl` (fixed patterns); `Sys.getlocale`,
`Sys.setlocale`, `Sys.localeconv`, `Sys.which`, `OlsonNames`; `showConnections`
and `closeAllConnections`; `balancePOSIXlt`; `print.restart`,
`invokeRestartInteractively`, `summary.warnings` and its print method;
`taskCallbackManager` and the dot helpers around it. `c()` takes `recursive` and
`use.names`, and the `abort` restart is listed among the restarts.

Bound: `lchoose` is within 4u of the logarithm of the exact binomial (u = 2^-53,
k up to 1000 and |n| under 1e300; `TestLchooseAgainstBig`) and goes through the
gamma function beyond, with a looser bound.

Gates: 152 new goldens in two shards, **6 830 in all** (6 678 at v0.24.0), all
agreeing with R 4.6.2; basecov goes from 1 077 to 1 105 of 1 362 (81.1 %);
the slice 23 fuzz mode (seeds 41 to 44, 2 000 programs each) ends with 0
differences; `FuzzEval` (60 s, 1 032 130 executions) found no crasher. The first
mutation sweep of `eval/slice23.go` (15 refusals) left 4 alive, all deleted; the
last sweep (12 refusals) left 0 survived and 0 hung. An `agrep` table past 2^24
cells is refused with "too large" (`eval/bomb_slice23_test.go`). The minimal
program grows from 12 914 489 to 13 023 213 bytes for `GOOS=js` (+0.84 %).

Divergences: `abbreviate(method = "both.sides")` is treated as `"left.kept"`;
`agrep` of a regular expression and non-default `costs` are refused, since
go-embedded-r/tre v0.1.3 has no approximate matching;
`Sys.setlocale("LC_COLLATE", ...)` does not change how strings sort;
`closeAllConnections` is covered by a Go test only; `invokeRestart("abort")` does
not jump to the top level. Deferred: `globalCallingHandlers`,
`truncate.connection`, `contributors`, `licence` and `license`, `lbeta`,
`getAllConnections`, `getConnection`, `l10n_info`, `builtins`, `date`,
`returnValue`, `search`, `grepRaw`, `polyroot`, `psigamma`, `prmatrix`. The
timing against R is deferred (the 1-minute load was above 20 against a limit of
8): open item go-embedded-r/r#48.

## The random streams (slice 24, M4, v0.26.0)

v0.26.0 (slice 24, the first slice of M4; [pull request 57](https://github.com/go-embedded-r/r/pull/57))
adds the random streams. The plan of M4 is [M4 plan / numerics]({{< relref "m4-plan" >}}).

Added: `.Random.seed`, `set.seed`, `RNGkind`, `RNGversion`, `runif`, `sample`,
`sample.int`, `rnorm` by Inversion and `jitter`, bound to go-ndarray v0.46.0
`random.MT19937`.

Bound: the state (`.Random.seed`) and `runif` are exact against the oracle;
`rnorm` is within 1 ulp of a math/big inverse normal CDF at the uniform actually
drawn.

Gates: 86 new goldens (`testdata/eval/slice24a.R` 60, `slice24b.R` 26), **6 916
in all** (6 830 at v0.25.0), all agreeing with R 4.6.2; basecov goes from 1 105
to 1 111 of 1 362 (81.1 % to 81.6 %); `FuzzRandomSeed` and `FuzzEval` (733 326
executions) found no crasher; `rparity evalfuzz --mode slice24` (seeds 41 to 44,
1 600 programs each) has 0 differ. The mutation sweep of `eval/slice24.go` (31
refusals) left 0 survived and 0 hung. Bombs: a seed of the wrong length or kind,
a position outside 0..625, `sample` of 2^53 elements and `n > 4.5e15` are
refused, not run. The minimal program grows from 13 023 213 to 13 124 604 bytes
for `GOOS=js` (+0.78 %).

Divergences: the Marsaglia, Super-Duper, Knuth, L'Ecuyer and Wichmann-Hill kinds,
and a Normal kind other than Inversion, are refused with `eval.Unsupported`; a
`.Random.seed[2]` below 0 or `NA` is refused (R reads out of bounds);
`RNGversion` below 1.7.0 is refused; on a 32-bit build a population past 2^31 - 1
is refused; `print` of a subnormal still differs from R on amd64
([go-embedded-r/r#58](https://github.com/go-embedded-r/r/issues/58)). Deferred:
the other `r*` functions (slice 28) and the discrete samplers. The timing against
R is deferred (the load was 22.9): open item go-embedded-r/r#48.

## The special functions (slice 25, M4, v0.27.0)

v0.27.0 (slice 25, the second slice of M4; [pull request 59](https://github.com/go-embedded-r/r/pull/59),
which closes #14 and #58) adds the special functions. The plan of M4 is
[M4 plan / numerics]({{< relref "m4-plan" >}}).

Added: `gamma`, `lgamma`, `beta`, `lbeta`, `digamma`, `trigamma`, `psigamma`,
`besselI`, `besselJ`, `besselK`, `besselY` (with `expon.scaled` and a vector or
negative `nu`), and the last bits of `exp` and `^`, bound to go-numerics/special
v0.20.2.

Bound (measured, in ulps against double-double and math/big oracles): `gamma`,
`lgamma`, `digamma`, `trigamma`, `psigamma` (orders 2 to 5), `beta` and `lbeta`
0.00 (asserted at 2); `besselI` 1.00 (2); `besselJ` of integer order 1.00 of the
amplitude (2), of half-integer order 40.35 of the amplitude (64); `lbeta` where
|value| < 0.5 47 ulp (64). `exp` and `^` are correctly rounded except within
2^-76 of a rounding boundary and by double rounding in the subnormal range
(measured 0.00 ulp against a 320-bit oracle; integer powers up to 1024 are exact
where a double-double holds them, so ties round to even). `besselY` and `besselK`
have no big oracle: they are checked against R only. For x beyond 1e8 a local
Hankel expansion with a 320-bit phase reduction replaces `special.Jv`, which
loses the phase there.

Gates: **6 944 goldens** agree with R 4.6.2 (`testdata/eval/slice25a.R` and
`slice25b.R`; 6 916 at v0.26.0); basecov goes from 1 111 to 1 118 of 1 362
(81.6 % to 82.1 %); `rparity evalfuzz --mode slice25` (seeds 41 to 44, 2 000
programs each) has 0 differ; `FuzzEval` (1 050 633 executions after a fix) found
a crasher in `..agrepGo` (an empty vector, from slice 23), fixed and kept in
`eval/testdata/fuzz/FuzzEval`; `govulncheck` is clean and wasip1 under wazero
passes. The mutation sweep of `eval/slice25.go` found 3 survivors, one hang and
one guard held by a panic only in its first run (all fixed); the last sweep of
12 refusals caught 12, with 0 survived, 0 hung and 0 by panic. Bombs
(`eval/bomb_slice25_test.go`): a huge `nu` or `x`, results past `MaxVector` and
`psigamma` with a derivative past 2^31 are refused or answered NaN with a
warning, not run. Clean room: `slice25a.R` 125 tokens (0.00 exact, 0.04
normalised), `slice25b.R` 2 307 tokens (0.00, 0.02). The wasm of a minimal
program grows by 1.23 MB (+9.4 %): js 13 122 578 to 14 357 483 bytes, wasip1
13 104 510 to 14 339 470. Also fixed: `print` and `format` of a subnormal take
their exponent from the shortest decimal form (#58).

Divergences: R is the less accurate where it differs from the oracle:
`digamma(-5.6875)`, `psigamma(-55.5, 4)`, `beta(1e5, 16.08)`, `besselJ` at
half-integer orders, `trigamma(1e300)` and `besselJ` for x past 1e8. A list of R
quirks not reproduced is in the README of go-embedded-r/r. Found, not fixed:
`print(matrix(1:9, 9))` pads its row labels differently, and `signif` of a
subnormal differs from R in its last digits. Upstream gaps (go-numerics/special,
not filed from here): `BetaIncInv` is unbounded for a or b below 1e-3
(special#11), `Jv` loses the phase beyond about 1e8, `lbeta` is 47 ulp off and
half-integer `Jv` is 40 amplitude-ulp off. Deferred: `choose` and `lchoose` stay
as in slice 23, and the distributions (slices 26 and 27). The timing against R is
deferred (the load was above 100): open item go-embedded-r/r#48; the size is
tracked as go-embedded-r/r#62.

## `integrate` glue rewritten clean room (patch v0.34.3)

[v0.34.3](https://github.com/go-embedded-r/r/releases/tag/v0.34.3) ([pull request 85](https://github.com/go-embedded-r/r/pull/85); 2026-11-29) rewrites the R glue of `integrate` and `print.integrate` (`eval/baselib/slice31a.R`) whole, from ?integrate, the goldens and the contract of the Go builtin, after an audit found fingerprints of R's implementation in the first rewrite: a constant spelled as R prints it (`5e-29`), merged checks and a token run kept from a flagged draft. Behaviour is unchanged: 7 163 of 7 163 goldens agree. The containment check passes (exact 0.00, normalised 0.27, longest exact run 13 tokens, gate 40). The messages for QUADPACK codes 3 and 6 are now cited to netlib's documentation of `dqags` (the `ier` entry), and code 6 follows `stop.on.error`; R validates its arguments before calling QUADPACK, so that code cannot be observed there and no golden covers it.

## `polyroot` on a compensated Horner scheme (patch v0.34.2)

[v0.34.2](https://github.com/go-embedded-r/r/releases/tag/v0.34.2) ([pull request 82](https://github.com/go-embedded-r/r/pull/82); 2026-11-29) moves go-numerics/optimize to v0.16.1, whose `PolyrootContext` evaluates the polynomial and its derivative with the compensated Horner scheme (Graillat, Langlois and Louvet, 2005). The Chebyshev polynomials of degree 20, 30, 40 and 50 in monomial form now keep their roots distinct, and the bound of `TestSlice29PolyrootBound` (8 times the evaluation noise) holds on all of them again: the worst root measured 2.64 times the noise, where v0.34.1 measured 82.1 on degree 40 and kept a looser bound there. The degree-40 accuracy gap of v0.34.1 is closed. Upstream states the evaluation costs about twice as much as before with the same allocations; the speed of `polyroot` against v0.16.0 was deferred (the load of the machine was above 8). The README's note on `qbeta(0.5, 1e-5, 2)` now says that R's 5.56e-309 is not a quantile and that our 0 is the correctly rounded answer.

## Library bumps, `polyroot` and `integrate` on (-Inf, Inf) (patch v0.34.1)

[v0.34.1](https://github.com/go-embedded-r/r/releases/tag/v0.34.1) ([pull request 81](https://github.com/go-embedded-r/r/pull/81); 2026-11-29) moves go-numerics/integrate to v0.5.1, go-numerics/optimize to v0.16.0 and go-numerics/special to v0.23.1. `BetaIncInv` for a or b in [1e-8, 1e-3] is now within 5 ulp (it was 5764), which closes the `BetaIncInv` gap listed under slice 25, and `Jv` for x in [1e6, 1e15] is within 2.05 ulp (tests only upstream). Re-measured against R 4.6.2 in the new golden `testdata/eval/slice34a.R`: `qbeta` with a shape of 1e-3 or 1e-4 and `besselJ` at 1e6 to 1e12 agree to 9 digits (7 163 of 7 163 goldens). Where the quantile underflows (`qbeta(0.5, 1e-5, 2)`) the true quantile, about 1e-30104, is below the smallest subnormal, so our 0 is the correctly rounded answer; R returns 5.56e-309, which is not a quantile (`pbeta(5.56e-309, 1e-5, 2)` is about 0.993, not 0.5).

`integrate` over (-Inf, Inf) now calls `f` twice with 15 nodes, as R does: the guard test asserts R's 10 calls of 15 and 3 subdivisions for `dnorm`, measured on R 4.6.2, and the 30-node divergence of v0.33.2 and v0.34.0 is gone. `polyroot` binds `PolyrootContext` with `PositiveImagFirst` and the session's context, so the roots come in R's order and the session time limit applies; the local iteration (`startingPoints`, the Newton-polygon radii) is deleted.

**Measured**: the 7 162 goldens agree; the bound of `TestSlice29PolyrootBound` (8 times the evaluation noise) holds on the nine polynomials of v0.31.0 and on the Chebyshev polynomials of degree 20 and 30; **it does not hold on the Chebyshev polynomial of degree 40 in monomial form**, where the worst root is 82.1 times the noise (the local iteration met 8) and two roots refine to the same one. The test kept a looser bound of 100 there and skipped the distinctness check; that accuracy gap of the library was closed in v0.34.2 (see above). **Size**: js 16 641 304 and wasip1 16 593 328 bytes (v0.34.0: 16 549 002 and 16 499 325; the budget was 16 376 588 and 16 326 907 since v0.32.0 and its 2 % tolerance was nearly spent), so `testdata/sizebudget.json` is raised to these measured numbers. **Mutation sweep** of `eval/slice29.go`: 7 refusals, 6 caught, 1 caught by a panic only (`n <= 1`, an indexing guard whose removal crashes), 0 survived. **Divergence**: `polyroot(runif(1500))` returns 1499 roots where R fails with `root finding code failed` (the library's documented divergence); the 1e308 coefficients still fail with R's message.

## `SANN`, `nlm`, `nlminb` and the Nash methods (slice 32b, M4, v0.34.0)

v0.34.0 (slice 32b; [pull request 79](https://github.com/go-embedded-r/r/pull/79) and [pull request 80](https://github.com/go-embedded-r/r/pull/80), which makes CG on Rosenbrock lighter in the golden `slice30a.R` for the WebAssembly time; 2026-11-29) lifts the last refusals of M4: M4 is complete, with none left. It binds `optim(method = "SANN")` (go-numerics/optimize v0.13.0, fed with our R Mersenne-Twister), `nlm` (optimize v0.14.0, Uncmin) and `nlminb` (optimize v0.15.0, `NLMinB`: the call shape of `nlminb` with L-BFGS-B inside, not PORT), and moves `optim`'s Nelder-Mead, BFGS and CG to the Nash methods of optimize v0.15.0 (`eval/slice32b.go`, `eval/baselib/slice32b.R`). The plan is [M4 plan / numerics]({{< relref "m4-plan" >}}).

**Bound** (`eval/slice32b_test.go`, `eval/slice30_oracle_test.go`): on the zero-residual Moré-Garbow-Hillstrom problems (Rosenbrock, Beale, helical valley, Wood), `nlm` reaches |f - f*| <= 1e-6 (1 + |f*|) with and without a gradient (worst 9.0e-8, Rosenbrock without a gradient; with a gradient at most 4e-16), and `nlminb` reaches it with convergence 0 (worst 2.5e-11). The Nash methods keep the slice 30 bounds loosened to x within 1e-5 max(1, |x*|) and f within 1e-8 relative (worst x error 4.7e-7, Wood with Nelder-Mead; worst f error 5.5e-10, Brown-Dennis with CG). On Rosenbrock the counts equal R's: BFGS 110/43, Nelder-Mead 195, CG 402/101 (convergence 1). SANN with seed 123 and the default 10000 evaluations leaves `.Random.seed[2]` at 590 as R does (other positions checked: 52, 8, 31, 122, 380) and reaches f = 4.3e-4. 12 goldens in `testdata/eval/slice32b.R` agree with Linux R 4.6.2 (7162 of 7162 in all). **Bombs** (`eval/bomb_slice32b_test.go`): an objective that never returns is stopped by the session timeout, huge `maxit`, `iterlim`, `ndigit`, `stepmax`, `typsize` are bounded, more than 2000 parameters and invalid `temp`, `tmax`, `typsize` are refused, the session stays usable. **Mutation sweep** of `eval/slice32b.go` and `eval/slice30.go`: 7 refusal sites, 7 caught, 0 survived. **Clean room**: no R source was opened and no closure printed; ?optim, ?nlm and ?nlminb with go-numerics' docs/uncmin.md and docs/nash.md, and R 4.6.2 as a black box for counts and messages.

**Divergences**: `nlm` ignores `print.level` and `check.analyticals`; its `hessian` is central differences written here; its iterates, counts and some codes differ from R's (10 of 14 codes agree in docs/uncmin.md; it answers 1 where R answers 4 when both apply); more than 2000 parameters are refused; a non-finite value becomes the largest double with R's warning. `nlminb` is not PORT: codes 3, 6 and 7 are never produced, code 11 is the library's own (with `convergence` 0), `scale`, `hessian`, `abs.tol`, `x.tol` and other controls are ignored (unknown names warn as in R), `evaluations` counts finite-difference evaluations in `function`, and a non-numeric objective value is an error where R coerces with a warning. SANN: the walk differs from R's by about 1e-8 relative (the library's schedule uses exactly e-1 where R uses 1.7182818), the draws are R's, a user `fn` that draws random numbers is not synchronised with the held generator, `normal.kind` other than Inversion is refused, `trace` and `REPORT` are ignored. Nash methods: CG Polak-Ribière and Beale-Sorenson drift from R on 5 of 21 runs (docs/nash.md), CG type 2 on Rosenbrock takes 388 evaluations against R's 385, BFGS without a gradient takes 122 against R's 118, CG ignores `abstol` as R does, and L-BFGS-B (unchanged) now refuses a non-finite value at any point, as R does.

## Batch integrand of `integrate` (patch v0.33.2)

[v0.33.2](https://github.com/go-embedded-r/r/releases/tag/v0.33.2) ([pull request 78](https://github.com/go-embedded-r/r/pull/78); 2026-11-29) calls the integrand of `integrate` with one vector per rule, as R does: 21 nodes on a finite range, 15 on a half-infinite one, measured against R. On (-Inf, Inf) it passes 30 nodes per call where R passes 15 in two calls; that divergence was closed in v0.34.1 (see above). It takes go-numerics/integrate v0.5.0, optimize v0.13.0 and special v0.23.0; the lazy tables of special shrink the WebAssembly build (js) from 16,503,298 to 16,376,588 bytes.

## Position of `.Random.seed` (patch v0.33.1)

[v0.33.1](https://github.com/go-embedded-r/r/releases/tag/v0.33.1) ([pull request 77](https://github.com/go-embedded-r/r/pull/77); 2026-11-29) moves go-ndarray to v0.47.0, whose `MT19937.SetState` returns an error for a position outside [0, 624]. The two places that load a generator (`set.seed` and the reading of `.Random.seed`) normalise the position first, so the error is reached only by a bug; it is reported (a panic in `rngSeed`, an R error in the loader), never dropped. **Measured against R 4.6.2 on Linux, as a black box** (assign `.Random.seed`, then draw): a position of 0, 624 or 626 and above regenerates the table; 625 re-initialises it with the default seeding; 1 to 623 are used as they are. **Divergence**: for a negative position R reads outside its state (-1 and -2 read the seed vector itself, larger magnitudes read other memory), and for `NA` or -2147483647 it segfaults; we refuse all of these with the R error `'.Random.seed[2]' is not a valid position`. Goldens: `testdata/eval/slice32a.R` (`runif`, `sample`, `rnorm` rounded to 9 digits, at positions 0, 1, 623, 624, 625, 626, 700, 1000000, 2147483647). **Mutation sweep** of the two `SetState` checks in `eval/slice24.go` (`-sites all`): 2 sites, 2 caught, 0 survived. go-numerics/optimize v0.11.0 and special v0.22.2 are not taken yet: sum.golang.org could not verify them.

## Numerical integration (slice 31, M4, v0.33.0)

v0.33.0 (slice 31, the eighth and last slice of M4; [pull request 76](https://github.com/go-embedded-r/r/pull/76);
2026-11-29) adds `integrate`. The plan of M4
is [M4 plan / numerics]({{< relref "m4-plan" >}}).

**Added**: `integrate(f, lower, upper, ..., subdivisions = 100L, rel.tol = .Machine$double.eps^0.25, abs.tol = rel.tol, stop.on.error = TRUE)`, finite and infinite limits (`-Inf`, `Inf`, either order), the `"integrate"` object (`value`, `abs.error`, `subdivisions`, `message`, `call`) and its `print` (`1 with absolute error < 1.1e-14`, or `failed with message '...'`), the tolerance check (`abs.tol <= 0` needs `rel.tol >= max(50 * eps, 5e-29)`, else `invalid parameter values`), R's messages for the QUADPACK codes (maximum number of subdivisions reached, roundoff error was detected, extremely bad integrand behaviour, roundoff error is detected in the extrapolation table, the integral is probably divergent), and for an integrand of the wrong length, the wrong type or a non-finite value (always an error, as in R). Bound to go-numerics/integrate `Quad` (QUADPACK `dqags` and `dqagi`; v0.4.0), and since v0.33.2 to its `QuadBatch` (v0.5.0, the same results bit for bit). `eval/slice31.go` and `eval/baselib/slice31a.R`. **Bound** (asserted in `eval/slice31_oracle_test.go`, against exact values in 320-bit arithmetic): on 17 integrands (endpoint singularities `x^-1/2`, `x^-0.9`, `log x`, `log(x)^2`, `1/sqrt(1-x)`; oscillatory `cos(20x)`, `cos(50x)`, `exp(-x) cos(10x)` on `[0, Inf)`; `1/(1+x^2)`, `exp(-x^2)`, `exp(-x)/sqrt(x)`, `1/((1+x) sqrt(x))`, `1/x^2`, `exp(x)` on infinite ranges; two `sech^2` peaks), at R's default tolerance and at 1e-10, the true error is within `max(abs.tol, rel.tol |I|)` and `abs.error` bounds it (up to 4 eps |I| for the rounding of the sum); the worst true error at the default tolerance is 1.8e-7 (`exp(-x)/sqrt(x)`, `abs.error` 2.0e-5). **The batch integrand** (v0.33.2): R calls `f` once per rule application with a vector of 21 (finite) or 15 (half-infinite) nodes, and so does `QuadBatch`; v0.33.1 called `f` once per node after a probe call and `Quad` was the binding. Measured on R 4.6.2 (Linux) with a closure that records `length(x)`: `x^2` on [0, 1] one call of 21; `1/sqrt(x)` on [0, 1] 11 calls of 21 (6 subdivisions); `exp(-x)` on [0, Inf) 5 calls of 15 (3 subdivisions); `dnorm` on (-Inf, Inf) 10 calls of 15 (3 subdivisions), and the same on `exp(-x^2/2)`; these counts are asserted in `TestSlice31Guards`. **Gates**: 6 new goldens in `testdata/eval/slice31a.R` agree with Linux R 4.6.2; `gofmt`, `buildscan --vet`, `go mod tidy`, the wasip1 lane and `TestWasmSizeBudget` pass (no raise: wasip1 16 615 342 bytes of a 16 781 941 limit, js 16 665 063 of 16 833 363). **Mutation sweep** of `eval/slice31.go` (the default refusal sites find none in this file, so `-sites all`): 13 sites, 13 caught, 0 survived; the first run let the NaN-limit check and the two tolerance switches survive, held now by `eval/slice31_guard_test.go`. **WebAssembly time**: slice 31 adds under 1 s to `go test ./eval` under wazero (`TestSlice31OracleBound` 0.3 s; the bombs are skipped there); the 320-bit series oracles of `TestSlice26Bounds` (46 s of 208 s) are now checked natively only, with the reason logged. **Bombs** (`eval/bomb_slice31_test.go`): `subdivisions` above 1 048 576 is refused (R would allocate until it fails), an integrand that never returns is stopped by the session timeout, a hard integrand with 1e6 subdivisions ends by itself in about 25 ms, an error in the integrand unwinds out of `Quad` and the session is usable afterwards. **Clean room**: the first `slice31a.R` was flagged by the containment check (the return structure and the print method, a run of 51 tokens) and rewritten from ?integrate and the observed output; no R source and no closure was printed. That rewrite kept fingerprints and was itself replaced whole in v0.34.3 (see above). **Sources**: ?integrate and the go-numerics/integrate documentation; since v0.34.3 also the netlib QUADPACK documentation (public domain; the `ier` entry of `dqags`), opened for the meaning of codes 3 and 6 and for the rule `epsabs <= 0 and epsrel < max(50 * eps, 0.5d-28)`. The R glue was rewritten whole in v0.34.3 (see above); the earlier sentence that QUADPACK was not opened was wrong. **Divergences**: on a half-infinite or finite range the nodes and the number of calls of `f` are R's, on (-Inf, Inf) too since v0.34.1 (go-numerics/integrate v0.5.1: two calls of 15 nodes, x and then their exact negations; `dnorm` makes 10 calls of 15 and 3 subdivisions, as on R 4.6.2, asserted in `TestSlice31Guards`; v0.33.2 to v0.34.0 called `f` once with 30 nodes there); `subdivisions` is limited to 1 048 576; `keep.xy` and `aux` are ignored; `abs.error` can differ from R's in the second digit on platforms that fuse multiply-adds (arm64), the value agrees (goldens print `signif(value, 12)` and a bound on `abs.error` there); `integrate(f, "a", 1)` is an error here (`a limit is NA or NaN`) where R reports a divergent integral; the call in an error message and `conditionCall` for NA tolerances differ; `print.integrate` is visible from the global environment here (R keeps it in the `stats` namespace), and `..integrate` is the internal builtin.

## Multi-dimensional optimisers (slice 30, M4, v0.32.0)

v0.32.0 (slice 30, the seventh slice of M4; [pull request 73](https://github.com/go-embedded-r/r/pull/73)
and [75](https://github.com/go-embedded-r/r/pull/75); 2026-11-29) adds `optim`, `optimHess` and `constrOptim`. v0.32.1
([pull request 74](https://github.com/go-embedded-r/r/pull/74)) rewrites the non-central `rt`, `rchisq`, `rbeta` and `rf` clean room, with the streams unchanged
(see the random samplers below). The plan of M4
is [M4 plan / numerics]({{< relref "m4-plan" >}}).

**Added**: `optim` with Nelder-Mead, BFGS, CG, L-BFGS-B (bounds, `lmm`, `factr`, `pgtol`) and Brent (through `optimize`), `control` (`fnscale`, `parscale`, `ndeps`, `maxit`, `abstol`, `reltol`, `warn.1d.NelderMead`), names kept on `par` and `hessian`, the result list with `counts`, `convergence` (0, 1, 52) and `message`; `optimHess`; `constrOptim` (the adaptive logarithmic barrier of ?constrOptim, with `outer.iterations`, `barrier.value` and convergence 7). The four methods are bound to go-numerics/optimize v0.9.0 `Minimize` (`go.mod` already at v0.9.0); the scaling (the function is called at `par * parscale` and divided by `fnscale`, central differences of `ndeps` clipped to the bounds) is written here from ?optim. `eval/slice30.go` and `eval/baselib/slice30a.R`. **Bound** (asserted in `eval/slice30_oracle_test.go`): on the Rosenbrock, Beale, helical valley, Wood and Brown-Dennis problems, the minimiser is within 1e-8 max(1, |x*|) and the value within 1e-12 relative of the known optimum, or of one refined in 200-bit arithmetic, for each method; measured worst 9.2e-8 absolute on Brown-Dennis (CG, bound 1.8e-7) and 1.9e-9 on Wood (L-BFGS-B). **One case misses**: Brown-Dennis with Nelder-Mead stops 1.85e-7 away (bound 1.76e-7), a condition number of about 1e6 along a valley the simplex shrinks slowly; it is listed in the test and fails the test if it ever passes. **Gates**: eight new goldens in `testdata/eval/slice30a.R` agree with Linux R 4.6.2 (7 133 of 7 133 in all); `gofmt`, `buildscan --vet`, `go mod tidy`, the wasip1 lane and `TestWasmSizeBudget` pass. **Mutation sweep** of `eval/slice30.go`: 2 refusals, 2 caught, 0 survived (the first run let `f <= abstol` survive, held now by `TestSlice30Abstol`). **Bombs** (`eval/bomb_slice30_test.go`): more than 2000 parameters, a zero or non-finite `fnscale`, `parscale` or `ndeps`, a non-finite start, a gradient of the wrong length are refused; a descent with `maxit = 1e12` ends by itself in milliseconds; a huge `ndeps` is an error, not a hang. **Size**: js 16 503 298 and wasip1 16 452 884 bytes (from 15 750 532 and 15 702 343, +4.8 %: L-BFGS-B and CG come in with `Minimize`). **Clean room**: the first `slice30a.R` was flagged by the containment check three times and rewritten each time (the opening of `optim`, the Brent branch, `optimHess` and the body of `constrOptim`). **Sources**: ?optim (which holds `optimHess`) and ?constrOptim with the papers they cite; ?nlm and ?nlminb were not opened. **Unsupported in v0.32.0 (bound in v0.34.0, slice 32b, above)**: `method = "SANN"` (an R-level error), `nlm` (Dennis-Schnabel) and `nlminb` (PORT) refuse as builtins; none is written locally. **Divergences**: the iterates, the stopping rules and so the `counts` are the library's, not R's (`counts` are integers named `function` and `gradient`, `NA` for the gradient of Nelder-Mead and for Brent); `message` is `NULL` except for L-BFGS-B, whose texts are R's; `abstol` is checked once per iteration; a `NaN` objective is taken as `+Inf` inside the search (R's line searches also step back); BFGS losing precision counts as convergence 0; `hessian` is the difference of the gradient with `ndeps` steps, symmetrised; `trace` and `REPORT` are ignored; the timing against R is not measured (open item go-embedded-r/r#48).

## One-dimensional search and polynomial roots (slice 29, M4, v0.31.0)

v0.31.0 (slice 29, the sixth slice of M4; [pull request 72](https://github.com/go-embedded-r/r/pull/72);
2026-11-29) adds the one-dimensional search and the polynomial roots. The plan of M4
is [M4 plan / numerics]({{< relref "m4-plan" >}}).

**Added**: `optimize` (alias `optimise`, with `maximum`), `uniroot` (with `extendInt`, `f.lower`, `f.upper`, `check.conv`, and the result list `root`, `f.root`, `iter`, `init.it`, `estim.prec`) and `polyroot`. `optimize` and `uniroot` are bound to go-numerics/optimize v0.9.0 (`Fminbound`, `Brentq`; `go.mod` moves from v0.6.0), with R's default `tol = .Machine$double.eps^0.25`; `extendInt` is local R code that widens the interval by steps starting at 1 % of its size and doubling. `polyroot` is an Ehrlich-Aberth iteration with Newton-polygon starting radii, the roots sorted by modulus, a pair with the positive imaginary part first. **Bound** (asserted against math/big): the final bracket of `uniroot` contains the exact root and `|root - x*| <= estim.prec`; `optimize` is within `sqrt(eps)*|x| + tol/3`; `polyroot` is within 8 times the noise of evaluating the polynomial (measured worst 2.88). **Gates**: the new goldens (`testdata/eval/slice29a.R`, six shards) agree with Linux R; `gofmt`, `buildscan --vet`, `govulncheck` and the wasip1 lane pass. **Mutation sweep** of `eval/slice29.go`: 8 refusals, 7 caught by an assertion, 0 survived, 1 caught by a panic only (`n <= 1`, which guards an index and cannot be held by a value: the answer is the same for one coefficient). **Bombs** (`eval/bomb_slice29_test.go`): a degree above 2000 is refused (`polynomial degree is too large`), a search that never changes sign stops when its ends stop being finite, and a huge `maxiter` or a tiny `tol` ends. **Size**: the wasm grows to js 15 750 532 and wasip1 15 702 343 (from 15 605 169 and 15 556 239). **Clean room**: the first `slice29a.R` was flagged by the checker and rewritten from the help pages. **Sources**: `?optimize`, `?uniroot`, `?polyroot`; Brent (1973), the Jenkins-Traub algorithm and Bini (1996) were not opened. **Divergences**: `estim.prec` after an exact hit or an extension, and `iter` (and so the last bits of the root), can differ from R by one step (the termination of `Brentq` differs from `zeroin`); `polyroot` returns the roots in another order with other rounding noise, a multiple root is accurate to about 1e-8, and a degree above 2000 or a polynomial the iteration cannot solve is an error; `trace` is ignored.

## The random samplers (slice 28, M4, v0.30.0)

v0.30.0 (slice 28, the fifth slice of M4; [pull request 70](https://github.com/go-embedded-r/r/pull/70)
and [71](https://github.com/go-embedded-r/r/pull/71); 2026-11-29) adds the random samplers. The plan of M4
is [M4 plan / numerics]({{< relref "m4-plan" >}}).

**Added**: `rbinom`, `rpois`, `rgamma`, `rbeta`, `rhyper`, `rexp`, `rweibull`,
`rgeom`, `rnbinom` (`prob` or `mu`), `rchisq`, `rt`, `rf`, `rcauchy`, `rlogis`,
`rlnorm`, `rmultinom`, `rsignrank` and `rwilcox`, on slice 24's MT19937 uniform
source. **Contract**: after every call `.Random.seed` is identical to R's (the
goldens compare it after each draw), and each value is within the bound of the
transform it applies. **Written from the help pages and the papers, none of
which could be read in full here**: Ahrens and Dieter 1974 and 1982 (gamma, DOI
10.1145/358315.358390), Ahrens and Dieter 1982, TOMS 8(2) 163-179 (Poisson),
Cheng 1978 (beta, DOI 10.1145/359460.359482), Kachitvichyanukul and Schmeiser
1985 (hypergeometric) and 1988 (binomial); the oracle was used as a behaviour
oracle only, and no R or nmath source was opened. **Bound** (measured against
double-double or math/big oracles at the uniform actually drawn): `rweibull`
0.00 ulp (asserted at 1), `rlnorm` 1.00 ulp (1), `rlogis` 2.00 ulp of the larger
term (2), `rcauchy` 2.00 ulp (2); the other samplers return integers or are
exact functions of the draws, so their contract is the stream. **Gates**: 7 118
goldens agree with R (new shards `testdata/eval/slice28a.R` to `slice28d.R`);
`rparity evalfuzz` has no slice28 mode (the goldens carry the differential
check); bombs (`eval/bomb_slice28_test.go`): `rwilcox` and `rhyper` past their
limits are refused before allocating, and extreme parameters (1e300, 1e-300,
2^31, 1e15) return in microseconds. **Mutation sweep** of
`eval/slice28_rng.go` and `slice28_rng2.go`: the first sweeps found guards that a
lower layer already held (removed) and guards held by a panic only (now value
tests); the last sweep, with no skip: 63 refusals, 57 caught, 3 caught by a
panic only (the `rwilcox` NaN and negative guards and the empty-parameter guard
of the dispatcher, whose removal crashes in `make` or an index; each now has a
value test, but a sweep that stops at the first red test sees the crash first), 3
survived, 0 hung. The 3 survivors are the squeeze acceptances of `rgamma` and
`rpois` and the polynomial form of the gamma quotient, which only save a
logarithm and so leave every value unchanged; they are now held by counters
(`rgen.taken`, `eval/slice28_squeeze_test.go`: each shortcut must be taken over
a fixed stream), and a re-sweep of those three lines gives 3 caught, 0
survived. **Divergences**: `qhyper` is now bound to a bounded search from the
mode, and `rhyper` at an argument of INT_MAX or more, which R answers by
`qhyper`, is refused when the standard deviation exceeds 2^19 (N about 4.4e12 at
k = N/2) where R answers; `rmultinom` assumes the x86-64 80-bit long double
(`big.Float` of precision 64), so on a platform whose long double is narrower the
counts could differ (untested); `rwilcox` is limited to m + n of 2^26; the
non-central `rchisq`, `rbeta`, `rt` and `rf` are implemented at R level as the
Poisson mixture and the quotient definitions, and the stream of the non-central
`rbeta`, `rt` and `rf` is checked by the goldens that exist, not by exhaustive
fuzz; the `rpois` table for mu below 10 is rebuilt per draw (R caches it; the
output is identical). `print(rt)` was run once on the oracle to see the shape of
the function. **Rewritten in v0.32.1**: because that printed R's GPL source, the non-central code of `rt`, `rchisq`, `rbeta` and `rf` (the four R wrappers and the Go `rnchisq`) was deleted without being read again and rewritten from the help pages `?Chisquare`, `?TDist`, `?Beta` and `?FDist` alone (the Poisson mixture for the non-central chi-squared, `(Z + ncp) / sqrt(V / df)`, `X / (X + Y)` and `(X / df1) / (Y / df2)`). The order of the draws was found by comparing `.Random.seed` with the oracle on calls only, and the old goldens plus the new shard `testdata/eval/slice28e.R` agree with R 4.6.2. **Size**: the js wasm of a minimal program grows from 15 417 057
to 15 605 169 bytes (+1.2 %), wasip1 from 15 367 973 to 15 556 239
(`testdata/sizebudget.json`). **Clean room**: `eval/baselib/slice28a.R` (468
tokens) first failed the gate with an exact containment of 0.35 against a stats
file (the `rgamma` rate/scale check and the non-central wrappers, which the help
page dictates); it was rewritten from the help text with a different structure,
and the gate now passes (`RGO_REQUIRE_RSOURCE=1`). **Timing**: deferred, not
measured here (go-embedded-r/r#48). **CI**: the first main run of this slice
timed out (`GOOS=wasip1 go test ./eval` under wazero, 10 minutes) because the
stepped-`qhyper` test took an estimated 280 s there; under WebAssembly it now
runs one law and one guess (8 s), the native run keeps them all.

## The discrete, rank and studentized-range distributions (slice 27, M4, v0.29.0)

v0.29.0 (slice 27, the fourth slice of M4; [pull request 69](https://github.com/go-embedded-r/r/pull/69);
2026-11-29) adds the discrete, rank and studentized-range distributions. The
plan of M4 is [M4 plan / numerics]({{< relref "m4-plan" >}}).

**Added**: `d`, `p` and `q` of `binom`, `pois`, `geom`, `hyper`, `nbinom` (`size`
with `prob` or `mu`), `wilcox` and `signrank`, and `ptukey` and `qtukey`, with
`log`, `lower.tail`, `log.p`, R's integer checks and warnings (`non-integer x`),
and its parameter edges. The first five are bound to go-statistics/stats v0.1.1;
stats has no rank or Tukey distribution, so the exact `wilcox` and `signrank`
tables are built here in double-double arithmetic, and `ptukey` is two
Gauss-Legendre integrals of the definition (`?Tukey`, Copenhaver and Holland
1988).

**Bound** (worst error in ulps against double-double and math/big oracles;
asserted at 4 ulp, quantiles exact):

| family | plain | log | quantile |
|---|---|---|---|
| binom | 1 | 1 | exact |
| nbinom | 1 | 1 | exact |
| geom | 1 | 0 | exact |
| hyper | 0 | 0 | exact |
| pois | 1 | | |
| wilcox, signrank | 1 | | exact |

`ptukey` for two means is compared with a 320-bit closed form: absolute error
5.2e-15 (asserted below 1e-11); for more means the quadrature is the same and
`qtukey` is asserted to invert `ptukey` to 1e-10. R's own `qtukey` is a secant
iteration good to about 1e-4, ours solves to a relative 1e-12. **Tolerance of
the oracle fuzz**: the cases that go through the C library are compared after
`signif(, 9)` (`signif(, 6)` at the parameter edges) and within 4 ulp, because
R's `pbinom` and `ppois` are not correctly rounded (the largest difference seen
is 3 ulp).

**Gates**: `rparity evalfuzz --mode slice27` (seeds 41 to 44, 800 programs each,
over binom, pois, geom, hyper, nbinom, wilcox, signrank and tukey) has 0 differ
after the last code change (seed 44 had found `pnbinom(-1, -1, mu = 0)`, NaN in
R: the check is back, with a test); the goldens `testdata/eval/slice27a.R`,
`slice27b.R`, `slice27c.R` agree; basecov stays at 1 118 of 1 362 (82.1 %);
`FuzzEval` (60 s, 1.08 million executions) found no crasher; `govulncheck` is
clean; wasip1 builds, and its tests run under wazero in CI. **Mutation sweep**
of `eval/slice27.go`, `slice27_rank.go`, `slice27_tukey.go` and
`cmd/rparity/evalfuzz_slice27.go`, with no skip: the first sweep had 46
survivors out of 87; they became value tests or removed guards that a lower
layer already held; the last sweeps have 0 survivors and 0 hung (3 guards that
index a slice are held by a panic only, the ceiling for an indexing guard).
**Bombs** (`eval/bomb_slice27_test.go`): rank tables beyond m * n of 2^17 or n
of 1000, extreme sizes and results that do not fit are refused before
allocating. **Size**: the js wasm of a minimal program grows from 15 064 332 to
15 417 057 bytes (+2.3 %), wasip1 from 15 015 289 to 15 367 973
(`testdata/sizebudget.json`). **Timing**: deferred, the machine load was above
the limit for a measurement (go-embedded-r/r#48).

**Limits and divergences**: R's `dwilcox`, `pwilcox` and `qwilcox` give wrong
answers when one call varies both `m` and `n` (R caches its table across the
elements: `qwilcox(c(.5, .5), 30, c(25, 6), lower.tail = FALSE)` is `375 49`, the
true answer `375 90`), so the fuzz keeps `m` and `n` scalar and ours answers the
true values; `df` above 25000 is treated as infinite in `ptukey`, as R does;
`qtukey` is fuzzed through `ptukey(qtukey(p))` to three digits and without
`nranges` (R answers NaN, `convergence failed`, for many `nranges` above 1); the
rank limits are `m * n` of at most 2^17, `n` of at most 1000 and `nmeans` of at
most 10 000; the log-probability tails of the quantiles are capped at e^-20 in
the fuzz (R's `qhyper` has about 2e-13 of slack there); the geometric quantile
keeps R's relative slack of 1e-12; R returns -0 from `qpois`, `qbinom` and
`qnbinom` where the answer is 0, ours 0 (no golden); `ptukey` is accurate to an
absolute 1e-11 in the extreme tails, where P saturates, so
`qtukey(1 - 1e-16, ...)` is a finite 6736 and not the true 1e8; the non-central
`t`, `beta` and `f` stay refused (stats has no version of them). **Deferred**:
the non-central families and the `r*` samplers (slice 28).

## Two fixes after slice 26 (v0.28.1 and v0.28.2)

**v0.28.1** ([pull request 65](https://github.com/go-embedded-r/r/pull/65), closes issue 60; 2026-11-28).
`print` of a matrix without row names sized the `[i,]` labels from the number of
rows, where R sizes them from the number plus one. A matrix of 9, 99 or 999
rows printed its labels one column narrower than R (`[1,]` over `[9,]` instead
of ` [1,]`); the other row counts were right, because the width is the same for
`n` and `n + 1` unless `n + 1` gains a digit. Found by comparing the output
with the oracle over 9 to 1 000 rows (`testdata/eval/print60.R`); it was never
a regression of v0.8.2, which changed how dimnames are padded and not these
default labels.

**v0.28.2** ([pull request 66](https://github.com/go-embedded-r/r/pull/66), closes issue 61; 2026-11-28).
`signif` of a subnormal. The contract: round the exact binary value of `x` to
`d` significant decimal digits, then take the nearest representable double
(`eval/signif_subnormal.go`, integer arithmetic, so no intermediate product is
rounded). `TestSignifSubnormalContract` asserts it against `math/big`
(`big.Float.Text` and `strconv.ParseFloat`, written without the code under
test) for the first 3 000 subnormals, both sides of every power of ten from
1e-323 to 1e-308, 3 000 random ones, `d` from 1 to 22 and both signs. The cause:
the old code scaled `x` by powers of ten in `float64` (`x * 1e306 * 10^k`, then
back), which rounds two or three times, and took its decimal exponent from the
shortest decimal form, which can sit across a power of ten.

**Divergence, recorded and not copied**: R 4.6.2 (linux/amd64) differs from this
contract for subnormals near the smallest normal number: in a sample of 5 372
cases (`d` from 1 to 17, 316 subnormals, drawn uniformly over the bit patterns,
so nearly all above 1e-310) R's answer differed in 3 569, by up to 201 units of
2^-1074 (5 cases at 1e-310, 942 at 1e-309, 2 622 at 1e-308; for instance
`signif(2^-1022 - 2^-1074, 1)` is `1.9999999999999993e-308` in R and
`1.9999999999999998e-308`, the double nearest 2e-308, here); the cases below
1e-310 that the sample and the goldens hold (some twenty subnormals down to
2^-1074) agree. The goldens (`testdata/eval/signif61.R`) therefore hold only
cases where R agrees, and `TestSignifSubnormalDivergesFromR` pins three where it
does not.

## The continuous distributions (slice 26, M4, v0.28.0)

v0.28.0 (slice 26, the third slice of M4; [pull request 63](https://github.com/go-embedded-r/r/pull/63))
adds the continuous distributions. The plan of M4 is
[M4 plan / numerics]({{< relref "m4-plan" >}}).

Added: `d`, `p` and `q` of `norm`, `unif`, `exp`, `gamma`, `beta`, `t`, `f`,
`chisq`, `lnorm`, `logis`, `cauchy` and `weibull`, with `log`, `lower.tail` and
`log.p`, `rate` or `scale` for `gamma`, partial argument names inside these
functions, and R's boundary values (`sd = 0`, `min == max`, infinite
parameters), bound to go-statistics/stats v0.1.1.

Bound (measured, worst error in ulps against double-double and math/big oracles,
for the plain, log and quantile forms; the asserted bound follows in brackets):

| family | plain | log | quantile |
|---|---|---|---|
| norm | 0 (4) | 0 (8) | 1 (8) |
| lnorm | 35 (64) | 35 (64) | 4 (16) |
| exp | 1 (4) | 1 (4) | 1 (8) |
| weibull | 32 (64) | 4 (8) | 1 (16) |
| logis | 2 (4) | 2 (8) | 1 (8) |
| cauchy | 1 (8) | 0 (8) | 1 (16) |
| gamma | 565 (1024) | 565 (1024) | 21 (64) |
| chisq | 0 (16) | 1 (16) | 1 (16) |
| beta | 1 (16) | 1 (16) | 1 (16) |
| t | 1 (16) | 1 (16) | 2 (16) |
| f | 1 (16) | 1 (16) | 2 (16) |

The `lnorm` and `weibull` errors come from the conditioning of `log(x)` and
`exp(-t)`, not from the binding. The `gamma` worst case, 565 ulp, is the upper
tail, `pgamma(30, 2.5, lower.tail = FALSE)`, which is go-statistics/stats' own
accuracy: an upstream gap, not an accurate result.

Gates: **7 025 goldens** agree (new shard `testdata/eval/slice26c.R`; 6 944 at
v0.27.0); basecov stays at 1 118 of 1 362 (82.1 %); `rparity evalfuzz --mode
slice26` (seeds 41 to 44, 2 000 programs each) has 0 differ; `FuzzEval` (60 s)
found no crasher; `govulncheck` is clean; wasip1 under wazero passes. The
mutation sweep of `eval/slice26.go`: 89 refusals, 89 caught, 0 survived, 0 hung,
with no skip. Bombs (`eval/bomb_slice26_test.go`): hostile parameters and vector
lengths are refused or answered NaN, not run. Clean room: no R file was added.
Size (#62): the js wasm of a minimal program is 15 064 332 bytes (v0.26.0:
13 128 894; +14.7 %), wasip1 15 015 289 (13 110 871; +14.5 %); the growth is the
data tables of go-numerics/special, which are not lazy, and `TestWasmSizeBudget`
(`testdata/sizebudget.json`, 2 % tolerance) fails on any further growth. Timing
against R: deferred, the machine load was 16.5 (go-embedded-r/r#48).

Limits: `ncp` other than 0 for `t`, `beta` and `f` is refused (stats has no
non-central version; slice 27); `pgamma`, `pchisq` and `pt` with `log.p = TRUE`
answer NaN with a warning where the probability underflows
(`pgamma(3, 1000, rate = 2, log.p = TRUE)` is -4126.36 in R), and `t`, `gamma`
and `chisq` answer NaN for |x| beyond about 1e150; `dbeta(x, 1, 1, log = TRUE)`
is +0 here and -0 in R; `pgamma(0.5, Inf)` is a quirk of R not reproduced; the
Weibull density with shape 1 and scale Inf is untested; partial argument
matching is local to these functions. Divergences where R is the less accurate:
`qt(1e-10, 0.5, lower.tail = FALSE)`, `qf(-1e-5, 1, 1, lower.tail = FALSE,
log.p = TRUE)`, `qf(0.001, 0.5, 100)`, `qf(-30, 2, 10, log.p = TRUE)`;
`qweibull(-1000, 2, 3, log.p = TRUE)` is the true root here and 0 by underflow
in R. Deferred: the `r*` samplers (slice 28), the discrete families and the
non-central ones (slice 27).

History: slice 2 was released in
[v0.3.0](https://github.com/go-embedded-r/r/releases/tag/v0.3.0)
([pull request 8](https://github.com/go-embedded-r/r/pull/8)); v0.4.0
([pull request 9](https://github.com/go-embedded-r/r/pull/9)) bounded the
session limits by default;
[v0.5.0](https://github.com/go-embedded-r/r/releases/tag/v0.5.0)
([pull request 10](https://github.com/go-embedded-r/r/pull/10), 2026-11-05)
added slice 3;
[v0.6.0](https://github.com/go-embedded-r/r/releases/tag/v0.6.0)
([pull request 11](https://github.com/go-embedded-r/r/pull/11), 2026-11-06)
made its regular expressions a port of TRE (v0.5.0's were an approximation on
Go's `regexp`); see [Regular expressions]({{< relref "regex" >}}).
The design is
[`docs/m2-design.md`](https://github.com/go-embedded-r/r/blob/main/docs/m2-design.md);
the API is on [Eval API]({{< relref "eval-api" >}}).

## Design choices

- **Clean room.** R's C code is a specification, never a source. The design is
  written from the R Language Definition, *R Internals*, the help pages and what
  the oracle (GNU R 4.6.2) does; each slice is checked by the oracle lane before
  it is merged.
- **Bounded.** Recursion depth (R's own `expressions` limit, 5000), vector
  allocation size and evaluation steps are session limits, refused with R's own
  error, never a Go crash.
- **Typed Go slices for vectors**, not `[]interface{}`: arithmetic loops run over
  `[]float64` and `[]int32`, and NA is a value inside the slice (R's INT_MIN and
  NaN-payload conventions), never a side bitmap.
- **Calls are `*Lang` with an argument slice**, not pairlists; a real pairlist type
  is only for `formals`, `attributes` and `pairlist()`.
- **Attributes are an ordered slice**, because their order is observable.
- **Symbols are interned**, so `quote(x) == quote(x)` is pointer equality.
- **`*Missing` is its own type**, for `f(x, )` and `missing()`.
- **No byte-code**: the AST walker is the semantics; a faster tier would be a
  later, measured decision.
- **Closures take promises**: lazy arguments, `missing`, `...`, with R's
  three-pass argument matching (exact name, unique partial name, position).
- **Lexical control flow is not panic-based** on the hot path (`break`, `next`,
  `return` travel as a flow code); errors and non-lexical exits use a typed Go
  panic recovered at the owning context.
- **Conditions**: handlers are a stack on the session. Exiting handlers unwind
  with a typed panic caught by their `tryCatch`, calling handlers run with the
  stack truncated below them, and restarts are found by name. Errors are
  signalled as conditions before they end the evaluation, so `tryCatch(error=)`
  and `withCallingHandlers(error=)` see them.
- **Replacement functions** use always-copy semantics; the ownership
  optimisation stays deferred.
- **The oracle judges.** Goldens are R's answers to inputs written in the
  repository, compared byte for byte; the tests replay them without R.

## Coverage: 102 of R's 210 primitives and 94 base closures

**Slice 1:** constants and symbols, environments, `<-`/`=`/`<<-`, `function` and
closures with R's three-pass argument matching, promises (lazy arguments,
`missing`, `...`), `{`, `if`, `for`, `while`, `repeat`, `break`, `next`,
`return`, `quote`, and arithmetic, comparison and logic with R's recycling, NA
rules, type promotion and integer overflow; `c`, `list`, `length`, `is.*`,
`as.*`, `sum`/`prod`/`min`/`max`/`any`/`all`,
`abs`/`sqrt`/`floor`/`ceiling`/`exp`, `seq_len`, `seq_along`.

**Slice 2:**

- replacement functions with copy-on-modify (`x[i] <- v`, `x[[i]] <- v`,
  `x$a <- v`, `names(x) <- v`, `attr(x, "a") <- v`, `f(g(x)) <- v`, user `"f<-"`
  functions);
- `[`, `[[` and `$` with R's drop, NA, out-of-bounds, negative,
  partial-matching and matrix/array rules;
- attributes (`attr`, `attributes`, `class`, `dim`, `dimnames`, `levels`,
  `structure`; factors keep levels);
- S3 (`UseMethod`, `NextMethod`, internal dispatch on `[`, `[[`, `$`, their
  assignment forms, `length`, `print`, and the group generics `Ops`, `Math`,
  `Summary`);
- the condition system (`stop`, `warning`, `message`, `signalCondition`,
  `tryCatch` with `finally`, `withCallingHandlers`, `try`, `on.exit`, the
  restarts `muffleWarning` and `muffleMessage`, `suppressWarnings`,
  `suppressMessages`, custom conditions);
- `print` and auto-print that reproduce R's text for atomic vectors, named
  vectors, lists, matrices and arrays, factors, conditions, closures and
  attributes (R's `formatReal` with 7 digits, `[k]` labels at width 80).

**Slice 3:**

- environments as values (`environment`, `environment<-`, `new.env`,
  `globalenv`, `emptyenv`, `baseenv`, `parent.env`, `parent.frame`, `sys.call`,
  `sys.function`, `assign`, `get`, `get0`, `exists`, `mget`, `ls`, `rm`, `local`,
  `eval`, `evalq`, `list2env`, `as.environment`);
- the apply family (`lapply`, `sapply`, `vapply`, `Map`, `mapply`, `Reduce`,
  `Filter`, `Find`, `Position`, `do.call`, `match.fun`);
- character functions (`nchar`, `substr`, `substring`, `strsplit`, `sprintf`,
  `format`, `toupper`, `tolower`, `casefold`, `chartr`, `trimws`, `startsWith`,
  `endsWith`, `Encoding`, `enc2utf8`, `utf8ToInt`, `intToUtf8`, `validUTF8`);
- regular expressions (`grepl`, `grep`, `sub`, `gsub`, `regexpr`, `gregexpr`,
  `regmatches`): POSIX extended syntax with leftmost-longest matching, on a Go
  port of TRE since v0.6.0 (see [Regular expressions]({{< relref "regex" >}})).

**Slice 4** (v0.7.0) completes M2: the rest of the math group (`log` family,
trigonometric and hyperbolic functions, `gamma` family, `trunc`, `sign`, `round`
and `signif` with R 4's rounding algorithm), `cumsum`/`cumprod`/`cummax`/`cummin`,
`range`, `is.finite`/`is.infinite`/`is.nan`, `anyNA`, `nzchar`, `switch`,
`substitute`, `nargs`, `...length`/`...elt`/`...names`, `call`, `as.call`,
`forceAndCall`, `::`/`:::` (resolved in the base and global environments),
`%*%`/`crossprod`/`tcrossprod`, `seq.int`, `proc.time`, and `typeof`, `mode`,
`deparse`, `as.name`, `unique`, `duplicated`, `match`, `%in%`, `factor`, `levels`,
`format` of factors. **Collation** is decided and documented: see
[M3 plan / base coverage]({{< relref "m3-plan" >}}).

**Slice 10** (M3, v0.13.0 and v0.13.1) adds connections and files, documented on
[Files and connections]({{< relref "files-and-connections" >}}).

**Slice 9** (M3, v0.12.0 and v0.12.1) adds dates and times. **Classes**: `Date`,
`POSIXct`, `POSIXlt` (a list of the 11 components with `tzone` and `balanced`),
`difftime`. **Functions**: `Sys.time`, `Sys.Date`, `as.Date`, `as.POSIXct`,
`as.POSIXlt` (character with `format` and `tryFormats`, numeric with `origin`,
`Date`, between classes, factors), `strptime` (every conversion R's help page
lists, `%OS`, `%z`, 24:00, names matched without case, trailing text ignored),
`format`/`strftime`/`as.character` (`usetz`, `digits`, `%OSn`,
`options(digits.secs)`), `ISOdate`, `ISOdatetime`, `weekdays`, `months`,
`quarters`, `julian`, `difftime`, `as.difftime`, `units`, `units<-`, `format` and
`print` of differences, `seq.Date` (day, week, month, quarter, year, a number, a
difftime), `c`, `[`, `[[`, `[<-`, `rep`, `rev`, `sort`, `unique`, `mean`,
`range`, `diff` on all three classes, arithmetic, comparisons and
`Math`/`Summary` of `difftime` with R's rules. Non-finite times are kept apart as
R 4.2 does. **Time zones** come from Go's embedded IANA database (`time/tzdata`,
about 450 KB in the binary): `tz = ""` is the session's zone, the `TZ` variable
else the system's (the oracle runs with `TZ=UTC` and so do the goldens); a
repeated local hour reads as its first occurrence, as R's does. Support added on
the way: `options`, `getOption`, `deparse1`, `gettext`, `gettextf`, `rep.int`,
`is.factor`, `pmatch`, `unname`; `as.character` and `paste` of a factor give its
labels; `print` forwards its arguments to the method; `deparse` writes
attributes as `structure(...)`. `NewSession` now costs 56 µs and 1 091
allocations (626 at v0.11.0), measured at 1-minute load 5: `datetime.R` alone is
420 allocations, 110 closures defined eagerly at session start.

**Slice 8** (M3, v0.11.0) adds environments and a one-namespace model.
**Bindings**: `lockBinding`, `unlockBinding`, `bindingIsLocked`,
`lockEnvironment(bindings =)`, `environmentIsLocked`, `makeActiveBinding`,
`bindingIsActive`, `activeBindingFunction`, `delayedAssign`; every assignment
(`<-`, `<<-`, `assign`, `$<-`, `[[<-`, `list2env`, replacement forms) honours locks
and runs active bindings, with R's messages and calls; the base environment and
all its bindings are locked as in R (`assign("sum", 1, baseenv())` is refused).
`rm` takes `inherits`; `get`/`get0`/`exists`/`mget` take `mode`, `inherits` and
`ifnotfound` and give R's messages; `exists` does not force a promise. `as.list` is
generic (`as.list.environment` with `all.names` and `sorted`, `.default`,
`.function`, `.factor`); `eapply`, `with`, `within` (lists), `withVisible`,
`names(env)`. Environments carry attributes, so S3 dispatch works on them.
**Namespaces**: `asNamespace`, `getNamespace`, `isNamespace`, `isBaseNamespace`,
`getNamespaceName`, `getNamespaceExports`, `isNamespaceLoaded`, `requireNamespace`,
`.BaseNamespaceEnv`, `.GlobalEnv`, `topenv`, `::` and `:::`. The namespace of base
is an environment of its own (printed `<environment: namespace:base>`, enclosed by
the global environment) that shares the base frame. Errors raised directly under
`eval`, `evalq`, `local` and `with` report R's call. An active binding that read
itself used to overflow the Go stack; it is fixed, with a corpus entry and a bomb
test.

**Slice 7** (M3, v0.10.0) adds restarts (`withRestarts` with functions and
arguments, `computeRestarts`, `findRestart`, `invokeRestart(r, ...)`,
`tryInvokeRestart`), the call stack (`sys.nframe`, `sys.calls`, `sys.frames`,
`sys.frame`, `sys.on.exit`), `Recall`, `match.call` (positional, partial and exact
matching, `...` expanded from the caller, `expand.dots`), `errorCondition`,
`warningCondition`, `geterrmessage`, and `$` on a call. A calling handler or
`finally` no longer changes the visibility of the value.

**Slice 6** (M3, v0.9.0 and v0.9.1) adds string functions: `strrep`, `substr<-`,
`strtoi`, `make.unique`, `basename`, `dirname`, `formatC` (formats `d`, `f`, `e`,
`g`, `s`; flags `-`, `0`, `+`, space; `big.mark`; negative width), `prettyNum`,
`toString`, `sQuote`/`dQuote` (curly quotes, as the oracle's UTF-8 locale gives),
`shQuote`, `noquote` and `print(quote = FALSE)`, `file.path`; part 2 adds
`format(big.mark =)`, `formatC(mode =, format = "fg")`, `shQuote(type = "csh"/"cmd"/"cmd2")`
and `match.arg`, and `sprintf("%#x", 0)` prints no prefix, as C does. Text produced
by `sprintf`, `formatC` and `strrep` counts against `MaxAlloc`.

**Slice 5** (M3, v0.8.0) starts the base library. `eval/baselib/*.R` is base R's
glue written by us, BSD, under the clean-room rule of the M3 plan (`isTRUE`,
`isFALSE`, `xor`, `Negate`, `setNames`, `union`, `intersect`, `setdiff`,
`is.element`, `append`, `head`, `tail`, `ifelse`, `nrow`, `ncol`, `NROW`, `NCOL`,
`lengths`, `rep_len`, `diff`, `outer`), embedded, parsed once and evaluated into
the base environment of each session (43 µs per `NewSession`). Go natives:
`as.vector`, `order`, `rank` (`average`, `first`, `min`, `max`), `pmax`, `pmin`,
`which.max`, `which.min`, `tabulate`, `rowSums`/`colSums`/`rowMeans`/`colMeans`,
`t`, `diag`, `mean`, `stopifnot`.

`matrix`, `array`, `letters` and `LETTERS` are there for the tests. Each
primitive and each of the 110 closures (`print`, `cat`, `paste`, `tryCatch`,
`structure`, `inherits`, ...) is exercised by the goldens; the rest of the
27 primitives that remain (since v0.15.0; 35 before the complex and raw types) are refused with an error that says why. Errors and
warnings are R's own: `Error in f(1) : object 'y' not found`.

## Judged by the oracle

| Check | Result |
| --- | --- |
| goldens: 7 025 snippets (9 of them recorded for macOS only, `testdata/eval/platform_darwin.R`, and compared only there) of `testdata/eval` (matrices, arrays and grouping, vectors, math group, language primitives, factors and matching, environments, apply, strings, regular expressions, arithmetic, comparison, sequences, coercion, summaries, closures, matching, laziness, loops, subsetting, assignment, attributes, S3, conditions, printing, errors), each compared with R 4.6.2's serialized value (byte for byte), visibility, printed output, standard error, warnings, and error message and call; replayed by `go test` without R | **7 025 / 7 025** (v0.28.0; 6 944 at v0.27.0, 6 916 at v0.26.0, 6 830 at v0.25.0, 6 678 at v0.24.0, 6 516 at v0.23.0, 6 095 at v0.22.0, 5 838 at v0.21.0, 5 802 at v0.20.0, 5 265 at v0.19.0, 4 498 at v0.18.1, 3 733 at v0.17.0, 3 289 at v0.16.0, 3 048 at v0.15.0, 2 737 at v0.14.1, 2 356 at v0.13.1, 2 028 at v0.12.1, 2 022 at v0.12.0, 1 570 at v0.11.0, 1 302 at v0.10.0, 1 202 at v0.8.0, 1 154 at v0.7.0) |
| differential fuzz, environments (`--mode env`; seeds 1, 2, 3, 5 000 programs each): `get`, `exists`, `get0`, `mget` with modes, `inherits` and `ifnotfound`; `assign`, `$<-`, `[[<-`, `local`, `evalq` into locked bindings and environments; `rm`; the lock functions; active bindings; `delayedAssign`; `as.list`, `eapply`, `with`, `within`; the namespace functions; `::`, `:::`; `topenv`, `environmentName`. **Exclusions, generated on purpose and counted (1 858 of the 15 000 programs, not in the figure)**: 473 print an environment's address (compared with the address replaced, 0 differ), 458 print a builtin (our `print` shows no formals; compared as `.Primitive("name")`, 0 differ), 485 use a package R installs besides base (compared exactly: 363 differ, the divergence of slice 8), 442 list a hashed environment unsorted (compared exactly: 210 differ, R's order is undefined) | **13 142 / 13 142** compared, plus the exclusions above |
| differential fuzz, connections and files (`--mode io`; seeds 1, 2, 3, 6 000 programs each, 11 families). **One exclusion, generated on purpose and counted (1 706 of the 18 000 programs, not in the figure)**: non-ASCII text through a connection (compared exactly except for the mark, 0 differ) | **16 294 / 16 294** compared |
| differential fuzz, dates and times (`--mode datetime`; seeds 1, 2, 3, 6 000 programs each): formatting with 40 conversions (`%s` included), parsing, `POSIXlt` fields, round trips through text, `difftime` in every unit, arithmetic and comparison on `Date`/`POSIXct`/`difftime`, `seq` by day, week, month, quarter, year, `c`, `rep`, `rev`, `sort`, `unique`, time zone conversion in 8 zones; years 1971 to 2037, never 01:00 to 03:59 local. **Exclusions, generated on purpose and counted (1 848 of the 18 000 programs, not in the figure)**: 462 in years before 1902 (R warns once per session, so the warning is not compared; the rest is, 0 differ), 463 in years after 2037 in zones with daylight saving (compared exactly, 0 differ), 445 `tzone` attributes of zones with unusual daylight abbreviations (compared exactly, 56 differ), 478 local times that a daylight-saving change skips or repeats (compared exactly, 64 differ) | **16 152 / 16 152** compared, plus the exclusions above |
| differential fuzz, `sprintf` and `format`, extended with 20 more formats (v0.9.1; seed 7; no exclusions) | **10 000 / 10 000** |
| differential fuzz, strings part 2: `strrep`, `substr<-`, `strtoi`, `make.unique`, `basename`, `dirname`, `formatC`, `prettyNum`, `toString`, `sQuote`/`dQuote`/`shQuote`, `noquote`, `file.path` (`--mode strings2`; seeds 1, 3; no exclusions) | **16 000 / 16 000** (after the first run's 255 differences in 6 000 were fixed) |
| differential fuzz, arithmetic, logic and summary (`go run ./cmd/rparity evalfuzz`; seeds 3, 6, 7, 8) | **189 998 / 190 000** |
| differential fuzz, subsetting and assignment on vectors, lists, matrices and arrays (`evalfuzz --mode subset`; seeds 7, 11, 21) | **35 963 / 36 000** |
| differential fuzz, regular expressions: random POSIX extended patterns, with lazy quantifiers, back-references, `\<` `\>` `\b` and non-ASCII text, through `grepl`, `sub`, `gsub`, `regexpr`, `gregexpr`, `strsplit`, `regmatches` (`--mode regex`; seeds 1, 7, 21; nothing excluded) | **60 000 / 60 000** |
| differential fuzz, character functions: `nchar`, `substr`, `substring`, `toupper`, `trimws`, `strsplit`, `sprintf`, `format`, `chartr` (`--mode strings`; seeds 1, 5, 21) | **20 000 / 20 000** |
| differential fuzz, `lapply`, `sapply`, `vapply`, `Map`, `mapply`, `Reduce`, `Filter`, `unlist`, `rep`, `seq`, `rev` (`--mode apply`; seeds 3, 21) | **18 000 / 18 000** |
| differential fuzz, vectors: `as.vector`, `order`, `rank`, `pmax`, `pmin`, `which.max`, `tabulate`, row/column sums and means, `t`, `diag`, `outer`, `mean`, set operations, `head`, `tail`, `ifelse`, `diff`, `append` (`--mode vec`; seeds 1, 5; no exclusions) | **18 000 / 18 000** |
| differential fuzz, the math group (`--mode math`; seed 9, 20 000 expressions). **Comparison classes, counted:** exact for everything except 5 644 libm cases (trigonometric, hyperbolic, logarithmic, `gamma`, `expm1`, `log1p`, `log(x, base)`) compared **within 4 ulp**, where the largest difference seen is 2 ulp (`log`, `log10`) and 1 ulp for the others; and 335 gamma-family cases (`lgamma`, `digamma`, `trigamma`) compared through `signif(x, 12)` because our routines are less accurate than R's (open [issue 14](https://github.com/go-embedded-r/r/issues/14)). `sinpi`, `cospi`, `tanpi` agree exactly | **20 000 / 20 000** |
| `FuzzEval`: random source never panics, hangs or allocates without bound (the corpus keeps the 13 crashers it found) | about 70 million executions in the last runs, clean |

## Known divergences

Of slice 2:

- `[[<-` with a vector subscript on a list that goes through an NA, an absent
  name or a logical (`x[[c(1, NA)]] <- v`, `x[[c("a", "c")]] <- v` on an
  unnamed list): R's message comes from its recursive indexing and ours differs
  (31 of 26 000 fuzz cases in the earlier run). A few R messages for `[[<-` on
  atomic vectors with 0, negative or NA subscripts follow the oracle for the
  common cases only.
- **Function printing**: `print` of a function does not show R's
  `<environment: 0x...>` address (a placeholder), and `.Primitive` formals are
  not shown.
- Printing an array with more than 2^20 slices or 2^22 rows is refused instead
  of running for ever. `print` of list elements dispatches only to the methods R
  registers itself (factor, condition), as R does.

Of slice 9 (v0.12.0 and v0.12.1):

- The C locale only (English names, `%x` is `%m/%d/%y`, `%c` the C form; `%E`
  and `%O` modifiers read as the plain conversion).
- R's warning `datetimes before 1902 may not be accurate` (once per session) is
  never given.
- The daylight abbreviation in the `tzone` attribute of a zone with unusual or no
  daylight time is found by scanning Go's transitions and differs from R's for
  some zones (56 of 445 fuzz cases: the attribute has three elements, the first is
  always right).
- Of the local times that a daylight-saving change skips or repeats, ours read as
  R's in most cases, and 64 of 478 fuzz cases differ.
- `%s` is not the epoch time on macOS: R gives the fields read as UTC unless the
  format also has `%z` or `%Z`, in which case it subtracts the zone's offset. That
  is reproduced exactly (the 9 goldens of `platform_darwin.R`, the fuzz). Whether
  glibc does the same is not known, so those goldens are not compared on Linux.
- The call shown in an error from a long `structure(...)` breaks its lines where
  R does not.
- `Date` and `POSIXct` have no `round`, `trunc`, `cut`, `summary`, `seq.POSIXt`,
  `Sys.setenv`, `Sys.timezone`, `OlsonNames`, and date columns in data
  frames were not checked in v0.17.0.

Of slice 8 (v0.11.0):

- **There is no package loading**: no `library`, `require`, `loadNamespace`,
  `attach`, `search`, `sys.source` (planned with the slices that need them).
- The installed packages other than base (`stats`, `utils`, ...) resolve through
  our base environment (`utils::head` works, `stats::sd` is "'sd' is not an
  exported object"), and any other name is `there is no package called ‘x’`.
- `parent.env(globalenv())` is base; R's is the last attached package.
- `as.list.environment` and `names(env)` list in creation order, where R's hashed
  order is unspecified.
- `sys.call()` and `parent.frame()` inside `eval`/`local` do not see R's eval
  frame.
- The text `requireNamespace("foo")` writes without `quiet` was read from the
  oracle, not goldened (its harness adds a connection warning).
- `print` of an environment does not list its attributes.
- `getNamespace(<environment>)` raises R's message with another call.
- `within` has no data frame method.

Of slice 7 (v0.10.0), all because R runs `tryCatch` and `try` through closures
we do not have:

- the `conditionCall` of a `stop()` made directly inside `try()` or `tryCatch()`
  at top level is empty here, and R's internal call there (`doTryCatch(...)`,
  `try(...)`);
- `match.call(expand.dots = FALSE)` keeps `...` as a list where R keeps a pairlist
  (`deparse` shows `list(` for `pairlist(`);
- absolute frame numbers differ from the oracle's, which runs each snippet inside
  its own harness frames, so the goldens compare numbers of frames relative to a
  starting point;
- `computeRestarts` has no top-level `abort` restart.

Of slice 5 (v0.8.0):

- **A matrix whose `dimnames` carry names** (`names(dimnames(x))`, as `table()`
  makes) prints without the variable-name header lines R adds.
- **`lgamma`, `digamma` and `trigamma` are less accurate than R's**: an open
  defect, [issue 14](https://github.com/go-embedded-r/r/issues/14); the fuzz
  compares them through `signif(x, 12)` and counts them.
- **`mean` sums in `float64`** (with R's second pass) where R uses `long double`:
  last-bit differences are possible on long sums.
- The math fuzz compares libm functions within 4 ulp (largest seen: 2), not
  exactly: the last bit of those functions depends on the C library.

Of slice 3:

- **Regular expressions**: TRE's approximate-matching syntax is not ported,
  non-ASCII classes use Go's Unicode tables, `perl = TRUE` is refused, and
  `grepl` is 1.44 times slower than R (an open defect); see
  [Regular expressions]({{< relref "regex" >}}).
- `sort` of non-atomic values is not implemented.
- **Collation** (decided in slice 4): strings sort and compare as R 4.6.2 does
  under the oracle's `C.UTF-8`, which is ICU order, not code point (punctuation,
  digits, letters; accents after the plain letter; lowercase before uppercase).
  Strings outside Latin script compare by code point after the Latin letters, a
  documented divergence. See [M3 plan / base coverage]({{< relref "m3-plan" >}}).
- Widths of `sprintf` and `format` above 2^24 are refused. `sprintf("%05d", NA)`
  zero-pads the `NA` as macOS does, where glibc pads with spaces (the C library
  decides in R, so the golden leaves it out).

From the platform rather than the semantics:

- The bits of a NaN (its sign, whether it is quiet) are whatever the hardware
  made of it, so goldens and the fuzz compare NA against NaN, not their
  payloads.
- `exp` and the power with a fractional or negative exponent can differ from the
  C library's `pow`/`exp` in the last bit (the fuzz keeps the exponents integral
  and leaves `exp` out; they come with go-numerics in M4). The 2 of 190 000
  arithmetic fuzz cases are one of each (a `pow` last bit, and `NA %% 3` added to
  a NaN).
- `min`/`max` of a character vector mixed with numbers is not collated like R's.
- The modulus family is written with explicit fused multiply-adds, as R is
  compiled on arm64, so it gives the same result everywhere; R on x86-64 Linux
  does not fuse, so its `%%` of huge doubles can differ there (the CI lane
  reports the evaluator fuzz on Linux, it does not gate it).

## Not started

M3 (base R) is in progress. M4 to M8 (stats, graphics, notebook bridge, wasm
playground, CRAN ports) are planned.
