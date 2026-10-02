# Master delta

Sourced facts only. Recommendations stay in `AUDIT.md`. Do not copy F2, F3, F4, F10, or F11 onto the board.

Compared with `kaspa-master-file` `origin/main` `99ae9620dd580ff0630cd720f83a0e78de616f4e` (2 Oct 2026). That commit already says #66 is open at `9592dd99`, names the three layers, says verify needs an outside id, says a pass does not prove correctness, a trusted compile, inclusion, unspentness, or a genesis signature, says there are no review comments, and says it is not a tag. It already says the DOTK manifest is not an Argent genesis-verify package and that no `.sil` is in the repo. Do not repeat those sentences.

`origin/build/2026-10-02` was at `9f5d3ca`, behind that main commit. The new sentences belong on `build/2026-10-02` after it contains main's #66 paragraph, not as a second copy of the whole paragraph.

## Add to the Argent cell

The lowest layer calls `kaspa_consensus_core::hashing::covenant_id::covenant_id`. At rusty-kaspa `a41a333b08848f41bf737b72592e463a6011b8ac` the file `consensus/core/src/hashing/covenant_id.rs` is blob `48d8bcc23de775464cf6e7b51db7055508792bea`, the same blob as tag v2.1.0 `01b532e8`. `write_len` and `write_var_bytes` write a little-endian u64 length, which is KIP-20 section 3.2. The hasher is BLAKE2b-256 keyed with `CovenantID`. GitHub marks the pull ready for review (`draft` false). No reviewers are assigned.

Source: the pull head, KIP-20, and those two blobs. This pass.

## Replace in the DOTK cell

Current sentence: "This desk did not recompute the covenant id on a node."

Replacement: "This desk did not recompute the covenant id through a node RPC. A local KIP-20 recompute of `genesisBinding`'s single output (index 0, 100000000 sompi, script version 0, 35-byte script) matches registry `ee2128c03dfac7f6d74734bb3c879bd999434c47a55945b8a6daae2a1e4a21de`. The published redeem script equals the DotkGap bytecode (6342 bytes) and the state span equals the published state. The deed template hash bytes occur inside that gap script. The file is still not an Argent genesis-verify package."

Keep the existing "no `.sil`" sentence. Source: `genesis/mainnet.json` at `17ca993bec66`, local hashlib, this pass. Not a node.

## Do-not-weld

Add only if the cell does not already say it: a local recompute of the DOTK binding is not `argentc genesis verify`.

Do not add a KCC-23 recommendation. Do not add "must review" or "should-fix" wording.

## master.json

Mirror the two cell edits in the existing Argent and DOTK notes. Do not rewrite the file with a JSON dump.

## Leave alone

Pins. The Argent master tip `b312deda`. The "not a tag" sentence. Challenge branches. `master/*`.
