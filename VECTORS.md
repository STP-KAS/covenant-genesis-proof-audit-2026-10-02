# Vectors

Desk: Windows, rustc 1.97.1, cargo 1.97.1. Clone: `C:\Users\Remco\Documents\kaspa\argent-genesis-proof`, branch `genesis-proof-tooling`, HEAD `9592dd996d2503eb166335d6da92548de193877f`. No mainnet transaction was built or sent. No node was restarted.

## V1 — argent-genesis unit tests

Command:

```text
cargo test --offline -p argent-genesis --lib -- --test-threads=8
```

Result: `test result: ok. 15 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.00s`. Exit 0.

Those 15 cover the consensus preimage against `TxBuilder::populate_genesis_covenants`, empty and unordered indices, Sil ABI separation, package round trips, and unknown envelope fields.

## V2 — compiler lib and genesis CLI integration tests

The first `cargo test --offline` failed because `cc` v1.2.66 was not in the local cache (exit 101). The online rerun compiled rusty-kaspa `a41a333b` and the workspace.

Command:

```text
cargo test --test genesis_cli --lib -- --test-threads=8
```

Results:

- lib: `test result: ok. 430 passed; 0 failed`. Includes `builder::tests::genesis_proof` (7 tests), among them the launch-context round trip and the rejection of caller-supplied route fields.
- `tests/genesis_cli.rs`: `test result: ok. 10 passed; 0 failed`.

Exit 0. This is not the author's "543 tests, doctests, fmt, clippy, and regeneration". Those were not re-run. `check.sh` was not run.

## V3 — compose and verify the documented fixture

Command:

```text
cargo run --offline --quiet -- genesis compose tests/fixtures/emit/capsule_route_context/app.ag --bootstrap tests/fixtures/genesis_cli/expanded.json --out C:\Users\Remco\AppData\Local\Temp\covenant-audit\asset-genesis-proof.json
```

Stdout:

```text
wrote C:\Users\Remco\AppData\Local\Temp\covenant-audit\asset-genesis-proof.json
covenant ID: 656c9d1c4d30b77b2418ed4ad1421315eef55fcf852393bc09183b95983a9c48
```

Verify with `--require-argent` and `--source` of the same app:

```text
covenant ID matches: 656c9d1c4d30b77b2418ed4ad1421315eef55fcf852393bc09183b95983a9c48
checked: Argent artifacts, authored states, and derived runtime state
source correspondence matches the primary app and dependency artifact IDs
```

Exit 0.

Verify of the same file with `--covenant-id 0000…0000` (64 zeros) and `--require-argent`:

```text
argentc: ...\asset-genesis-proof.json: genesis proof produces covenant ID 656c9d1c4d30b77b2418ed4ad1421315eef55fcf852393bc09183b95983a9c48, expected 0000000000000000000000000000000000000000000000000000000000000000
```

Exit 1. The zero id is not accepted.

The proof file was left in the temp directory and is not part of this repo.

## V4 — KIP-20 layout against the KCC-23 vector

Independent of the Argent crate. Python `hashlib.blake2b(digest_size=32, key=b"CovenantID")`, then little-endian `u32` outpoint index, little-endian `u64` output count, and for the one output little-endian `u32` index, `u64` value, `u16` version, `u64` script length, and the script bytes. No byte reversal.

Inputs from `kcc-0023.md` at kccs commit `d51721ad0ac5fa43679d24dc77aeef4e48da8d0a`:

- preparation transaction id `206a0c31dbe45384b86de451a177fd7c8e986d278f2a86724d941937443113ef`, spent at index 0
- one genesis output, index 0, value 90000000 sompi, script version 0, script bytes `51`

Computed covenant id: `c86366cec738e9a1578b2d871ee493dcaabfd79156810f13f3b62429859e394e`

The KCC prints the same id. Reversing the transaction id or the digest does not match. This Python hasher was not linked against `kaspa_hashes`. The KCC text says its vector was produced with the pinned rusty-kaspa rules. The match says this layout and that vector agree.

## V5 — DOTK mainnet binding

Manifest: `https://github.com/supertypo/dotk-indexer/blob/17ca993bec66/genesis/mainnet.json` (blob sha `99a7679242ebf3816d0e656f67488ad7e36999a9`, 64711 bytes).

Same Python hasher as V4.

- authorizing outpoint `e077087a4761098dcb55a953057b4a92aadf0f834c7df85f53c8bae8634d5d10` index 0
- one output, index 0, value 100000000, script version 0, script public key 35 bytes

Computed id: `ee2128c03dfac7f6d74734bb3c879bd999434c47a55945b8a6daae2a1e4a21de`

That is `registryCovenantId`. Reversed interpretations do not match.

Further byte checks on that file, still local, still not a node:

- redeem script length 6342, equal to `gapAbi.contracts.DotkGap.compiled.bytecode`
- state span offset 1 length 66, equal to the binding's `state`
- script public key equals `aa 20 || BLAKE2b-256(redeem script) || 87` using unkeyed BLAKE2b
- deed template hash `238a8d0a5af1ea136d50dd49973487929b8e713a84f1bd1650e97776b9a3f5a0` occurs in the gap script at offset 5604
- deed bytecode length 3220, not equal to the redeem script
- published `gapTemplateHash` equals the gap ABI `template_hash` bytes

`argentc` was not asked to parse this file. It is not a `GenesisProofPackage`.

## V6 — not run

Full `cargo test --workspace`, doctests, `cargo fmt --check`, `cargo clippy --workspace --all-targets -- -D warnings`, and `check.sh --regen-examples` were not run. No Testnet-10 RPC was required. The fixture compose does not need a node.
