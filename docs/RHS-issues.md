# RHS • Open questions from the original design

[Repository at the reviewed revision](https://github.com/dilapidated-shed/rhs/commit/7bf9092689a91bd23210ca005606e7b914b93540) · 29 December 2026 · 12 issue drafts

**Start with the two buffers.** A single stored value can be correct in one call and wrong in another. Following it to the right payload is a prerequisite for diagnosing what computation went missing. Then measure how often that evidence is available in existing programs.

The dates trace each question back to the discussions. The examples and acceptance tests below are proposed ways to settle it. The original Coxeter request is preserved in its source repository. The arithmetic follow-up is on a separate research branch. These draft numbers are local to this document.

| Draft | Question | Origin |
| ---: | --- | --- |
| 01 | Identify which buffer a length describes before judging a store | December 16–20 · Context, buffers and the roles of operands |
| 02 | Measure which real project assignments RHS can judge after following calls and branches | December 17–20 · Checking whole projects |
| 03 | Find a second use of an intermediate value that distinguishes two repairs | December 28–29 · Recovering the missing computation |
| 04 | Check what downsize_image does to the image it was passed | August 15 · IRK and the two parts of a function name |
| 05 | Give PI ← intToUtf8(0x03c0) a verdict against the declared glyph | August 26 · The original same-input comparison |
| 06 | Use the Coxeter reducer to check claims about sequences of reflections | August 26 · The pending request preserved in Coxeter |
| 07 | Retrieve comparable computations by vector and challenge the nearest match | August 26 and December 16 · Inspectable vectors and exact verification |
| 08 | Test whether changing a name predicts the corresponding change in computation | August 28 and October 7 · The Hungarian notation experiment |
| 09 | Distinguish expanding an abbreviation from correcting a misleading name | August 15 and December 16 · The naming papers and project vocabulary |
| 10 | Send real assignment observations to ai-ci and measure the cost of warnings | August 26 · Per-assignment warnings and their cost |
| 11 | Test whether a Givens rotation zeros the coordinate named by the caller | August 26 and September 22 · What a rotation promises |
| 12 | Distinguish exact byte packing from approximate recovery of a direction | September 22 · Which inverse is exact |

## 01 · Identify which buffer a length describes before judging a store

Keep `cbRaster = 14` fixed. One buffer holds seven two-byte records and another holds fourteen two-byte records. A full write of the first takes 14 bytes. A full write of the second takes 28. Simply finding a count and width in the same scope can justify either answer.

[Observe](https://github.com/dilapidated-shed/rhs/blob/7bf9092689a91bd23210ca005606e7b914b93540/docs/observed-names.md) already handles simple calls. For expressions without calls it can use unrelated locals. The [checked store pass](https://github.com/dilapidated-shed/rhs/blob/7bf9092689a91bd23210ca005606e7b914b93540/examples/checked_stores.pi) separates groups by spelling, and [recovery](https://github.com/dilapidated-shed/rhs/blob/7bf9092689a91bd23210ca005606e7b914b93540/recovery_sites.pi) currently expects a direct final consumer. Test whether the value actually reaches the relevant buffer.

### Acceptance

- Execute both buffers in one checked Ithon scope. Establish the full-write requirement independently of the assignment. Pass the same value through an alias and a helper. Switch just the payload at the consumer. Expect tested agreement for 14 bytes and a contradiction with a 14-byte shortfall for 28.
- Exchange declaration order, rename both buffers, introduce an unrelated channel and rebind an alias. Cite the reaching definition, call, argument slot, payload length and actual extent for that event. Observe each call once.
- Include a deliberately partial write with its own contract. If the consumer or buffer is ambiguous, withhold the verdict and any edit. A branch whose taken path is known at runtime can support a narrower finding than the static scan.
- Compare local-only, producer and consumer evidence on the same cases. Report wrong associations and abstentions separately. Replay at least one naturally occurring pair of buffers from a pinned project and report unsupported sites too.

Preserve independent findings about the name, the computation and the use. An intentional prefix write can be valid even when a variable poorly describes it.

---

## 02 · Measure which real project assignments RHS can judge after following calls and branches

[The seven-module scan](https://github.com/dilapidated-shed/rhs/blob/7bf9092689a91bd23210ca005606e7b914b93540/docs/compiler-questions.md) produced 205 questions and no verdicts. Six values were integer initializers. The same pass handled the 204 generated examples, where the operand roles were supplied. [Recording actual returns](https://github.com/dilapidated-shed/rhs/blob/7bf9092689a91bd23210ca005606e7b914b93540/docs/advisers.md) adds evidence, but a function return and a particular assignment in its caller are different events.

A place to start is [the two assignments already joined to scanner advice](https://github.com/dilapidated-shed/rhs/blob/7bf9092689a91bd23210ca005606e7b914b93540/rhs_names.pi#L43-L61). In `predicted`, the values at lines 45 and 53 come from a dictionary and depend on the selected branch. Capture the actual lookup and follow it to the return. Check it against independently recorded caller inputs. Keep the scanner’s suggested spelling separate from that check.

### Acceptance

1. Replay the [original module list](https://github.com/dilapidated-shed/rhs/blob/7bf9092689a91bd23210ca005606e7b914b93540/tests/test-checked-project.pi) and a pinned independent Ithon project without renaming variables or rewriting the subjects. Publish counts of discovered, rejected, compiled, executed and assessable sites. Separate unsupported types, unknown roles, missing values and unfamiliar promises.
2. Pick a real store whose value crosses a checked sibling call or conditional. Recover the relevant definition, argument roles and result by matching the execution to the checked site. Keep the static scan free of target execution. Use a separate, explicitly requested trusted run for runtime evidence.
3. Exercise two calls from one line, the same local name in different functions, a branch with different units on its two arms and a changed source file between scan and run. Refuse stale or ambiguous joins. A never-taken branch has no runtime observation.
4. Show one newly answerable natural case with independent evidence. Add a deliberately changed copy that preserves the name and breaks the computation, plus an equivalent rewrite that should pass. Keep constructed cases out of the natural coverage counts.
5. Compare the same sites before and after. Report false warnings, missed changes and remaining abstentions alongside the increase in coverage. A new integer result without an independently supported claim is still insufficient.

The first deliverable is one explainable finding in ordinary code with its full path from source to use.

---

## 03 · Find a second use of an intermediate value that distinguishes two repairs

[The 28-conflict investigation](https://github.com/dilapidated-shed/rhs/blob/a39a5bb2db5202229b08a28e48b2dcc6b0fbfadf/tests/hungarian_grounding/results/recovery-2026-12-29/README.md) found that a solver given only inputs and peer answers could reproduce the expected results in all 24 cases with a reference. The [subtotal experiment](https://github.com/dilapidated-shed/rhs/blob/a39a5bb2db5202229b08a28e48b2dcc6b0fbfadf/tests/hungarian_grounding/results/recovery-2026-12-29/RHS-investigation.pi) broke ties by supplying the correspondence to an intermediate expression. [Current recovery](https://github.com/dilapidated-shed/rhs/blob/7bf9092689a91bd23210ca005606e7b914b93540/docs/recovery.md) can compensate at the caller while leaving a damaged callee in place.

Let `q = x // y` and `r = x % y` for positive `y`. If the damaged total is `k × q + x`, both `k × q + r` and `(k − y) × q + x` repair the total on **every** input. For `x = 37, y = 7, k = 13`, both produce 67. Their first terms are 65 and 30. More totals cannot choose a location.

### Acceptance

- Discover a value used twice in a checked program. Follow its actual definition to each use. Establish each expectation independently, before examining the target result. No hand-supplied subtree label or grading key may identify the repair.
- Hide the second use and retain both repairs. In a fresh trial reveal a use requiring 65, then a variant requiring 30. Show the corresponding change in the selected edit with the same observed total. An uninformative second use must leave the tie intact.
- Repeat on an existing program outside this identity. One candidate is [`width` in `solve`](https://github.com/dilapidated-shed/rhs/blob/7bf9092689a91bd23210ca005606e7b914b93540/difference.pi), which checks the length of each row and sets how many operands the search considers. Verify that each use actually distinguishes the proposed changes. Plant an omission at a known site and hide the original from the solver. Give a control solver only the inputs and peer answers. Compare its results with the solver that sees the damaged expression.
- Freeze the candidate before reserved inputs. Execute edited temporary copies and report restored outputs, exact fault locations, competing repairs, failed challenges and abstentions separately. Preserve the four cases without a reference as missing evidence unless new independent examples are supplied.

A fix at the caller may restore output without identifying where the operation disappeared.

---

## 04 · Check what downsize_image does to the image it was passed

Can a function pass the image checks and return a smaller, unrelated picture? First check the kind of value on each side. Then check the change to that particular picture.

[IRK’s example](https://github.com/dilapidated-shed/irk/blob/20fb7cd5e2dac2087682178953993d5a86fe7920/examples/downsize_image.irk) selects rows and columns 1, 3, 5, … in R. [IRK](https://github.com/dilapidated-shed/irk/blob/20fb7cd5e2dac2087682178953993d5a86fe7920/README.md) checks the input and result structure and leaves input dependence open. [RHS’s current name checks](https://github.com/dilapidated-shed/rhs/blob/7bf9092689a91bd23210ca005606e7b914b93540/rhs_names.pi) take integer facts. Add a runnable RHS case that observes the generated R on actual images. Keep compilation in IRK.

### What to check

- Record the input and output kind, dimensions and actual pixel matrix separately. Reject a table masquerading as an image or stale dimensions even if the reported area shrinks.
- For a reducible image, test that neither dimension increases and at least one decreases. Identity and enlargement should fail. Report the 1×1 boundary separately under an explicit policy.
- Run the pinned example on non-square grids with distinct pixel values. For example, a 3-row by 5-column grid should yield 2 rows by 3 columns. Change one retained pixel and then one discarded pixel in separate runs. Check the expected cells independently of the generated code.
- Substitute a constant image of the right reduced shape. Show which checks still pass and which observation exposes the substitution. The exact sampling rule belongs to this fixture. Other downsizers may average pixels.

Keep the input, source revision, generated program identity and observed outputs with each verdict. Missing execution or pixel evidence leaves the corresponding claim untested. A successful type check alone cannot establish that the picture was downsized.

---

## 05 · Give PI ← intToUtf8(0x03c0) a verdict against the declared glyph

[IR’s Unicode test](https://github.com/isomorphisms/ir/blob/7829f310ce505109fc4bfd0e1d151b2c92b4b29f/code/tests/ir-unicode-lexer.R) already checks that `PI` evaluates to `π` and uses that character as a function name. RHS has a [same-input observation](https://github.com/dilapidated-shed/rhs/blob/7bf9092689a91bd23210ca005606e7b914b93540/semantic_equality.py) and a [glyph byte fixture](https://github.com/dilapidated-shed/rhs/blob/7bf9092689a91bd23210ca005606e7b914b93540/keyboard-glyphs/glyph_bytes.expected.txt). Finish the original comparison in RHS so the same check can be used by another client.

### Acceptance

- Take the intended glyph from an independent local declaration. Capture the executed assignment from the pinned IR case in a UTF-8 locale. Preserve the identifier, declared glyph, observed value, scalar and UTF-8 bytes with source identity.
- With `PI` declared to mean the character `π`, accept the literal and the computed U+03C0 (bytes `CF 80`). Reject U+03A0 (`Π`), the two letters `PI` and the integer 960 under that same claim. A correct-looking comment must not hide a changed expression.
- Change only the declaration, then only the computation. The result must follow the side that changed. With no declaration, report the observed character but withhold judgment about what `PI` means. A skipped locale test supplies no execution evidence.
- If a vector search suggests a candidate meaning, record the candidate separately. Force an incorrect nearest match and show that it cannot overrule exact comparison.

Run the same check for a second pair such as `LEFT` and `RIGHT`. Include one mismatch with the actual differing code points in the diagnostic.

---

## 06 · Use the Coxeter reducer to check claims about sequences of reflections

The [August 26 request](https://github.com/walnut-burgundy/coxeter/blob/bdb763cff452359f28529ae37dfdf089e49be8a0/issues/rhs-verification-import-coxeter.md) is still parked in Coxeter. Its [A₂/A₃ reducer](https://github.com/walnut-burgundy/coxeter/blob/bdb763cff452359f28529ae37dfdf089e49be8a0/reducer.py) already produces a reduced word and replayable steps. [RHS](https://github.com/dilapidated-shed/rhs/blob/7bf9092689a91bd23210ca005606e7b914b93540/examples/autogenerated/behavior-evaluation/relations-scope.md) checks individual matrix actions. Connect the two so a claim like `undo_reflections` can be challenged on the transformation it performs.

### Acceptance

- Consume a pinned Coxeter result for an explicitly declared system and ordered generator word. Here `1`, `2`, `3` denote adjacent swaps, read from left to right. Preserve the generator convention, original word, reduced word and each step with its rule and location. Keep reduction in Coxeter.
- Exercise cancellation `11 = identity`, the braid `121 = 212` and, in A₃, `13 = 31`. Check the action of both sides independently by applying adjacent swaps to every basis vector. Verify an actual implementation’s observed action against the declared claim.
- Include `12 ≠ 21`. An all-equal input hides the difference. Return a separating basis vector and both results. Also test a truthful reduction attached to the wrong implementation.
- Reject altered steps, wrong rank and broken chains as evidence. Leave an undeclared or merely approximate reflection outside the exact verdict. A small floating-point residual cannot identify a generator.

Save a replayable example of each outcome. Keep algebraic equality, agreement on sampled inputs and invalid evidence distinct. Related work includes [ai-ci’s observation request](https://github.com/isomorphisms/ai-ci/issues/15).

---

## 07 · Retrieve comparable computations by vector and challenge the nearest match

A column number and a row number can have identical vectors of observed values. On `(index, columns) = (10, 4), (15, 4)`, quotient and remainder both yield `[2, 3]`. On `(12, 4)` they yield 3 and 0. Even zero distance on the original observations leaves the choice open.

[The name vector entry point](https://github.com/dilapidated-shed/rhs/blob/7bf9092689a91bd23210ca005606e7b914b93540/name_vectors.pi) represents a spelling. [The trained adviser](https://github.com/dilapidated-shed/rhs/blob/7bf9092689a91bd23210ca005606e7b914b93540/behavior_vectors.pi) uses named arithmetic coordinates, and the [peer search](https://github.com/dilapidated-shed/rhs/blob/7bf9092689a91bd23210ca005606e7b914b93540/docs/observed-names.md) groups by prefix and arity. Test the original proposal that a vector index can **find** a comparison and a separate check can assess it.

### Acceptance

- Build a small inspectable index of known examples. Keep the identifier and local context on one side, and name-blind observations of executable bodies on the other. Pair them only through independently established examples. Record what every coordinate measures and the ordered inputs it uses.
- Query a held-out name and implementation separately. Compare raw token co-occurrences, a small GloVe-style fit to the counts and vectors of actual outputs on the same examples. Keep distances within each representation. Return the neighbors, ties, source identities and distances for each side. Include a reference using a different spelling and a misleading same-prefix candidate. Compare against ordinary prefix lookup and exhaustive search on this small corpus.
- Reproduce the collision above. Choose a separating input using the rival computations, before seeing the candidate’s answer. Preserve that answer and both predictions. If the available probes cannot separate rivals, retain both and abstain.
- Test one changed implementation and one unchanged implementation under a rename. Withhold the relevant reference entirely in a separate run. A missing or wrong neighbor must not become an assertion of equality or a programmer error.

Report retrieval misses separately from failed comparisons. Exact equality on the sampled inputs is a finite observation. Require independent evidence for any stronger claim.

---

## 08 · Test whether changing a name predicts the corresponding change in computation

Does the change from `ceRaster` to `cbRaster` point in the same direction as changing the return value from an element count to a byte count?

[The October scorer](https://github.com/dilapidated-shed/rhs/blob/7bf9092689a91bd23210ca005606e7b914b93540/tests/hungarian_grounding/score.pi) uses vector differences for prefix recovery. Its agreement test compares the two winning English labels instead. [The later advisers](https://github.com/dilapidated-shed/rhs/blob/7bf9092689a91bd23210ca005606e7b914b93540/docs/advisers.md) start from supplied arithmetic operations. Neither result answers the paired question on fresh implementations.

### Experiment

1. Before examining new results, freeze the implementation families, five encoder revisions, representation, pairing, held-out projects, tie rule and scoring. Keep the [original result](https://github.com/dilapidated-shed/rhs/blob/7bf9092689a91bd23210ca005606e7b914b93540/tests/hungarian_grounding/results/2026-10-07.md) intact.
2. Within each encoder compare `E(cbRaster) − E(ceRaster)` with `E(byte computation) − E(element computation)`. Capture each computation without the target name. Grade against executed results on common inputs. Include a width of one where the numbers coincide and larger widths that separate them.
3. Reserve genuinely different code for the test. Use renamed operands, reordered products, an equivalent loop and a helper. Include order-sensitive examples such as quotient versus remainder. Keep related spellings and copies of one algorithm in one partition.
4. Compare abbreviated, full-word and invented prefixes with character counts, a literal lookup and a shuffled pairing. Reversing one difference should reverse the score. Use this as an arithmetic check. Test transfer separately on unseen code.
5. Save per-case differences, inputs, observations, scores, ties and errors. Report results by independent implementation family. A two-way choice supplies alternatives that a standalone warning does not have. Score that separate task only if run.

A reproducible negative result is a valid outcome. The question is whether the relation survives a change of both vocabulary and implementation.

---

## 09 · Distinguish expanding an abbreviation from correcting a misleading name

A rename with an unchanged body can preserve a promise, fix it or introduce a new mistake. [The project scanner](https://github.com/dilapidated-shed/rhs/blob/7bf9092689a91bd23210ca005606e7b914b93540/examples/name_exchange/project_names.pi) proposes spellings from uses and vocabulary. [The context tests](https://github.com/dilapidated-shed/rhs/blob/7bf9092689a91bd23210ca005606e7b914b93540/tests/test-context-advisers.pi) already vary neighboring definitions and arithmetic separately. Check the meaning of **both** names against one captured execution.

### A discriminating case

Under a declared byte-count convention, run a function on seven elements of width four. Keep the body fixed within each row.

| Old → new | Returned | Expected reading |
| --- | ---: | --- |
| `cbBuffer` → `ByteCountBuffer` | 28 | Same promise, both supported |
| `cbBuffer` → `ByteCountBuffer` | 7 | Same promise, both contradicted |
| `cbBuffer` → `ElementCountBuffer` | 7 | The rename corrects the claim |
| `cbBuffer` → `ElementCountBuffer` | 28 | The rename introduces a false claim |

A one-byte observation alone cannot tell the two computations apart. Test a second width before suggesting which name fits. Add a same-leading-word pair such as `get_bytes` and `get_elements` with the meanings supplied by independent local examples.

### Acceptance

- Start with the spelling only. Add project vocabulary, sibling definitions, callers and actual uses one at a time. Show exactly which source changed a reading or resolved a conflict. Keep the original observation fixed.
- Reverse a project convention in a second project. Include competing expansions and a name needed to distinguish two providers in a shared namespace. Abstain when evidence is missing or inconsistent.
- Run on at least one pinned real rename alongside controlled cases. Use the edit history for discovery only. Report the old and new verdicts, the supporting or separating input and any remaining uncertainty about author intent. Leave the source untouched.

---

## 10 · Send real assignment observations to ai-ci and measure the cost of warnings

[ai-ci’s equality consumer](https://github.com/isomorphisms/ai-ci/blob/1231e751431a924376be8873466dd3685ee0f9a5/equality/README.md) measures signal parsing with `rubber_stamp` and `cry_wolf`. [RHS Observe](https://github.com/dilapidated-shed/rhs/blob/7bf9092689a91bd23210ca005606e7b914b93540/observe.pi) already sees individual assignments. [The recorder](https://github.com/dilapidated-shed/rhs/blob/7bf9092689a91bd23210ca005606e7b914b93540/record.pi) streams function returns. Connect an executed store to the warning path and measure the work a caller would actually pay for. Keep [native finding verification](https://github.com/isomorphisms/ai-ci/blob/1231e751431a924376be8873466dd3685ee0f9a5/docs/rhs-findings.md) separate.

### Acceptance

- Use a checked Ithon program with a counting helper, a repeated assignment in a loop, a branch never entered, a failing call and an unsupported value. Compare execution with observation off and on. The helper must run once per original call. Preserve the program’s output, effects and exit status.
- Send one observation per supported executed store. Carry the source revision, site, event order, inputs and result through the existing question protocol. Reconcile attempted, observed, skipped and unsupported events with an independent execution log. A static store count cannot stand in for this denominator.
- Pass the warning for seven four-byte elements reported as 7 bytes instead of 28 through ai-ci. Repeat with a correct report of 28. Preserve the diagnostic and its witness without failing the subject build on disagreement. Report missing evidence explicitly. Keep both [dishonest controls](https://github.com/dilapidated-shed/rhs/blob/7bf9092689a91bd23210ca005606e7b914b93540/equality_mocks.py) switchable, visibly marked and excluded from real verdict counts. Exercise ragged extra text, lost warnings and malformed records.
- Benchmark the same pinned workload unobserved, observed locally and with the full exchange. Report startup separately from repeated per-store cost, including call counts and variability. Include at least one unmodified repository module and its unsupported cases.

The RHS deliverable is a replayable producer and a demonstrated consumer run. Any changes to the shared acceptance policy belong in ai-ci.

---

## 11 · Test whether a Givens rotation zeros the coordinate named by the caller

[The current rotation check](https://github.com/dilapidated-shed/rhs/blob/7bf9092689a91bd23210ca005606e7b914b93540/examples/autogenerated/behavior-evaluation/relations.pi) checks orthogonality, determinant +1 and the stated action. [The geometry cases](https://github.com/dilapidated-shed/rhs/blob/7bf9092689a91bd23210ca005606e7b914b93540/docs/geometry-semantic-validation.md) also ask whether the intended coordinate vanishes. A rotation can be perfectly valid and still turn the wrong way.

Take the input `(3, 4, 12)`. Require a rotation in the first two coordinates that zeros the second and leaves the third alone.

| Rows of the 2D block before division by 5 | Output | Proper rotation | Requested elimination |
| --- | --- | --- | --- |
| `(3, 4), (−4, 3)` | `(5, 0, 12)` | Yes | Yes |
| `(3, −4), (4, 3)` | `(−7/5, 24/5, 12)` | Yes | No |

### Acceptance

- Declare the plane, target coordinate, indexing convention and any required sign of the surviving coordinate independently of the returned matrix. Keep the existing general rotation check.
- Exercise both matrices and a proper rotation that alters the third coordinate while keeping the second zero. For example, follow the first matrix with a quarter turn in the first and third coordinates to get `(−12, 0, 5)`. Check the action outside the plane, including basis vectors. A missing target leaves the stronger verdict unknown.
- Include an already-zero target and a zero pair under an explicit domain policy. Preserve exact rational witnesses for these controls.
- Capture a named operation from a pinned geometry implementation and replay the same two questions against it. Keep any declared numerical tolerance separate from rational equality. Label synthetic controls and actual owner executions separately.

The [shared Givens requirement](https://github.com/isomorphisms/ai-ci/issues/29) covers shader conformance. This issue covers what the RHS verdict is entitled to say about an observed result.

---

## 12 · Distinguish exact byte packing from approximate recovery of a direction

The [three-byte direction codec](https://github.com/Ashtray-Archer/utilities-android-phone-user/blob/afd4e61cc38988deaeaafb82f1dcd71dd5ee6d69/geometry/README.md) gives three different answers to “is the inverse exact?” Packing two bounded integers is reversible. Recovering a unit direction after quantization is approximate. Recovering the original vector magnitude is impossible from those bytes alone.

[RHS’s current exact relations](https://github.com/dilapidated-shed/rhs/blob/7bf9092689a91bd23210ca005606e7b914b93540/examples/autogenerated/behavior-evaluation/relations-scope.md) exclude approximate comparisons. Use the [actual codec](https://github.com/Ashtray-Archer/utilities-android-phone-user/blob/afd4e61cc38988deaeaafb82f1dcd71dd5ee6d69/geometry/compact_unit_direction.h) as a controlled example of why the object being compared matters.

### Acceptance

- Capture integer codes, packed bytes, unpacked codes, original vector and reconstructed unit direction from one pinned build. Check exact integer round trips at both signed 12-bit limits and near zero. Reject an altered bit against the declared input.
- For +X, verify the owner fixture `ff 07 00`. Compare the decoded coordinates with +X both exactly and under the [owner’s component and norm bounds](https://github.com/Ashtray-Archer/utilities-android-phone-user/blob/afd4e61cc38988deaeaafb82f1dcd71dd5ee6d69/geometry/tests/compact_unit_direction_test.c#L291-L307) of maximum component error below 0.0011 and unit-length error at most 0.000002. Record the actual errors and exhibit a case where exact equality fails and the declared approximation passes.
- Show that +X and twice +X produce the same direction and bytes. Use that collision to refute a claim of recovering the original magnitude. Exercise a seam, a rejected zero vector and a missing precision policy.
- Change the claim while reusing the observation. Report separate verdicts for the codes, direction and full vector. Missing evidence or an unspecified approximation bound leaves that question open.

Keep the numerical implementation in its owner project. A host codec run establishes no physical phone behavior.
