# What did the name promise?

In [the example](../examples/buffer.pi), `cbBuffer` returns the element count.
The same result flows into an assignment called `cbPayload`. Both names
suggest byte counts under the project's [declared conventions](../tests/hungarian_grounding/primitives.tsv).
The two warnings refer to different sites along the same call.

## Observe an ordinary run

Use the Ithon runner at `d6e83969f82512e920fb17b44326cb54f31d015c`.
With Ithon and RHS in adjacent checkouts, from the RHS root run
`../ithon/ithon observe.pi examples/buffer.pi`. Place `--all` before the
program to see matching observations too. Trailing arguments go to the
program. A warning looks like this.

```text
𝕽 examples/buffer.pi:3 return cbBuffer contradiction
𝕋 byte-count
𝕎 cbBuffer implies byte-count 28 for element_count=7, bytes_per_element=4, observed 7
```

The observer uses the pinned Ithon frontend's checked tree for locations
and its program runner for execution. For a direct call like
`cbPayload ← measure(3, 2)`, it captures the parameters of the actual
local function at entry, even when the function itself has an unfamiliar
name. It never calls the function again. A caller's unrelated
`element_count` and `bytes_per_element` cannot explain that call.
If a call is imported, composite or otherwise untraceable, RHS withholds
judgment about the assignment. For expressions without calls it snapshots
local facts before the assignment. These can still describe a different
buffer in the same scope.

Diagnostics go to standard error. The program keeps its output and exit
status. By default RHS shows the first warning per site and status.
Counts are observations, so loops and callers can produce correlated
results. Only the current thread and entry file are in scope. It can
follow simple single-name assignments on their own lines. It skips
multi-statement lines, multi-line bindings, writes through containers and
imported modules. It needs the host trace hook and trusted code. A program
can tamper with tracing.

## Check a convention by example

Run `../ithon/ithon probe.pi --peers examples/peers/training.pi examples/peers/candidates.pi`.
The [examples](../examples/peers/training.pi) agree on a calculation.
Each [candidate](../examples/peers/candidates.pi) has a new stem. Both
files use opaque parameter names. The comparison uses only positional
arguments and returned integers, with no table assigning a meaning to `qx`.

| Candidate | Smallest discrepancy found, or remaining evidence |
| --- | --- |
| `qxPixel` | On (1, 2), both examples return 2 and this function returns 1. |
| `qxWave` | Matches both examples on all 135 tested pairs. |
| `qxRaster` | On (32, 8), both examples return 256 and this function returns 0. |
| `qzSample` | Unknown. No examples with the prefix `qz`. |

RHS takes the text preceding the last capitalized stem as the prefix.
It requires at least two other local function definitions of the same
arity in a separate module. It excludes aliases and the candidate's exact
name. If any eligible example fails or the examples disagree anywhere
in the sweep, RHS withholds the entire judgment. Candidate errors are
reported separately. A mismatch establishes divergence from those examples.
Two examples can share a mistake, so agreement alone cannot establish what
the author intended. This mode assumes positional inputs have the same roles
across the group. It handles one or two positional integers and an integer
result. It does not infer parameter permutations.

[The transfer test](../tests/hungarian_grounding/test-peers.pi) uses the
historical training edges to generate two example functions per available
prefix. Their implementations differ. It runs held-out stems in other
modules and repeats the test with opaque prefixes. No example of element
count is supplied, including for its familiar spelling. The withheld cases
include both matching and conflicting implementations.

| Spelling | Matches | Conflicts | Unknown |
| --- | ---: | ---: | ---: |
| Abbreviated | 24 | 36 | 8 |
| Full words | 24 | 36 | 8 |
| Opaque replacement | 24 | 36 | 8 |

The 204 trials repeat the same 68 computations under three spellings.
They use public, constructed examples. [Additional controls](../tests/test-peers.pi)
hold the candidate fixed, change the convention of `cb` from addition to
multiplication, and force missing, duplicated, failing and contradictory
examples.

## Search for an input

Use active probes only with trusted, importable modules and pure functions
that are cheap to call repeatedly on the entire range. Import-time effects
still run. The runner has no execution sandbox or per-call timeout.

