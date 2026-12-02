# Step 8.12 — Independent APK Inspection with APKTool

**Date:** 2026-12-02

## Tool and result
APKTool 2.7.0-dirty successfully decoded app-debug.apk.
All three DEX files were baksmalied without reported errors.

Output:
evidence/apktool-decoded/

## Packaged manifest observations
- Package: com.remoteussd.manager
- Compile SDK: 36
- allowBackup=false
- debuggable=true
- MainActivity exported=true
- ConnectionService exported=false
- UssdAccessibilityService exported=true
- Accessibility service requires BIND_ACCESSIBILITY_SERVICE
- UssdReplyConfirmationActivity exported=false

## Compiled-code observations
Smali references confirmed:
- authenticated
- ussd_request
- ussd_reply_execute
- CALL_PHONE permission checks
- Authentication message construction

These findings agree with the JADX and original-source
observations.

## Assessment
The independent APKTool inspection supports the earlier
source and JADX findings.

The debuggable=true flag is expected for this debug APK.
A production release build must be separately inspected.

No runtime vulnerability was demonstrated.

