# Changelog

All notable changes to pg_num2int_direct_comp will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Fixed

- The support-function switch is now registered as `pg_num2int_direct_comp.enable_support_functions`, the name the README documents. 1.0.0 registered it as `pg_num2int_direct_comp.enableSupportFunctions`, so the documented `SET ... = off` created a placeholder and had no effect. The library also reserves the `pg_num2int_direct_comp` prefix, so a misspelled setting is now an error instead of a silent no-op.
- **Action needed if you set the camelCase name.** There is no alias. A `pg_num2int_direct_comp.enableSupportFunctions` value persisted in `postgresql.conf` or with `ALTER DATABASE ... SET` / `ALTER ROLE ... SET` is now an unknown name under the reserved prefix: when the library loads, PostgreSQL drops it with a `WARNING` and the setting reverts to its default, so the optimization turns back on. Re-set it under `pg_num2int_direct_comp.enable_support_functions` (and `RESET` or remove the old name).
- README: `<>` is not in the btree operator families (btree has strategies 1-5 only); the GUC example's `EXPLAIN` output now matches what the server prints.

### Changed

- The `DROP EXTENSION` cleanup trigger now lists only the 90 operator family entries whose operator or support function is a core object. The other 156 DROPs targeted entries that PostgreSQL already removes when `DROP EXTENSION` drops the extension's own operators and functions (every int × float entry and every hash family entry). The 1.0.0 install script is changed in place, with no upgrade script: an existing 1.0.0 installation keeps the longer list, which removes the same entries.

### Tests

- `float_int_ops`: transitivity tests now check stored float values at the float4 (2^24) and float8 (2^53) precision limits, where rounding comparisons would break transitivity, for int4 × float4, int8 × float8 and int8 × float4 (each reports how many nearby integers equal the stored value, expected at most 1); NaN and ±Infinity ordering is checked for all six float × int pairs in both operand orders; per-pair btree family completeness and MERGES checks list offenders instead of recording a count.
- `extension_lifecycle`: the GUC test now runs against the registered name (it recorded an error and identical plans before) and checks that a misspelled name is rejected; the post-`DROP EXTENSION` check also covers the same-type entries added to `float_ops` and `integer_ops`.
- `comparison_exactness`: Check 3 (operator functions, column vs column) now covers both operand orders, so the `float OP int` operators are checked against the exact reference too; it reports how many cases it ran. `ex_float` now has `Infinity` and `-Infinity` for both float types. The hand-written NaN/Infinity checks in `float_int_ops` (T018/T019) now point here.
- `extension_lifecycle`: the post-`DROP EXTENSION` check no longer lists the entries it expects to be gone. It snapshots `pg_amop` and `pg_amproc` (all access methods and families) in a fresh database made from `template0`, installs the extension, prints what it added, and checks that `DROP EXTENSION` restores the snapshot exactly, that a reinstall matches the first install, and that every upgrade path to the default version matches a fresh install (none exist for 1.0.0). The comparison also covers the extension's member objects and the planner-relevant properties of its operators and functions.
- `extension_lifecycle`, `doc_examples`: the GUC blocks `LOAD` the library first, so `SHOW` and the misspelled-name check no longer depend on earlier statements in the file having used an operator.

## [1.0.0] - 2026-11-27

First tagged release, and the first on PGXN. A pre-release snapshot of the
code was described here as 1.0.0 in January 2026 but never tagged; this
entry replaces that description. If you built that snapshot from git, drop
and recreate the extension: there is no upgrade script from it, and it had
the wrong-result bugs listed under "Fixed in this release" below.

### Added

- **108 operators**: `=`, `<>`, `<`, `<=`, `>`, `>=` for (numeric, float4, float8) × (int2, int4, int8), plus their commutators. Every comparison is exact: no value is rounded before it is compared.
- **Btree operator families**: the operators join `integer_ops`, `numeric_ops` and `float_ops`, with 9 cross-type comparison support functions, so indexes, indexed nested loop joins and merge joins apply to both int × numeric and int × float. See [Float × Integer Btree Ops research](specs/002-float-btree-ops/research.md).
- **Hash operator families**: the equality operators are `HASHES` and join the `numeric_ops` and `float_ops` hash families (integers are hashed as numeric or float8), so hash joins apply.
- **Constant predicate rewriting** via `SupportRequestSimplify`:
  - Impossible predicates: `int_col = 10.5::numeric` → `FALSE`
  - Exact matches: `int_col = 100::numeric` → `int_col = 100` (native operator)
  - Range boundaries: `int_col > 10.5` → `int_col >= 11`
  - Out-of-range constants: `int2_col = 99999` → `FALSE` at plan time
  - The constant may be on either side, and NULL semantics are kept on nullable columns.
