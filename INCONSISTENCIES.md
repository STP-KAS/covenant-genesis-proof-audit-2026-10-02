# Inconsistencies

Each row quotes both sides. A social expectation is not written up as a consensus rule.

## I1 — KIP wording and the helper name

KIP-20 section 3.2:

```text
le_u64(len(out.script_public_key.script)) || out.script_public_key.script
```

Node `write_var_bytes` at `a41a333b`:

```text
self.write_len(bytes.len()).update(bytes)
```

and `write_len` is `(len as u64).to_le_bytes()`.

The bytes match. The function name suggests a compact size. It is not one. Not a cousin implementation.

KIP-20 section 3.1 says BLAKE2b-256 with domain separation tag `"CovenantID"`. The node constructs that hasher with `.key(b"CovenantID")` and hash length 32, the same macro as `TransactionID`. The KIP cites `consensus/core/src/hashing/covenant_id.rs`. Treated as the same construction, not as a second spec.

## I2 — Discord card and the GitHub draft flag

Supplied with the audit request, and not re-opened here: a Discord card titled "Genesis proof tooling [DRAFT]", body text including "wip", and a message that the work was kind of ready.

GitHub API for pull 66 on 2 Oct 2026: `"draft": false`, `"state": "open"`, title "Add layered covenant genesis proof APIs and CLI tooling".

Those two status words disagree. The code and the tests are what make the pull reviewable. The card is not a second primary source.

## I3 — The post's example and the pull's file format

Post `2106033659698450492`:

> kudos to @supertypo_kas for being an early-bird example of such a proper deployment process

and the author is not sure the Sil contracts are public yet.

Reply `2106047257867079683`:

> They will be very soon!

`genesis/mainnet.json` at `17ca993bec66` is version 6, with `gapAbi`, `deedAbi`, and `genesisBinding`. It has no `schema_version` 1 envelope and no `proof.kind`. The indexer tree has no `.sil` file. The binding's one output does recompute the registry covenant id (VECTORS V5). The example is a real consensus binding plus ABI JSON. It is not the package this pull verifies, and the source reply is still a promise.

## I4 — followups.md and the guide

`docs/followups.md` at the head:

> Implement the layered composition and verification plan in Genesis proof tooling. It covers the consensus preimage, Silverscript contracts and physical state, Argent actors and authored state, and the source dependency closure.

`docs/genesis-proof-tooling.md` describes those three layers as the design of the code in the tree, and says portable source collection remains separate. Commit `9592dd99` removed the "Implementation sequence" that had still been a plan. The follow-up sentence was not updated to match.

## I5 — Bounds in the issue and bounds in the file

Issue #57:

> Name the bounds in the package itself.

CLI verify prints the layer it checked and either "source correspondence matches…" or "source correspondence was not checked". The JSON envelope has no bounds field. Parsing is not verification (`GenesisProofPackage::from_json`).

## I6 — Spawn preimage in the compiler, not in this proof

`src/compiler/codegen/emitter.rs` builds a Silverscript `blake2bWithKey(..., byte[]("CovenantID"))` preimage for spawn clauses and assumes a version-0 script public key of 35 bytes. Output indices are appended in declaration order. The comment says consensus orders a genesis group by global output index.

That file is not in the #66 diff (`git diff --stat b312ded..HEAD`). `argent-genesis` does not call it. A mismatch there would be a compiler bug, not a cousin hasher inside this proof. This pass did not execute the generated script.

## I7 — Two different "launch proofs"

KCC-23 section 3.3: both the preparation transaction and the genesis transaction may be shared as a launch proof. Status in the file is Draft.

This pull: a `GenesisProofPackage` is the launch proof, and it does not contain the preparation transaction.

Both recomputation stories use KIP-20 for the covenant id. They are not the same document. The KCC-23 vector's id matches the KIP layout (VECTORS V4). That does not make #26 a standard and does not make Argent a KCC-23 verifier.
