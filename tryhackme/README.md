# Day 15 – Who Turned Out the Lights?

## Room Information

- **Platform:** TryHackMe
- **Event:** Advent of Cyber 2026
- **Day:** 15
- **Topic:** Network Traffic Analysis
- **Tool Used:** Wireshark
- **Status:** Completed (100%)

## Overview

This room focused on network traffic analysis using Wireshark. The objective was to investigate a simulated cyberattack that caused a power outage in Wareville by examining previously captured network traffic.

Through this challenge, I learned how to analyze packet captures, filter network traffic, examine HTTP requests and responses, and identify suspicious communication patterns.

## Learning Objectives

- Understand network packets and IP addresses.
- Understand packet capture files (PCAP).
- Navigate the Wireshark interface.
- Apply display filters to isolate relevant network traffic.
- Analyze HTTP requests and responses.
- Understand HTTP Basic Authentication and Base64 encoding.
- Identify suspicious User-Agent headers.
- Investigate network traffic from a SOC analyst's perspective.

## 1. Understanding Network Traffic

Network traffic refers to the data exchanged between devices across a network. This data is transmitted in smaller units called packets.

An IP packet contains information such as:

- Source IP address
- Destination IP address
- Protocol information
- Payload

### Common Network Protocols

| Protocol | Purpose |
|---|---|
| HTTP | Communication between web clients and servers |
| DNS | Resolves domain names into IP addresses |
| TCP | Provides reliable data transmission |
| IP | Provides addressing and routing of packets |

## 2. Understanding Packet Captures

A packet capture is a recording of network traffic collected at a particular network interface or observation point.

Packet capture files allow security analysts to investigate previous network activity without requiring the original communication to happen again.

Two capture files were provided in this room:

- `training.pcapng` – Used to understand Wireshark and practice traffic analysis.
- `blackout.pcapng` – Used to investigate the simulated power grid incident.

## 3. Exploring the Wireshark Interface

Wireshark provides three main sections for analyzing network traffic.

| Section | Description |
|---|---|
| Packet List | Displays captured packets |
| Packet Details | Displays protocol information and individual packet fields |
| Packet Bytes | Displays raw packet data in hexadecimal and ASCII |

### Packet List Columns

| Column | Description |
|---|---|
| No. | Packet number |
| Time | Time of packet capture |
| Source | Sender's address |
| Destination | Receiver's address |
| Protocol | Identified network protocol |
| Length | Packet size in bytes |
| Info | Summary of packet activity |

## 4. Filtering Network Traffic

Network captures can contain large amounts of unrelated traffic. Wireshark display filters help analysts focus on relevant packets.

The following display filter was used to isolate HTTP traffic:

`http`

Display filters only change which packets are visible. They do not delete packets from the original capture file.

## 5. Following Network Streams

Wireshark's Follow Stream feature helps reconstruct communication between devices.

I explored how individual packets can be reassembled into a readable conversation containing HTTP requests and responses.

This feature helps security analysts understand communication patterns and investigate suspicious network activity.

## 6. Analyzing HTTP Headers

During the investigation, I examined important HTTP headers.

### User-Agent Header

The User-Agent header provides information about the client application sending an HTTP request.

Unusual or repeated User-Agent values can help analysts identify potentially suspicious traffic. However, these values can be modified and should not be treated as definitive evidence of an attack.

### Authorization Header

The Authorization header carries authentication information.

The room demonstrated the security risks associated with HTTP Basic Authentication over unencrypted HTTP.

### Base64 Encoding

Base64 is an encoding mechanism that represents data using printable characters.

An important lesson from this exercise was that Base64 is not encryption and does not provide confidentiality.

HTTPS should be used to protect sensitive authentication information during transmission.

## 7. Practical Investigation – Catching the GET Bandits

The practical challenge involved investigating the `blackout.pcapng` capture to understand the simulated attack against Wareville's power grid.

During the investigation, I:

- Analyzed captured network traffic using Wireshark.
- Distinguished relevant HTTP traffic from unrelated packets.
- Identified a repeated suspicious User-Agent signature.
- Examined communication involving the power grid administration system.
- Identified insecure transmission of authentication information.
- Correlated network evidence to understand the simulated incident.
- Successfully completed the investigation and all room questions.

## 8. Security Findings and Mitigation

| Security Finding | Recommended Mitigation |
|---|---|
| Unencrypted HTTP communication | Enforce HTTPS using TLS |
| Exposure of authentication information | Use secure authentication mechanisms |
| Suspicious HTTP request patterns | Monitor network traffic and application logs |
| Unauthorized administrative activity | Implement strong access controls and MFA |
| Potentially compromised credentials | Rotate credentials and investigate affected accounts |

## Skills Gained

- Network Traffic Analysis
- Wireshark
- PCAP Analysis
- HTTP Protocol Analysis
- Network Protocol Identification
- Packet Inspection
- Suspicious Traffic Identification
- Network Forensics Fundamentals
- SOC Investigation Fundamentals

## Key Takeaways

- Network captures provide valuable evidence during cybersecurity investigations.
- Unencrypted HTTP can expose sensitive information.
- Base64 encoding does not provide security or confidentiality.
- Wireshark helps analysts reconstruct and understand network communication.
- Repeated traffic patterns can serve as useful investigation indicators.
- HTTPS, secure authentication, access controls, and continuous monitoring are essential for protecting sensitive systems.

## Conclusion

This room helped me strengthen my networking fundamentals and develop practical experience in network traffic analysis using Wireshark.

It also improved my understanding of how SOC analysts investigate security incidents, identify suspicious network activity, and use packet captures as evidence during cybersecurity investigations.

## Disclaimer

All activities were performed within an authorized TryHackMe learning environment for educational purposes. Challenge flags and authentication credentials have been intentionally excluded from this write-up.
