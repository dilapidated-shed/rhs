# Asking RHS about a named computation

[Project review with trained advisers](advisers.md) runs the scanner and
checks each contribution before computing the final answer. The mock
exchange below remains a control for the protocol.

## Check a project

From the RHS root with the same pinned Ithon runner, run

```text
../ithon/ithon examples/checked-project.pi /path/to/project > questions.jsonl
../ithon/ithon ask.pi < questions.jsonl
```

The [driver](../examples/checked-project.pi) discovers the project once.
The [scanner](../examples/name_exchange/scan.pi) sees checked Ithon and
lexical C and header evidence. The [store pass](../examples/checked_stores.pi)
uses the same checked Ithon trees after a successful compile. Neither pass
executes the project. Standard error reports discovery decisions, file
rejections, compiled modules, emitted stores, integer results and advice
joins. Review rejected paths before interpreting coverage.

Each question describes one static site, conditional on reaching it.
The ID encodes relative path, owner, line, lowered tree column and target.
The source stays at path and line for compatibility. The existing context
filter attaches unique scanner matches with their table digest and witnesses.
A spelling suggestion or competing reading cannot supply an input, change
the target, or vote on the result. The existing rule in ask.pi determines
the status. No convention is learned from the observed integers.

For example, in [compiler-input.pi](../examples/compiler-input.pi) the new
pass obtains 7 and 28 for the first two cb stores, with no operand roles.
Both abstain. It recovers 28 for cbRuntime because the two reaching
definitions are known integer constants. This gives agreement. The original
fixed demonstration below uses different evidence.

### Scope of the analysis

* A direct name store can copy an earlier integer and its evidence. Supported
  expressions include integer literals, unary minus, addition, subtraction,
  multiplication, floor division and remainder. Values are limited to 256
  bits and combined provenance to 1,024 characters.
* Explicit role names follow rhs_names.pi. A common prefix on element_count
  and bytes_per_element distinguishes buffers. Only used operands contribute.
  Mixed groups or incompatible roles withhold inputs even when arithmetic
  gives a result. These are naming assumptions, not proof of physical units.
* A direct call to a previously defined function in the same straight-line
  scope binds positional arguments to formal names. A simple local assignment
  chain and return can be evaluated without knowing the function name.
  Explicit formal roles describe the call even when a faulty function
  ignores one argument. No caller-wide search fills missing roles.
* A fresh scope starts with no known globals or parameter values. Unsupported
  expressions and control flow discard reaching facts. Branch stores are
  reported as unavailable. Container writes, unpacking and augmented stores
  have no direct assignment question. Imported, recursive and nested calls,
  dynamic rebinding and arbitrary side effects are outside this analysis.

### Reproduce the measurements

```text
../ithon/ithon examples/name_exchange/project-checks.pi
../ithon/ithon tests/test-ask.pi "$PWD" "$PWD/../ithon/ithon"
../ithon/ithon tests/test-checked-project.pi "$PWD" "$PWD/../ithon/ithon"
```

The [integration test](../tests/test-checked-project.pi) verifies unique
IDs, order and every echoed question across the process boundary.

| Input | Result |
| --- | --- |
| Seven RHS modules at f175513, listed in the test | 205 questions, six recovered integer initializers, two advice joins, 205 abstentions |
| Two vocabulary conditions | All 13 labeled stores matched in each run. A separate packet_buf store kept 18 while new evidence changed the suggestion to a question. |
| Existing grounding corpus, generated functions with explicit roles | 204 of 204 values and statuses matched, including 136 held-out cases. 84 agreements and 120 contradictions. |

The seven modules include noninteger stores. All six recovered values are
zero initializers. Both scanner joins concern unavailable dictionary reads
in rhs_names.pi. This sample provides no estimate of verdict accuracy in
ordinary projects. The generated corpus tests supported arithmetic and
declared conventions under controlled conditions.

## Fixed compiler demonstration

From the RHS root with the [pinned Ithon checkout](observed-names.md) alongside it, run

```text
../ithon/ithon examples/compiler.pi "$PWD" "$PWD/../ithon/ithon"
../ithon/ithon ask.pi < examples/component-question.jsonl
../ithon/ithon tests/test-ask.pi "$PWD" "$PWD/../ithon/ithon"
```

The [example compiler pass](../examples/compiler.pi) checks and compiles
[a straight-line fixture](../examples/compiler-input.pi) without executing it.
The fixture declares one buffer with seven four-byte elements. The pass reads
integer constants immediately before stores in the generated bytecode. It
sends three questions to a separate RHS process and checks reply IDs.

| Store | Compiler evidence | RHS status |
| --- | --- | --- |
| cbBuffer | Literal 7, expected 28 | contradiction |
| cbPayload | Folded product 28, expected 28 | agreement |
| cbRuntime | Multiplication still in bytecode | insufficient_evidence |

