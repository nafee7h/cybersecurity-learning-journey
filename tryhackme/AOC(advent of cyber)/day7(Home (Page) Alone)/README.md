# Day 07 – Home (Page) Alone

## Overview

- **Platform:** TryHackMe
- **Event:** Advent of Cyber 2026
- **Topic:** Web Fundamentals and Phishing Analysis
- **Difficulty:** Beginner
- **Status:** Completed

## Scenario

McSkidy investigates a suspicious URL discovered in the phishing email from the previous investigation. The URL leads to a fake holiday gift portal designed to collect sensitive employee information.

The objective of this room was to investigate the phishing website, understand its underlying source code, and analyse how browsers communicate with web servers.

## Learning Objectives

- Understand the fundamentals of HTML, CSS and JavaScript.
- Understand DNS resolution and domain names.
- Analyse HTTP requests and responses.
- Understand HTTP methods, headers and status codes.
- Investigate the purpose of a phishing website.

## Investigation Process

### Step 1 – Identifying the Suspicious Website

The phishing email contained a URL directing employees to a fake holiday gift portal.

```text
https://tbfc-holiday-2026.thm/confirm
```

The website attempted to collect employee names, department details, applications used, security software information and system passwords.

### Step 2 – Analysing the Website Source Code

I examined the website's source code using the interactive environment provided by TryHackMe.

The investigation involved understanding three fundamental web technologies:

- **HTML:** Defines the structure, content and forms of a webpage.
- **CSS:** Controls the visual appearance of the website.
- **JavaScript:** Provides dynamic behaviour and interactivity.

By examining the HTML form, I understood how the website was designed to collect and submit user information.

### Step 3 – Understanding DNS Resolution

Before communicating with a web server, the browser needs to resolve the domain name into an IP address.

The investigation revealed the following DNS information:

```text
Domain: tbfc-holiday-2026.thm
IP Address: 10.10.87.42
```

DNS resolution allows the browser to locate the server hosting the website.

### Step 4 – Analysing the HTTP Request

I examined the HTTP request generated when accessing the suspicious webpage.

```http
GET /confirm HTTP/1.1
Host: tbfc-holiday-2026.thm
User-Agent: Mozilla/5.0
Accept: text/html
```

The request revealed the following information:

- `GET` – HTTP method used to retrieve the webpage.
- `/confirm` – Requested resource.
- `Host` – Destination domain.
- `User-Agent` – Browser or client identifier.
- `Accept` – Content type accepted by the browser.

### Step 5 – Analysing the HTTP Response

The web server returned the following response headers:

```http
HTTP/1.1 200 OK
Content-Type: text/html
Content-Length: 1842
Set-Cookie: session=abc123; HttpOnly
```

The response demonstrated how a server returns webpage content, status codes, headers and cookies.

The `HttpOnly` attribute prevents client-side JavaScript from directly accessing the cookie.

### Step 6 – Understanding Data Submission

The phishing website used a GET request to load the webpage and a POST request to submit information entered by the victim.

This demonstrated how attackers can misuse ordinary web technologies and HTTP methods to collect sensitive information.

## Investigation Findings

| Indicator | Finding |
|---|---|
| Suspicious domain | `tbfc-holiday-2026.thm` |
| Server IP address | `10.10.87.42` |
| User-Agent | `Mozilla/5.0` |
| HTTP status code | `200 OK` |
| Attack type | Phishing |
| Threat actors | GET Bandits |
| Objective | Credential and confidential information collection |

## Tools and Technologies

- TryHackMe interactive web environment
- HTML
- CSS
- JavaScript
- DNS
- HTTP/HTTPS

## Key Takeaways

- Website source code can reveal how user information is collected and submitted.
- DNS analysis helps identify the infrastructure behind suspicious domains.
- HTTP requests and responses provide valuable information during security investigations.
- HTTPS encryption does not guarantee that a website is legitimate.
- Phishing websites can collect credentials and organisational information without requiring sophisticated technologies.

## Conclusion

This room strengthened my understanding of web fundamentals, HTTP communication and phishing website analysis. It demonstrated how basic web technologies can be misused for credential harvesting and information gathering, and how understanding these technologies can help cybersecurity professionals investigate suspicious websites.

## Disclaimer

This write-up is intended for educational purposes only. All activities were performed within the authorised TryHackMe learning environment.
