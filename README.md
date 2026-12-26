# cybersecurity-roadmap-journey
My 24-month cybersecurity journey, from networking fundamentals to SOC analysis and red teaming. Monthly lab projects, reports and notes to show how the roadmap begins and grows.
month-01-networking/README.md
# Network Analysis Report

Amro · 26 December 2026 · Lab project

## 1. Objective
To capture normal traffic from my laptop, identify the protocols, and understand how a connection travels from a device to a server.

## 2. Tools
Wireshark, tcpdump, curl, ping, ip

## 3. Network Diagram
```
                                                   +--> example.com
                                                   |    104.20.23.154 / 172.66.147.243
[ My Laptop ] --Wi-Fi--> [ Gateway / DNS ] --> ( Internet )
  10.210.111.213          10.210.111.226           |    HTTP 80, HTTPS 443
  wlo1                    DNS: UDP 53              |
                                                   +--> 8.8.8.8 (ICMP)
```

## 4. Protocols Identified
| Protocol | Port | Purpose | Seen |
|---|---|---|---|
| DNS | 53 (UDP) | Name resolution | Yes |
| TCP | - | Reliable delivery | Yes |
| UDP | - | Connectionless delivery | Yes |
| HTTP | 80 | Unencrypted web traffic | Yes |
| TLS / HTTPS | 443 (TCP) | Encrypted web traffic | Yes |
| QUIC | 443 (UDP) | Transport for HTTP/3 | Yes |
| ARP | - | IP to MAC on the LAN | Yes |
| ICMP | - | Diagnostics (ping) | Yes |
| DHCP | 67, 68 | Automatic IP settings | No |
| SSH / SFTP | 22 | Secure access and file transfer | No |
| FTP | 20, 21 | Unencrypted file transfer | No |

## 5. Packet Observations

### DNS, TCP handshake, HTTP and termination
![DNS and HTTP](images/dns_http.png)

- **DNS (packets 6-7):** example.com resolved to 104.20.23.154 and 172.66.147.243 in about 154 ms.
- **Handshake (8-10):** SYN, SYN-ACK, ACK. The server replied after about 294 ms.
- **HTTP (11-14):** `HEAD /` (75 bytes), answered by `200 OK` (319 bytes), readable in plain text.
- **Termination (15-17):** FIN-ACK, FIN-ACK, ACK.

### ARP and ICMP
![ARP and ICMP](images/arp_icmp.png)

- **ARP (70-71, 164-165):** the gateway and my laptop learned each other's MAC addresses (hidden here).
- **ICMP (166-169):** two requests and two replies from 8.8.8.8, about 55 ms and 75 ms. TTL was 64 outgoing and 113 in replies.

### TLS
![TLS Client Hello](images/tls_sni.png)

Packets 15973 and 16089 are Client Hello messages with SNI=example.com. TLS encrypted the HTTP request and response.

## 6. Conclusions
1. All the connections I analyzed were successful, without errors.
2. HTTP is not secure, because anyone who captures the traffic can read it. HTTPS encrypts the data.
3. My laptop used ARP to find the gateway's MAC address, because 8.8.8.8 is outside the local network.

## 7. Commands and Filters
```bash
sudo tcpdump -i wlo1 -nn port 53 or port 80
curl -4 -I http://example.com

sudo tcpdump -i wlo1 -nn arp or icmp
ip route
sudo ip neigh flush dev wlo1
ping -c 2 8.8.8.8

sudo tcpdump -i wlo1 -nn -w tls.pcap port 443
curl -4 -I https://example.com
wireshark tls.pcap
```
Wireshark filters:
```
dns || tcp.port == 80
arp || icmp
tls
tls.handshake.extensions_server_name == "example.com"
```
