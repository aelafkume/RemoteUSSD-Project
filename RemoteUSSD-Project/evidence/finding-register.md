# Remote USSD Manager — Preliminary Finding Register

Date: 2026-12-02

## Assessment status

This register contains verified findings and security observations
identified during static analysis and controlled local testing.

Runtime phone testing was not completed. Runtime-dependent observations
are therefore explicitly marked as requiring validation.

Only verified results are presented as confirmed findings. Concerns that
were not demonstrated as exploitable are retained as observations or
design issues.

---

## OBS-01 — Sensitive Historical USSD Data Exposure

**Severity:** Medium — preliminary  
**Status:** Confirmed exposure to authenticated administrative access

### Description

The authenticated administrative API exposes historical USSD request
information. USSD transactions may contain sensitive account,
authentication, or transaction-related information depending on the
carrier and application.

### Security impact

An account with administrative API access can retrieve historical
transaction data. The assessment did not demonstrate unauthorized access
to this data without valid administrative authentication.

### Classification

This is a confirmed data-exposure/privacy concern, not a demonstrated
authentication bypass or IDOR.

### Recommended remediation

- Minimize sensitive fields returned by administrative endpoints.
- Mask sensitive USSD values where operationally possible.
- Define appropriate retention periods.
- Implement role-based access control if multiple administrative roles
  are expected.
- Audit access to historical USSD records.
- Avoid storing authentication secrets or PIN-like values unnecessarily.

### Evidence

See API reconnaissance, authentication, authorization, and USSD request
testing evidence in the assessment log.

---

## OBS-02 — WebSocket TLS Enforcement Not Guaranteed by Application Logic

**Severity:** Medium — preliminary  
**Status:** Static observation; runtime validation incomplete

### Description

The Android application accepts both `ws://` and `wss://` server URLs.
The reviewed ConnectionService constructs the WebSocket URL from the
configured server value and does not enforce `wss://`.

The application does not define a custom network security configuration.

Android/OkHttp platform cleartext policy may still prevent a cleartext
connection. Successful cleartext communication was not demonstrated.

### Security impact

If cleartext WebSocket communication becomes permitted through platform
configuration or future application changes, device authentication
tokens and USSD traffic could potentially be exposed to a network
attacker.

### Recommended remediation

- Require `wss://` for production.
- Reject `ws://` in application validation.
- Use a trusted TLS certificate.
- Consider certificate pinning where appropriate to the threat model.
- Add automated tests preventing accidental regression to cleartext
  transport.

### Evidence

`evidence/step-08-network-security-static-review.md`

`evidence/step-08-android-static-review.md`

---

## OBS-03 — Device Token Stored Without Application-Level Encryption

**Severity:** Medium — preliminary  
**Status:** Static design observation

### Description

The Android application stores the server URL, device ID, and device
token in private SharedPreferences.

No application-level encryption mechanism was identified in the reviewed
source.

Application backup is disabled.

### Security impact

If an attacker obtains sufficient access to the application's private
storage, the stored device token may be recoverable. The assessment did
not demonstrate extraction of the token from a production device.

### Recommended remediation

- Store device credentials using Android Keystore-backed protection.
- Consider encrypted storage for sensitive configuration.
- Support device-token rotation/revocation.
- Avoid displaying tokens in logs or diagnostics.
- Treat device tokens as credentials.

### Evidence

`evidence/step-08-android-static-review.md`

`evidence/step-08-apk-decompilation.md`

---

## OBS-04 — Broad Accessibility Text Collection

**Severity:** Medium — preliminary  
**Status:** Static observation; runtime validation incomplete

### Description

The Accessibility Service retrieves the active phone window,
recursively collects visible text, and forwards the resulting text
as the USSD menu.

The implementation restricts processing to `com.android.phone`, which
is a positive security control.

However, collection is not limited to a narrowly identified USSD node.

### Security impact

If the phone's USSD accessibility tree exposes additional sensitive
text, that information could be forwarded to the backend unnecessarily.

No runtime demonstration of unrelated sensitive-data capture was
performed.

### Recommended remediation