This pass assumes the fixed fixture's input roles and store order. It does
no general data flow analysis. A compiler that can establish the runtime
value can ask again with that observation.

## Version 1

Write one UTF-8 JSON object per line on standard input. Read one flushed
JSON object per line on standard output, in order. For example

```json
{"version":1,"id":"store-3","source":"compiler-input.pi:3","name":"cbBuffer","inputs":{"element_count":7,"bytes_per_element":4},"actual":7}
```

All fields above are required except that a caller without a value replaces
`actual` with `"unavailable":"trace skipped"`. Use nonblank text for the
correlation ID, name and observation source. Supply named integer inputs
and an integer result. Booleans are invalid. Missing input facts, out-of-domain
values and unfamiliar names give insufficient evidence. An empty inputs
object is valid.

A successful reply contains version, id, the original question, status,
conflict and the full `rule` record from [rhs_names](../rhs_names.pi).
For this request, rule.meaning is `byte-count`, rule.expected is `"28"`
and rule.actual is `"7"`. The original numeric values remain in question.
The warning explains a mismatch or why evidence was unavailable.
Agreement covers only this observation under the declared convention.
The caller is responsible for matching inputs and result to the same event.

Malformed JSON, duplicate or unexpected fields and invalid types return
`{"version":1,"error":"..."}` at that line's position. Errors carry no
verdict. Use this local pipe with bounded, trusted clients. It buffers a
whole line. Source labels are caller assertions and never cause file reads.

## Sharing evidence

The [complete mock exchange input](../examples/component-question.jsonl)
adds two optional arrays. Each context entry has a fact and its source.
For example, a nearby memcpy call and a project glossary expansion have
different sources. Neither establishes the units of the result.

Each component can read the same question including context and earlier
opinions, then contribute one record to opinions. For example

```json
{"component":"cart","status":"contradiction","evidence":"width > 1 and result equals count","source":"mock/tree:leaf-4"}
```

Use one of `vector`, `cart`, `language_model` and one of the three statuses
above. All four fields are required nonblank strings. The caller collects
these records for the same observation. Any subset and order works.
The reply preserves each opinion and its provenance under question.opinions.

Conflict is true whenever agreement and contradiction both occur among
the rule and opinions. Insufficient evidence abstains. Check conflict
separately from status, which always describes the declared rule. Even
unanimous opinions cannot supply an unavailable result. No component runs
inside the pipe. The mock records exercise interchange only.

## Replay the exchange across processes

Each [mock peer](../examples/mock-component.pi) accepts a version 1 question
and emits the same question with its own opinion appended. A caller can
omit or reorder stages. Here the last peer records which sources it saw.

```text
../ithon/ithon examples/mock-component.pi vector < examples/buffer-question.jsonl |
  ../ithon/ithon examples/mock-component.pi cart |
  ../ithon/ithon examples/mock-component.pi language_model |
  ../ithon/ithon ask.pi
```

The mocks use a literal context
match, a hand-written branch and a summary of prior opinions respectively.
They run no learned models. In this fixture, removing the memcpy fact
causes the vector mock to abstain. The conflict flag clears while the
same numerical contradiction remains. Withholding the result instead
leaves all three peers and the rule without enough evidence.

All example filters validate before transforming a line. They forward a
malformed line unchanged so RHS can report the error and continue. This
preserves duplicate fields that a permissive JSON parser would lose.

For a checked round trip, add `--peers` to the compiler command. It keeps
each question and accepts exactly one additional opinion per peer. It
also checks the full echoed question in the RHS answer. A raw shell
pipeline alone cannot detect a peer replacing a valid result with a
different one. Neither method establishes that a source label is true.

## Use naming evidence from the same project

[The scanner](https://github.com/dilapidated-shed/rhs/blob/4513512ea48b52456a4e252eb02c1868344f9feb/examples/name_exchange/scan.pi)
produces a seven-column TSV table. The example includes one row from a
scan of RHS and a question with an illustrative integer result.

```text
../ithon/ithon examples/project-context.pi examples/count-scan.tsv < examples/count-question.jsonl |
  ../ithon/ithon ask.pi
```

The scanner suggests `element_count` for the local `count` at
[rhs_names.pi line 45](../rhs_names.pi#L45). Its reason and supporting
location travel with the question, along with a hash of the table supplied
to the filter. RHS still returns insufficient evidence for `count`, which
has no declared meaning.

Supply a table from the same project revision as the questions, before
consulting peers. The filter requires exactly one matching relative
path, line number and spelling. It skips ambiguous or missing matches.
The hash identifies the input table. The caller must check its revision.
