# Remote USSD Manager
## Security Assessment Portfolio Report

**Assessment type:** Authorized application security assessment  
**Target:** Android application + FastAPI backend  
**Assessment date:** December 2, 2026  
**Environment:** Controlled test environment

---

## Executive Summary

A security assessment was conducted against the Remote USSD Manager
Android application and its FastAPI backend.

The assessment examined authentication, authorization, API validation,
business logic, WebSocket security, Android application security,
accessibility-service behavior, APK configuration, and network-security
controls.

No Critical or High severity vulnerability was demonstrated during the
tested attack paths.

The strongest observations concerned:

- historical USSD data exposure to authenticated administrative access;
- lack of explicit WSS-only enforcement in application logic;
- device-token storage without identified application-level encryption;
- broad accessibility-tree text collection;
- missing ownership validation for diagnostic WebSocket messages;
- use of a debug APK as the assessed artifact.

Several potentially serious attack paths were specifically tested and
did not produce successful unauthorized access or cross-device
modification.

Runtime phone testing was not completed. Runtime-dependent observations
are therefore clearly separated from confirmed test results.

---

## Scope

### Android application

The assessment reviewed:

- application manifest;
- exported components;
- permissions;
- `ConnectionService`;
- `UssdManager`;
- `UssdAccessibilityService`;
- `UssdReplyConfirmationActivity`;
- WebSocket handling;
- accessibility configuration;
- application storage design;
- APK signing and debug configuration.

### Backend

The assessment reviewed:

- device registration;
- device authentication;
- administrator authentication;
- device status;
- USSD submission;
- USSD replies;
- historical USSD requests;
- WebSocket authentication;
- WebSocket message handling;
- diagnostic messages;
- cross-device authorization.

---

## Methodology

Testing was performed against the application's controlled test
environment.

The assessment combined:

1. reconnaissance;
2. source-code review;
3. API testing;
4. authentication testing;
5. authorization and IDOR testing;
6. input-validation testing;
7. business-logic testing;
8. WebSocket protocol testing;
9. Android static analysis;
10. APK decompilation and comparison;
11. remediation planning.

Only supported observations were recorded as findings.

Negative test results were retained as evidence rather than treating
every tested attack path as a vulnerability.

---

## Key Security Results

### 1. Historical USSD data exposure

**Severity:** Medium — preliminary

Authenticated administrative access can retrieve historical USSD
transaction information.

The testing did not demonstrate access to this information without
valid administrative authentication.

### Security impact

Depending on the carrier and transaction content, historical USSD data
may contain sensitive account or transaction information.

### Recommendation

Apply data minimization, masking, retention controls, appropriate role
separation, and access auditing.

---

### 2. WebSocket TLS enforcement

**Severity:** Medium — preliminary

The Android application accepts both `ws://` and `wss://` server URLs.

The reviewed application logic does not explicitly enforce WSS.

However, successful cleartext WebSocket communication was not
demonstrated during the assessment.

### Recommendation

Require `wss://` in production and reject insecure WebSocket
configuration.

**Validation status:** Runtime testing required.

---

### 3. Device-token storage

**Severity:** Medium — preliminary

The reviewed Android implementation stores device connection
information in private application preferences.

No application-level encryption mechanism was identified during static
review.

Application backup was disabled.

### Recommendation

Use Android Keystore-backed encrypted storage and implement credential
rotation and revocation.

**Validation status:** Runtime/device-storage testing required.

---

### 4. Accessibility text collection

**Severity:** Medium — preliminary

The Accessibility Service is restricted to the phone application
package, which is a useful control.

However, the implementation recursively collects visible accessibility
text rather than limiting collection to narrowly defined USSD nodes.

### Recommendation

Restrict collection to required USSD elements and avoid forwarding
unrelated UI text.

**Validation status:** Live USSD runtime testing required.

---

### 5. WebSocket diagnostic ownership

**Severity:** Low

The diagnostic WebSocket handler validates the request identifier and
diagnostic length but does not perform the same ownership/state
validation used by security-sensitive USSD message handlers.