`../ithon/ithon probe.pi examples/buffer.pi` uses these declared rules.

| Name or prefix plus capitalized stem | Integer facts | Interpretation |
| --- | --- | --- |
| `cb`, `ByteCount`, or exact `byte_count` | `element_count`, `bytes_per_element` | Product |
| `ce`, `ElementCount`, or function `element_count` | Same | Number of elements |
| `i`, `Index` | `linear_index`, `columns` | Zero-based linear index |
| `rw`, `RowNumber`, or exact `row_number` | Same | Row-major quotient |
| `col`, `ColumnNumber`, or exact `column_number` | Same | Row-major remainder |
| `w`, `Unsigned16BitValue` | `input_value` or one integer argument | Low 16 bits |
| `dw`, `Unsigned32BitValue` | `input_value` or one integer argument | Low 32 bits |
| Exact `sign`, `absolute_value`, `square`, `cube` | `value` or one integer argument | Integer sign, magnitude, second or third power |

An element count or index must be nonnegative. Widths and column counts
must be positive. The assignment `element_count` is an input fact and
never serves as its own reference. The probe accepts named binary inputs
in either order. Unary functions can use any parameter name. Other callers
can pass a specific set of facts directly to `rhs_names.assess(name, inputs, actual)`.

To compare two arbitrary local functions, use
`../ithon/ithon probe.pi MODULE.pi REFERENCE_NAME IMPLEMENTATION_NAME`.
Both must take the same number of positional integers, one or two, and
return an integer. The first supplies the expected value. Arguments are
matched by position.

[Probe inputs](../probe_inputs.pi) start with 13 unary values, 49 signed
pairs in explicit pair mode, or 135 nonnegative count and positive width
pairs for declared names and peers. The last set crosses products of 32,
256, 65,536 and 4,294,967,296 at six widths. The search also tests neighbors
of up to 12 distinct integer constants per function. These include literal
constants and directly loaded module integers at the time of the probe.
For two arguments,
it crosses the neighborhoods within each function, then shares the union
of the resulting pairs across all implementations. This catches a packing
error that occurs only for 137 items in boxes of 5. The two examples both
require 28 boxes and the candidate reports 27. Testing either argument in
isolation missed the error.

[The packing test](../tests/test-peers.pi) moves this kind of error to
32 different input pairs. For each pair it generates a faulty function
and an equivalent control, then writes the condition three ways using
literal values, open intervals or named module constants. All 96 faulty
variants must produce the exact offending inputs and off-by-one result.
All 96 equivalent variants must match. The repeated variants test robustness
to rewriting the same calculation.

The extra binary probes cap the magnitude of the second argument at 4,096
and the first at 65,536 for signed pairs or 4,294,967,297 for nonnegative
counts. Thresholds computed indirectly or in helpers can still be missed.
Every implementation receives the same trial set. The first
discrepancy minimizes the sum of absolute inputs among those tested.
A failed call counts separately, including division by zero. Neither mode
checks side effects or proves a universal identity.

## Replaying the naming experiment

[The replay](../tests/hungarian_grounding/test-observed.pi) feeds the
identifier, input facts and observed integer to the rule, then grades
the returned findings. The 204 public cases contain 84 matching and
120 mismatched computations. The prior held-out subset contains 56 and
80 respectively. Its names and conventions were known during development.
This tests implementation of the conventions. It cannot measure learning
an unfamiliar vocabulary or understanding arbitrary prose.

[The execution test](../tests/hungarian_grounding/test-programs.pi) renders
the 204 combinations as actual Ithon functions. The observer sees the
historical inputs. The probe receives only the module and selects inputs
itself. Neither process receives the grading labels. The test compares
the program's standard output against the original fixture returns as well
as grading the two commands separately.

The tests also check cases in which bytes and elements, rows and columns,
or both word widths produce the same number. Observing one such input
cannot distinguish the computations. The original encoder measurements,
dishonest mock oracles and C evaluation remain separate.

See [compiler questions](compiler-questions.md) for the JSON Lines interface and a checked compiler example.
