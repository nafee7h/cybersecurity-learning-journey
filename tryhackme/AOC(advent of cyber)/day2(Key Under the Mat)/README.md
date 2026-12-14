# Day 2 – Key Under the Mat

## Room Overview

- **Platform:** TryHackMe
- **Event:** Advent of Cyber 2026
- **Topic:** Password Security
- **Difficulty:** Beginner
- **Status:** Completed (100%)

## Scenario

McSkidy discovered unauthorized access to SleighTrack, Wareville's gift-tracking system. Attackers compromised multiple elf accounts and modified shipment routes across three regions.

The investigation revealed that the compromised accounts used weak and predictable passwords.

The objective of this challenge was to understand password-related attacks, identify common password mistakes, and learn how to protect user accounts.

## 1. What Makes a Password Weak?

A weak password is a password that an attacker can easily guess, discover, or crack.

Common password mistakes include:

- Using short and common passwords.
- Using personal information such as names and birth dates.
- Using dictionary words.
- Using keyboard patterns such as `qwerty`.
- Reusing passwords across multiple accounts.
- Storing passwords in unsecured notes or text files.

### Examples of Weak Passwords

| Password | Reason |
|---|---|
| `123456` | Predictable numeric sequence |
| `password` | Common dictionary word |
| `sarah1990` | Personal information |
| `qwerty` | Keyboard walk pattern |
| `iloveyou` | Common phrase |
| `Fluffy99` | Predictable name and number combination |

## 2. Common Password Attacks

### Brute Force Attack

An attacker systematically attempts possible character combinations to discover a password.

Short passwords are particularly vulnerable to this technique.

### Dictionary Attack

An attacker uses a predefined list of common words, phrases, and previously leaked passwords to guess a password.

Predictable substitutions and common dictionary words are vulnerable to this attack.

### Credential Stuffing

An attacker uses previously leaked username and password combinations to attempt authentication on other websites or services.

This attack takes advantage of password reuse.

## 3. Creating Strong Passwords

The room explained three important characteristics of strong passwords:

- **Length:** Use long passwords, preferably at least 16 characters.
- **Unpredictability:** Avoid recognizable patterns and use randomly selected characters or unrelated words.
- **Uniqueness:** Use a different password for every account.

### Password Improvement Example

The room demonstrated how a weak password could be improved progressively.

| Stage | Example |
|---|---|
| Weak password | `dragon` |
| Increased length | `dragoncastlefirekingdom` |
| Unrelated words | `marbletrumpetcactusrailway` |
| Additional complexity | `m4rbl3-Trump3t-c4ctu5-r4i1W4y@#!` |

Length and randomness are more important than simply replacing letters with numbers or special characters.

These examples are for educational purposes and should not be used as actual passwords.

## 4. Password Managers

A password manager is a secure vault used to generate, store, and manage passwords.

Benefits include:

- Generating strong and random passwords.
- Reducing password reuse.
- Encrypted password storage.
- Automatically filling login credentials.
- Managing multiple account credentials.
- Providing breach alerts, where supported.

The master password is used to unlock the password vault.

### Examples

- 1Password – Cloud-based password manager.
- KeePass – Local password manager.

## 5. Multi-Factor Authentication (MFA)

Multi-Factor Authentication adds another layer of security by requiring two or more authentication factors from different categories.

| Authentication Factor | Examples |
|---|---|
| Something you know | Password or PIN |
| Something you have | Phone, authenticator app, or security key |
| Something you are | Fingerprint or facial recognition |

MFA reduces the risk of unauthorized access even when a password has been compromised.

## 6. Practical Challenges

The room provided an interactive password security simulation called **PassSec**.

I completed the following three challenges:

### Challenge 1 – The Break-In

Focused on password security weaknesses and defensive practices.

### Challenge 2 – The Stalker's Notebook

Demonstrated the security risks associated with publicly available personal information and predictable passwords.

### Challenge 3 – The Spare Key

Highlighted the importance of Multi-Factor Authentication in protecting accounts against compromised credentials.

All three challenges were successfully completed.

## Tools and Environment

- TryHackMe
- PassSec interactive simulation
- Web browser

No AttackBox or virtual machine was required for this challenge.

## Key Takeaways

- Weak passwords can lead to unauthorized account access.
- Password reuse increases the impact of credential leaks.
- Personal information shared online can help attackers guess passwords.
- Password length, randomness, and uniqueness improve password security.
- Password managers help users maintain unique credentials.
- MFA provides additional protection against credential-based attacks.

## Conclusion

This challenge improved my understanding of password security, common credential-based attacks, and effective defensive measures.

It also demonstrated how predictable human behavior can introduce security weaknesses and why strong authentication practices are important in both personal and enterprise environments.

## Disclaimer

This write-up is intended for educational purposes and documents my learning through an authorized TryHackMe training environment.
