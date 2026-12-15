# Advent of Cyber 2026 – Day 8: Behind Every Door

## Room Information

- **Platform:** TryHackMe
- **Event:** Advent of Cyber 2026
- **Day:** 08
- **Room:** Behind Every Door
- **Category:** Web Application Security
- **Topic:** Directory Brute-Forcing
- **Difficulty:** Beginner
- **Status:** Completed (100%)

## Overview

This room focuses on directory brute-forcing, web content discovery, and identifying sensitive information exposed through insecure web server configurations.

The practical challenge involved investigating the Wareville Gazette website, discovering a hidden administrative panel using Gobuster, identifying an exposed configuration file containing login credentials, and gaining access to the administrative dashboard.

## Scenario

McSkidy identified that the GET Bandits were targeting websites by discovering hidden and improperly protected resources.

Their next suspected target was the Wareville Gazette, a local newspaper website. The objective was to investigate the website, identify hidden resources, and discover potential security weaknesses before the attackers could exploit them.

## Learning Objectives

- Understand hidden directories and files in web applications.
- Learn directory brute-forcing and content discovery.
- Understand dictionary attacks and pure brute-force attacks.
- Perform web enumeration using Gobuster.
- Interpret HTTP response status codes.
- Identify exposed configuration files and credentials.
- Understand the risks of security misconfiguration.

## Tools Used

| Tool | Purpose |
|---|---|
| Gobuster | Directory and file enumeration |
| Web Browser | Website inspection and manual verification |
| Linux Terminal | Executing enumeration commands |
| common.txt | Wordlist for content discovery |

## Methodology and Practical Walkthrough

### Step 1: Initial Website Reconnaissance

I accessed the target website using the IP address provided by TryHackMe.

```text
http://MACHINE_IP/
```

The website appeared to be a normal newspaper application containing news articles, navigation menus, and a search bar.

However, there were no visible links to an administrative panel or staff login page.

This suggested that additional application endpoints might exist without being publicly linked.

### Step 2: Directory Enumeration Using Gobuster

I performed directory enumeration using Gobuster and the common.txt wordlist.

```bash
gobuster dir -u http://MACHINE_IP -w /usr/share/wordlists/dirb/common.txt
```

**Command breakdown:**

| Parameter | Description |
|---|---|
| gobuster | Executes the Gobuster tool |
| dir | Enables directory and file enumeration mode |
| -u | Specifies the target URL |
| -w | Specifies the wordlist |

Gobuster sends HTTP requests using potential directory and file names from the wordlist and analyzes the server responses to identify interesting resources.

### Step 3: Analyzing HTTP Status Codes

During enumeration, HTTP response codes helped identify potentially accessible resources.

| Status Code | Meaning |
|---|---|
| 200 | OK – Request successful |
| 301 | Moved Permanently – Resource redirects |
| 403 | Forbidden – Access denied |
| 404 | Not Found – Requested resource not found |

These responses provide useful information about how the web server handles requested paths.

However, status codes alone do not confirm a vulnerability. Discovered resources should be manually verified.

### Step 4: Discovering the Hidden Admin Panel

The initial enumeration revealed the following administrative endpoint:

```text
/admin
```

I accessed the discovered endpoint through the browser.

```text
http://MACHINE_IP/admin
```

The endpoint contained an administrative login page that was not linked from the public homepage.

Although the login page was hidden from normal visitors, it was discoverable through directory enumeration.

### Step 5: Enumerating Configuration Files

After discovering the administrative panel, I performed another Gobuster scan to search for files with the `.env` extension.

```bash
gobuster dir -u http://MACHINE_IP -w /usr/share/wordlists/dirb/common.txt -x env
```

The additional `-x env` parameter instructs Gobuster to test filenames with the `.env` extension alongside the original wordlist entries.

This scan revealed an exposed configuration file:

```text
/config.env
```

Configuration files are particularly interesting during web application security assessments because they may contain sensitive application settings, database credentials, API keys, or authentication secrets.

