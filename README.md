# phi-scan — HIPAA PHI/PII Scanner Action

Scan your codebase for PHI/PII violations in CI/CD. Blocks patient data — SSNs,
MRNs, dates of birth, FHIR identifiers, and 18 HIPAA Safe Harbor categories —
before it reaches production.

[![phi-scan](https://img.shields.io/badge/phi--scan-HIPAA%20compliant-blue?style=flat-square&logo=shield)](https://github.com/joeyessak/phi-scan)

---

## Quick start

```yaml
- uses: joeyessak/phi-scan-action@v1
```

That's it. Findings appear as inline annotations on the PR diff via GitHub Code Scanning.

---

## Full example

```yaml
name: PHI/PII Scan

on:
  push:
    branches: [main]
  pull_request:

permissions:
  contents: read
  pull-requests: write      # post PR comment
  security-events: write    # upload SARIF to Code Scanning

jobs:
  phi-scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0    # required for --diff

      - uses: joeyessak/phi-scan-action@v1
        with:
          severity_threshold: medium
          diff_ref: origin/main   # scan only changed files on PRs
          post_comment: true
          upload_sarif: true
```

---

## With AI confidence review

Reduces false positives on medium-confidence findings using Claude:

```yaml
- uses: joeyessak/phi-scan-action@v1
  with:
    severity_threshold: medium
    diff_ref: origin/main
    anthropic_api_key: ${{ secrets.ANTHROPIC_API_KEY }}
```

---

## Inputs

| Input | Required | Default | Description |
|---|---|---|---|
| `severity_threshold` | No | `medium` | Minimum severity to report: `info`, `low`, `medium`, `high` |
| `fail_on_violation` | No | `true` | Fail the workflow when findings are detected |
| `output_format` | No | `sarif` | Report format: `sarif`, `json`, `csv`, `junit`, `codequality` |
| `diff_ref` | No | `` | Scan only files changed since this ref (e.g. `origin/main`) |
| `anthropic_api_key` | No | `` | Anthropic API key for AI confidence review |
| `scan_path` | No | `.` | Directory or file to scan |
| `version` | No | latest | phi-scan version to install (e.g. `0.5.0`) |
| `post_comment` | No | `true` | Post findings as a PR comment |
| `upload_sarif` | No | `true` | Upload SARIF to GitHub Code Scanning |
| `report_path` | No | `phi-scan-results.sarif` | Path to write the scan report |
| `github_token` | No | `github.token` | Token for PR comments and SARIF upload |

## Outputs

| Output | Description |
|---|---|
| `sarif_path` | Path to the generated SARIF report file |
| `scan_clean` | `true` if no findings were detected above the threshold |

---

## Permissions

```yaml
permissions:
  contents: read
  pull-requests: write    # required for post_comment: true
  security-events: write  # required for upload_sarif: true
```

---

## What it detects

- **HIPAA Safe Harbor** — all 18 identifier categories
- **SSN, MRN, NPI, DEA numbers**
- **Dates of birth, admission/discharge dates**
- **Phone numbers, email addresses, IP addresses**
- **FHIR R4 resource fields** (Patient, Encounter, Observation)
- **HL7 v2 segments** (PID, NK1, IN1)
- **Genetic data, biometric identifiers**
- **Variable-name context** — flags `patient_id = "12345"` even without a regex match

---

## Why phi-scan

Most secrets scanners look for API keys and passwords. phi-scan is built specifically
for healthcare — it understands HIPAA, FHIR, and HL7, and it knows the difference
between a test fixture and a real patient record.

---

## License

MIT — see [LICENSE](LICENSE)
