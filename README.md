# ShadowBill

**Catch billing regressions before a Java modernization ships.**

ShadowBill replays the same synthetic invoices against a legacy build and a proposed replacement. It compares discounts, taxes, refunds, totals, and error outcomes, then gives the reviewer the input and both outputs needed to reproduce a difference.

Team LARP · CODERED ’26 · Niveus Solutions PS 01

## How it works

1. **Propose a change.** Choose a saved candidate or use the optional Gemini integration to propose billing-rule changes.
2. **Build and replay.** Compile the legacy and candidate Java code separately, then run the same fixtures against both builds.
3. **Review differences.** Inspect changed fields alongside the original invoice, build hashes, and run verdict. A mismatch or execution error prevents approval.
4. **Save a regression.** Keep the reviewed expected output as a fixture and rerun it against the corrected build. The reviewer can download a patch, a regression fixture, or JSON evidence.

Gemini proposes structured rule changes. The replay verdict comes from executing the compiled code. A recorded approval applies to the reviewed run.

## What the prototype demonstrates

| View | What to try |
| --- | --- |
| **Replay workspace** | Compare two builds, inspect an invoice, save a failing case, and replay a prior run with its original inputs. |
| **Presentation mode** | Walk through a seeded billing change, its correction, and a repeatable refund discovery benchmark. |
| **Refund ledger** | Inspect checkout and return sequences, including partial refunds and duplicate requests. Compare Java outputs with an independent Python contract. |
| **CLI and CI** | Run checks locally, generate HTML and JSON evidence, and use the exit status to gate a CI job. |

The benchmark uses a synthetic billing module with deliberately seeded defects in discount eligibility, rounding, and refund behavior. A passing run establishes agreement for the tested inputs.

## Run from the prototype source

This GitHub repository currently hosts the project overview. These commands apply to a checkout containing the prototype source, including `app.py` and the `java/` directory.

Requires **Python 3.10+** and **JDK 21**. Set `JAVA_HOME` if the JDK is outside your path.

```sh
python3 app.py
```

Open [the replay workspace](http://127.0.0.1:8787), [presentation mode](http://127.0.0.1:8787/demo), or [the refund ledger](http://127.0.0.1:8787/ledger). Saved demo candidates work offline. Set `GEMINI_API_KEY` in the server environment to enable live proposals.

```sh
python3 shadowbill.py demo --discover --out out/discovery-benchmark
python3 ledger.py --dataset web/ledger-template.json
```
