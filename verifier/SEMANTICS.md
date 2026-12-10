# Closure verifier semantics

## Baseline behavior

The 0.4.0 verifier is the tree at tag `baseline-0.4.0`. It computed decisions from records that carried summary booleans instead of the originals, and took target closure from those declared booleans. The four specification-violating closures (C01-C04) come from this path.

## Current requirements

The current verifier derives every closure from records that can be recomputed. The archived unit stdout is embedded, and its digest, parsed counts and executed ids are recomputed from its bytes. Snapshots and manifests are checked the same way. A target must be a legal later episode on the recorded lineage, and its own historical closure is recomputed from its inputs rather than accepted as declared. Attribution evidence cannot discharge an obligation by itself; population times follow event <= ingest <= decision; requirement links bind the exact accepted revision; a due date never closes an incomplete obligation early.

The requirements are exercised by `tests/test_a2_suite.py` and by the targeted mutants in `tools/a2_mutation.py`.

## Legacy inputs

Records in the earlier summary shape stay readable with their original meaning, but a legacy target obligation stays NFI: closure cannot be established from a summary without its originals.

## Same cases under both versions

| case family | 0.4.0 | current |
|---|---|---|
| the four violation variants | CLOSED | OPEN/NFI |
| frozen workflow batch | oracle expectations (`protocols/oracle_locked.csv`) | 45 of 51 B2 rows unchanged; the N03 and A203 target rows report NFI |
| current-schema no-fault and legal-successor cases | n/a | CLOSED (C05, C21, N01-N03) |
