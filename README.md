# Network Traffic Analysis

### Cybersecurity Internship Project | SOC Analyst Fundamentals

## 📌 Project Overview

This project focuses on capturing, monitoring, and analyzing network traffic using Wireshark to understand network communication and investigate potentially suspicious activities.

The project demonstrates practical knowledge of network protocols, packet analysis, TCP communication, and basic security monitoring techniques.

## 🎯 Objectives

- Capture live network traffic.
- Analyze different network protocols.
- Investigate DNS queries and responses.
- Identify TCP three-way handshakes.
- Analyze HTTP, HTTPS, UDP, and ICMP traffic.
- Investigate unusual network communication patterns.
- Understand basic network threat detection techniques.

## 🛠️ Tools & Technologies

- **Wireshark** – Network packet capture and analysis.
- **Operating System** – Windows 11.
- **Network Interface** – Wi-Fi.

## 🔍 Practical Implementation

### 1. Network Traffic Capture

Captured live network packets using Wireshark and saved the traffic in PCAPNG format.

### 2. DNS Traffic Analysis

Analyzed DNS queries and responses using the `dns` display filter.

### 3. TCP Traffic Analysis

Examined TCP packets, source and destination ports, sequence numbers, and acknowledgment numbers.

### 4. TCP Three-Way Handshake

Identified initial TCP connection requests using:

```wireshark
tcp.flags.syn == 1 && tcp.flags.ack == 0
```

Studied the SYN, SYN-ACK, and ACK connection establishment process.

### 5. HTTP and HTTPS Analysis

Examined HTTP requests and TLS handshake information using Wireshark filters.

### 6. UDP and ICMP Analysis

Investigated UDP communication and ICMP Echo Request and Echo Reply packets.

### 7. Suspicious Traffic Investigation

Used Wireshark display filters to investigate unusual connection attempts, TCP resets, retransmissions, and RDP traffic.

### 8. Network Statistics

Explored Protocol Hierarchy, Conversations, Endpoints, and I/O Graphs to understand network communication patterns.

## 📂 Project Structure

```text
Network-Traffic-Analysis/
│
├── README.md
│
├── 01-Project-Report/
│   └── Network_Traffic_Analysis_Report.pdf
│
├── 02-Packet-Captures/
│   ├── normal_traffic.pcapng
│   └── analysis_capture.pcapng
│
├── 03-Screenshots/
│   ├── 01-packet-capture.png
│   ├── 02-dns-analysis.png
│   ├── 03-tcp-analysis.png
│   ├── 04-tcp-handshake.png
│   ├── 05-tls-analysis.png
│   ├── 06-udp-analysis.png
│   ├── 07-icmp-analysis.png
│   ├── 08-suspicious-traffic.png
│   └── 09-protocol-statistics.png
│
└── 05-Documentation/
    ├── Wireshark-Filters.md
    └── Findings-and-Observations.md
```

## 📚 Skills Learned

- Network Packet Capture
- Packet Sniffing
- Network Traffic Analysis
- TCP/IP Fundamentals
- DNS Investigation
- TCP Three-Way Handshake Analysis
- Wireshark Display Filters
- Basic SOC Monitoring
- Suspicious Activity Investigation

## 📄 Project Report

The detailed project report, practical screenshots, and packet capture evidence are available in this repository.

## 👨‍💻 Author

**Apurba Kumar Saha**

B.Tech in Information Technology  
University of Kalyani

GitHub: [https://github.com/coderapu](https://github.com/coderapu)

## ⚠️ Disclaimer

This project was performed for educational and cybersecurity learning purposes. Network traffic should only be captured and analyzed on systems and networks where proper authorization has been granted.
