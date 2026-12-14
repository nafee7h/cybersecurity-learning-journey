# Day 3 – Gone Phishing

## Room Overview

- **Platform:** TryHackMe
- **Event:** Advent of Cyber 2026
- **Topic:** Phishing and Social Engineering
- **Difficulty:** Beginner
- **Status:** Completed (100%)

## Scenario

McSkidy discovered that the entire town of Wareville had been deserted after its residents received a fraudulent email offering a fully paid December holiday.

The email impersonated a trusted authority and convinced residents to leave the town. Meanwhile, malicious traffic was targeting Wareville's systems.

McSkidy recognized the phishing attempt and remained behind to defend the town.

The objective of this challenge was to understand phishing attacks, recognize suspicious emails, and distinguish legitimate communications from malicious ones.

## 1. What Is Phishing?

Phishing is a cyberattack in which attackers use deceptive electronic communications to manipulate victims into performing specific actions.

These actions may include:

- Clicking malicious links.
- Entering login credentials on fraudulent websites.
- Disclosing sensitive information.
- Approving fraudulent payments.

Phishing is a form of **social engineering** because it primarily targets human behavior and judgment rather than technical vulnerabilities.

## 2. Why Phishing Works

Attackers exploit psychological factors to persuade victims into trusting malicious messages.

The room explained three major persuasion techniques:

| Technique | Description |
|---|---|
| Authority | Impersonating a trusted organization, employer, or individual. |
| Tempting Offer | Offering unexpected rewards, prizes, or benefits. |
| Urgency | Creating time pressure to prevent careful verification. |

In the Wareville scenario, the phishing email combined all three techniques by impersonating an employer, offering a paid holiday, and encouraging immediate action.

## 3. Phishing Attack Lifecycle

The room demonstrated the general lifecycle of a phishing campaign.

1. **Target Selection:** Attackers identify their intended victims.
2. **Creating the Bait:** A deceptive message is prepared to attract the victims.
3. **Delivery:** The fraudulent message is distributed.
4. **Victim Interaction:** Victims interact with malicious links or requests.
5. **Attacker Objective:** Attackers obtain credentials or achieve another malicious objective.

Understanding this lifecycle helps identify opportunities to detect and prevent phishing attacks.

## 4. AI and Modern Phishing

Artificial intelligence has made phishing campaigns more convincing and difficult to identify.

Attackers can use AI to generate:

- Personalized phishing messages.
- Professionally written emails.
- Messages with accurate grammar and spelling.
- Large numbers of unique email variations.

Poor grammar and spelling mistakes are therefore no longer reliable indicators of phishing.

Even a professionally written email can be malicious.

## 5. Identifying Phishing Red Flags

The room introduced five important warning signs.

### 5.1 Sender Address vs Display Name

The display name of an email can be misleading.

An attacker may use the name of a trusted organization while sending the email from an unrelated address.

Always expand the sender details and inspect the actual email address.

### 5.2 Lookalike Domains

Lookalike domains are deceptive domain names designed to resemble legitimate ones.

Examples from the training scenario:

| Domain | Description |
|---|---|
| `wareville.thm` | Legitimate domain |
| `wareviIle.thm` | Visually similar character substitution |
| `wareville-hr.thm` | Additional word to appear legitimate |
| `warevile.thm` | Missing character |

Carefully inspecting domain names helps identify impersonation attempts.

### 5.3 Masked Links

The visible text of a hyperlink does not necessarily represent its actual destination.

A button displaying "Confirm my holiday" could redirect the user to a fraudulent website.

The actual destination should be inspected before clicking.

### 5.4 Urgency and Pressure

Phishing emails often create artificial deadlines or threaten negative consequences.

Examples include:

- Immediate account suspension.
- Expiring rewards.
- Urgent password changes.
- Unexpected payment requests.

These techniques encourage victims to act without verifying the request.

### 5.5 Generic Greetings

Generic greetings such as "Dear Customer" may indicate that a message was distributed to multiple recipients.

However, personalized greetings do not guarantee that an email is legitimate.

## 6. Checking Links Before Clicking

The room demonstrated how to inspect hyperlink destinations without intentionally visiting the website.

### Desktop

Hover the mouse pointer over the hyperlink and inspect the destination URL displayed by the browser or email application.

### Mobile

Long-press the hyperlink to inspect its destination, where supported.

### Shortened URLs

URL-shortening services can conceal the final destination of a hyperlink.

The room discussed a phishing incident involving a fraudulent Google security alert that contained a shortened `bit.ly` link.

Unexpected shortened links should be treated with caution.

## 7. Second-Channel Verification

Second-channel verification involves confirming a suspicious request through a separate, trusted communication method.

For example, if an unexpected email claims to be from an employer, the recipient can contact the employer using a previously verified phone number or official communication platform.

Contact details provided inside a suspicious email should not be trusted for verification.

## 8. Practical Challenge – The Verdict

The practical challenge involved analyzing messages inside a simulated Wareville email inbox.

For each email, I followed the verification process:

1. Inspected the sender's actual email address.
2. Checked the sender's domain for impersonation.
3. Examined the destination of hyperlinks.
4. Evaluated the greeting, offer, urgency, and request.
5. Classified the email as legitimate or phishing.
6. Reviewed the feedback provided by the simulation.

The challenge demonstrated that not every urgent email is malicious and not every professionally written email is legitimate.

A phishing message may even originate from a legitimate email address if the sender's account has been compromised.

I successfully cleared the required passing threshold and completed the challenge.

## Tools and Environment

- TryHackMe
- Wareville interactive email inbox
- Web browser
- Manual email analysis
- URL and domain inspection

## Key Takeaways

- Phishing exploits human trust and decision-making.
- Social engineering does not necessarily require a software vulnerability.
- Email display names can be misleading.
- Lookalike domains are common indicators of impersonation.
- Hyperlink destinations should be verified before clicking.
- AI-generated phishing emails can appear highly professional.
- Unexpected requests should be verified through a trusted second channel.
- Spam filters and automated security controls cannot detect every phishing attempt.
- Suspicious emails should be reported rather than interacted with.

## Conclusion

This challenge improved my understanding of phishing, social engineering, email analysis, and common techniques used to manipulate users.

The practical simulation helped me develop a structured approach to identifying suspicious emails and distinguishing legitimate communications from phishing attempts.

The most important defensive approach learned from this room was:

**Verify the source → Verify the destination → Verify the request → Report suspicious activity.**

## Disclaimer

This write-up is intended for educational purposes and documents my learning through an authorized TryHackMe training environment.
