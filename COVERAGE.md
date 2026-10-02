# Coverage

Pass window: 2026-10-02, about 18:00–20:25 Europe/Brussels. Times below are when this pass opened the source, not the upstream timestamp. "I already know this" was not used as a source. The DOTK indexer was read again at tip `17ca993bec66` rather than from an earlier desk note.

| When (CEST) | URL or path | Note |
| --- | --- | --- |
| 18:05 | https://github.com/argent-lang/argent/pull/66 | Open, draft false, head `9592dd99`, mergeable, blocked, 0 comments, 0 reviews, 0 assignees. Body read, including the four usage sections. |
| 18:10 | local clone `Documents/kaspa/argent-genesis-proof` @ `9592dd99` | `git log b312ded..HEAD` is 12 commits. Diff stat 22 files, +3231/−97. |
| 18:15 | `crates/argent-genesis/src/preimage.rs`, `sil.rs`, `ag.rs`, `package.rs`, `lib.rs` | Lowest layer calls consensus `covenant_id`. Higher layers derive. |
| 18:20 | `src/cli/genesis.rs`, `docs/genesis-proof-tooling.md` | Compose and verify behavior, including the unlabeled printed id. |
| 18:30 | `git show 9592dd99` | Removes the implementation sequence from the guide. 102 lines. |
| 18:35 | https://github.com/kaspanet/kips/blob/master/kip-0020.md (saved copy of the Active text) | Section 3.2 little-endian layout. Section 4.3 grouped validation. Status Active. |
| 18:40 | rusty-kaspa `a41a333b` `consensus/core/src/hashing/covenant_id.rs` | Blob `48d8bcc…`, same blob at v2.1.0 `01b532e8`. |
| 18:42 | same rev `consensus/core/src/hashing/mod.rs` | `write_len` and `write_var_bytes` are u64 little-endian lengths. |
| 18:44 | same rev `crypto/hashes/src/hashers.rs` and `lib.rs` | `CovenantID` keyed BLAKE2b-256. `Hash` hex does not reverse. |
| 18:50 | same rev `consensus/core/src/tx.rs` `populate_genesis_covenants` | Sorted indices, then disjointness, then `covenant_id`. |
| 18:55 | same rev `crypto/txscript/src/covenants.rs` | Genesis groups hashed in scan order. `WrongGenesisCovenantId`. |
| 19:05 | `crates/argent-runtime/src/script.rs`, `lib.rs` genesis helpers | Shared redeem-script materializer. |
| 19:10 | `crates/argent-artifact/src/lib.rs` `computed_id_hex` | Artifact id domain `argent/artifact/v1`. |
| 19:15 | `docs/followups.md`, `tests/genesis_cli.rs`, `src/builder/tests/genesis_proof.rs`, `package/tests.rs` | Stale follow-up. Tests named and later executed. |
| 19:20 | `src/compiler/codegen/emitter.rs` lines 771–845 | In-script spawn preimage. Not in the pull diff. |
| 19:30 | https://x.com/michaelsuttonil/status/2106033659698450492 | Post and replies, including supertypo `2106047257867079683`. t.co target is the mainnet manifest. |
| 19:40 | quote search `quoted_tweet_id:2106033659698450492` | Three Latest quotes read (`2106044491853353465`, `2106042689523228904`, `2106040367669776707`). Cheers and a paraphrase. Not used as evidence. The post's quote count was 4; one quote was not in this page. |
| 19:50 | https://github.com/kaspanet/kccs/pull/26 and `kcc-0023.md` @ `d51721ad` | Draft. Open. Not merged. Binding rules and the conformance id. |
| 20:00 | https://github.com/kaspanet/silverscript @ `3ed97333` | Workspace crates. `silverc` is `silverscript-lang/src/bin/silverc.rs`. Same rusty-kaspa pin `a41a333b`. |
| 20:05 | https://github.com/argent-lang/argent/issues/57 | Four launch-proof rules. Open. 0 comments. |
| 20:06 | https://api.github.com/repos/argent-lang/argent/discussions | HTTP 410, discussions disabled. |
| 20:08 | https://github.com/supertypo/dotk-indexer/git/trees/17ca993bec66 | Recursive tree. Only `genesis/mainnet.json` and `genesis/testnet-10.json` under genesis. No `.sil`, no `.ag`. Not truncated. |
| 20:12 | mainnet.json contents API, blob `99a76792…` | Shape, binding, ABI equality, local covenant-id recompute. |
| 20:15 | local `cargo test` and `cargo run -- genesis compose/verify` | VECTORS V1–V3. Exit 0 on the good path. Wrong id exit 1. |

Not opened: Discord, Telegram, a Testnet-10 node, the full `check.sh` fmt/clippy/doctest loop, and `pay_to_script_hash_script`'s Rust body. The DOTK script public key was checked as bytes against unkeyed BLAKE2b of the redeem script. Script public keys were not turned into addresses.
