# Step 8.7 — Packaged Debug APK Inspection

**Date:** 2026-12-02
**Artifact:** app-debug.apk
**Inspection:** aapt, apkanalyzer, stat and unzip

## APK metadata

- Package: com.remoteussd.manager
- Version name: 1.0
- Version code: 1
- Minimum SDK: 26
- Target SDK: 35
- Compile SDK: 36
- File size: 1,368,612 bytes
- APK type: Debug

## Packaged manifest observations

- android:debuggable=true
- android:allowBackup=false
- MainActivity exported=true
- ConnectionService exported=false
- UssdAccessibilityService exported=true and protected by
  android.permission.BIND_ACCESSIBILITY_SERVICE
- UssdReplyConfirmationActivity exported=false

## Declared permissions

- INTERNET
- ACCESS_NETWORK_STATE
- CALL_PHONE
- READ_PHONE_STATE
- FOREGROUND_SERVICE
- FOREGROUND_SERVICE_DATA_SYNC
- POST_NOTIFICATIONS
- RECEIVE_BOOT_COMPLETED

## Assessment

The packaged APK matches the reviewed source manifest.

The debuggable flag is expected for a debug artifact. A release
APK must be inspected before determining whether production
debugging configuration is secure.

Only a debug APK was present in the inspected output directory.

No runtime exploit was demonstrated.
