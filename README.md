> **Experimental only. Not a product.**
>
> Do not use wallet integrations on this GitHub. STP remains a clown. [DISCLAIMER.md](DISCLAIMER.md)

# Covenant genesis proof audit, 2 Oct 2026

Public desk note for stp (STP-KAS). Git tag `2026-10-02`. No GitHub release.

## What

This is a read of [argent-lang/argent#66](https://github.com/argent-lang/argent/pull/66), head [`9592dd996d2503eb166335d6da92548de193877f`](https://github.com/argent-lang/argent/commit/9592dd996d2503eb166335d6da92548de193877f) on `genesis-proof-tooling`, against KIP-20, the rusty-kaspa revision that crate compiles, Sutton's post [2106033659698450492](https://x.com/michaelsuttonil/status/2106033659698450492), and the public DOTK manifest.

The pull is open, not draft, not merged. GitHub reported `mergeable: true` and `mergeable_state: blocked` on 2 Oct 2026. There were 0 review comments, 0 reviews, 0 issue comments, and no requested reviewers.

## Why

Sutton asked that every stateful covenant on Kaspa eventually publish a genesis proof, and pointed at DOTK as an early example. The pull is the first Argent implementation of that tooling. It is covenant tooling. It is not a consensus change. KIP-20 already defines how a covenant id is derived.

## How

The sources were read in this pass, then `argentc` at that commit was built and the branch fixtures were run. The KIP-20 byte layout was also recomputed with Python `hashlib.blake2b` against the KCC-23 conformance vector and the DOTK mainnet binding. Details are in `AUDIT.md`, `VECTORS.md`, `COVERAGE.md`, and `INCONSISTENCIES.md`.

A bot-side review of `a97842da` is public at [covenant-genesis-proof-audit-2026-10-02-review](https://github.com/STP-KAS/covenant-genesis-proof-audit-2026-10-02-review). This copy accepts that review on three points: F2 is wider than the first write-up, this note is public, and the vector log no longer contains a local Windows profile path. The covenant-id claim is unchanged. No blockers were added.

## Conclusion

An explorer can honestly show, today, the covenant id carried by a UTXO and the pay-to-script-hash script on that output. From those chain fields alone it cannot show the contract, the initial state, or the source. If a deployer publishes an Argent, Silverscript, or consensus package from this pull, an explorer that reruns the matching verify step against the id it read from the UTXO can show the data that layer actually checks. For DOTK, the public `genesis/mainnet.json` at indexer tip `17ca993bec66` is enough to recompute registry id `ee2128c03dfac7f6d74734bb3c879bd999434c47a55945b8a6daae2a1e4a21de` from one genesis output, and the published redeem script is the published DotkGap bytecode. That file is not an `argentc` proof package, and the `.sil` sources are not in the repo.

Before this pull is the expected deployment process, a reviewer still has to take it (none is assigned), the default verify path must not be described as a source audit, and a live project that wants the Argent tool has to publish this package rather than a neighbouring JSON shape. `docs/followups.md` on the same commit still tells the reader to implement the plan the pull already contains.

A deployer must not claim yet that a passing verify proves application correctness, a trusted compile, inclusion, unspentness, a valid genesis signature, Silverscript source correspondence, or a KCC-23 metadata binding. KCC-23 is kaspanet/kccs#26, status Draft, not a standard. Publishing this proof is not a consensus requirement.

Blockers: 0. The single most important gap is that the post's goal is a link from the covenant id back to source, and the tool's default check does not do that. The pull is reviewable.

## Verdicts

| # | Question | Verdict |
| --- | --- | --- |
| 1 | Does the proof re-derive the consensus covenant id? | holds |
| 2 | Do the three layers derive downward through the existing runtime? | holds |
| 3 | What an explorer can show, and is a social expectation being upgraded into consensus? | holds |
| 4 | Where the Etherscan analogy holds and breaks | fails as an equivalent, holds as a comparison |
| 5 | KCC-23 inside Argent or outside | leave it outside |
| 6 | Can the lower layers live in `silverc`? | feasible later; do not block this pull |
| 7 | Is the DOTK manifest this genesis proof today? | fails |
| 8 | Can the publisher pick the id, drop an output, or swap the script? | holds, with one should-fix on ignored JSON fields |
| 9 | Is the pull reviewable, and is it the finished process? | reviewable; not the finished process |
| 10 | Master-file drift | the open-pull paragraph holds; the "did not recompute" clause is now incomplete |

PR head audited: `9592dd996d2503eb166335d6da92548de193877f`.

---

> **Standard disclaimer.** This GitHub, not the topic above.
>
> Intentions are good; thought process is questionable. STP remains delusional. Si vis pacem, para bellum.
>
> Intern at https://sixpack.wtf/  
> X: https://x.com/StppStp · GitHub: https://github.com/STP-KAS
