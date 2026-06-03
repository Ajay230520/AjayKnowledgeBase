# 📡 WiFi / Wireless Fundamentals

## 802.11 Standards
| Standard | Frequency | Max Speed | Year |
|----------|-----------|-----------|------|
| 802.11b | 2.4 GHz | 11 Mbps | 1999 |
| 802.11a | 5 GHz | 54 Mbps | 1999 |
| 802.11g | 2.4 GHz | 54 Mbps | 2003 |
| 802.11n | 2.4/5 GHz | 600 Mbps | 2009 |
| 802.11ac | 5 GHz | 6.9 Gbps | 2013 |
| 802.11ax (WiFi 6) | 2.4/5/6 GHz | 9.6 Gbps | 2019 |

## WiFi Frame Types
1. **Management**: Beacon, Probe, Authentication, Association, Deauth
2. **Control**: ACK, RTS, CTS
3. **Data**: User traffic

## Authentication (Weak to Strong)
Open → WEP (broken) → WPA (weak) → WPA2 (common) → WPA3 (latest)

## WPA2 4-Way Handshake
```
AP → Client: ANonce (random number)
Client → AP: SNonce + MIC (proves it knows the key)
AP → Client: GTK + MIC (proves AP knows key)
Client → AP: ACK (confirmed)
```

## Key Terms
- SSID = Network name
- BSSID = MAC address of AP
- PMK = Pairwise Master Key (from password)
- PTK = Session key per connection
- MIC = Tamper detection code

## Tools (Phase 2)
- Aircrack-ng (capture + crack)
- Wireshark (analyze packets)
- Kismet (detect networks)
- hashcat (GPU cracking)