- Collect only the specific USSD nodes required by the workflow.
- Apply strict length and content limits on the Android client.
- Avoid forwarding unrelated UI text.
- Minimize retention of USSD responses.
- Document the sensitivity of accessibility-collected data.

### Evidence

`evidence/step-08-accessibility-service-review.md`

---

## OBS-05 — WebSocket Diagnostic Messages Lack Request Ownership Validation

**Severity:** Low  
**Status:** Confirmed source behavior; no exploit demonstrated

### Description

The authenticated `ussd_diagnostic` WebSocket handler validates the
request ID type and diagnostic string length but does not verify that
the request belongs to the authenticated device.

Diagnostic text is written directly to server output.

### Security impact

An authenticated device may be able to create diagnostic log entries
associated with arbitrary request IDs.

The assessment did not demonstrate unauthorized modification of a USSD
transaction or unauthorized access to request data through this handler.

### Recommended remediation

- Validate request existence.
- Validate request ownership against the authenticated device.
- Validate request state.
- Redact sensitive diagnostic values.
- Use structured logging and production log controls.

### Evidence

`evidence/step-07-websocket-diagnostic-review.md`

---

## OBS-06 — Debug APK and Debug Signing

**Severity:** Low / Release Hygiene  
**Status:** Confirmed for tested APK

### Description

The assessed APK is a debug build and is signed with the Android debug
certificate.

### Security impact

A debug APK should not be treated as a production release artifact.
Debug configuration can expose development functionality or weaken
release assurance.

### Recommended remediation

- Produce a separate release build.
- Verify `debuggable=false` in the release artifact.
- Sign releases with a protected production signing key.
- Keep the release signing key outside source control.
- Perform security testing against the actual release artifact.

### Evidence

`evidence/step-08-apk-manifest-inspection.md`

`evidence/step-08-apk-decompilation.md`

---

## OBS-07 — Unused Reply Confirmation Activity

**Severity:** Informational  
**Status:** Design inconsistency

### Description

`UssdReplyConfirmationActivity` implements Approve/Reject behavior,
but the reviewed reply-execution path calls
`UssdAccessibilityService.submitReply()` directly.

No code launching the confirmation activity was identified.

### Security impact

The application may contain a misleading or incomplete user-approval
workflow.

No security exploit was demonstrated.

### Recommended remediation

Either integrate the confirmation activity into the intended
authorization workflow or remove the unused functionality and clearly
define whether remote replies require local approval.

### Evidence

`evidence/step-08-android-static-review.md`

`evidence/step-08-source-apk-comparison.md`

---

## OBS-08 — Active USSD Request Lifecycle Requires Review

**Severity:** Informational  
**Status:** Design review required

### Description

`activeRequestId` tracks the active USSD request.

The reviewed `sendUssdResult()` path does not clear the value, while
other lifecycle paths such as session termination and service destruction
do.

Whether this is incorrect depends on the intended multi-step USSD
session lifecycle.

### Security impact

No exploit was demonstrated.

### Recommended remediation

Document the intended USSD state machine and ensure every valid terminal
state performs the appropriate cleanup.

### Evidence

`evidence/step-08-android-static-review.md`

---

## Confirmed negative security tests

The following important attack paths were tested without demonstrating
successful exploitation:

- Unauthenticated WebSocket access.
- Invalid WebSocket token authentication.
- Cross-device WebSocket message modification.
- Cross-device `ussd_result` modification.
- Cross-device `ussd_menu` modification.
- Cross-device `ussd_session_ended` modification.
- Cross-device `ussd_error` modification.
- Cross-device `ussd_reply_decision` modification.
- API input-validation bypass.
- USSD reply-length validation bypass.
- USSD reply-character validation bypass.
- Invalid/nonexistent request manipulation.
- Offline-device submission bypass.
- Device-token use against administrator-only API endpoints.

## Assessment limitation

Runtime phone testing was not completed.

Therefore the following remain unverified:

- Actual cleartext WebSocket behavior on Android.
- Actual accessibility data captured from a live USSD screen.
- Runtime automatic reply execution behavior.
- Runtime token exposure from device storage.
- Behavior against the exact production/release APK.

