# Pi-hole DNS Sinkhole
**Hardware:** Raspberry Pi  
**Software:** Pi-hole, Linux  
**Purpose:** Home network security lab  

## Overview
Deployed Pi-hole as a network-wide DNS sinkhole on
Raspberry Pi, blocking domains, advertisements,
and tracking scripts at the DNS level before they reach
any device on the network.

## How It Works
Device DNS Request
↓
Raspberry Pi
(Pi-hole)
↓
Check against
blocklists
↓
Block ──────── Allow
(malicious) (legitimate)

## Security Applications
- Blocks known malicious domains from blocklists
- Prevents DNS-based exfiltration attempts
- Logs all DNS queries for network visibility

## Technical Implementation
- Raspberry Pi configured as primary DNS server
- blocklists from open-source feeds
- Web dashboard for query monitoring and statistics
- DHCP configuration for network-wide coverage

## Dashboard & Results 

<img width="1571" height="916" alt="Dashboard1" src="https://github.com/user-attachments/assets/b5c28e86-f9ea-456f-9f26-72f7da654d2a" />

<img width="620" height="612" alt="Dashboard4" src="https://github.com/user-attachments/assets/4bfc9517-1e6d-410d-8deb-eef47d03c3e2" />

## Skills Demonstrated
`DNS` `Network Security` `Linux` `Raspberry Pi`
`Network Monitoring` `Sinkhole` `Infrastructure Security`

## Connect
[LinkedIn](https://www.linkedin.com/in/abrarmalik/) | [GitHub Profile](https://github.com/abrarmalik2000)
