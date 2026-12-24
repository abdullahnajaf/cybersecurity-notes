# Networking Basics

## The models
- **OSI (7 layers):** Physical → Data Link → Network → Transport → Session → Presentation → Application
- **TCP/IP (4 layers):** Link → Internet → Transport → Application

Security thinking: attacks and defences exist at every layer — know which layer you're looking at.

## Key protocols & ports
| Port | Protocol | Notes |
|---|---|---|
| 21 | FTP | Plain-text credentials — avoid |
| 22 | SSH | Secure remote shell |
| 23 | Telnet | Plain-text — never use |
| 25 | SMTP | Email sending |
| 53 | DNS | Name resolution; abuse = DNS tunnelling |
| 80 | HTTP | Plain-text web |
| 443 | HTTPS | HTTP over TLS — encrypted |
| 3306 | MySQL | Database — should not be internet-facing |
| 3389 | RDP | Remote desktop — frequent brute-force target |

## TCP vs UDP
- **TCP:** connection-oriented, reliable, ordered (web, SSH, email). Three-way handshake: SYN → SYN-ACK → ACK.
- **UDP:** connectionless, fast, no delivery guarantee (DNS, streaming, gaming).

## DNS
Translates names to IPs. Record types: `A` (IPv4), `AAAA` (IPv6), `CNAME` (alias), `MX` (mail), `TXT` (verification/SPF).
Security: DNS spoofing, tunnelling, and typosquatting all abuse trust in names.

## HTTP/HTTPS
- Methods: `GET`, `POST`, `PUT`, `DELETE`
- Status codes: `200` OK, `301/302` redirect, `401` unauthenticated, `403` forbidden, `404` not found, `500` server error
- HTTPS = HTTP + TLS: encryption, integrity, and server authentication via certificates.

## Core security concepts
- **Least privilege:** only open the ports/services you need.
- **Segmentation:** separate networks so one breach doesn't reach everything.
- **Encryption in transit:** TLS protects data from sniffing and tampering.
