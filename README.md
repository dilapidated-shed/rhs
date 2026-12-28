# RHS

Functions should do what they say they do.

RHS is an empirical validation project for checking whether program names and
other human-facing claims agree with observed program behavior. Its first job is
not to prove a programming language or type theory correct. It is to build
controlled examples with known meanings, run candidate models or other
classifiers against them, and measure where names, descriptions, and behavior
agree or mislead.

## Recover a missing computation

[Try the experiment](docs/recovery.md) on a short write. A sender passes
`buffer_size_in_bytes ← element_count` to `transmit`. Two other callers
suggest that the second argument should equal the length of the data.
RHS measures that length before the assignment and observes the integer
the assignment produces. For seven four-byte records the difference is
21 bytes. Across several calls, one edit explains every difference.

```text
buffer_size_in_bytes ∈ int ← (element_count) × bytes_per_element
```

Run this with the [pinned Ithon](docs/observed-names.md) in a sibling
directory. It executes the trusted example. The probe table supplies
function names and inputs only.

```text
../ithon/ithon review.pi --recover examples/recovery/packets.pi examples/recovery/packets.tsv
```

Recovery is conditional on a convention inferred from other calls.
A fresh set of inputs challenges a unique candidate. A tie remains
ambiguous. The command leaves the program unchanged. For existing
one- and two-argument functions, [recover from executable peers](docs/recovery.md#existing-functions-without-a-probe-table)
without supplying a table of calls.

## A concrete warning

[The buffer example](examples/buffer.pi) returns the number of elements
from a function named `cbBuffer`. Under the byte-count convention this
looks fine for one-byte elements. Change the element width to four and
the same function returns 7 where its name implies 28.

[Observe](observe.pi) watches the actual Ithon assignments and returns.
[Probe](probe.pi) can find a counterexample without a supplied test case.
It can also compare two named functions on identical integer inputs when
neither name has a known convention. [Usage and limits](docs/observed-names.md).

RHS can also check a convention it has never been told. Give it
[two examples](examples/peers/training.pi) named `qxPacket` and
`qxFrame`. It tests [other functions](examples/peers/candidates.pi)
with the same prefix against both examples, including at integer boundaries.
`qxRaster(32, 8)` returns 0 where both examples return 256. For `qzSample`
there are no examples, so the result is unknown.

[Review a project](docs/advisers.md) with two advisers trained on labeled
observations. Each shows which examples led to its answer. You can change
the examples and see disagreements with the fixed rule. A third, optional
adviser runs Qwen on just the name, inputs and observed result.

To [record a trusted run](docs/advisers.md#record-a-trusted-run) and see
only the warnings, use a fresh output path and the pinned Ithon checkout.

```text
../ithon/ithon record.pi returns.jsonl examples/buffer.pi
../ithon/ithon review.pi --warnings ../ithon/ithon - < returns.jsonl
```

## First test cases

- `tests/hungarian_notation/` is the smallest controlled naming experiment: the
  intended name transformation is declared before a model is consulted.
- `tests/underhanded_c/` records adversarial programs whose apparent purpose and
  actual behavior are independently documented. These are negative controls for
  source-level semantic review.
- [`test_vector_transforms.py`](test_vector_transforms.py) exercises
  [`vector_transforms.py`](vector_transforms.py) as a small ordinary well-named
  positive control: exact coordinate reflections, exact quarter turns, and
  squared-length preservation.

A model score is evidence about the model, not a proof about the program.
Ground truth should come from independently checkable behavior or fixtures where
the intended transformation is explicitly defined.

## Scope boundary

Compiler implementation and GCC pruning belong to ICK. Speculative proof or
type-theory pipelines may be tested by RHS after their own assumptions are
validated, but they do not define the RHS baseline.

RHS began life as a fork of GCC. The inherited GCC working tree has been removed
from the current branch; its complete history remains in Git, and compiler work
that still matters is tracked in ICK.

## Current experiments

`semantic_equality.py` supplies the deliberately small same-input/two-sides
observation boundary. `equality_mocks.py` contains dishonest controls for testing
consumers. `vector_transforms.py` contains exact geometric utilities used by
some vector experiments. [`docs/geometry-semantic-validation.md`](docs/geometry-semantic-validation.md)
connects rotation, sphere, reflection, and hyperplane claims to controlled RHS
positive and negative cases. `keyboard-glyphs/` and `docs/` contain earlier
semantic fixtures that remain useful but do not define the architecture.

The first five-model Hungarian relation run is preserved as dated evidence in
[`tests/hungarian_notation/results/2026-08-28.md`](tests/hungarian_notation/results/2026-08-28.md).
It measures the named models under one declared probe; it does not supply ground
truth about the program names.

The current `.py` source and runners are existing Python migration debt, not the
permanent RHS implementation language. `name_vectors.pi` is a provisional Ithon
sketch; the grounding checks now check its source with the maintained Ithon
frontend. Frontend acceptance alone does not qualify its model provider.

[tests/hungarian_grounding/](tests/hungarian_grounding/) contains RHS-2's
executed predeclared experiment separating prefix recovery, full-word meaning
correspondence and name/computation agreement. The provider/experiment use
whole-module-checked Ithon, with Grease and the pinned Cat Food / Flexible Pipes
interfaces controlling execution on GitHub Ubuntu. Ordinary PR checks run without
model downloads; five real encoders execute in a separate heavyweight workflow.

The [2026-10-07 report](tests/hungarian_grounding/results/2026-10-07.md) records
strong prefix recovery for the code models and a negative primary behavioral
grounding result. It preserves exact source/run/model identities, family and
condition errors, tokenizer residuals and recomputable raw-evidence manifests.
The original dated Hungarian report and scorer remain unchanged.

## Claim-versus-behavior evaluation

The first reusable evaluation path is documented in [examples/autogenerated/behavior-evaluation](examples/autogenerated/behavior-evaluation/README.md). It keeps human claims, actual input/output/effect observations, independently declared relations, model-only estimates and grading labels separate. The maintained Ubuntu workflow runs the existing Flexible Pipes pipeline with pinned Cat Food build/runtime facts. Its receipts establish only the stages and tested scope that actually execute.
