# Step 8.13 — Compiled WebSocket Handler Review

**Date:** 2026-12-02
**Tool:** APKTool / Smali

## Method inspected
ConnectionService$2.smali:
onMessage(Lokhttp3/WebSocket;Ljava/lang/String;)V

## Confirmed compiled behavior

1. Handles the authenticated server response.
2. Handles incoming ussd_request messages.
3. Reads request_id and ussd_code.
4. Rejects empty USSD codes.
5. Rejects non-positive request IDs.
6. Checks CALL_PHONE permission before execution.
7. Sends an error if CALL_PHONE permission is missing.
8. Calls UssdManager.execute after the permission check.
9. Handles incoming ussd_reply_execute messages.

The authentication message construction was also inspected.
It includes the message type "authenticate" and the device token.

## Assessment
The inspected compiled instructions preserve the important
validation and permission checks visible in the original source.

No source-to-APK discrepancy was demonstrated in this method.

## Limitations
Static inspection only. Runtime behavior and other methods
remain to be tested.
