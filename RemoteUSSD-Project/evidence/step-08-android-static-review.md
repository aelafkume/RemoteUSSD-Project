# Step 8 — Android Application Static Security Review

**Date:** 2026-12-02
**Review type:** Source-code and manifest inspection

## Manifest and configuration

- INTERNET and ACCESS_NETWORK_STATE permissions declared.
- CALL_PHONE and READ_PHONE_STATE permissions declared.
- FOREGROUND_SERVICE, FOREGROUND_SERVICE_DATA_SYNC,
  POST_NOTIFICATIONS and RECEIVE_BOOT_COMPLETED declared.
- Application backup disabled.
- MainActivity exported as launcher activity.
- ConnectionService exported=false.
- UssdAccessibilityService exported=true and protected by
  android.permission.BIND_ACCESSIBILITY_SERVICE.
- UssdReplyConfirmationActivity exported=false.
- Target SDK 35, minimum SDK 26, compile SDK 36.
- Accessibility configuration permits window-content retrieval.
- No separate network security configuration was found.
- Debug build manifest contains debuggable=true. Release status
  has not been established.

## Source-code observations

### A. WebSocket transport selection

MainActivity accepts both ws:// and wss:// URLs.
ConnectionService constructs the WebSocket URL from the supplied
server value and does not enforce wss:// in the reviewed code.

Risk: credentials and USSD content could be exposed if a
cleartext connection is permitted and selected.

Note: Android cleartext policy and runtime behavior have not
yet been tested.

### B. Credential storage

Device ID, server URL and device token are stored in private
SharedPreferences using MODE_PRIVATE.

No encryption mechanism was identified in the reviewed code.
Application backup is disabled.

### C. Accessibility data access

The accessibility service retrieves window content from
com.android.phone, collects text, and forwards USSD menu content
to the backend.

This is an intended application feature but may process
sensitive account or authentication information.

### D. Reply confirmation workflow

UssdReplyConfirmationActivity implements Approve and Reject
actions, but no code reference launching this activity was found.

The actual ussd_reply_execute handler checks the active request
ID and calls UssdAccessibilityService.submitReply directly.

Assessment: The confirmation activity appears disconnected
from the reviewed reply-execution path. User approval through
that dialog is therefore not demonstrated.

### E. Active request lifecycle

activeRequestId is set when a USSD request is received.
It is cleared in sendSessionEnded and onDestroy.

The reviewed sendUssdResult method does not clear it.
Whether this is a defect depends on the intended multi-step
USSD session lifecycle and requires further review.

### F. Logging

The reviewed accessibility code logs request IDs and operational
messages. It does not directly log the collected USSD menu text
in the inspected code.

## Limitations

- Source-code review only.
- No runtime interception or unauthorized reply execution demonstrated.
- Cleartext policy behavior not tested.
- Release APK not yet available.
- No final severity assigned to these observations.

## Recommended improvements

1. Enforce TLS and reject ws:// for production connections.
2. Consider encrypted credential storage and token rotation.
3. Minimize collection and retention of sensitive USSD content.
4. Connect the confirmation dialog to the actual reply workflow,
   or remove misleading unused confirmation functionality.
5. Review request-state cleanup across all session completion paths.
6. Verify release build debuggability and APK configuration.
