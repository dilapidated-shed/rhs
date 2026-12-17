# Discover naming evidence in a project

[scan.pi](scan.pi) takes a directory. With [Ithon](https://github.com/dilapidated-shed/ithon/tree/d6e83969f82512e920fb17b44326cb54f31d015c)
and RHS checked out at known locations, pass the absolute path of
`examples/name_exchange/scan.pi` to the Ithon runner followed by the absolute
path of the project to inspect. The scan reads files without executing the
project or writing to it.

* Standard output is a TSV table. Each row gives an evidence location,
  enclosing function, current name, decision, candidate, reason and any
  supporting location in another file. `keep` means the candidate was declined.
  Unexamined bindings are absent.
* Standard error reports file coverage and every rejected input. `--trace`
  adds the facts and complete exchange for each row.
* `--explain buf` asks just for expansions of a spelling. For instance, in
  AI-CI the name `buffer` in [a fixture](https://github.com/isomorphisms/ai-ci/blob/932f5303bf217b668e8debc7ca2371418b8cd37d/fdroid/tests/make_receipt_fixtures.c#L140)
  supplies a vocabulary prefix. A different question is what to call the local
  `buf` in [inline_runner_list](https://github.com/isomorphisms/ai-ci/blob/932f5303bf217b668e8debc7ca2371418b8cd37d/src/aici_github.c#L238-L247).
  There `strcpy(buf, value)` supports `value_copy`.

## How to read the advice

[Discovery](discovery.pi) takes the first level-one heading in the first 40
lines of README.md or falls back to the directory name. It walks regular
`.pi`, `.c` and `.h` files in sorted order, including tests and fixtures.
It skips symlinks, `.git`, `.venv`, `__pycache__`, `node_modules`, `vendor` and `_ithon`.
The excluded entry count counts a skipped directory once. Failed inputs
contribute no partial facts. A run with no readable supported files fails.

[The Ithon reader](ithon_facts.pi) uses the checked syntax tree. It considers
simple function locals, literal field keys, method calls and operands.
[The C reader](c_facts.pi) recognizes a limited set of declarations and
direct calls, including Icky C assignments. It skips literal contents,
comments and preprocessor directives. It does not resolve macros, evaluate
conditional compilation, prove what a callee does or handle every C declarator.
A successful file read can yield zero suggestions.

[Project context](project_names.pi) combines the index with the
[exchange](README.md). The vector reports binary coordinates for direct
use, project prefix and support elsewhere. The last coordinate can mean
another spelling occurrence or an inspected definition. Inspect the reason
and other file before interpreting it. Evidence rechecked by the same rules
is counted once. No model weights or probability estimates are involved.

* Local roles can come from a direct operation. For example, `fread` suggests
  bytes when the item size is a literal one and items otherwise. These names
  describe ordinary successful results. A signed result can also convey a failure.
* For a compound such as `packet_buf`, the scanner considers a declared
  `packet_buffer` in another file with just one word expanded. Competing
  expansions prompt a question. A shared spelling does not establish shared intent.
* A function can lose an unambiguous project prefix when file-local. Externally
  visible C definitions keep it. An overlapping action under a different prefix
  raises a question when both are visible in the same file. A candidate already
  present anywhere in the file is conservatively withheld. This can miss viable
  names in disjoint scopes. Ithon parameters have unknown caller visibility.
* [Sibling calls](imported_roles.pi) support a narrow cross-file case. An
  unaliased import, a direct call, and a sibling Ithon function returning
  `hashlib.sha256(argument).hexdigest()` directly or through one typed local
  can justify a more specific suffix. Dynamic dispatch and the runtime module
  search path are outside this check. Other algorithms receive no such rule.

## December 17 replay

The [workflow](../../.github/workflows/name-exchange.yml) pins four public
snapshots. On the discovery branch [the replay](replay-projects.pi) checks
the complete TSV digests, retains tables and logs, and tests a changed
helper in a scratch directory. [Discovery tests](project-checks.pi) exercise
new examples independently of those frozen results.

| Project | Indexed / eligible files | Suggested | Kept |
| --- | ---: | ---: | ---: |
| [AI-CI](https://github.com/isomorphisms/ai-ci/tree/932f5303bf217b668e8debc7ca2371418b8cd37d) | 119 / 124 | 150 | 1 |
| [Cat Food](https://github.com/isomorphisms/catfood/tree/cfdf5c331cc108a05b6b22ae0be9dc120a0a9a96) | 12 / 18 | 18 | 0 |
| [Wegert](https://github.com/isomorphismes/wegert/tree/ab10a9e163b4be1250cc369d98901c9cc48a6501) | 37 / 37 | 4 | 33 |
| [ASE](https://github.com/the-twin-pines/ASE/tree/59708a9da850d2df6c4533485b413ec7ce022ab4) | 5 / 6 | 5 | 1 |

Twelve inputs were excluded after reading. The Ithon frontend rejected nine,
including six historical Cat Food migration attempts. The C reader rejected two
line-splice fixtures and one unterminated string fixture. The 177 suggestions
use 51 distinct spellings. Thirty-one pairs concern the result and capacity
of `getline`. These are counts of advice, with no accuracy claim.

In [the AI-CI caller](https://github.com/isomorphisms/ai-ci/blob/932f5303bf217b668e8debc7ca2371418b8cd37d/validators/accept_rhs_native.pi#L83-L84)
the name `digest` alone cannot distinguish SHA-256 from other algorithms.
Reading [the implementation](https://github.com/isomorphisms/ai-ci/blob/932f5303bf217b668e8debc7ca2371418b8cd37d/validators/rhs_findings.pi#L11-L13)
led to four proposals including `observation_hash` becoming `observation_sha256`.
With the identical caller alone there were zero such proposals. Replacing
SHA-256 with SHA-512 in the helper also gave zero.

A weaker suggestion is [`size` becoming `matrix_length`](https://github.com/isomorphisms/ai-ci/blob/932f5303bf217b668e8debc7ca2371418b8cd37d/validators/rhs_findings.pi#L131)
in a determinant calculation. The rule sees `len(matrix)`. A reader would
benefit more from knowing that the loop uses the order of a square matrix.
