# Remote USSD Manager — Security Assessment

This directory contains the security assessment report and supporting
portfolio material for the Remote USSD Manager project.

## Reports

- `remote-ussd-security-assessment.md` — GitHub-safe professional report
- `../evidence/final-assessment-report.md` — detailed assessment report
- `../evidence/finding-register.md` — finding register
- `../evidence/remediation-retest-matrix.md` — remediation and retest plan

## Assessment coverage

The assessment covered:

- API authentication and authorization
- IDOR and cross-device authorization
- API input validation
- Business-logic validation
- WebSocket authentication
- WebSocket authorization
- Cross-device WebSocket testing
- Android manifest review
- APK inspection
- APK decompilation
- Accessibility-service review
- Network-security review
- Release-build security review

## Important limitation

Runtime phone testing was not completed.

Accordingly, runtime-dependent observations are clearly identified as
pending validation and are not presented as confirmed runtime
vulnerabilities.

## Publication safety

Before publishing this repository, verify that it does not contain:

- administrator tokens;
- device tokens;
- `.env` files;
- private keys;
- signing keys;
- personal phone numbers;
- real USSD transaction data;
- private database contents;
- production credentials;
- private server configuration.
