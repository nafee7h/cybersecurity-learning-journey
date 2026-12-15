# Day 12 – Last Cookie Standing

## Room Information

- **Platform:** TryHackMe
- **Event:** Advent of Cyber 2026
- **Day:** 12
- **Topic:** Race Conditions
- **Category:** Web Application Security
- **Status:** Completed

## Overview

This room focuses on understanding race condition vulnerabilities in web applications and how improper handling of concurrent requests can lead to violations of application business logic.

The challenge involved investigating the Wareville Incident Review Portal, where multiple investigation tokens were being generated for a single report despite the application allowing only one token per report.

## Learning Objectives

- Understand race condition vulnerabilities.
- Understand sequential and concurrent HTTP requests.
- Identify sensitive backend operations.
- Understand how timing affects application state.
- Learn methods to prevent race conditions.

## Investigation

### Step 1 – Understanding the Application

The Wareville Incident Review Portal uses an AI-assisted reviewer to classify suspicious activity reports and recommend investigation tokens.

The intended business rule was that each report should receive only one investigation token.

### Step 2 – Understanding Normal Application Behaviour

Under normal conditions, the backend generates an investigation token and marks the report as processed.

Additional sequential requests should be rejected because a token has already been issued.

### Step 3 – Understanding the Backend Request

The application uses an HTTP POST request to perform the token-generation operation.

The backend is responsible for validating the report's current state, generating the token, and updating the report status.

### Step 4 – Investigating Concurrent Request Handling

The room demonstrated concurrent request handling using Python and the following libraries:

- `requests`
- `concurrent.futures`
- `ThreadPoolExecutor`

The exercise illustrated how overlapping operations could result in inconsistent backend state when validation and state updates are not properly coordinated.

### Step 5 – Identifying the Vulnerability

The investigation identified a race condition in the backend that allowed multiple investigation tokens to be generated for the same report.

The AI classifier was not the root cause of the vulnerability. The actual issue was improper concurrency handling within the backend.

## Root Cause

The application failed to enforce its one-token-per-report rule consistently during concurrent operations.

The validation and state-update operations were not handled atomically.

## Potential Security Impact

Similar vulnerabilities in real-world applications could result in:

- Duplicate financial transactions
- Multiple coupon redemptions
- Unauthorized reward generation
- Inventory inconsistencies
- Duplicate token generation
- Business logic violations

## Mitigation

- Implement atomic operations.
- Use appropriate database locking.
- Implement database transactions with suitable isolation.
- Enforce database uniqueness constraints.
- Implement idempotency controls.
- Enforce business rules at the backend.

## Tools and Technologies

- TryHackMe
- Python
- HTTP
- REST API concepts
- Python Requests library
- Concurrent Futures

## Key Takeaways

- Applications that behave correctly during sequential operations may still contain race condition vulnerabilities.
- Backend validation must remain consistent during concurrent operations.
- AI recommendations should not replace backend security enforcement.
- Secure application development requires proper concurrency and state management.

## Conclusion

This room helped me understand how race conditions occur in web applications, how concurrent operations affect backend state, and how developers can prevent timing-related business logic vulnerabilities.

## Disclaimer

This write-up is for educational purposes only. The challenge was completed within an authorized TryHackMe lab environment.
