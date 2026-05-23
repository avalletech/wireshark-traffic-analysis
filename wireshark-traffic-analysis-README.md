# Wireshark Traffic Analysis Lab

Packet capture and protocol analysis exercises from CST 3507 (Advanced Single LAN Concepts) at New York City College of Technology. Labs performed using Wireshark on live network traffic.

---

## What's in This Repo

| File | Description |
|------|-------------|
| `lab2-packet-capture-icmp-analysis.docx` | Packet capture, ICMP filtering, and ping analysis |
| `lab3-tcp-http-traffic-analysis.docx` | TCP segment reassembly and HTTP traffic inspection |

---

## Lab 2 — Packet Capture & ICMP Analysis

**Objective:** Capture live network traffic and analyze packets at multiple layers of the OSI model.

**What was done:**
- Captured live packets using Wireshark and inspected frame structure (Ethernet II, IPv4, UDP)
- Applied ICMP display filter to isolate ICMP traffic
- Pinged google.com and captured the resulting ICMP echo request/reply messages
- Analyzed captured ICMP packets including source/destination IP addresses and MAC addresses
- Inspected frame-level details across Ethernet II, Internet Protocol v4, and ICMP layers

**Key findings:**
- Source: `192.168.0.108` (local machine)
- Destination: `142.251.41.174` (Google)
- Identified MAC address `2c:f0:5d:9c:06:75` at the Ethernet layer

---

## Lab 3 — TCP Reassembly & HTTP Traffic Analysis

**Objective:** Analyze TCP session data and inspect HTTP application layer traffic.

**What was done:**
- Captured and inspected a specific frame containing reassembled TCP segments
- Identified Ethernet II frame details including LAN MAC and computer MAC addresses
- Analyzed IPv4 header with source server IP and local destination IP
- Examined TCP layer showing 9 reassembled TCP segments
- Drilled into HTTP layer and identified line-based text data in the HTTP response body

**Key findings:**
- LAN MAC: `60:32:b1:a3:15:e4`
- Computer MAC: `2c:f0:5d:9c:06:75`
- Server IP: `146.111.135.4`
- Local destination: `192.168.0.108`
- HTTP response contained readable application-layer content

---

## Tools Used

- Wireshark
- Windows 10 host machine
- Live network interface capture

---

## Concepts Demonstrated

- OSI model layer identification (L2 Ethernet, L3 IPv4, L4 TCP/UDP, L7 HTTP)
- Display filter usage (`icmp`, `tcp`, `http`)
- MAC address identification at the data link layer
- IP address identification at the network layer
- TCP segment reassembly
- HTTP traffic inspection at the application layer
- ICMP echo request/reply analysis

---

## Skills Demonstrated

`Wireshark` `Packet Analysis` `TCP/IP` `ICMP` `HTTP` `Protocol Analysis` `OSI Model` `Network Security`

---

## Course

CST 3507 — Advanced Single LAN Concepts
New York City College of Technology (City Tech CUNY)
Professor Igor Skuratovskiy
