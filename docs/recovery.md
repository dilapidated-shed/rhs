# What computation is missing?

In [packets.pi](../examples/recovery/packets.pi), `upload` builds a byte
string one record at a time. It sends the number of records as a byte
limit. The program silently truncates a packet when records are wider
than one byte.

From the RHS root with [Ithon](observed-names.md) at
`d6e83969f82512e920fb17b44326cb54f31d015c` in a sibling checkout, run

```text
../ithon/ithon review.pi --recover examples/recovery/packets.pi examples/recovery/packets.tsv
../ithon/ithon review.pi --recover examples/recovery/pages.pi examples/recovery/pages.tsv
```

Only run trusted, deterministic modules. Importing the module executes
its top-level statements. The command calls its functions, including
the consumer. Use pure examples with no external effects. There is no
sandbox or timeout. Ordinary output from the module shares stdout with
the report, so use quiet modules. No source file is rewritten.

## Two separate measurements

The first command reads [calls](../examples/recovery/packets.tsv). It
observes the quantities passed by `forward` and `join` to `transmit`.
On all four peer calls, the second argument equals the length of the
first. RHS fixes that convention before invoking `upload`.

* The left side uses the binding's **use**. At the start of the assignment,
  RHS measures the payload already in memory. The expression being
  checked has yet to run. It need never mention the record width.
* The right side uses the **executed result**. Immediately before the
  consumer call, RHS records the integer just assigned. It does not
  look up the spelling to classify this number.

Each coordinate is one input tuple, in table order. Subtract the
observed result from the expected one.

| Records | Width | Channel | Payload length | Assigned | Difference |
|---:|---:|---:|---:|---:|---:|
| 7 | 1 | 12 | 7 | 7 | 0 |
| 7 | 4 | 3 | 28 | 7 | 21 |
| 3 | 2 | 8 | 6 | 3 | 3 |
| 5 | 3 | 7 | 15 | 5 | 10 |

The [solver](../difference.pi) gets the input columns by position, the
observed vector and the difference. It tries one integer operation with
one parameter, including parameters absent from the faulty expression.
The operations are addition, subtraction, multiplication, floor division
and remainder. For subtraction, floor division
and remainder it tries both orders. Division by zero
eliminates a candidate.

A candidate survives when its change to the observed value equals the
difference on every fitting call. Here multiplying by the second parameter
adds exactly `[0, 21, 3, 10]`. The parameter name is restored after selection.
The extra channel is a competing input. The search contains no byte rule.

This is exact fitting over a small set of expressions. Comparing changes
is algebraically equivalent to testing each proposed result against the
expected vector. The value of keeping the two vectors separate is that
either measurement can be varied independently and inspected.

## What would refute the proposal?

The solver freezes a unique candidate before running the holdout calls.
The report includes both vectors, the tested inputs, their differences,
peer evidence, source and input-table digests, and the decision.

| Status | Interpretation |
|---|---|
| `recovered` | One change fit and survived every reserved call. A one-line source suggestion is included when supported. |
| `agreement_tested` | All observed values already matched, including the reserved calls. |
| `insufficient_evidence` | No single varying peer convention was established. |
| `ambiguous` | Several edits fit. The reserved calls stay unused. |
| `no_match` | None of the candidate operations fit. |
| `holdout_failed` | Reserved data refuted the selected operation or identity. No second attempt is made. |

The command checks a suggested line with Ithon. It tests the arithmetic
on reserved observations. The [regression test](../tests/test-recovery.pi)
also inserts the suggestions into temporary copies and executes them.
The short write changes from 7, 11 and 4 bytes to 28, 66 and 36.
Another test removes multiplication from a copy of the existing
`rhs_names.pi` byte rule. The edit compensates at the caller. This
does not locate the original defect inside the callee.

In [pages.pi](../examples/recovery/pages.pi) the same calculation,
`previous + written`, accompanies either all the bytes or just the
unflushed tail. Only the latter requires a remainder. With the
[page calls](../examples/recovery/pages.tsv), the proposed expression
`(previous + written) % page` gives 3, 0, 6 and 4 on the four reserved
calls. Making `channel` equal `page` in just the fit rows leaves two
indistinguishable repairs.

## Existing functions without a probe table

The second route uses the [existing peer comparison](observed-names.md#check-a-convention-by-example).
It requires no change to the subject.

```text
../ithon/ithon review.pi --recover-peers examples/peers/training.pi examples/peers/candidates.pi
```

The name selects other functions sharing its prefix. At least two have
to agree on every tested input. They construct the expected vector.
RHS then calls the candidate separately. These must be independent,
side-effect-free implementations with the same positional input roles.
The [existing examples](../examples/peers/training.pi) already implement
a full computation, a stronger source of evidence than a consumer
convention. No particular operation is assigned to their prefix.

For ordinary integer functions, the first six unary or first 24 binary
[probes](../probe_inputs.pi) form the fitting set. The remaining inputs,
including boundary probes, challenge the frozen candidate. The report
gives an operation on the return value. This mode leaves source unchanged
and makes no proposal about where inside the function to apply it.

* `qxPixel` omits a factor. Multiplication by its second parameter works
  on all 111 reserved inputs. Changing both peers to addition changes the
  inferred operation to addition for exactly the same `qxPixel`.
* `qxWave` needs no edit. `qxRaster` looks correct on the initial inputs,
  then fails on larger products. `qzSample` lacks matching examples.

The probe sweep includes very large integers. Use only cheap total
functions over the entire input domain.

## Try another assignment

Use a tab-separated file without a header. Each row contains the phase
(`peer`, `fit`, or `holdout`), function name and positional integers.
Supply at least three calls to trusted peers, three to the target for
fitting and two distinct reserved calls. Duplicate probes, reuse of the
target as a peer, and observed target execution by a peer are rejected.

The current [observer](../recovery_sites.pi) handles top-level synchronous
Ithon functions with required integer arguments. End each with a fresh
typed integer assignment on its own line and a direct return calling a
local function with simple named arguments. The assigned value must
occur exactly once among them. Parameters must retain their values.
The command needs an unused trace hook. Unsupported execution or a
malformed experiment fails the command.

Peer calls can associate an argument with another integer argument or
the length of a sibling sequence or dictionary. Association uses the
same consumer, arity and slot. A repeated binding name at another consumer
can supply additional evidence via identically named siblings. Spelling
alone cannot authorize an edit. The report numbers the target slot from
one and uses zero-based indices inside peer feature keys.

The experiment assumes that the examples express the desired convention
and that the sibling data provides independent evidence. Shared upstream
mistakes, stateful helpers and misleading peers can defeat that assumption.
For instance, a deliberately partial write may be valid. The method
cannot decide whether the name, the callers or the implementation should
change. It does not infer arbitrary meanings from English or prove
correctness beyond the observations.

Run the controls with

```text
../ithon/ithon tests/test-recovery.pi "$PWD" "$PWD/../ithon/ithon"
```
