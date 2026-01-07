# Wireshark Network Traffic Analysis – Core Labs

This repository contains a set of foundational Wireshark labs focused on **packet-level network traffic analysis**.  
The project demonstrates practical skills commonly required for **SOC, NOC, and Blue Team roles**.

---

## 📚 Labs Covered

1. **ICMP Traffic Analysis**
2. **TCP vs UDP Traffic Analysis**
3. **HTTPS (TLS) Traffic Analysis**

---

## 🎯 Objectives

- Understand how core network protocols operate at packet level  
- Capture and filter live traffic using Wireshark  
- Analyze protocol behavior and metadata  
- Identify security implications of different protocols  

---

## 🧪 Environment & Tools

- Kali Linux  
- Wireshark  
- Terminal utilities (`ping`, `hping3`)  
- Web Browser  

---

## 🔹 Lab 1: ICMP Traffic Analysis

This lab focuses on analyzing **ICMP Echo Request and Echo Reply** packets generated using the `ping` command.

### Key Observations
- ICMP Type 8 (Echo Request) and Type 0 (Echo Reply)
- Identifier and sequence numbers used to correlate requests and replies
- Payload consistency and round-trip time analysis
- Packet loss observed when ICMP is blocked by firewalls

### Security Insight
ICMP traffic is commonly restricted by firewalls because it can be abused for **network reconnaissance and denial-of-service attacks**.

---

## 🔹 Lab 2: TCP vs UDP Traffic Analysis

This lab compares **connection-oriented TCP traffic** with **connectionless UDP traffic**.

### TCP Analysis
- Observed TCP three-way handshake (SYN → SYN-ACK → ACK)
- Reliable delivery using sequence and acknowledgment numbers
- Commonly used by HTTP/HTTPS services

### UDP Analysis
- No handshake or delivery acknowledgment
- Smaller packet size and faster transmission
- Commonly used by DNS, VoIP, and streaming services

### Security Insight
- TCP traffic is susceptible to **session hijacking and replay attacks**
- UDP is frequently abused in **reflection and amplification attacks**

---

## 🔹 Lab 3: HTTPS (TLS) Traffic Analysis

This lab demonstrates how **encrypted HTTPS traffic** can still be analyzed at the metadata level.

### Key Observations
- TLS Client Hello packets indicate secure connections
- Server Name Indication (SNI) reveals requested domain names
- Application data remains encrypted
- CDN usage results in multiple destination IP addresses

### Security Insight
Even when payloads are encrypted, **traffic patterns and metadata** provide valuable information for **network monitoring and incident investigations**.

---

## 🛡️ Key Skills Demonstrated

- Protocol-level packet analysis  
- Wireshark display filtering  
- Traffic pattern identification  
- Security-focused network monitoring  

---

## ✅ Conclusion

These labs collectively demonstrate practical **Wireshark-based traffic analysis skills** across ICMP, TCP, UDP, and HTTPS protocols.  
Such analysis is essential for **detecting anomalies, investigating incidents, and understanding attacker behavior** in real-world environments.
