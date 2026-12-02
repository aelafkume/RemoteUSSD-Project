# Remote USSD Manager — Remediation & Retest Matrix

Date: 2026-12-02

## Purpose

This matrix maps each security observation to a recommended remediation
and a concrete retest procedure.

---

## OBS-01 — Sensitive Historical USSD Data Exposure

Severity: Medium — preliminary

Remediation:
- Minimize sensitive fields returned by administrative APIs.
- Mask sensitive USSD values where possible.
- Define retention and deletion requirements.
- Restrict historical-data access according to administrative role.
- Audit access to historical USSD records.

Retest:
1. Authenticate as the intended administrative role.
2. Request historical USSD data.
3. Confirm only required fields are returned.
4. Verify sensitive values are masked where appropriate.
5. Test a lower-privileged account, if role separation exists.
6. Verify unauthorized roles cannot retrieve historical transactions.

Expected secure result:
Sensitive information is minimized/masked and access is restricted to
authorized roles.

---

## OBS-02 — WebSocket TLS Enforcement

Severity: Medium — preliminary

Remediation:
- Require wss:// in production.
- Reject ws:// configuration.
- Use a valid trusted TLS certificate.
- Add automated regression testing for transport security.

Retest:
1. Attempt to configure the Android application with ws://.
2. Confirm the application rejects the configuration.
3. Configure a valid wss:// endpoint.
4. Confirm authenticated WebSocket communication succeeds.
5. Inspect network behavior to verify TLS is used.

Expected secure result:
Production configuration cannot establish an insecure cleartext
WebSocket connection.

Current status:
Pending runtime validation.

---

## OBS-03 — Device Token Storage

Severity: Medium — preliminary

Remediation:
- Use Android Keystore-backed encrypted storage for device credentials.
- Implement token rotation and revocation.
- Avoid logging tokens.

Retest:
1. Install the release APK.
2. Configure the device.
3. Inspect application storage under the controlled test device.
4. Confirm the token is not stored as plaintext in ordinary preferences.
5. Verify token rotation invalidates the previous credential.

Expected secure result:
Device credentials receive appropriate at-rest protection and can be
revoked/rotated.

Current status:
Static observation; runtime/device-storage validation pending.

---

## OBS-04 — Broad Accessibility Text Collection

Severity: Medium — preliminary

Remediation:
- Identify the specific accessibility nodes required for USSD operation.
- Avoid recursively collecting unrelated visible text.
- Apply client-side length and content restrictions.
- Minimize backend retention.

Retest:
1. Trigger a controlled test USSD session.
2. Record the accessibility tree available to the service.
3. Compare intended USSD content with the text forwarded to the backend.
4. Verify unrelated UI content is not transmitted.

Expected secure result:
Only required USSD information is collected and transmitted.

Current status:
Pending runtime validation.

---

## OBS-05 — WebSocket Diagnostic Ownership Validation

Severity: Low

Remediation:
- Require the diagnostic request to exist.
- Verify request ownership against the authenticated device.
- Verify appropriate request state.
- Redact sensitive diagnostic information.
- Use structured logging.

Retest:
1. Authenticate Device 1.
2. Send a diagnostic message for a Device 2 request.
3. Verify the message is rejected or ignored.
4. Send a diagnostic message for an owned valid request.
5. Verify legitimate diagnostics continue to work.

Expected secure result:
A device cannot create diagnostic records associated with another device.

Current status:
Source-level issue identified; retest after remediation required.

---

## OBS-06 — Debug APK / Debug Signing

Severity: Low / Release Hygiene

Remediation:
- Build a dedicated release variant.
- Verify debuggable=false.
- Sign using a protected production signing key.
- Keep signing credentials outside source control.

Retest:
1. Inspect the release APK manifest.
2. Verify debuggable=false.
3. Verify release signing certificate.
4. Confirm the release artifact does not contain development-only
   configuration.

Expected secure result:
The distributed production APK is a non-debug release artifact signed
with the intended production key.

Current status:
Current tested artifact is debug; release artifact not assessed.

---

## OBS-07 — Unused Reply Confirmation Activity

Severity: Informational

Remediation:
- Define whether local user approval is required.
- If required, integrate the confirmation activity into the actual
  reply-execution path.
- If not required, remove the unused confirmation workflow.

Retest:
1. Trace an incoming reply request.
2. Confirm the intended approval workflow executes.
3. Verify the final reply cannot bypass required approval.

Expected secure result:
The implemented workflow matches the documented security model.

Current status:
Design review required.

---

## OBS-08 — Active USSD Request Lifecycle

Severity: Informational

Remediation:
- Define the USSD state machine.
- Identify all terminal states.
- Explicitly clear activeRequestId when a session terminates.
- Add regression tests for multi-step sessions.

Retest:
1. Start a controlled multi-step USSD session.
2. Complete the session normally.
3. Confirm activeRequestId is cleared when appropriate.
4. Start another request and verify stale request state is not reused.

Expected secure result:
Request state transitions are deterministic and stale request IDs
cannot influence subsequent sessions.

Current status:
Design review and runtime validation required.

---

# Overall remediation priority

## Priority 1

- OBS-01 — Historical USSD data minimization/access control
- OBS-02 — Enforce WSS in production
- OBS-03 — Protect device credentials

## Priority 2

- OBS-04 — Reduce accessibility data collection
- OBS-05 — Validate diagnostic request ownership

## Priority 3

- OBS-06 — Produce and verify release APK
- OBS-07 — Resolve reply-confirmation workflow
- OBS-08 — Formalize USSD request lifecycle

