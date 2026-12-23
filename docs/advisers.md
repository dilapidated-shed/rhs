# Review a project with examples

Use the [pinned Ithon checkout](observed-names.md) alongside RHS.
From the RHS root, run

```text
../ithon/ithon review.pi ../ithon/ithon /path/to/project > review.jsonl
../ithon/ithon review.pi ../ithon/ithon - < examples/buffer-question.jsonl
```

The first command [checks the project](compiler-questions.md) without
executing it. The second takes existing v1 questions. Both read the
[sample convention table](../examples/conventions.tsv) by default. Pass
another table after the project path or dash to change what the advisers
learn. Review buffers the batch in memory and checks each reply against
its original question before computing the final answer. A failed peer
or a damaged exchange stops the run.

Standard output has one JSON answer per question. Standard error reports
coverage, including the number of integer observations with inputs.
Inspect the rejected files in the scanner report. Only a small fraction
of stores may have enough evidence. A literal stored without known operand
roles cannot tell these advisers whether the programmer multiplied by
the element width.

In the second command, `cbBuffer` holds 7 for 7 elements of 4 bytes.
The independent rule expects 28. Both advisers see the same computation
as lines 2 and 4 of the table, where the count alone contradicted the
name. Look under `question.opinions` for each answer, explanation,
training lines and table digest. The top-level status always comes from
the rule. Changing the labels can set `conflict` even when both advisers
agree with one another. Their answers share the same inputs and examples.

## What gets learned

Supply one tab-separated row per name and operation. Use the header
`name family a b actual label` with tabs, an observed integer result,
and an independently assigned label of `agreement` or `contradiction`.

| Family | a | b | Coordinates tested against actual |
| --- | --- | --- | --- |
| storage | element_count | bytes_per_element | count, count × width |
| positions | linear_index | columns | index, quotient, remainder |
| integer-width | input_value | 0 | unsigned low 16 and low 32 bits |

The coordinates are supplied by the program. The labels assigned to
those operations under a naming convention come from the table. Results
matching zero or multiple coordinates are uninformative. The domain is
bounded to 256 bits per observed integer. Counts and indices must be
nonnegative, widths and divisors positive.

A training group consists of a family and the words preceding the final
word of a name. Camel case and underscores are normalized. A query first
tries the whole spelling as a group, then removes the last word. A single
scanner expansion matching the source and target can select the spelling.
Competing expansions cause abstention. Scanner context supplied over stdin
is an assertion by the caller. It never supplies an integer or operand.

The queried name and its expansion are excluded from training. Each group
needs two other names, both labels, coverage of every operation and
consistent labels per operation. The [vector adviser](../behavior_vectors.pi)
compares squared distances to the two class centroids using exact integer
ratios. The [CART adviser](../evidence_cart.pi) selects binary splits by
weighted Gini decrease and reports the path and leaf counts. Ties abstain.
With this deliberately small set of mutually exclusive coordinates and
complete support, a table lookup can also solve the controlled task.
Neither score estimates general comprehension of source code.

## Optional language model

The [hosted job](../.github/workflows/advisory-model.yml) provisions the
pinned Cat Food CPU environment and runs the three compiler questions.
With that environment selected via `ITHON_PYTHON`, run

```text
../ithon/ithon review.pi ../ithon/ithon - examples/conventions.tsv new-evidence < examples/buffer-question.jsonl
```

Use a fresh evidence directory. [The adapter](../language_model.pi)
downloads the pinned Qwen2.5-Coder-1.5B-Instruct revision on demand
and runs inference locally. Only identifier names, input values and the
actual result go into its user prompt. It skips missing results, empty
inputs and non-identifier names. Unrecognized output is recorded as a
parse failure and yields insufficient evidence. A runtime error fails
the command. The source digest in each opinion identifies the exact
UTF-8 line of `observations.jsonl` excluding its newline. Treat that file
as project data. It includes prompts and raw replies when inference ran.

## Reproduce the controls

```text
../ithon/ithon tests/hungarian_grounding/test-learned.pi "$PWD" "$PWD/../ithon/ithon"
../ithon/ithon tests/test-cart.pi "$PWD"
../ithon/ithon tests/test-opinions.pi "$PWD" "$PWD/../ithon/ithon"
../ithon/ithon tests/test-context-advisers.pi "$PWD" "$PWD/../ithon/ithon"
../ithon/ithon tests/test-language-model.pi
```

The first control builds its own 102 training rows from three contexts.
It checks 68 held-out computations in six other contexts, each repeated
with abbreviated, full-word, opaque and snake_case spellings. Each adviser
matched 112 agreements and 160 contradictions. Removing the 12 training
rows naming element counts caused each to abstain on all 32 such queries
and retain 240 correct answers. The abbreviation test independently
changes arithmetic and a neighboring C file. The offline language-model
test checks filtering and parsing. Only the hosted job measures Qwen's
answers, and a successful exchange can still contain wrong guesses.
