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
and its program runner for execution. It snapshots the relevant integer
locals before a single-line assignment or on function entry and reads
the value after the assignment or on return. It never calls an observed
function a second time. It writes diagnostics to standard error and leaves
the program's output and exit status alone. By default it shows the first
warning per site and status. Counts are observations, so loops and callers
can produce correlated results.

The current thread and entry file are in scope. It can follow simple
single-name assignments on their own lines. It skips multi-statement
lines, multi-line bindings, writes through containers and imported modules.
It needs the host trace hook. It is for trusted code. It cannot certify
that a program did not tamper with tracing. Missing facts, unsupported
values and unrecognized names provide no evidence of agreement.

## Search for an input

`../ithon/ithon probe.pi examples/buffer.pi` imports the module and
exercises supported functions on a fixed set of inputs. The first mismatch
is one element of width two. The function returns 1 and the name implies 2.
Use this mode only for trusted modules intended to be imported and for
functions safe to call repeatedly. Import-time effects still run.

| Name or prefix plus capitalized stem | Required integer facts, in argument order | Interpretation |
| --- | --- | --- |
| `cb`, `ByteCount`, or exact `byte_count` | `element_count`, `bytes_per_element` | Product |
| `ce`, `ElementCount`, or function `element_count` | Same | Number of elements |
| `i`, `Index` | `linear_index`, `columns` | Zero-based linear index |
| `rw`, `RowNumber`, or exact `row_number` | Same | Row-major quotient |
| `col`, `ColumnNumber`, or exact `column_number` | Same | Row-major remainder |
| `w`, `Unsigned16BitValue` | `input_value` | Low 16 bits |
| `dw`, `Unsigned32BitValue` | `input_value` | Low 32 bits |
| Exact `sign`, `absolute_value`, `square`, `cube` | `value` | Integer sign, magnitude, second or third power |

An element count or index must be nonnegative. Widths and column counts
must be positive. The assignment `element_count` is an input fact and
never serves as its own reference. The convention assumes the named
facts refer to the value being computed. A scope containing unrelated
buffers can give misleading warnings. Other callers can pass a specific
set of facts directly to `rhs_names.assess(name, inputs, actual)`.

To compare two arbitrary local functions instead, use
`../ithon/ithon probe.pi MODULE.pi REFERENCE_NAME IMPLEMENTATION_NAME`.
Both must take the same number of positional integers, one or two, and
return an integer. The first supplies the expected value. The search
runs 13 unary cases or 49 binary pairs. A failed call counts separately,
including division by zero. A disagreement gives a concrete witness.
Agreement covers only completed inputs. Neither mode checks side effects
or proves a universal identity.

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
