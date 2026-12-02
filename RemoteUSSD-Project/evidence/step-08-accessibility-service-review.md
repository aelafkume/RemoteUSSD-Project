# Step 8.15 — Accessibility Service Security Review

Date: 2026-12-02

## Scope

Reviewed the original Android Accessibility Service configuration and source code against the APKTool-decoded APK and Smali implementation.

## Accessibility configuration

Original source configuration:

- accessibilityEventTypes:
  - typeWindowStateChanged
  - typeWindowContentChanged
- accessibilityFeedbackType: feedbackGeneric
- notificationTimeout: 100 ms
- canRetrieveWindowContent: true
- description references the application accessibility-service description string.

APKTool-decoded configuration contains the same effective settings.

## Source implementation

UssdAccessibilityService.java was reviewed.

The service:

1. Obtains the active accessibility window using getRootInActiveWindow().
2. Restricts processing to package name `com.android.phone`.
3. Searches recursively for an editable AccessibilityNodeInfo.
4. Uses ACTION_SET_TEXT to insert the remotely supplied USSD reply.
5. Searches recursively for a clickable node whose visible text is `Send`.
6. Uses ACTION_CLICK to submit the reply.
7. Recursively collects visible text from the USSD interface.
8. Excludes the visible labels `Send` and `Cancel`.
9. Sends the collected menu text to ConnectionService.sendUssdMenu().
10. Associates the captured menu with ConnectionService.activeRequestId.

## Packaged APK confirmation

APKTool-decoded Smali confirms:

- getRootInActiveWindow() is called.
- `com.android.phone` is checked before processing.
- The behavior is present in the packaged APK, not only in the source tree.

## Security observations

### Observation A — Sensitive accessibility capability

The service can retrieve window content and interact with the phone UI. This is inherently security-sensitive because accessibility services can read UI content and perform UI actions.

No unauthorized third-party application was demonstrated to be controlled by this service because the implementation explicitly checks for `com.android.phone`.

### Observation B — Broad text collection

The collectText() function recursively collects visible text from the matching phone accessibility tree and forwards the resulting text to the backend.

The implementation does not restrict collection to a specific USSD node or a narrow set of expected fields. Consequently, other text exposed by the carrier/phone USSD interface may potentially be included.

This is a data-minimization/privacy observation. Runtime testing is required to determine whether sensitive unrelated content is actually captured.

### Observation C — Automated reply submission

Remote replies are inserted using ACTION_SET_TEXT and then automatically submitted by locating a `Send` button and performing ACTION_CLICK.

This creates a powerful interaction capability. The existing package restriction reduces the attack surface, but the security of the remote authorization path remains important.

## Static assessment result

No confirmed accessibility-service vulnerability was demonstrated during static analysis.

The following areas require runtime validation:

- exact information captured from a real USSD screen;
- whether sensitive text outside the intended USSD menu is forwarded;
- behavior when the phone UI changes;
- whether a remotely supplied reply can be automatically submitted without additional local user approval;
- behavior when multiple accessibility windows or unexpected UI states are present.

## Evidence

Source:
`~/Desktop/remote-ussd-manager/android-app/app/src/main/java/com/remoteussd/manager/UssdAccessibilityService.java`

Decoded configuration:
`evidence/apktool-decoded/res/xml/ussd_accessibility_config.xml`

Decoded Smali:
`evidence/apktool-decoded/smali_classes3/com/remoteussd/manager/UssdAccessibilityService.smali`

## Conclusion

The packaged APK preserves the expected accessibility-service behavior. The service is constrained to `com.android.phone`, which is a positive control. However, its ability to retrieve window content, inject replies, click the Send control, and recursively collect visible text makes runtime testing necessary before determining the practical security and privacy impact.