No unauthorized USSD transaction modification was demonstrated.

### Recommendation

Require the diagnostic request to exist and belong to the authenticated
device before accepting diagnostic information.

---

### 6. Debug APK and signing

**Severity:** Low / Release hygiene

The assessed APK was a debug build and used the Android debug signing
certificate.

This does not demonstrate a production vulnerability because a
production release artifact was not assessed.

### Recommendation

Produce a release APK with:

- `debuggable=false`;
- protected release signing;
- production configuration;
- no development-only secrets.

---

## Security Controls That Performed Well

The assessment also demonstrated several effective controls.

### WebSocket authentication

Unauthenticated WebSocket access was rejected.

Invalid device credentials were rejected.

### Cross-device authorization

Attempts by one test device to manipulate another device's USSD
request did not produce unauthorized state changes.

Tested message categories included:

- `ussd_result`;
- `ussd_menu`;
- `ussd_session_ended`;
- `ussd_error`;
- `ussd_reply_decision`.

### API validation

Testing did not demonstrate bypasses for:

- USSD-code format validation;
- USSD-code length limits;
- reply-character validation;
- reply-length limits;
- nonexistent request handling;
- offline-device submission controls.

### Administrative authentication

Device credentials were not accepted as substitutes for administrator
authorization on protected administrative endpoints.

---

## Findings Summary

| ID | Finding | Severity | Validation |
|---|---|---|---|
| OBS-01 | Historical USSD data exposure | Medium preliminary | Confirmed authenticated exposure |
| OBS-02 | WSS not explicitly enforced | Medium preliminary | Runtime pending |
| OBS-03 | Device-token storage | Medium preliminary | Static observation |
| OBS-04 | Broad accessibility collection | Medium preliminary | Runtime pending |
| OBS-05 | Diagnostic ownership validation | Low | Source behavior confirmed |
| OBS-06 | Debug APK/signing | Low | Confirmed for tested artifact |
| OBS-07 | Reply confirmation workflow | Informational | Design review |
| OBS-08 | Active USSD lifecycle | Informational | Design/runtime review |

---

## Remediation Priorities

### Priority 1

- Minimize and protect historical USSD data.
- Enforce WSS in production.
- Protect device credentials.

### Priority 2

- Reduce accessibility data collection.
- Add diagnostic ownership validation.

### Priority 3

- Produce and assess a release APK.
- Resolve the reply-confirmation workflow.
- Formalize the USSD session state machine.

---

## Testing Limitations

The following runtime activities were not completed:

- live-phone WebSocket cleartext testing;
- live USSD accessibility-tree capture;
- runtime credential-storage inspection;
- runtime automatic reply verification;
- production release APK assessment.

These limitations prevent the static observations above from being
treated as confirmed runtime vulnerabilities.

---

## Evidence

Detailed evidence is maintained in the assessment repository, including:

- WebSocket authentication tests;
- cross-device authorization tests;
- API validation tests;
- Android manifest inspection;
- APK decompilation;
- source/APK comparison;
- accessibility-service review;
- network-security review;
- finding register;
- remediation/retest matrix.

---

## Conclusion

The Remote USSD Manager assessment demonstrated a number of effective
authentication, authorization, validation, and cross-device WebSocket
controls.

No Critical or High severity vulnerability was demonstrated.

The primary improvement opportunities are protection of sensitive
historical data, mandatory secure WebSocket transport, device-credential
protection, accessibility-data minimization, and production release
hardening.

A follow-up assessment against the production APK and a controlled
physical test device should be performed after remediation.

---

## Portfolio Note

This assessment demonstrates practical application-security skills
across both backend and Android components, including:

- threat-surface analysis;
- API security testing;
- authentication and authorization testing;
- IDOR testing;
- business-logic testing;
- WebSocket security assessment;
- Android static analysis;
- APK reverse engineering;
- evidence-driven vulnerability classification;
- remediation planning;
- retest planning.
