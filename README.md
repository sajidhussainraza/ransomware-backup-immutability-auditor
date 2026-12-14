<p align="center">
  <img src="assets/banner.svg" alt="Ransomware Backup Immutability Auditor banner" width="1280">
</p>

<h1 align="center">Ransomware Backup Immutability Auditor</h1>

<p align="center"><strong>Audit declared backup sets for immutability, air-gap, separate credentials, retention lock and tested restores before ransomware tests them for you. Dependency-free Python CLI.</strong></p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-green.svg" alt="License: MIT"></a>
  <img src="https://img.shields.io/badge/python-3.10%2B-blue.svg" alt="Python 3.10 or newer">
  <img src="https://img.shields.io/badge/dependencies-none-brightgreen.svg" alt="No dependencies">
</p>

## Why this exists

Can ransomware delete the backups it needs you to lose? This tool turns a declared backup set posture into a scored,
ranked fix list a reviewer can gate in CI, instead of a spreadsheet nobody
re-reads. Domain: ransomware.

> Only assess systems you own or have permission to assess. This tool only
> reads a JSON file you declare: it never connects to a live system, probes
> a host, or touches the network, and has no network code at all. All
> shipped samples are synthetic.

## Quick start

```bash
python3 ransomware_backup_immutability_auditor.py examples/sample-hardened.json
python3 ransomware_backup_immutability_auditor.py examples/sample-exposed.json --format json
python3 ransomware_backup_immutability_auditor.py examples/sample-critical.json --format csv --output report.csv
python3 ransomware_backup_immutability_auditor.py examples/sample-exposed.json --fail-below 75
```

Exit codes: 0 on success, 1 when `--fail-below` trips, 2 on usage, file or
validation errors. Expected outputs for every sample are shipped beside the
inputs in `examples/` as `-output.txt`, `-output.json` and `-output.csv`.

## Input format

```json
{
  "organization": "Example Organization",
  "backup_sets": [
    {"id": "backup-set-1", "criticality": "critical",
     "immutable_storage": true, "air_gapped_copy": false}
  ]
}
```

Each backup set declares the controls below as true/false (missing counts
as false). `criticality` is one of critical, high, medium, low and weights
that item in the overall score.

## Checks

| Key | Severity | Weight | Finding when absent |
|---|---|---:|---|
| `immutable_storage` | critical | 22 | Backups are not immutable |
| `air_gapped_copy` | critical | 18 | No air-gapped or offline copy |
| `separate_credentials` | high | 16 | Backup credentials are not separate |
| `retention_lock_days` | high | 12 | Retention lock is missing or too short |
| `restore_tested_90d` | high | 14 | Restore not tested in 90 days |
| `encryption_at_rest` | medium | 8 | Backups not encrypted at rest |
| `deletion_alerting` | medium | 6 | No deletion or mass-change alerting |
| `recovery_time_documented` | low | 4 | Recovery time not documented |

## Scoring

Per item: earned weight / 100. Overall: criticality-weighted average.
Grades A (90+) to F (below 40); verdicts HARDENED, SUPERVISED, EXPOSED,
UNGUARDED, CRITICAL. See `docs/scoring.md`.

## Tests

```bash
python3 -m unittest discover -s tests
```

## Author

Sajid Hussain Raza, Co-founder and Director, Cyber Legends, Lahore.
https://cyberlegends.org

## License

MIT. See `LICENSE`.
