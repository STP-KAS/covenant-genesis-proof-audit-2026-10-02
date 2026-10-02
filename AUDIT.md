# Audit

Pull: [argent-lang/argent#66](https://github.com/argent-lang/argent/pull/66)
Head: [`9592dd996d2503eb166335d6da92548de193877f`](https://github.com/argent-lang/argent/commit/9592dd996d2503eb166335d6da92548de193877f) (2026-10-02T13:38:38Z, "remove the impl process from the guide")
Base parent on this branch: `b312deda6fe10f6493c8d49eb748e3f61860458a`
Diff: 12 commits, 22 files, +3231 / −97. Not merged. `draft: false`.

Blockers: 0. Should-fix: 2. Nits: 2.

The consensus id this pull computes is the node function, and that function's byte layout matches KIP-20 section 3.2. The pull is reviewable as code. It is not yet the deployment process described in the post.

## F1 — The lowest layer calls the consensus hasher

- **ID:** F1
- **What:** `ConsensusGenesisProof` does not reimplement BLAKE2b. After it rejects an empty output list and a list whose indices are not strictly increasing, it calls `kaspa_consensus_core::hashing::covenant_id::covenant_id`.
- **Why it matters:** A second hasher with a different length prefix would be a cousin id. Explorers would then disagree with consensus.
- **How you checked:** Read `crates/argent-genesis/src/preimage.rs` at the head. The workspace pin is rusty-kaspa `a41a333b08848f41bf737b72592e463a6011b8ac` (`Cargo.toml`). At that revision, `consensus/core/src/hashing/covenant_id.rs` blob `48d8bcc23de775464cf6e7b51db7055508792bea` is byte-identical to the same path at tag v2.1.0 `01b532e8b553523216471682649693af92f0fd16`. `write_len` updates `(len as u64).to_le_bytes()`. `write_var_bytes` is `write_len(bytes.len())` then the bytes (`consensus/core/src/hashing/mod.rs`). `CovenantID` is `blake2b_hasher!` with key `b"CovenantID"` and hash length 32 (`crypto/hashes/src/hashers.rs`). KIP-20 section 3.2 writes `le_u64(len(auth_outputs))` and `le_u64(len(script)) || script`, and names BLAKE2b-256 with domain tag `"CovenantID"`. The KIP cites this file. Keyed BLAKE2b is how this revision separates the other consensus hashes as well. `Hash` display and `FromStr` at this revision hex-encode the internal bytes and do not reverse them (`crypto/hashes/src/lib.rs`).
- **Verdict:** holds
- **Inconsistency:** none between the pull, the node, and the KIP text. `write_var_bytes` is not a compact integer. The name sounds like one. The body is a fixed little-endian u64.
- **Proposed solution:** none for the hash. A short comment next to the call, pointing at KIP-20 section 3.2 and the keyed hasher, would stop the next reader from hunting a varint.
- **Alternative:** leave the code as it is. The docs already say the proof calls the consensus function.
- **Sources:** `preimage.rs` in the clone; KIP-20 section 3; the two covenant_id.rs blobs; `hashers.rs`; `hashing/mod.rs`.

## F2 — Unknown JSON fields are dropped in more places than the proof structs

- **ID:** F2
- **What:** `GenesisProofPackage`, `GenesisProofLayer`, `ArgentGenesisPackage`, and both bootstrap types set `deny_unknown_fields`. `ConsensusGenesisProof`, `IndexedGenesisOutput`, `SilGenesisProof`, `SilGenesisOutput`, `ArgentGenesisProof`, and `ArgentGenesisOutput` do not. `argent_artifact::Artifact` does not either. A search of `crates/argent-artifact` at this head finds no `deny_unknown_fields` at all. Silverscript ABI types inside a Sil package were not probed.
- **Why it matters:** Serde ignores unknown fields unless that attribute is set. A package can carry `"audited": true` on an output, or `"audit_status": "verified"` inside the embedded artifact. A typed verifier drops the field. A person or an explorer reading the raw file can treat it as part of the check. The `--source` path is the sharp case, because its stdout says the source correspondence matches.
- **How you checked:** Read the derives in `preimage.rs`, `sil.rs`, `ag.rs`, `package.rs`, and `crates/argent-artifact/src/lib.rs`. `package/tests.rs` rejects an extra field on the envelope and on `proof`, and does not plant an extra field on an output or inside an artifact. After the fixture compose, this desk wrote `"audit_status": "verified"` onto `proof.value.primary` and ran `argentc genesis verify` with `--require-argent` and `--source`. Exit 0. Stdout included `source correspondence matches the primary app and dependency artifact IDs`. The bot-side review ran the same shape of probe and recorded exit 0 in its `logs/P2-cli-annotated-package.log`.
- **Verdict:** should-fix
- **Inconsistency:** Bootstraps reject a smuggled `claimed_covenant_id`. The proof objects, and the embedded artifact, do not reject a smuggled annotation. Setting `deny_unknown_fields` on the six proof structs would still leave the artifact annotation in place.
- **Proposed solution:** Reject unknown fields on the six proof structs and through the `Artifact` tree, and add a JSON test for both an extra output field and an extra artifact field. Until that lands, an explorer should show `to_json` of the parsed package, not the publisher's raw bytes. The Silverscript ABI types still need their own pass.
- **Alternative:** Document that only the typed parse is authoritative. Weaker, because `--source` already prints a line that reads like an endorsement while the raw file can say `verified`.
- **Sources:** the structs named above; `crates/argent-artifact/src/lib.rs` `Artifact`; `package/tests.rs`; this desk's probe; [covenant-genesis-proof-audit-2026-10-02-review](https://github.com/STP-KAS/covenant-genesis-proof-audit-2026-10-02-review) `8a2cea5a`.

## F3 — followups.md still assigns the finished plan

- **ID:** F3
- **What:** Commit `9592dd99` deleted the implementation-sequence section from `docs/genesis-proof-tooling.md` (102 lines). That commit did not edit `docs/followups.md`. The pull diff against `b312ded` did. The "Launch proofs" item there still says "Implement the layered composition and verification plan" and includes the source dependency closure in that sentence.
- **Why it matters:** A reviewer can think the three layers are still unimplemented, or that source collection already shipped. The guide says a later source package is separate, and the CLI says source correspondence was not checked unless `--source` is passed.
- **How you checked:** `git show 9592dd99 -- docs/genesis-proof-tooling.md` and `git diff b312ded..HEAD -- docs/followups.md`. Read the current follow-up paragraph and the guide sections "Source verification and dependencies" and "Command-line tools".
- **Verdict:** should-fix
- **Inconsistency:** The guide describes code that is in the tree. The follow-up still describes that work as future, and it bundles the unfinished source-package format with the finished layers.
- **Proposed solution:** Leave a follow-up only for the portable source package and for Silverscript source comparison. Say the consensus, Sil, and Argent artifact layers and the CLI are in this pull.
- **Alternative:** Delete the launch-proof follow-up and point at the guide. That hides the remaining source-package work.
- **Sources:** `docs/followups.md` lines 157–164 at the head; the deleted sequence in `9592dd99`.

## F4 — Compose prints an unlabeled id

- **ID:** F4
- **What:** `argentc genesis compose` prints `covenant ID: {covenant_id}`. The pull body says that line is the publisher's claim and must not be the recipient's reference. The process output does not say "publisher claim".
- **Why it matters:** The id is determined by the preimage. Printing it is useful. Copying it into `--covenant-id` on the same machine checks the file against itself.
- **How you checked:** `src/cli/genesis.rs` lines 111–112. The fixture compose on this desk printed `covenant ID: 656c9d1c4d30b77b2418ed4ad1421315eef55fcf852393bc09183b95983a9c48`. Verify against a zero id failed and named both ids. Verify does not read the claim out of the file and use it as the expected id.
- **Verdict:** nit
- **Inconsistency:** The pull body labels the line. The CLI does not.
- **Proposed solution:** print `publisher claim: ...` and keep the existing sentence that the recipient supplies their own id.
- **Alternative:** leave it. The verify command already requires `--covenant-id`.
- **Sources:** `src/cli/genesis.rs`; `VECTORS.md`.

## F5 — The three layers derive downward

- **ID:** F5
- **What:** Argent `compose` materializes authored state with `TxBuilder::materialize_actor_state`, builds one `SilGenesisProof` from the primary ABI, and that layer builds a `ConsensusGenesisProof`. Silverscript `materialize_outputs` calls `materialize_redeem_script` and then `pay_to_script_hash_script`. Neither higher layer stores a second copy of the hash.
- **Why it matters:** Cached lower proofs can disagree with the data the verifier reruns.
- **How you checked:** `ag.rs` `compose` and `sil_proof`; `sil.rs` `materialize_outputs`; `crates/argent-runtime/src/script.rs` `materialize_redeem_script`; `package.rs` comments that higher layers do not store cached lower proofs. Tests `context_bootstrap_round_trip_matches_launch_and_first_spend_with_routes_and_expansions` and the Sil independent-ABI test passed in this run.
- **Verdict:** holds
- **Inconsistency:** none found. The Argent layer uses only the primary app's ABI. Dependency artifacts are checked by `TxBuilder::from_bundle` and are stored on the package. They do not become genesis actors. That matches the guide.
- **Proposed solution:** none.
- **Alternative:** none.
- **Sources:** `ag.rs`, `sil.rs`, `script.rs`, `docs/genesis-proof-tooling.md`.

## F6 — Node order matches the proof's strict indices

- **ID:** F6
- **What:** The proof rejects `current <= previous`. Consensus recomputation is `CovenantsContext` in `crypto/txscript/src/covenants.rs`: each genesis group collects output indices in scan order, then calls the same `covenant_id`, and returns `WrongGenesisCovenantId` on mismatch. `Transaction::populate_genesis_covenants` is the builder helper the unit test uses. It requires `is_sorted` and then rejects a repeated index via `seen_outs`. It is not the block validator.
- **Why it matters:** A proof that demanded a different order than consensus would reject real genesis groups or accept impossible ones.
- **How you checked:** `covenants.rs` and `consensus/core/src/tx.rs` `populate_genesis_covenants` at `a41a333b`. KIP-20 section 4.3 requires strictly increasing output indices. The bot review names the validator call in `tx_validation_in_utxo_context.rs`. This desk did not reopen that call site. The two functions above are enough for the order conclusion.
- **Verdict:** holds
- **Inconsistency:** `is_sorted` allows equals. The following disjointness check rejects them. The sets of index lists that survive are the strictly increasing ones. The proof reports the failure one step earlier.
- **Proposed solution:** none.
- **Alternative:** none.
- **Sources:** `tx.rs`, `covenants.rs`, KIP-20 section 4.3, `preimage.rs`.

## F7 — Issue 57's four rules, as far as this pull goes

- **ID:** F7
- **What:** Open issue [argent#57](https://github.com/argent-lang/argent/issues/57) (2 Sep 2026, 0 comments) asks for derivation-forward checks, a bound program, an explicit "what this does not prove", and no required launch transaction.
- **Why it matters:** This is the only other genesis-proof issue in the repo. The pull does not mention it.
- **How you checked:** The issue body. The pull's `verify` recomputes then compares. `--source` compares artifact ids from `computed_id_hex` (`argent/artifact/v1`, with `id`, `root`, and `modules` cleared). The CLI prints the layer it checked and whether source was checked. The package has no full transaction. The consensus layer does not name a template. The Sil layer carries ABI units and `check_consistency` on each ABI.
- **Verdict:** nit that the issue is not linked. Rules 1, 3, and 4 are met. Rule 2, bind the program, is met on the Sil and Argent layers. A consensus-layer package has no template or artifact id, and plain `verify` accepts it. That is the lowest layer by design. The CLI prints that scope.
- **Inconsistency:** The issue asks for the bounds "in the format". The bounds are in the guide, the pull body, and the CLI stdout. They are not a field in the JSON.
- **Proposed solution:** Mention #57 in the pull body. Keep the bounds in the CLI output.
- **Alternative:** Add an unhashed `limits` string to the envelope. Easy to drift from the code. Not worth a schema change.
- **Sources:** issue 57; `src/cli/genesis.rs` `verify`; `crates/argent-artifact/src/lib.rs` `computed_id_hex`.

## F8 — Security of the id

- **ID:** F8
- **What:** The id changes when the outpoint, the outpoint index, the output count, an output index, a value, a script version, or script bytes change. `check_consistency` fails if the stored claim does not match the recompute. `verify` then fails if that claim is not the caller's expected id. Omitting an output changes the length prefix and the body.
- **Why it matters:** The post's trust story depends on the publisher not being able to show a different id for the same launch, or the same id for a different launch.
- **How you checked:** `preimage.rs` tests `every_consensus_preimage_field_affects_the_claim` and `proof_checks_its_claim_before_the_external_id`. `package/tests.rs` replaces the claim and also builds a new consistent claim for a mutated value; the new claim fails the original id. CLI test `verify_rejects_wrong_ids_changed_states_and_changed_claims` passed. The authorizing input index is not in the preimage. The outpoint of that input is. Two different outpoints do not produce the same id under this hash. JSON text is not an input to the hash.
- **Verdict:** holds
- **Inconsistency:** A publisher chooses the preimage, and the id follows. They do not get to choose an id that verifies against someone else's UTXO id. The tool does not itself fetch the UTXO.
- **Proposed solution:** none beyond F2.
- **Alternative:** none.
- **Sources:** `preimage.rs`, `package/tests.rs`, KIP-20 section 3.2, `VECTORS.md`.

## F9 — DOTK is not this package, and its binding does recompute

- **ID:** F9
- **What:** `supertypo/dotk-indexer` tip `17ca993bec66` has `genesis/mainnet.json` and `genesis/testnet-10.json`. The tree has no `.sil` and no `.ag`. `genesisBinding.authorizedOutputs` has one object: index 0, value 100000000 sompi, script version 0, a 35-byte script public key, a 6342-byte redeem script, and a 66-byte state. That redeem script equals `gapAbi` contract `DotkGap` bytecode. The state span `{offset: 1, len: 66}` equals the state bytes. The script public key is `aa20 || BLAKE2b-256(redeem script) || 87`. The deed template hash bytes occur inside the gap script at offsets 5604 and 5851. The deed bytecode is 3220 bytes and is not the genesis redeem script.
- **Why it matters:** The post calls this manifest an early example of the deployment process and says the author is not sure the Sil contracts are public. supertypo replied "They will be very soon!" ([2106047257867079683](https://x.com/supertypo_kas/status/2106047257867079683)).
- **How you checked:** Git tree `17ca993bec66` (not truncated). The manifest was parsed for shape and compared in Python. The covenant-id recompute is in `VECTORS.md`. It matches `registryCovenantId`. This was not a node RPC, and the file was not passed to `argentc`.
- **Verdict:** fails as a stranger-re-verifiable Argent or Silverscript genesis proof. The consensus preimage of that one output is public and matches the registry id.
- **Inconsistency:** The post groups this file with the pull. The file's shape is a version-6 indexer manifest. The pull's envelope is `schema_version` 1 and `proof.kind` of `consensus`, `sil`, or `argent`. "Very soon" is not a publication of the `.sil` text.
- **Proposed solution:** none in this pull. A later DOTK package can be a real `GenesisProofPackage` once the sources exist. Until then an explorer can recompute this one output and must say the source was not published.
- **Alternative:** treat the ABI JSON plus the binding as a Sil proof. The state in the binding is raw bytes, not the tagged `ArtifactValue` map `argentc` requires, and the envelope is different. An adapter would be a new program, not a claim that verify already accepts the file.
- **Sources:** `genesis/mainnet.json` at `17ca993bec66`; the post and the reply; `VECTORS.md`.

## F10 — KCC-23 stays outside the package

- **ID:** F10
- **What:** [kaspanet/kccs#26](https://github.com/kaspanet/kccs/pull/26) "Add KCC-23: MJ (Metadata JSON)", head `d51721ad0ac5fa43679d24dc77aeef4e48da8d0a`, is open and not merged. `kcc-0023.md` says `Status: Draft`. It binds a version-1 preparation payload to a covenant id because the genesis hash commits to the spent outpoint and the transaction id commits to the payload. Verification is optional and needs both transactions.
- **Why it matters:** A Discord note supplied with the audit request asked whether Argent should later verify KCC-23 inside the tool or leave it external. That note was not re-fetched. The documents do not answer it.
- **How you checked:** The pull request body and `kcc-0023.md` at `d51721ad`. The Argent package has no preparation transaction and the genesis crate has no node client. The KCC-23 binding vector's covenant id matches the KIP-20 layout (see `VECTORS.md`). That shows the hash, not that Argent implements KCC-23.
- **Verdict:** holds as a recommendation: leave KCC-23 outside `schema_version` 1.
- **Inconsistency:** KCC-23 calls its two transactions a launch proof. This pull uses the same words for a different file. They share step "recompute the covenant id". They do not share a schema.
- **Proposed solution:** Do not parse MJ JSON in `argent-genesis` while #26 is Draft. An explorer that wants metadata follows `authorizing_outpoint` and applies KCC-23 on its own. A later optional checker can take the two transactions #26 already specifies.
- **Alternative:** Embed the preparation payload in the Argent package now. That freezes a Draft codec into a proof schema and mixes a metadata failure with a covenant-id failure.
- **Sources:** `kcc-0023.md`; kccs#26; `package.rs` (no payload field).

## F11 — silverc can take the lower layers later

- **ID:** F11
- **What:** Commit `0c70d461ab70f05bb0367c3e13b3bfc85f0e6ba4` ("extract genesis proofs into argent-genesis") moves the proof API out of the compiler crate. `argent-genesis` still depends on `argent-runtime`, `argent-artifact`, `silverscript-abi`, and kaspa. `silverc` is `silverscript-lang/src/bin/silverc.rs` in kaspanet/silverscript `3ed973335b59269293564805cc2c58a14595ec03` (v1.0.0). It compiles `.sil` to ABI JSON. The consensus proof module needs only `kaspa-consensus-core` plus serde. The Sil proof's script step is `materialize_redeem_script`, about twenty lines over `silverscript_abi::encode_runtime_state_script`.
- **Why it matters:** The audit request asks whether the lower layers and the sil-abi API can live in `silverc`. sil-abi already lives in silverscript. The Argent layer needs artifact plans and route derivation.
- **Verdict:** holds as a recommendation. Do not block #66 on a move.
- **Inconsistency:** The crate split is real and is not a `silverc` command. A reader of `0c70d46` can think the move already happened.
- **Proposed solution:** After this schema has been reviewed, a `silverc` subcommand can verify a consensus or Sil package by calling the same kaspa function and the existing ABI encoder. The Argent layer stays in Argent.
- **Alternative:** Split the package enum in this pull. That churns a schema nobody has reviewed.
- **Sources:** `0c70d46`; `crates/argent-genesis/Cargo.toml`; silverscript `Cargo.toml` and `silverc.rs` path at `3ed97333`.

## F12 — Ready for review, not the finished process

- **ID:** F12
- **What:** GitHub on 2 Oct 2026: `state` open, `draft` false, 12 commits, 22 files, assignees empty, requested reviewers empty, labels empty. The supplied Discord card called the same work "Genesis proof tooling [DRAFT]" and "wip", and a message on that card said it was kind of ready. Discord was not opened in this pass. The card text and the GitHub flag disagree.
- **Why it matters:** A reviewer who trusts the card will wait. A reviewer who trusts GitHub will start. Neither state means the post's ecosystem expectation is already met.
- **How you checked:** `gh api repos/argent-lang/argent/pulls/66`. The commit list in the clone matches the ten commits named in the request, plus `554f221c34b7` (clap) and `9592dd99` (guide). Discussions on argent-lang/argent return HTTP 410. Issue search for "genesis proof" returned this pull and #57 only.
- **Verdict:** the code is reviewable. It is not the expected deployment process.
- **Inconsistency:** Discord card versus `draft: false`. Recorded in `INCONSISTENCIES.md`. The in-script spawn preimage in `emitter.rs` is a different surface and was not changed by this diff. It hardcodes a version-0, 35-byte pay-to-script-hash and hashes spawn outputs in declaration order. This proof does not call it.
- **Proposed solution:** Leave the GitHub flag. The author can say on the pull that the Discord card is stale. This desk does not post that.
- **Alternative:** Convert the pull back to draft until a reviewer is assigned. That matches the card and hides a diff that already has usage, tests, and a passing local run.
- **Sources:** GitHub pull JSON; `git log b312ded..HEAD`; `git diff --stat`; `emitter.rs` lines 771–845 not in the 22-file diff.

## What an explorer can show

Without a published package, show the covenant id from the UTXO and the output script. Do not show a contract, a state, or a source.

With a package from this pull, rerun the layer the file claims, against the id taken from the UTXO the explorer selected. Say which layer ran. Say that source was not checked unless a recompile compared artifact ids. Do not say the transaction is included, the output is unspent, the signature was valid, or the program is safe. Continuation rules are the script that was committed, reviewed separately. They are not a trace inside this package.

With the DOTK manifest, an explorer can show that one mainnet genesis output recomputes the published registry id and that the redeem script equals the published gap bytecode. It cannot show a Silverscript source audit. It should not call the file an Argent genesis verify package.

## What must be fixed before this is the expected process

1. Someone has to review the pull. Nobody is assigned.
2. The default story has to stay "script and state at the selected layer", not "source verified". `--source` is the source check, and it compares artifact ids, not a second independent bytecode hash.
3. `docs/followups.md` has to stop describing the finished layers as work still to do (F3).
4. Unknown JSON fields should be rejected on the proof structs and on the embedded artifact, or explorers should render the parsed package rather than the raw file (F2). A field planted on the artifact still passes `genesis verify --require-argent --source`.
5. A project that wants this tool, DOTK included, has to publish this envelope or publish a stated adapter. The manifest is not that envelope (F9).

## What a deployer must not claim yet

- That Kaspa consensus requires this file. It does not. KIP-20 requires the id, not the publication.
- That a green `genesis verify` audited the source, unless `--source` was run and the compiler is one the verifier trusts.
- That the check proved inclusion, unspentness, or the genesis signature.
- That the application logic or the continuation rules are safe.
- That KCC-23 metadata was verified. This tool does not read it.
- That the DOTK manifest has been through `argentc genesis verify`. It has not. The `.sil` files are not public at tip `17ca993bec66`.
