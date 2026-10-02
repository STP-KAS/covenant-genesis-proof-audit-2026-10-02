# Second pass

Date: 2026-10-02, after the private repo's first push `fad7c0c13d01de514bb88a55950d76a502167006`.

Re-opened:

- Pull 66 API. Still open, `draft` false, 0 review comments, head still `9592dd996d2503eb166335d6da92548de193877f`, updated `2026-10-02T13:47:33Z`.
- KIP-20 section 3.2 preimage. Still `le_u64(len(auth_outputs))` and `le_u64(len(script)) || script` under BLAKE2b-256 domain tag `CovenantID`.
- Sutton post `2106033659698450492` as fetched in this pass, including the supertypo reply `2106047257867079683` ("They will be very soon!"). Not re-fetched a second time. The pull head it points at did not move.

## Blockers

There were none. None were added. The id derivation was not downgraded. The Python KCC-23 vector still matches the published id, and that layout is what `write_len` / `write_var_bytes` implement.

## Should-fix

| ID | Second look |
| --- | --- |
| F2 unknown JSON fields | Still true. The six proof structs still have no `deny_unknown_fields`. Not run as an extra serde probe. The derive gap is enough. Not a blocker: the covenant id does not cover JSON. |
| F3 stale follow-up | Still true. Wording fixed. Commit `9592dd99` only deletes the guide's implementation sequence. The stale "Implement the plan" sentence is in the pull diff, not in that one commit. The verdict stays should-fix. |

The first draft's header said "Should-fix: 3". That counted a nit. It now says 2. F4 and F7 stay nits.

## Checks the request required

Publishing the package is not written as a consensus requirement. The conclusion says KIP-20 requires the id, not the file.

KCC-23 is left as Draft kaspanet/kccs#26. It is not called a standard and not called finalized.

The DOTK deed note is a byte find: the published deed template hash occurs in the gap script at offsets 5604 and 5851. That is not a claim that the deed source was audited or that `argentc` accepted the manifest.

No finding was deleted.

## After the bot review

The bot-side review is [covenant-genesis-proof-audit-2026-10-02-review](https://github.com/STP-KAS/covenant-genesis-proof-audit-2026-10-02-review) at `8a2cea5a`. It reran the tests and the hashes and matched. This desk agrees, and the text above was updated.

- F2 stays a should-fix and is wider. `Artifact` has no `deny_unknown_fields`. Planting `"audit_status": "verified"` on `proof.value.primary` still exits 0 under `genesis verify --require-argent --source`. The six-type fix is not enough. Silverscript ABI types were not probed.
- F6 still holds. The lead citation now says `CovenantsContext` is the consensus recompute and `populate_genesis_covenants` is the builder helper.
- F7 still a nit. Rule 2 is named as met on the Sil and Argent layers, and absent from a consensus-layer package on purpose.
- The opening line now says this note is public. The vector log no longer prints a Windows profile path.
- Blockers stay 0. The covenant-id claim was not changed. KCC-23 stays Draft. Publishing the package stays voluntary.
- The deed template hash occurs twice in the gap bytecode, at 5604 and 5851. The first write-up named only 5604.
