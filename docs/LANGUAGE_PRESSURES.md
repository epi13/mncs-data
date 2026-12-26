# MNCS language pressure ledger

## Gen 10 handoff

The baseline is Data `a79e2da`. Checkouts used for the probes were
Compiler `a543560`, VM `30c5c87`, Test `a663e79`, Stdlib `4308286`
and Language `122ac5f`. The release Language command and the Gen 9
runner both pass 29 core and 21 interchange tests without skips.
The repository has no host source. The external Gen 9 runner still
uses Python for transport. The two normal project commands invoke
the Language executable directly and report zero host subprocesses.

### P-DATA-009 — Gen 9 rejects nested fixed arrays in record fields

Thirteen original tests failed VM emission while building tables.
The [isolated test](../pressure/nested_rows.mncs) removes all Data
dependencies. Run these commands separately from the Data root.

```bash
../mncs-language/target/release/mncs test pressure/nested_rows.mncs --library ../mncs-test/native --format json
../mncs-test/bin/mncs-test gen9 pressure/nested_rows.mncs
```

Language passes. Gen 9 exits 3 with `native vm_emit rejected input:
error_code=4 fn=0 blk=0 inst=3`. This is a compiler rejection before
the assertion runs. The active suites use `[StoredRow; 16]` with
`cells: [Cell; 4]` instead of `[[Cell; 4]; 16]`. The separate pressure
fixture should pass unchanged on both paths before retiring the
workaround. Compiler diagnostics should identify the source field.

### P-DATA-010 — VM step budget for generated CSV cases

The original eight indices took 214,903 steps together under a
1,000,000-step diagnostic run. The default is 200,000 per declaration.
The two batches take 107,452 and 107,504 steps with identical seeds
and index coverage. This is a VM cost and runner budget issue.
Recombine only when the same eight cases fit the default budget.

Reproduce the full Gen 9 run with the sibling compiler bootstrapped.

```bash
../mncs-test/bin/mncs-test gen9 \
  --dependency ../mncs-stdlib/library/std/text_view.mncs \
  --dependency ../mncs-stdlib/library/std/encoding.mncs \
  --dependency ../mncs-stdlib/library/std/fnv1a.mncs \
  --dependency src/data/cell.mncs --dependency src/data/schema.mncs \
  --dependency src/data/validate.mncs --dependency src/data/table.mncs \
  --dependency src/data/ops.mncs --dependency src/data/csv.mncs \
  --dependency src/data/image.mncs \
  tests/native/datacore.mncs tests/native/dataio.mncs
```

### Language retests

The release Language frontend still rejects inferred `fnv.fold`
on the eight-byte encoding (MNE220), `CellKind.Int == CellKind.Bool`
(MNE121) and the quoted spelling `"id"` (MNL002). These are frontend
observations. Gen 9 parity for those negative cases is unverified.
Inline sequence arguments now work on both paths. The remaining
entries below are historical unless explicitly retested above.

## P-DATA-001: no lambdas or closures for predicates (designed around)

- Workload: filter/map over rows with caller-supplied predicates.
- Current: predicates are descriptor data (`IntPred` six ways,
  one pinned column). Anything richer is inexpressible in-language.
- Desired: bounded closures or a documented descriptor idiom.
- Reproducer: `RowPred` in `src/data/ops.mncs` — the honest boundary;
  a `Fn`-style parameter does not exist to write.
- Owner: mncs-language (read-only this campaign).
- Workaround: explicit predicate enums; row mapping stays with
  callers outside Data.
- Closure: lambda/type-inference support with a filter-property test.
- Blocking: for expressive queries, yes; for the descriptor slice
  delivered here, no.

## P-DATA-002: generic inference fails across exact-to-view coercion

- Workload: `fnv.fold(state, exact_bytes, len)` where the parameter
  is `[byte; up_to N]`.
- Current: `MNE220` (cannot infer N); explicit `<...>` required even
  though the profile docs describe inference through exact bounds.
- Desired: inference through exact-to-view coercion, or documented
  limits.
