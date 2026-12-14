# TryHackMe: Open House (Advent of Cyber 2026, Day 5)

**Room:** Open House
**Platform:** TryHackMe
**Event:** Advent of Cyber 2026, Day 5
**Difficulty / Time:** Easy, ~60 min
**Topics:** OSINT, robots.txt, file metadata, username reuse
**Status:** Completed (100%)

---

## Overview

The town of Wareville was hit by a personalised phishing campaign. Every resident got a different email, and each one mentioned details only someone who knew them would know (a bakery name, a boat, an employer). Nothing was hacked. The attacker simply collected publicly available information, which is **OSINT (Open Source Intelligence)**.

In this room you act as the attacker and look at the fictional newspaper site, *The Wareville Gazette*, to see what it gives away.

## Learning Objectives

- Understand what OSINT is and why attackers start with it
- Find pages a website did not intend you to visit
- Read hidden details stored inside a file
- Follow a username to the person behind it

---

## Task 1: Everybody Got the Same Email

Story intro and setup. The room explains the phishing scenario and how to start the AttackBox and Lab Machine. No answer was needed.

## Task 2: Looking Up Wareville

### Key concept: OSINT

OSINT means information that is publicly available to anyone. Reading a company's staff page or someone's public profile counts. It involves no hacking, no passwords and no broken laws, and the target never knows you looked. That makes it both powerful and hard to detect.

### Step 1: Browse the public site

I opened `http://MACHINE_IP` in Firefox on the AttackBox. The site is a normal small-town newspaper with sections like *Front Page*, *Our Team*, *Harbour*, *Town Council* and *Notices*. Staff names and job titles appear in bylines (e.g. *Jamie Frostwood, Features Editor*). Staff emails follow a predictable pattern:

```
firstname.lastname@gazette.thm
```

So anyone's address can be guessed without ever being told it.

### Step 2: Check `robots.txt`

`robots.txt` sits at the root of a site and tells search engines which pages not to index. Two things to remember:

1. It is **public**, so anyone can read it.
2. "Please don't index this" is **not** "you can't go here". It only asks search engines to look away.

```
http://MACHINE_IP/robots.txt
```

The `Disallow:` line pointed to a path that isn't linked anywhere on the site. Visiting it loaded the page fine. It wasn't hidden, just unlinked.

```
Disallow: /<hidden-path>
```

### Step 3: Download the report

The hidden page hosted an old annual report PDF (`WarevilleGazetteAnnualReport2025.pdf`). I saved it to the machine, and Firefox put it in `~/Downloads`.

### Step 4: Read the metadata with exiftool

Every file stores metadata about itself, such as the program that made it, the date and often the author's account name. None of it shows when you open the file.

```bash
exiftool Downloads/WarevilleGazetteAnnualReport2025.pdf
```

Trimmed output:

```
File Name     : WarevilleGazetteAnnualReport2025.pdf
File Type     : PDF
Create Date   : 2025:11:14 09:42:17+00:00
Creator       : Microsoft Word
Producer      : Microsoft Word
Title         : The Wareville Gazette - Annual Report 2025
Author        : jfrostwood
```

The `Author` field wasn't a real name. It was the **computer login username**: `jfrostwood`.

### Step 5: Pivot on the username

People reuse handles across social media, forums, gaming and work systems, so one username becomes a thread to pull. Tools like **Sherlock** and **WhatsMyName** check a single username against hundreds of sites at once.

Searching `jfrostwood` on the Gazette site turned up the unlinked staff page with a real name, job title, email and a personal bio.

That gives an attacker a name, a face, a job, an email address and personal details, which is everything needed for a convincing phishing email.

---

## Task 3: What the Town Gave Away

Nothing was hacked or stolen. Everything was public:

- A public staff page
- A forgotten, unlinked page
- A PDF with leftover metadata
- A reused username
- A public bio

### Answers

| Question | Answer |
|---|---|
| What is the name of the file that tells search engines which pages to skip? | `robots.txt` |
| Which username is stored in the report's metadata? | `jfrostwood` |
| Which member of Gazette staff does that username belong to? | `Jamie Frostwood` |

---

## Tools Used

| Tool | Purpose |
|---|---|
| Firefox | Browsing the site and `robots.txt` |
| exiftool | Reading file metadata |
| Sherlock / WhatsMyName | Username enumeration (covered in theory) |

## Key Takeaways

- **OSINT is the first step of most attacks.** Attackers read before they hack.
- **`robots.txt` is not security.** It lists exactly what you'd rather people not find.
- **Unlinked does not mean hidden.** Security through obscurity fails.
- **Files leak metadata.** Strip it before publishing documents or images.
- **Usernames are identifiers.** Reusing one across sites lets anyone connect your accounts.

## Defensive Notes

- Don't rely on `robots.txt` to protect sensitive pages; use authentication.
- Remove metadata from files before publishing them (e.g. Word's *Inspect Document*, or `exiftool -all= file`).
- Use different usernames for work and personal accounts.
- Limit staff details on public pages, since they feed phishing.
- Train staff to question emails that seem unusually well informed.

---

*Part of my Advent of Cyber 2026 write-up series.*
