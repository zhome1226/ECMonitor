# ECMonitor

Turning scattered monitoring papers into traceable concentration records for emerging contaminants in surface water.

[Website](https://eco-website.pages.dev/) · [Methodology](https://eco-website.pages.dev/methodology/) · [Daily screening logs](daily-logs/) · [Harness code](harness/) · [Changelog](CHANGELOG.md)

[![Source release checks](https://github.com/zhome1226/ECMonitor/actions/workflows/ci.yml/badge.svg)](https://github.com/zhome1226/ECMonitor/actions/workflows/ci.yml)
![Python 3.12](https://img.shields.io/badge/python-3.12-blue)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)

![ECMonitor graphical abstract: fragmented monitoring literature passes through Retrieve, Download, Extract and Validate to become validated monitoring evidence](docs/assets/ecmonitor-graphical-abstract.png)

## Why we built it

A large share of the world's monitoring data on emerging contaminants is buried in journal articles. The numbers are there, but they sit in PDF tables, supplementary spreadsheets and figure captions, each with its own units, site names and detection-limit conventions. Pulling them together by hand for a single review can take months, and it's hard to check afterwards where a given number came from.

ECMonitor is our attempt to make that step repeatable. Each record it keeps points back to the paper, the table and the row it was taken from, so anyone can open the source and check it.

## How it works

The figure above is the whole idea. Four agents pass work along a loop:

1. **Retrieve** — search the literature (currently OpenAlex) for candidate field-monitoring studies.
2. **Download** — get the full text and supporting information from a local library or an authorized public route.
3. **Extract** — read tables and text, and pull out chemical identity, concentration, unit, matrix, site and year.
4. **Validate** — check every row against four gates (R1 field data with a verified DOI, R2 a finite reported value, R3 a convertible aqueous unit, R4 dissolved surface water). Problems are sent back to the step that can fix them; anything genuinely ambiguous goes to a person.

A small deterministic worker coordinates the loop (queueing, retries, checkpoints). It doesn't make scientific decisions.

The live database runs this loop every morning at 08:00 Beijing time, aiming for about five new papers a day. Most candidates never get that far: between April and November 2026, about 61% were papers already in the database and another 26% had no accessible PDF. The full tallies are in [`daily-logs/`](daily-logs/).

## Quick start

The code lives in [`harness/`](harness/) and needs Python 3.12.

```sh
cd harness
python3.12 -m venv .venv
source .venv/bin/activate
pip install -e ".[dev,fulltext-pdf]"

pytest -q                          # synthetic tests, no API keys needed
ecmonitor-workflow validate-layout # check configs and schemas are in place
```

Running against real papers needs your own model keys and full-text access, set through environment variables. The [harness README](harness/README.md) and the [release-candidate runbook](harness/docs/runbooks/release_candidate.md) cover setup, the CLI commands and the durable worker.

## What's in this repo

```text
harness/                       the workflow code (v0.2.0rc1)
  src/ecmonitor/               retrieval, download, extraction, validation, orchestration
  schemas/  configs/  prompts/ versioned contracts, settings and model instructions
  tests/                       unit, contract and synthetic end-to-end tests
daily-logs/                    public ledger of the daily screening runs
examples/benchmark-instances/  three published studies we used as reference cases
paper-materials/               dated data and analysis snapshots for the manuscript
docs/                          how this repo relates to the website
```

The three reference studies are Ackerman Grunfeld et al. (*Nature Geoscience*, 2024) on PFAS in global waters, Zhang et al. (*Science Advances*, 2024) on legacy POPs in the ocean, and Arp et al. (*ES&T*, 2024) on TFA. The example files show what their data look like. They are not our evaluation results, which will come with the paper.

## Recent updates

- **2026-12-14** — Tidied the docs and added a contributing guide and issue templates.
- **2026-12-04** — Archived the TFA benchmark denominator audit and a field-level source check ([`paper-materials/2026-12-04`](paper-materials/2026-12-04/README.md)).
- **2026-11-29** — Started publishing the daily screening and exclusion logs.
- **2026-10-13** — Archived the literature-search records and exploratory analysis used in the manuscript.
- **2026-10-08** — Released harness `v0.2.0rc1`.

Older entries are in the [changelog](CHANGELOG.md).

## Data and scope

The website and this repository aren't the same thing. The website is the live database and changes as new records come in. This repository holds the code, the logs and small examples ([more on how they relate](docs/data-portal.md)). We don't redistribute article PDFs, credentials or private run logs. The synthetic test fixtures check that the plumbing works and say nothing about extraction accuracy. `v0.2.0rc1` is a release candidate, so treat it as research code rather than a production service.

Code and docs are MIT-licensed. The cited papers and their supporting information belong to their publishers and authors.

## Citing

A paper describing ECMonitor is currently under review. Until it's out, please cite the repository:

```bibtex
@software{zhang_ecmonitor_2026,
  author  = {Zhang, Shuo},
  title   = {ECMonitor: an auditable literature-to-evidence workflow for emerging-contaminant monitoring},
  year    = {2026},
  version = {0.2.0rc1},
  url     = {https://github.com/zhome1226/ECMonitor}
}
```

## Contact

ECMonitor is maintained by Shuo Zhang ([@zhome1226](https://github.com/zhome1226)), a PhD candidate in environmental science and engineering at Fudan University. Bug reports, data questions and pull requests are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md), or open an issue.
