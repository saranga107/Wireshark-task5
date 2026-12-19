cd ~/task5-wireshark
f=captures/capture.pcap
c() { tshark -r $f -Y "$1" 2>/dev/null | wc -l; }
total=$(tshark -r $f 2>/dev/null | wc -l)

cat > report.md <<EOF
# Network Traffic Analysis Report

- **Date:** $(date +%F)
- **Interface:** eth0
- **Capture duration:** 60 seconds
- **Total packets:** $total
- **Traffic generated:** ping 8.8.8.8 (4 of 5 replies, 20% loss), nslookup example.com, curl http://neverssl.com, curl https://example.com

## Protocols identified
| Protocol | Filter | Packets | Observation |
|---|---|---|---|
| DNS | dns | $(c dns) | Query for example.com over UDP port 53 and the response with A and AAAA records |
| ICMP | icmp | $(c icmp) | Echo request and reply from ping to 8.8.8.8 |
| TCP | tcp | $(c tcp) | 3-way handshake (SYN, SYN-ACK, ACK) before HTTP and TLS |
| HTTP | http | $(c http) | Plain-text GET request to neverssl.com is readable |
| TLS | tls | $(c tls) | Client Hello to example.com, payload encrypted |
| ARP | arp | $(c arp) | Local MAC address resolution |

## Packet details
See captures/dns_detail.txt and captures/tcp_detail.txt.

## Key findings
- HTTP traffic is readable in plain text, while HTTPS (TLS) payload is encrypted.
- Every web request began with a DNS lookup.
- One of five ping packets was lost (20% packet loss).
- TCP connections began with a SYN, SYN-ACK, ACK handshake.

## Interview questions (short answers)
1. **Wireshark** is a packet analyzer used to capture and inspect network traffic.
2. A **packet** is a small unit of data with a header (addresses, protocol info) and a payload.
3. **Filtering:** capture filters (e.g. port 53) apply before capture, display filters (e.g. dns, ip.addr==1.1.1.1) apply afterwards.
4. **TCP vs UDP:** TCP is connection-oriented and reliable; UDP is connectionless and faster with no delivery guarantee.
5. A **DNS query packet** asks a DNS server to resolve a domain name to an IP address (UDP port 53).
6. **Troubleshooting:** shows retransmissions, resets, DNS failures and latency, so you can find where a connection breaks.
7. A **protocol** is a set of rules defining how devices communicate.
8. **Decryption:** only with the keys, e.g. TLS session keys (SSLKEYLOGFILE) or a server private key for older RSA key exchange.
EOF

cat report.md | head -20
