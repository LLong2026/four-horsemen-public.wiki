# Four Horsemen, the public research line

This repository is a record of things that were run: deterministic-machine benchmarks,
preregistrations written before the runs, specifications for the cores under test, long-form
papers and machine-readable receipts. The numbers, the pass conditions and the failures are
left where they landed.

Start with the [README](https://github.com/LLong2026/four-horsemen-public#readme) for the
allowlist the export was built from, then the
[ledger](https://github.com/LLong2026/four-horsemen-public/blob/main/LEDGER.md) for the
continuation log, started 18 November 2026.

## What is in the repository

| Path | Files | What it holds |
|---|---|---|
| `docs/benchmarks/` | 32 | runs, each named for the campaign and the date it ran |
| `docs/preregistrations/` | 102 | pass conditions written before the run, including the ones that later failed |
| `docs/specs/` | 39 | specifications for the cores under test |
| `docs/papers/` | 12 | long-form write-ups |
| `docs/receipts/` | 180 | machine-readable receipts: hashes, verdicts, counts |
| `attest/` | | one night's commitment over a private governance journal: 341 leaf hashes across 41 epochs, no content |
| `llm-guard-30day/` | | daily ledger and harness of a preregistered soak, closing 11 December 2026 |

## Reading a receipt

A receipt names its inputs, the checker version and the verdict. `pass` means the checker found
nothing it could prove wrong. It never means the claim is true. Coverage is bounded by what the
checker can parse, and every preregistration in this repository states that bound for the run it
covers.

## Checking the attestation yourself

    node attest/verify.mjs attest/attestation_20261117.json

Node 18 or newer, no dependencies, no network, no account. It rebuilds every epoch root from the
leaf hashes and the corpus root from the epoch roots, and prints `VERDICT: PASS` only if what it
computes equals what was pinned. Change one hash and it fails naming the epoch; delete one and it
fails on the count.

To check a single record you were shown, ask for its preimage and pass it with `--preimage`. If
the record is in the attested set it says `row included`; alter one field and it says so.

## What is not in here, and why

No application source, no keys, no client data. This is a fresh export produced by allowlist:
only files matching an approved pattern were copied, each was screened before it was added, and
every file that tripped a screen was left out rather than edited.

A receipt missing from `docs/receipts/` is not an accident. It failed a screen, so it was
omitted, and the underlying run still happened. Omitting it is the disclosure.

## Limits, stated plainly

- The numbers describe runs on one operator's hardware, self-adjudicated against preregistered
  conditions. They are measurements, not certification by any outside body.
- Where a quorum signed a record, the signing pair is named in that record. Agreement between
  seats certifies agreement about bytes, not truth.
- Nothing here is a product claim. The software is a prototype, provided for research and
  education, and may contain defects.
