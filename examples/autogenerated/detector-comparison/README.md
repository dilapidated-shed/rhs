# Replaying the October comparison

[The original run](https://github.com/dilapidated-shed/rhs/actions/runs/38568391535)
used RHS `65095cf491c6194fa2c754a17d9c5dc249df3c33`.
[Artifact 11897193760](https://github.com/dilapidated-shed/rhs/actions/runs/38568391535/artifacts/11897193760)
has SHA-256 `939159345e80e82f90493f2a78de68983a544e1498b104dfdb19e6a2092a03f4`.
GitHub schedules that download to expire on January 12, 2027.

[october-2026.tsv](october-2026.tsv) preserves 631 original files from
`work/evidence/` with SHA-256 `c7d301ef23d7c6c0254b220eacdbe00aadb333a78616ac9de0ef1854f502c683`
for the complete TSV. Each row contains a relative path, a tab and the
file's UTF-8 text escaped with the `unicode_escape` codec. The fixed list
includes the manifest, 104 neutral packets, separate grading labels, the
0.5B model identity, configuration, revision, completion and findings,
plus each prompt, input and response token IDs, raw answer and execution
record. It excludes model weights, tokenizers, build logs and executables.

The hosted job validates the fixture before inference and checks the
restored tree again after grading. The comparison engine receives only the
candidate directory. AI-CI reads the historical answers separately when
grading. The new archives retain the selected inputs and both check logs.
The evidence for 0.5B remains historical. The comparison still runs the
pinned 1.5B and 3B candidates with both [preregistered presentations](preregister.md).

## Reproduction

Run [frozen.pi](frozen.pi) with Ithon at
`d6e83969f82512e920fb17b44326cb54f31d015c` and the desired operation.
The first two operations require the original ZIP and verify its SHA-256
before reading any member. The other two work offline from a checkout.

| Arguments | Check |
| --- | --- |
| `extract ZIP NEW_TSV` | Derive the pinned subset, compare every decoded file to the original, and write a new TSV. |
| `verify ZIP TSV` | Rebuild the subset and compare every supplied file with the original archive. |
| `restore TSV NEW_DIRECTORY` | Validate the digest, packet IDs and file list, exercise mutation controls, then restore and read back every file. |
| `check TSV DIRECTORY` | Reject changed, missing, added or symlinked files in the restored tree. |
