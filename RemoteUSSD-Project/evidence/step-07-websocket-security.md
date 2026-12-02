# Step 7 — WebSocket Security Evidence

**Target:** Remote USSD Manager  
**Endpoint:** ws://127.0.0.1:8000/ws/devices/1  
**Environment:** Local test environment  
**Date:** 2026-12-02

Note: This is a structured evidence record based on the observed
terminal test results. It is not a raw terminal transcript.

---

## Test 7.5 — Unauthenticated WebSocket Connection

**Objective:** Determine whether a WebSocket client can authenticate
without supplying a device token.

**Test action:**
- Connected to the device WebSocket endpoint.
- Sent a heartbeat message without authentication.

**Observed result:**
- WebSocket transport connection established.
- Heartbeat message sent.
- Server closed the connection.
- WebSocket close code: 1008 (Policy Violation).

**Assessment:**
The unauthenticated connection was rejected. Successful authenticated
device access was not demonstrated.

**Outcome:** No unauthenticated WebSocket access demonstrated.

---

## Test 7.6 — Invalid WebSocket Token

**Objective:** Determine whether an invalid device token is accepted.

**Test action:**
- Connected to the device WebSocket endpoint.
- Sent a heartbeat message containing an invalid test token.

**Observed result:**
- WebSocket transport connection established.
- Invalid token submitted.
- Connection closed by the server.
- WebSocket close code: 1008 (Policy Violation).

**Assessment:**
The server rejected the connection after receiving the invalid token.
Successful authenticated device access was not demonstrated.

**Outcome:** No invalid-token authentication bypass demonstrated.

---

## Evidence limitations

The recorded close code establishes that the server closed both
connections with a policy-violation status. Further testing is needed
to establish the exact authentication sequence and confirm that
unauthenticated clients cannot send application-level messages before
authentication.

## Overall Step 7 status

Tests 7.5 and 7.6 completed.

Further WebSocket testing remains necessary, including valid device
authentication, unauthorized message handling, and connection
lifecycle behavior.
