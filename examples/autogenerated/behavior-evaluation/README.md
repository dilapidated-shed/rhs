# Reusable claim-versus-behavior pilot

Read preregister.md for the fixed decision rule and attempt.md for ownership and the executable language route. The Ubuntu workflow runs the existing Flexible Pipes command pipeline against a pinned Cat Food ICK/QEMU profile. Claims and verdicts are deliberately distinct from observations and relation checking.

Supported domain: the explicitly declared finite relations in checker.pi over supplied completed UTF-8 key/value observation rows. Integer/Boolean outputs, copied record fields, serialized redactions, macro widths, alias state, audit effect counts and independently observed unordered NaN are supported for these witnesses. Vague claims and other relations are unknown. Agreement means agreement within supplied observations only; no universal source correctness or arbitrary floating-point semantics is claimed.

`checker.finding(relation, observation, execution, source_hash, claim_hash)` is reusable without the corpus or model. It returns contradiction plus the observed rows as witness, agreement-tested, unknown, or execution-failure, carrying separate source/claim/observation identities, producer, declared relation and tested scope. `checker.ragged` renders plain text with unequal observation lengths. The caller must justify the relation independently. The language model's name/claim interpretation is uncertain evidence even when an arithmetic relation is checked exactly. Candidate findings remain model-only-estimate.

Input/effect capture: each observer copies pre-call inputs by value and captures post-call output/effects immediately without another call. The generic capture_once serializer retains independent strings around exactly one action invocation. Callback results that alias input are serialized before later mutation. The boundary adversaries check snapshots, disclosures, absent execution/findings, and grade-only label reversal.

No candidate performance is claimed until a completed measured run is recorded. Original controls and transformed executions at both O0/O2 are required before inference. Exact findings are produced without the grading labels; the independent grader then reads already-produced findings. Full evidence artifacts retain source hashes, tool/dependency/model/tokenizer revisions, packet and prompt bytes, raw model outputs, per-case grades and baselines.

## Evidence checks

A missing operand can hide behind a comparison that has already failed. For
example, an exchange trace showing only a wrong left output and its expected
right input lacks both the rest of the swap and the aliased call. The checker
returns `unknown` until the required observations are present and in scope.
[The static tests](test-relations.pi) delete each required field from both
the passing and failing examples for all 29 relations. Integer fields accept
ASCII decimal digits with an optional minus. Boolean results use 0 or 1.
A redaction of 7 and 255 must serialize black both times. Two identical
nonzero decimal tokens violate that claim.

For the 104-packet pilot, the exact stage checks the independently declared
claim–relation pairs and reconstructs every candidate from its source, claim
and observation bytes. A different byte, duplicate contract or stale
20-hex-digit SHA-256 prefix stops the batch before any new findings are
written. Grading checks the full payload digest and evidence tag. It also
recomputes the exact table and each witness from the bound inputs, so a
matching change to a verdict and its tag still fails verification. These
checks establish internal consistency. Execution still needs the independently
retained producer records. [The packet tests](test-evidence.pi) use a static
envelope and supply no execution evidence.
