
# Day 15 – Network Traffic Analysis: Who Turned Out the Lights?

## Room Information

- Platform: TryHackMe
- Event: Advent of Cyber 2026
- Day: 15
- Topic: Network Traffic Analysis
- Tool Used: Wireshark
- Category: Blue Team / Network Security
- Status: Completed (100%)

## Overview

This room focuses on network traffic analysis using Wireshark to investigate a simulated cybersecurity incident.

The scenario involves a power outage in Wareville caused by the GET Bandits. A packet capture recorded by the Security Operations Centre (SOC) was provided to investigate suspicious network activity and understand how the incident occurred.

The objective was to analyse captured network traffic, identify suspicious HTTP requests and reconstruct network conversations.

## Learning Objectives

- Understand network traffic and packets.
- Understand source and destination IP addresses.
- Learn about common network protocols.
- Understand packet capture files (PCAP).
- Analyse network traffic using Wireshark.
- Apply display filters to isolate relevant traffic.
- Understand HTTP requests and responses.
- Examine HTTP headers.
- Reconstruct network conversations.
- Identify suspicious traffic patterns.

## 1. Network Traffic Fundamentals

Network traffic refers to data exchanged between devices over a network.

### Packets

A packet is a small unit of data transmitted across a network.

An IP packet contains information such as:

- Source IP address
- Destination IP address
- Protocol information
- Payload

### IP Addresses

IP addresses identify network interfaces and help deliver packets to their destinations.

- Source IP: Identifies the sender.
- Destination IP: Identifies the intended receiver.

### Network Protocols

| Protocol | Purpose |
|----------|---------|
| HTTP | Transfers web requests and responses |
| DNS | Resolves domain names to IP addresses |
| TCP | Provides reliable, ordered data transmission |
| HTTPS | Protects HTTP communication using encryption |

## 2. Packet Capture (PCAP)

A packet capture is a recording of network packets observed during a specific period.

Packet capture files are useful for:

- Network troubleshooting
- Security monitoring
- Incident investigation
- Network forensics
- Identifying suspicious communication

The room provided PCAPNG files containing recorded network traffic for analysis.

## 3. Introduction to Wireshark

Wireshark is a free and open-source network protocol analyser used to capture and inspect network traffic.

### Wireshark Interface

Wireshark contains three main sections:

| Section | Description |
|---------|-------------|
| Packet List | Displays captured packets |
| Packet Details | Displays protocol and header information |
| Packet Bytes | Displays raw packet data |

### Packet List Columns

| Column | Description |
|--------|-------------|
| No. | Packet number |
| Time | Packet capture time |
| Source | Sender's IP address |
| Destination | Receiver's IP address |
| Protocol | Network protocol |
| Length | Packet length in bytes |
| Info | Summary of packet activity |

## 4. Wireshark Display Filters

Display filters help isolate relevant packets without modifying the original capture file.

Examples of basic display filters:

| Filter | Purpose |
|--------|---------|
| `http` | Display HTTP traffic |
| `tcp` | Display TCP traffic |
| `dns` | Display DNS traffic |
| `tls` | Display TLS traffic |

Filtering reduces unnecessary network traffic and makes investigations more efficient.

## 5. HTTP Traffic Analysis

HTTP traffic analysis helps security analysts understand communication between clients and web servers.

Important information includes:

- HTTP request methods
- Requested resources
- HTTP response status codes
- Request and response headers
- Client and server communication

### HTTP Status Codes

| Status Code | Meaning |
|-------------|---------|
| 200 | OK |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 500 | Internal Server Error |

## 6. Following Network Streams

Wireshark provides stream reconstruction features that allow analysts to examine related network packets as a complete conversation.

This helps analysts understand the relationship between requests and responses instead of examining every packet individually.

## 7. HTTP Headers and Authentication

### User-Agent Header

The User-Agent header provides information about the client application sending an HTTP request.

Unusual or repeated User-Agent values may help security analysts identify suspicious traffic.

However, User-Agent values can be modified and should not be treated as definitive proof of an attack.

### Authorization Header

The Authorization header carries authentication information in HTTP requests.

The room demonstrated how insecure HTTP communication can expose sensitive authentication information.

### Base64 Encoding

Base64 converts binary data into a text-based representation.

Base64 is encoding, not encryption, and does not provide confidentiality.

Sensitive authentication information should be protected using HTTPS.

## 8. Practical Investigation – Catching the GET Bandits

The practical exercise involved investigating the provided `blackout.pcapng` capture file.

During the investigation, I:

- Examined recorded network packets.
- Isolated relevant HTTP traffic.
- Analysed communication between network devices.
- Examined HTTP requests and responses.
- Identified unusual User-Agent patterns.
- Investigated suspicious administrative activity.
- Identified insecure transmission of authentication information.
- Reconstructed network conversations.
- Successfully completed all investigation tasks.

The exercise demonstrated how network traffic analysis can help identify suspicious behaviour and support cybersecurity incident investigations.

## 9. Security Recommendations

- Use HTTPS instead of unencrypted HTTP.
- Implement strong authentication mechanisms.
- Enforce proper access controls.
- Monitor unusual network activity.
- Implement network intrusion detection systems.
- Maintain security logs.
- Investigate suspicious traffic patterns.
- Protect sensitive authentication information.

## Tools and Technologies Used

- Wireshark
- PCAP and PCAPNG
- HTTP
- TCP/IP
- DNS
- Base64 Encoding
- Network Traffic Analysis

## Skills Developed

- Packet analysis
- Network protocol identification
- Wireshark display filtering
- HTTP traffic inspection
- Network conversation reconstruction
- Suspicious traffic identification
- Basic network forensics
- SOC investigation fundamentals
- Security incident analysis

## Key Takeaways

This room strengthened my understanding of network communication and demonstrated how Wireshark can be used to investigate suspicious network activity.

I also learned the security risks associated with unencrypted HTTP communication and the importance of protecting authentication information.

The practical investigation helped me understand how SOC analysts use packet captures and network evidence during incident investigations.

## Completion Status

- [x] Introduction
- [x] What Is Network Traffic
- [x] Getting Started With Wireshark
- [x] Practical: Catching the GET Bandits
- [x] Conclusion

**Room Completion: 100%**

## Disclaimer

This write-up documents my learning from an authorized TryHackMe laboratory environment for educational purposes.

Challenge flags and credentials have been intentionally excluded.
