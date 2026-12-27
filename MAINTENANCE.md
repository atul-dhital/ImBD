# ImBD — maintenance and verification

## Audit scope

Snapshot reviewed on 2026-12-16 (main branch). This is a source and repository-structure review, not a production certification.

## Project entry points

- `LICENSE`
- `README.md`
- `ablation_exp`
- `data`
- `local_infer_ref`
- `other_models`
- `requirements.txt`
- `results`
- `scripts`
- `spo`
- `tools`

## Open findings and next actions

Public fork, research code and data/results; verify dataset licenses, reproducibility, upstream changes and dependency reports.

## Verification checklist

- [ ] Create a disposable virtual environment; install `requirements.txt`, run `python -m pip check` and a dependency audit. Use synthetic inputs only.
- [ ] Confirm relevant negative cases, permissions and failure recovery using a disposable environment; record commit SHA and logs.
- [ ] Review tracked sensitive data, credentials, and generated artifacts before distribution; retain original submission/backup evidence until the owner approves removal.
- [ ] Record release acceptance only after verification. No deployment, live changes, or release approval is implied by this document.