### Step 6: Identifying Exposed Credentials

I accessed the configuration file directly through the browser.

```text
http://MACHINE_IP/config.env
```

The file was publicly accessible without authentication and contained sensitive CMS configuration information.

The exposed information followed this structure:

```text
APP_NAME=Wareville Gazette CMS
CMS_USERNAME=admin
CMS_PASSWORD=[REDACTED]
```

This confirmed a sensitive information disclosure vulnerability caused by an improperly exposed configuration file.

### Step 7: Accessing the Administrative Dashboard

Using the credentials obtained from the configuration file, I authenticated through the previously discovered administrative login page.

After successful authentication, I gained access to the Wareville Gazette CMS staff dashboard.

The dashboard contained administrative sections and unpublished draft articles.

The challenge flag was successfully obtained, completing the room.

## Attack Flow

```text
Initial Website Reconnaissance
              |
              v
     Directory Enumeration
              |
              v
    Hidden Admin Panel Found
              |
              v
  File Extension Enumeration
              |
              v
   Exposed config.env Found
              |
              v
     Credential Disclosure
              |
              v
     Administrative Login
              |
              v
    Admin Dashboard Access
              |
              v
       Challenge Completed
```

## Vulnerabilities Identified

### 1. Security Misconfiguration

A sensitive configuration file was stored in a location accessible through the web server.

### 2. Sensitive Information Disclosure

The exposed configuration file contained administrative credentials in plaintext.

### 3. Security Through Obscurity

The administrative endpoint was not publicly linked. However, hiding an endpoint does not prevent attackers from discovering it.

The hidden endpoint itself was not the primary vulnerability. The exposed credentials allowed the administrative authentication mechanism to be compromised.

## Potential Impact

In a real-world application, similar vulnerabilities could lead to:

- Unauthorized administrative access.
- Exposure of confidential application information.
- Access to unpublished or restricted content.
- Unauthorized modification of website content.
- Credential compromise.
- Potential further compromise of the application.

## Dictionary Attack vs Pure Brute-Force

| Dictionary Attack | Pure Brute-Force |
|---|---|
| Uses predefined wordlists | Tries every combination within a defined search space |
| Generally faster | Generally slower |
| Depends on wordlist coverage | Depends on search space and available resources |
| Used by Gobuster in this challenge | Exhaustively tests possible combinations |

## Mitigation and Prevention

- Store sensitive configuration files outside publicly accessible web directories.
- Configure web servers to deny access to sensitive files.
- Remove unnecessary backup and configuration files from production environments.
- Implement strong authentication and authorization.
- Enable multi-factor authentication for administrative accounts.
- Rotate exposed credentials immediately.
- Use secure secret management mechanisms.
- Monitor web server logs for suspicious enumeration activity.
- Implement appropriate rate limiting.
- Conduct regular web application security assessments.
- Never rely solely on hidden URLs as a security mechanism.

## Key Concepts Learned

- Web application reconnaissance
- Directory brute-forcing
- File and directory enumeration
- Wordlist-based content discovery
- HTTP status code analysis
- Sensitive information disclosure
- Security misconfiguration
- Credential exposure
- Administrative access
- Security through obscurity

## Conclusion

This room demonstrated how a seemingly normal website can contain hidden endpoints and improperly exposed sensitive files.

By combining directory enumeration, file discovery, and manual verification, I identified exposed administrative credentials and successfully accessed the application's administrative dashboard.

The most important takeaway from this challenge is that hiding sensitive resources does not make them secure. Proper access controls, secure configuration management, and regular security testing are essential for protecting web applications.

## Room Link

[TryHackMe – Behind Every Door](https://tryhackme.com/room/directorybruteforcing-aoc2026-x8fj2k4rqp)

## Disclaimer

This write-up is intended for educational purposes only. All security testing was performed within an authorized TryHackMe lab environment. Sensitive credentials and challenge flags have been intentionally omitted.
