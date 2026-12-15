# Advent of Cyber 2026 – Day 9: Next Door Neighbour

## Room Information

- **Platform:** TryHackMe
- **Event:** Advent of Cyber 2026
- **Day:** 09
- **Room:** Next Door Neighbour
- **Category:** Web Application Security
- **Topic:** Insecure Direct Object Reference (IDOR)
- **Difficulty:** Beginner
- **Status:** Completed (100%)

## Overview

This room focuses on identifying and exploiting Insecure Direct Object Reference (IDOR), a web application vulnerability that occurs when an application fails to verify whether a user has permission to access a requested resource.

The practical challenge involved investigating the Wareville Gazette subscriber portal, manipulating a URL parameter, and accessing another user's private account information without proper authorization.

## Scenario

Following the investigation of the Wareville Gazette website, McSkidy became concerned about the security of its subscriber portal.

The portal contained sensitive subscriber information, including names, addresses, subscription details, and private account notes.

The objective was to determine whether an authenticated subscriber could access information belonging to other users by manipulating account identifiers.

## Learning Objectives

- Understand IDOR and its root cause.
- Identify user-controlled URL parameters.
- Perform manual parameter manipulation.
- Understand authentication and authorization.
- Identify broken access control vulnerabilities.
- Understand horizontal privilege escalation.
- Learn why encoding and hiding identifiers do not fix IDOR.
- Understand server-side authorization mechanisms.

## Tools Used

| Tool | Purpose |
|---|---|
| Web Browser | Accessing and inspecting the target application |
| Browser Address Bar | Manually modifying URL parameters |
| Base64 | Understanding identifier encoding and its limitations |

No automated exploitation tools were required for the practical challenge.

## Methodology and Practical Walkthrough

### Step 1: Accessing the Subscriber Portal

I accessed the target web application using the IP address provided by TryHackMe.

```text
http://MACHINE_IP/
```

I logged in using McSkidy's subscriber credentials provided in the room.

After successful authentication, the application displayed the subscriber's account information, including:

- Subscriber name
- Subscriber reference number
- Subscription details
- Email address
- Delivery address
- Private account notes

### Step 2: Identifying the User-Controlled Parameter

After logging in, I examined the URL displayed in the browser.

```text
http://MACHINE_IP/account.php?user_id=54
```

The URL contained a query parameter named `user_id`.

| Component | Description |
|---|---|
| account.php | Endpoint responsible for displaying account information |
| ? | Beginning of the query string |
| user_id | Parameter name |
| 54 | Parameter value representing McSkidy's account |

The corresponding HTTP request was:

```http
GET /account.php?user_id=54 HTTP/1.1
Host: MACHINE_IP
```

The application appeared to retrieve account information based on the supplied user identifier.

This made the parameter an interesting target for access control testing.

### Step 3: Testing for IDOR

To determine whether the application properly enforced authorization, I modified the `user_id` parameter while remaining authenticated as McSkidy.

**Original URL:**

```text
http://MACHINE_IP/account.php?user_id=54
```

**Modified URL:**

```text
http://MACHINE_IP/account.php?user_id=55
```

The application returned information belonging to another subscriber without verifying whether the authenticated user had permission to access that account.

The session remained unchanged. Only the requested account identifier was modified.

This demonstrated an Insecure Direct Object Reference vulnerability.

### Step 4: Enumerating Account Identifiers

I tested additional numerical identifiers to understand the extent of the vulnerability.

The application used predictable numerical account identifiers, making other subscriber accounts easy to discover.

Eventually, I requested the following account:

```text
http://MACHINE_IP/account.php?user_id=1
```

The corresponding HTTP request was:

```http
GET /account.php?user_id=1 HTTP/1.1
Host: MACHINE_IP
```

This account belonged to the Wareville Gazette's head of security.

The application returned private account information and confidential notes despite the current session belonging to McSkidy.

The challenge flag was located within the private account notes, completing the practical challenge.

## Attack Flow

```text
Authenticate as a Legitimate Subscriber
                  |
                  v
       Inspect the Account URL
                  |
                  v
       Identify user_id Parameter
                  |
                  v
        Modify the Account ID
                  |
                  v
     Missing Authorization Check
                  |
                  v
      Access Another User's Data
                  |
                  v
   Access Head of Security's Account
                  |
                  v
         Challenge Completed
```

## Root Cause of the Vulnerability

The application verified whether the user was authenticated but failed to verify whether the authenticated user was authorized to access the requested account.

The server trusted the `user_id` parameter supplied by the client.

### Vulnerable Application Logic

```text
1. Check whether the user is logged in.
2. Read user_id from the request.
3. Retrieve the requested account.
4. Return account information.
```

The missing step was verifying whether the authenticated user had permission to access the requested account.

### Secure Application Logic

```text
1. Check whether the user is logged in.
2. Identify the authenticated user from the session.
3. Read the requested account
