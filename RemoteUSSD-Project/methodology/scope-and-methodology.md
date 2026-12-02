# Remote USSD Manager — Scope and Methodology

## Target

Remote USSD Manager, consisting of an Android application and its
FastAPI backend.

## Project locations

Application:
~/Desktop/remote-ussd-manager

Assessment:
~/Desktop/Remote-USSD-Security-Assessment

## Assessment areas

1. Scope and environment setup
2. Architecture and attack-surface mapping
3. API reconnaissance
4. Authentication testing
5. Authorization and IDOR testing
6. API input validation and business logic
7. WebSocket security
8. Android application security
9. Runtime and phone testing
10. Remediation, retesting, and reporting

## Methodology

Testing is performed against the user's own application and local
test environment. Tests should avoid modifying real USSD sessions,
exposing credentials, or disrupting devices.

Results are recorded with the test objective, request or command,
observed response, assessment, and evidence reference.

Only verified results are reported as findings. Unverified concerns
are recorded as observations or test hypotheses.
