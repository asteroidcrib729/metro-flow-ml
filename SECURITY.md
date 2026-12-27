# Security Policy

## Supported Versions

Only the latest state of the `main` branch is actively maintained and receives
security updates and dependency patches.

| Version / Branch | Supported |
| :--- | :--- |
| `main` (latest) | Yes |
| Older commits / tags | No |

## Reporting a Vulnerability

Please **do not** open a public GitHub issue for suspected security
vulnerabilities, exposed credentials, or unsafe serialization findings.

Instead, report vulnerabilities privately using **GitHub Private Vulnerability
Reporting** on the repository's **Security -> Advisories** tab:

- [Report a vulnerability privately](https://github.com/asteroidcrib729/metro-flow-ml/security/advisories/new)

Alternatively, contact the repository maintainer at
`farazhussain5000@gmail.com` with:

- A clear description of the issue and affected files or notebook cells
- Steps to reproduce or a minimal proof of concept
- Potential impact (for example, API input validation, untrusted model
  deserialization, or dependency CVE)

### Response & Disclosure Timeline

- **Acknowledgment:** Within **3 business days**
- **Triage & Severity Assessment:** Within **7 business days**
- **Remediation & Coordinated Disclosure:** Patches are prioritized based on
  severity and verified through automated CI security workflows (`CodeQL`,
  `pip-audit`, `Bandit`, `Ruff`, and secret scanning) before public advisory
  release.

## Security Practices in This Repository

- **Serialized Models (`model/traffic_xgboost_model.pkl`):** Only load model
  artifacts generated from trusted notebook runs inside this repository. Never
  load untrusted `.pkl` files with `joblib.load`.
- **FastAPI Service (`POST /api/predict-traffic`):** All inference inputs are
  validated with strict Pydantic v2 bounds (`TrafficPredictionRequest`).
- **Automated Scanning:** Pull requests and pushes to `main` are scanned via
  GitHub CodeQL, Code Scanning (SARIF), Dependency Security (`pip-audit` and
  `dependency-review-action`), Security Review (`Bandit` + `zizmor`), and
  Secret Scanning (`Gitleaks` + GitHub Secret Scanning with push protection).
