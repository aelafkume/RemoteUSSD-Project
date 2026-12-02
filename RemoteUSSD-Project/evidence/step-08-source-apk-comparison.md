# Step 8.11 — Source and Decompiled APK Comparison

**Date:** 2026-12-02

## Comparison method
Compared original Java source with JADX-decompiled application
classes and inspected the WebSocket message handler.

## Results
The following incoming WebSocket message types were present
in both source and decompiled APK:

- authenticated
- ussd_request
- ussd_reply_execute

The following behaviors were also consistent:

- WebSocket authentication response handling
- Request ID validation
- CALL_PHONE permission check
- USSD request execution
- USSD reply execution
- Error handling

## Interpretation
Whole-file comparisons differed because JADX reconstructs
Java code from compiled bytecode. Formatting, imports,
variable names and compiler-generated lambda structures differ.

The detailed handler comparison did not demonstrate a
security-relevant source-to-APK discrepancy.

## Limitations
JADX reported five decompilation errors.
This was a static comparison, not a runtime test.
The APK is a debug build.

No vulnerability was demonstrated by this comparison.
