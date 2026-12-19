# Task 5: Capture and Analyze Network Traffic Using Wireshark

**Objective:** Capture live network packets and identify basic protocols and traffic types.
**Tools:** Wireshark / tshark on Kali Linux

## What I did
1. Installed Wireshark and tshark (`sudo apt install wireshark tshark`).
2. Found my active interface with `ip a` (eth0).
3. Captured traffic for 60 seconds with `tshark -i eth0 -a duration:60 -w capture.pcap`.
4. Generated traffic with ping, nslookup and curl (HTTP and HTTPS).
5. Filtered by protocol: dns, icmp, tcp, http, tls.
6. Identified protocols and analyzed sample packets.
7. Exported the capture as `captures/capture.pcap`.

## Contents
- `captures/capture.pcap`: packet capture
- `captures/*.txt`: filtered output per protocol, protocol hierarchy, packet details
- `report.md`: report of protocols identified
- `screenshots/`: terminal and Wireshark screenshots
