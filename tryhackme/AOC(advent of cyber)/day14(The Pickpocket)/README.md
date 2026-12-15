# Day 14 – Malware Awareness: The Pickpocket

## Room Information

- **Platform:** TryHackMe
- **Event:** Advent of Cyber 2026
- **Day:** 14
- **Room:** The Pickpocket
- **Topic:** Malware Awareness
- **Category:** Defensive Security
- **Difficulty:** Beginner
- **Status:** Completed

## Overview

This room focuses on understanding malware, different types of malicious software, and how information stealers compromise sensitive user data.

The practical challenge involved examining a simulated information stealer discovered on a recovered machine in Wareville. The objective was to understand the risks associated with browser-saved credentials and explore security measures that help prevent credential theft.

## Learning Objectives

- Understand malware and its purpose.
- Identify different types of malware.
- Understand how information stealers compromise sensitive information.
- Recognise common malware distribution methods.
- Understand the risks of storing passwords in browsers.
- Understand password managers and encrypted vaults.
- Learn the importance of Multi-Factor Authentication (MFA).
- Observe information-stealing behaviour in a controlled environment.

## Investigation

### Step 1 – Understanding Malware

Malware, short for malicious software, is software designed to damage systems, steal information, disrupt operations, or perform unauthorised activities.

Different types of malware serve different purposes.

| Malware Type | Description |
|---|---|
| Virus | Attaches itself to files or programs and spreads when executed. |
| Worm | Spreads automatically across systems and networks. |
| Trojan | Disguises itself as legitimate software to deceive users. |
| Ransomware | Restricts access to files or systems and demands payment. |
| Spyware | Secretly monitors user activity and collects information. |
| Information Stealer | Steals sensitive information such as credentials and session data. |
| Adware | Displays unwanted advertisements and may track user activity. |

The primary focus of this room was information-stealing malware.

### Step 2 – Understanding Information Stealers

An information stealer, also known as an infostealer, is a type of malware designed to collect sensitive information from compromised devices.

Potential targets include:

- Saved browser passwords
- Usernames
- Authentication credentials
- Session information
- Personal information

Unlike ransomware, information stealers often operate silently without causing immediately noticeable disruption to the victim's computer.

Stolen credentials can subsequently lead to unauthorised account access and identity theft.

### Step 3 – Understanding Malware Distribution

The room explained how attackers disguise malicious software as legitimate or desirable downloads.

Common distribution methods include:

- Cracked or pirated software
- Fake software downloads
- Malicious advertisements
- Misleading search results
- Malicious email attachments
- Suspicious download links

Users may unknowingly install malware while attempting to download legitimate-looking applications.

This demonstrates how social engineering can contribute to malware infections.

### Step 4 – Understanding Browser Password Security

Modern web browsers can store usernames and passwords to provide convenient automatic login functionality.

Although browsers generally encrypt stored credentials, malware running with sufficient access on a compromised device may still be able to access sensitive information.

The room demonstrated the security risks associated with relying entirely on browser-based password storage.

The effectiveness of credential protection depends on the browser, operating system, and security mechanisms in use.

### Step 5 – Examining the Simulated Information Stealer

The practical exercise was conducted inside an isolated TryHackMe virtual machine containing fictional user credentials.

The lab provided a harmless simulation of information-stealing malware using a Bash script and a Python helper.

The simulation demonstrated how stored browser credentials could become exposed when a device is compromised.

The resulting output illustrated the potential consequences of credential-stealing malware, including the exposure of usernames and passwords.

No real browser credentials or personal accounts were involved in the exercise.

### Step 6 – Examining Password Manager Protection

The second part of the practical exercise compared browser-stored credentials with credentials protected inside a locked password manager vault.

The password manager vault was protected using a master password.

When the simulation attempted to access the protected vault, it was unable to recover any credentials.

| Storage Method | Simulation Result |
|---|---|
| Browser-saved credentials | Credentials exposed |
| Locked password manager vault | No credentials recovered |

This demonstrated the additional protection that a properly secured password manager can provide against certain credential-stealing techniques.

However, password managers are not completely immune to malware, particularly when the vault is unlocked or the device itself is compromised.

### Step 7 – Understanding Multi-Factor Authentication

Multi-Factor Authentication (MFA) adds an additional layer of security beyond a password.

Common authentication factors include:

- Something you know — Password or PIN
- Something you have — Authentication device or security key
- Something you are — Fingerprint or facial recognition

Even if an attacker obtains a password, MFA can help prevent unauthorised account access.

However, stolen authenticated sessions may sometimes bypass additional login verification, making endpoint security equally important.

## Prevention and Mitigation

The room highlighted three primary security practices:

### 1. Use a Password Manager

- Store credentials inside an encrypted vault.
- Use a strong and unique master password.
- Generate unique passwords for different accounts.
- Avoid unnecessary duplicate credential storage.

### 2. Enable Multi-Factor Authentication

- Enable MFA wherever supported.
- Use authenticator applications or security keys.
- Protect important accounts with additional authentication factors.

### 3. Download Software Carefully

- Download applications from official websites or trusted app stores.
- Avoid cracked and pirated software.
- Avoid suspicious advertisements and download links.
- Verify unexpected email attachments before opening them.

Combining these security measures provides stronger protection than relying on a single security control.

## Tools and Technologies

- TryHackMe
- Linux virtual machine
- Linux terminal
- Bash scripting
- Python
- Simulated information stealer
- Password manager vault

## Skills Developed

- Malware awareness
- Malware classification
- Information stealer fundamentals
- Credential security
- Understanding malware distribution methods
- Social engineering awareness
- Password management
- Multi-Factor Authentication
- Endpoint security awareness
- Malware prevention and mitigation

## Key Takeaways

- Malware does not always produce visible symptoms.
- Information stealers can operate silently in the background.
- Legitimate-looking software may contain malicious components.
- Browser credential storage can become a target for malware.
- Encrypted password manager vaults provide additional credential protection.
- MFA reduces the risk of unauthorised account access.
- No single security measure provides complete protection.
- Safe downloading habits are essential for preventing malware infections.

## Conclusion

This room provided practical exposure to malware awareness, particularly information-stealing malware and credential theft.

The controlled simulation demonstrated the risks associated with compromised endpoints and the importance of encrypted password storage, Multi-Factor Authentication, and responsible downloading practices.

It also highlighted how combining multiple defensive security measures can reduce the risk of credential theft and account compromise.

## Disclaimer

This write-up is for educational purposes only. All practical activities were performed within an authorised TryHackMe lab environment using simulated malware and fictional credentials.