- Reproducer: `src/data/image.mncs` before the turbofish fix;
  `/tmp/datasmoke/turbo.mncs` proves `fold<8>` works.
- Owner: mncs-language (read-only this campaign).
- Workaround: explicit `fold<8>` / `fold<32>` / `fold<256>`.
- Closure: inference success on the image module without turbofish.
- Blocking: no.

## P-DATA-003 — closed for concrete byte-array arguments

Both suites now pass eight-byte literals directly to `schema.make_column`.
The core suite also exercises this form with `schema.pad_name`.

## P-DATA-004: float cells deferred (non-goal with a reason)

- Workload: scientific columns needing f64 with ordering semantics.
- Current: no Float cell; CSV interchange and the messy-data core
  (ids, counts, categories, flags) are fully served without one.
- Desired: a Numeric-coherent float design (ordering, NaN, tolerance
  discipline owned beside numerics, not improvised in Data).
- Reproducer: scope decision, not a diagnostic; see README non-goals.
- Owner: mncs-numeric + language (both read-only this campaign).
- Workaround: none in-slice; integers carry the interchange story.
- Closure: a float-cell RFC with Numeric-owned comparison semantics.
- Blocking: for float-heavy science workloads, yes; for the
  interchange/validation slice, no.

## P-DATA-005: no string literals (standing friction, paid again)

- Workload: column names, text spellings, CSV words.
- Current: `"` rejected at lexing (`MNL002`, evidenced last campaign);
  all spellings are numeric bytes via arrays and `t32`.
- Desired: byte-string literals projecting to bounded arrays.
- Owner: mncs-language (read-only this campaign).
- Workaround: chunk helpers with comments.
- Closure: literal support with a schema-spelling test.
- Blocking: no.

## P-DATA-006: no enum equality (standing friction, projected around)

- Workload: comparing cell kinds, failure kinds, line statuses.
- Current: `==` on enums rejected (`MNE121`); decisions go through
  `match`.
- Desired: derived equality for field-less enums or documented idiom.
- Owner: mncs-language (read-only this campaign).
- Workaround: `match` internally; numeric projections
  (`kind_code`, `fail_code`, `line_code`, `pred_code`) as the stable
  host/test vocabulary.
- Closure: decision either way; projections stay useful.
- Blocking: no.

## P-DATA-007: views refuse span copy and functional update (designed around)

- Workload: buffer building from argv/line views.
- Current: `copy_span` needs an exact destination (`MNE265`);
  `replace` an exact base (`MNE198`).
- Desired: documented read-only-view rule or view-accepting forms.
- Owner: mncs-language (read-only this campaign).
- Workaround: exact buffers inside (`LineBuf`, `[byte; 32/64]`),
  views only at ingestion and transport.
- Closure: documentation or primitives.
- Blocking: no.

## P-DATA-008: reserved words and single-level projection (standing friction)

- Workload: ordinary bindings (`over`, `match`) and nested reads.
- Current: `over`/`match` rejected as bindings; `a.b.c` does not
  parse — intermediate lets required.
- Owner: mncs-language (read-only this campaign).
- Workaround: renames (`toolong`, `is_match`) and level-by-level lets.
- Closure: reserved-word documentation; nested projection or idiom.
- Blocking: no.

## External gaps observed (not language pressures)

- Doctor reports `DOC102: unknown profile 0.18` for all 9 `.mncs`
  files here, while the toolchain compiles and runs profile 0.18
  (same as sibling campaigns). Doctor's profile registry is stale;
  recorded here, fix belongs to mncs-doctor (read-only).
- Debug `import-test` cannot resolve out-of-tree suite sources
  (derives `target/tests/native/...` under the data root). Noted for
  mncs-debug (read-only); native results stand on their own.
- Store round-trip stays host-side: tables are persistable by value
  and `validate_table` is the restore gate, but no in-campaign run
  writes to Store (read-only). A Store-owned Data-image round-trip
  check is the natural follow-up, owned by Store.
