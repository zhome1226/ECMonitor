# Contributing to ECMonitor

Thanks for your interest in ECMonitor, an auditable literature-to-evidence
workflow for emerging-contaminant monitoring research.

## Reporting issues

Please use the issue templates. For a bug, include:

- what you ran (command and version, e.g. harness 0.2.0rc1, Python version),
- what you expected and what happened instead,
- a minimal synthetic example if possible.

Do not attach article PDFs, credentials, private host logs, or unpublished
manuscript data. Only public bibliographic metadata and synthetic examples
belong in issues and pull requests.

## Pull requests

- Keep changes scoped: one fix or feature per pull request.
- Run the harness tests before submitting (see `harness/README.md`).
- Update `CHANGELOG.md` under "Unreleased" for user-visible changes.
- Synthetic examples must stay synthetic; do not add real source documents.

## Scope

The live website's records and totals are maintained separately from this
repository. See `docs/data-portal.md` for how the repository and website
relate. Code and documentation are released under the MIT License; rights
to cited publications remain with their respective owners.