- **`DROP EXTENSION` cleanup**: an event trigger removes the extension's entries from the built-in operator families, which `pg_depend` cannot track, so the extension can be reinstalled cleanly.
- Type aliases (`serial`, `bigserial`, `smallserial`, `decimal`), SQL NULL handling, and IEEE 754 special values (NaN, Infinity).
- **PostgreSQL 16, 17, 18 and 19.** 16 is the minimum: the NULL handling uses `Var.varnullingrels`, which 16 added, and building against an older server stops with an `#error`. PostgreSQL 19 has alternate expected outputs for its `Replaces:` EXPLAIN line.
- **Regression suite** (pg_regress), including `comparison_exactness`, which checks every int × numeric/float comparison against an exact reference, constant on either side, on NOT NULL and nullable columns, plus hash/equality consistency for every hashable operator. `returning_old_new` runs only on PostgreSQL 18 and later.
- **PGXN packaging**: `META.json`, `make dist` (writes the release zip from the committed tree) and `make check-version` (checks `META.json` against the control file). `.gitattributes` keeps the agent and editor files out of the archive.
- **CI**: GitHub Actions builds with warnings as errors and runs the regression tests on PostgreSQL 16 to 19, on x86_64 and arm64.
- `-Werror` is opt-in (`make WERROR=1`), so a compiler with warnings this code has not met still builds it.
- Documentation: README, `doc/installation.md`, `doc/operator-reference.md`, `doc/benchmark.md`, `doc/development.md`, and research notes under `specs/`.

### Performance

- Numeric values are compared by reading their digit arrays directly (`numeric_cmp_int64_direct()`), without `OidFunctionCall` overhead.
- Hash functions compute on stack arrays, with no palloc/pfree.
- Integer type bounds are cached as Numeric values; operator OIDs are kept in a lazy per-backend array cache, checked against the catalog by tests.

Benchmark (2026-01-02):

| Operation | Extension | Stock PostgreSQL | Speedup |
|-----------|-----------|------------------|---------|
| Point lookup | 0.025 ms (Index) | 17.3 ms (Seq Scan) | **~690x** |
| Range scan | 0.8 ms (Bitmap) | 23.4 ms (Seq Scan) | **~29x** |
| Nested Loop Join | 3 ms | 49,658 ms | **~16,500x** |

### Fixed in this release (relative to the January 2026 snapshot)

- **Wrong results with the constant on the left of a range comparison**: `const OP column` was rewritten as if it were `column OP const`, so `<`, `<=`, `>` and `>=` returned the complement of the right answer (for example `0.5 > col` matched no rows for `col = 0`). `=` and `<>` were not affected.
- **Wrong int × float results at the integer type limits**: out-of-range floats were converted back to integers (undefined behaviour in C), and `(float) INT_MAX` was used as a range bound, which rounds up to 2^31 (float4) or 2^63 (float8). `2147483647::int4 = 2147483648::float4` returned true, and hash joins on such values used mismatched hashes.
- **Missing `MERGES`** on int2 × float4, int2 × float8 and int4 × float8 `=`, so the planner never chose a merge join for them.
- **NULL semantics** were dropped by some support-function rewrites.
- **Build on PostgreSQL 16 and 17**: `Var.varreturningtype`, which exists only from 18, is now read only there.
- **`DROP EXTENSION` cleanup** ran for any extension whose name started with ours, and ignored all errors; it now matches the whole name and ignores only `undefined_object`.

### Removed (relative to the January 2026 snapshot)

- The `SupportRequestIndexCondition` callback, superseded by `SupportRequestSimplify`.
- `doc/api-reference.md` and `doc/user-guide.md`, merged into `doc/operator-reference.md`.

[Unreleased]: https://github.com/datastone-inc/pg_num2int_direct_comp/compare/v1.0.0...HEAD
[1.0.0]: https://github.com/datastone-inc/pg_num2int_direct_comp/releases/tag/v1.0.0
