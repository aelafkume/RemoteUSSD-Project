# Step 8.9 — APK Decompilation

**Date:** 2026-12-02

## Tool
JADX

## Result
Decompilation completed with five reported errors.

Six application Java files were recovered:
- MainActivity.java
- ConnectionService.java
- UssdAccessibilityService.java
- UssdReplyConfirmationActivity.java
- UssdManager.java
- R.java

## Confirmed compiled-code observations
- MainActivity accepts ws:// and wss:// URL prefixes.
- Connection settings are stored in SharedPreferences.
- The device token is stored and retrieved from SharedPreferences.
- ConnectionService sends the token during WebSocket authentication.

## Limitation
The APK file is dated November 19, 2026.
Its correspondence with the latest source code has not yet
been established.

The five JADX errors require caution when interpreting
decompiled output.

No runtime exploit was demonstrated.
