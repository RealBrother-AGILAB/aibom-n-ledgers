# AIBOM-N ledgers — public models, release PUB1e

Signed slot-level ledgers for 6 public models and 5 official quantized releases. A ledger records a fingerprint for
every FFN neuron, attention head, KV group, MoE expert neuron and router row of a model. With the ledger and the
model you can check that a checkpoint is bit-for-bit the one that was signed and, if not, which neurons differ.

Publisher: RealBrother Inc. / AGI Lab (주식회사 리얼브라더 / AGI연구실)

This release replaces PUB1. Ten ledgers were re-issued with aibom-n 0.2.0.dev14. These ledgers add a canonical
sketch, which does not change when per-channel scales are folded into the norm weights. They also record whether the
model ties its output head to the input embedding. As a result, the official AWQ and GGUF releases are now
recognised as requantized copies of their master.

> **Signed with the company's operating key since 2026-12-18.** The preview (`pub1e-preview`) was signed with a
> provisional key, which is now retired. Only the signed manifests and the log proofs changed. Every
> `ledger.parquet` and `components.json` is byte-for-byte the file from the preview.
> - operating issuer key (Ed25519), the one to trust: `24b60f0b9bb4d496dc3ca798cbb20fa2ad6c61b186cb02d3fe3835b088fbed81`
> - transparency log operator key (Ed25519): `f208e053f820c69fc469bb0b9466b6946b099a3580ba7eeaf80a6d7ec9895e99`
> - retired provisional issuer key: `bd8c17c2348d965754c66044a80d9f85f6ab2e2ddc4b800bc4a3a0d0d5b61bfd`
>
> `keys/key_rotation_20261218.json` records the change. It lists the old and new manifest hash of all 11 ledgers and is
> signed by both the old and the new key.
>
> The ledgers are entered in our own RFC 6962 transparency log (`log/`, 32 entries: the 11 PUB1 ledgers, the 10
> re-issued ones, and the 11 re-signed ones). They are not in the public Sigstore Rekor log.

## Repository layout

| Path | What it holds |
| --- | --- |
| `ledgers/<ID>.aibom/` | One signed package per model: `manifest.json` (signed), `ledger.parquet` (one row per slot), `components.json` (non-weight parts), `transparency.json` (log inclusion proof) |
| `log/` | The transparency log: `entries.jsonl` (one leaf per issuance) and `sth.json` (signed tree head) |
| `keys/` | Public keys only (operating issuer, log operator, retired provisional issuer) and the signed key-rotation statement |
| `reports/internal/`, `reports/reproduction/` | `aibom-n verify` and `log-verify` outputs, in the issuing environment and in a fresh one |
| `reports/operating_key/` | Checks of the re-signed ledgers: key rotation, log inclusion of all 11, and one model against its ledger |
| `reports/cyclonedx/` | CycloneDX 1.6 and 1.7 exports of every ledger |
| `REPRODUCE_ko.md` | Step-by-step reproduction (Korean) with every model commit |

**One file is a release asset, not in git.** `ledgers/M4.aibom/ledger.parquet` (gpt-oss-20b, 153 MB) is larger than
GitHub's 100 MiB file limit. Download `M4.ledger.parquet` from the release `pub1e`, save it as
`ledgers/M4.aibom/ledger.parquet`, and check it before use:

```
sha256: a9a3e3aae96355c2d453a9f883f91b8a7689f58534e3104bfd545c25bc6cb0f7
```

The same hash is pinned in the signed `ledgers/M4.aibom/manifest.json`, so `aibom-n verify` rejects any other file.
The release also carries the whole bundle as one zip.

## Contents

| ID | Model (commit) | Compared slots | Ledger | Issued with |
| --- | --- | --- | --- | --- |
| M1 | Qwen/Qwen2.5-1.5B-Instruct@989aa7980e | 251,330 | 17.4 MB | dev14 |
| M2 | Qwen/Qwen3-0.6B@c1899de289 | 86,803 | 6.0 MB | dev14 |
| M3 | HuggingFaceTB/SmolLM2-135M@93efa2f097 | 46,502 | 3.2 MB | dev14 |
| M4 | openai/gpt-oss-20b@6cee5e81ee | 2,215,179 | 153.2 MB | dev14 |
| M5 | ibm-granite/granite-3.1-3b-a800m-base@d4dd87aa3a | 1,186 | 0.1 MB | dev12 (PUB1, kept) |
| M6 | allenai/OLMoE-1B-7B-0924@6d84c48581 | 1,050,179 | 71.8 MB | dev14 |
| D1 | Qwen/Qwen2.5-1.5B-Instruct-AWQ@3ecffa0ceb | 251,330 | 17.7 MB | dev14 |
| D2 | Qwen/Qwen2.5-1.5B-Instruct-GPTQ-Int4@4f5a0e3100 | 251,330 | 17.7 MB | dev14 |
| D3 | Qwen/Qwen2.5-1.5B-Instruct-GPTQ-Int8@a4d4d71314 | 251,330 | 17.7 MB | dev14 |
| D4 | Qwen/Qwen2.5-1.5B-Instruct-GGUF@91cad51170:q4_k_m | 251,330 | 17.7 MB | dev14 |
| D5 | Qwen/Qwen3-0.6B-FP8@e5be080333 | 86,803 | 6.1 MB | dev14 |

Derived releases (D1–D5) carry a `--derived-from` link to their master ledger. Each ledger is about 1.77× the size of
its PUB1 ledger, because of the canonical sketch column.

## Results

Each check was run twice: once in the issuing environment, and once in a fresh virtual environment with only the
public aibom-n build installed (`reports/reproduction/`).

