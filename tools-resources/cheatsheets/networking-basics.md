# 🌐 Networking Quick Reference

## OSI Model
| Layer | Name | Protocol/Tech |
|-------|------|---------------|
| 7 | Application | HTTP, DNS, FTP, SSH |
| 6 | Presentation | SSL/TLS, JPEG |
| 5 | Session | NetBIOS, RPC |
| 4 | Transport | TCP, UDP |
| 3 | Network | IP, ICMP, ARP |
| 2 | Data Link | Ethernet, WiFi |
| 1 | Physical | Cables, Signals |

## Must-Know Ports
| Port | Service |
|------|---------|
| 21 | FTP |
| 22 | SSH |
| 23 | Telnet |
| 25 | SMTP |
| 53 | DNS |
| 67/68 | DHCP |
| 80 | HTTP |
| 110 | POP3 |
| 143 | IMAP |
| 443 | HTTPS |
| 445 | SMB |
| 3389 | RDP |
| 3306 | MySQL |
| 8080 | HTTP-Alt |

## TCP vs UDP
| TCP | UDP |
|-----|-----|
| Reliable | Fast |
| Connection | No connection |
| Ordered | No order |
| Web, SSH, FTP | DNS, Video, Gaming |

## Useful Commands
```
nmap -sV -sC target        # Scan services
netstat -tulnp              # Show open ports
nslookup google.com         # DNS lookup
tcpdump -i eth0 -w out.pcap # Capture packets
curl -I https://site.com    # Check headers
tracert google.com          # Trace route
```