These runs used aibom-n builds older than 0.2.0.dev30. From dev30, `verify` also compares each slot of a copy stored
in another precision with the other slots of the same kind in the same layer
([release notes](https://github.com/RealBrother-AGILAB/aibom-n/releases/tag/v0.2.0.dev30)). This affects the checks of D1–D5 against their
masters, which have not been re-run with dev30. Checks of a model against its own ledger are not affected.

| Check | Result (fresh environment) |
| --- | --- |
| Masters M1–M4, M6 against their own ledgers | EXACT, every compared slot bit-exact |
| D1 AWQ against M1 | REQUANTIZED, 0 mismatched, 0 extra (129,397 slots match only in canonical form; the stored output head is recognised as a copy of the tied head) |
| D2 GPTQ-Int4, D3 GPTQ-Int8 against M1 | REQUANTIZED, 0 mismatched |
| D4 GGUF q4_k_m against M1 | REQUANTIZED, 0 mismatched, 0 extra (132,160 slots match only in canonical form; the tie flag comes from the master ledger, because GGUF does not carry it) |
| D5 FP8 against M2 | REQUANTIZED, 0 mismatched |
| Each release against its own ledger | EXACT |
| Transparency log inclusion of the preview ledgers; signed tree head of size 21 | OK, single issuer per origin |

These runs used the preview ledgers, signed with the provisional key. After re-signing we checked the following with
aibom-n 0.2.0.dev23 on Windows (`reports/operating_key/`):

| Check | Result |
| --- | --- |
| All 11 packages: operating-key signature and file hashes | OK |
| Key-rotation statement | OK, signed by both keys |
| Transparency log inclusion, all 11 ledgers; signed tree head of size 32 | OK, issuer change covered by the rotation statement |
| M3 (SmolLM2-135M) against its re-signed ledger | EXACT, 46,502 of 46,502 slots bit-exact |

The other models were not run again, because their ledger data did not change.

In the issuing environment, the gpt-oss-20b check ran out of memory (7 GB machine). The fresh-environment check
finished with dev14 at a peak of 6.17 GB. With dev15, which frees each matrix sooner, the peak is 4.83 GB and the
verdict is the same (`reports/reproduction/verify_M4_dev15.json`). Use dev15 or later on machines with less than 8 GB.

## Known limitations

- **Granite (M5) is the PUB1 ledger, recorded per tensor rather than per neuron.** Its weights were not kept, so it
  was not re-issued. Its log entry still verifies. aibom-n does not yet split GraniteMoE's fused expert tensors into
  neuron slots.
- **A canonical match is weaker evidence than a plain match.** On an unrelated model, 43 of 46,502 slots (0.09%)
  matched only in canonical form. The verdict was still UNRELATED.
- EXACT shows that a checkpoint is the one the issuer signed. It does not show that the model is safe.
- No skill cards in this release.
- Keyed sketch values and seeds are held by the issuer and are not published.

## How to verify

```
python3 -m venv venv && venv/bin/pip install https://github.com/RealBrother-AGILAB/aibom-n/releases/download/v0.2.0.dev30/aibom_n-0.2.0.dev30-py3-none-any.whl
#   or from a clone of the code repository: venv/bin/pip install ./aibom-n   (0.2.0.dev30 or later)
huggingface-cli download Qwen/Qwen2.5-1.5B-Instruct --revision 989aa7980e4cf806f80c7fef2b1adb7bc71aa306 --local-dir models/M1
venv/bin/aibom-n verify models/M1 ledgers/M1.aibom --pubkey 24b60f0b9bb4d496dc3ca798cbb20fa2ad6c61b186cb02d3fe3835b088fbed81
venv/bin/aibom-n log-verify ledgers/M1.aibom --log-pubkey f208e053f820c69fc469bb0b9466b6946b099a3580ba7eeaf80a6d7ec9895e99 --log log --rotation keys/key_rotation_20261218.json
venv/bin/aibom-n rotation-verify keys/key_rotation_20261218.json
```

What you should see:

- For a master: `verdict EXACT` with the compared and bit-exact counts equal.
- For the log: `log OK` and two issuers for the origin, with the change covered by the key-rotation statement.
- For a derived release: verify it against its master ledger (`REQUANTIZED` expected for all of D1–D5) and against its
  own ledger (`EXACT` expected).
- For the GGUF: pass the `.gguf` file path instead of a folder.

The log commits to the exact bytes of each `manifest.json`. Do not reformat these files or convert their line endings;
`.gitattributes` keeps git from doing so.

Commits for all 11 models are in `REPRODUCE_ko.md` and in each ledger's manifest.

## CycloneDX

`reports/cyclonedx/` holds a CycloneDX export of every ledger, in 1.6 (`<ID>.cdx.json`) and 1.7 (`<ID>.cdx-1.7.json`).
Both pass the official JSON schemas. They were written by aibom-n 0.2.0.dev23 (`aibom-n export <ledger> --spec-version 1.7
--base-url <published folder>`). For M4, the link to `ledger.parquet` was changed to point to the release asset.
Property names use the `aibom-n` namespace, defined in `docs/taxonomy/aibom-n.md` in aibom-n. Its registration in the
CycloneDX property taxonomy is proposed in [CycloneDX/cyclonedx-property-taxonomy#233](https://github.com/CycloneDX/cyclonedx-property-taxonomy/pull/233).

## Licence and citation

Ledger data and reports in this repository: CC-BY-4.0 (`LICENSE`). Credit: "AIBOM-N ledgers, RealBrother Inc. / AGI
Lab". aibom-n code: Apache-2.0, in its own repository. The models themselves are not included; each is under its own
licence (all Apache-2.0 here). See `CITATION.cff`.

Security reports: realbrother24@naver.com (subject "aibom-n security").
