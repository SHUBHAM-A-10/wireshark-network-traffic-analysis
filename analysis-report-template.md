# Wireshark Network Traffic Analysis Report

## 1. Project information
- **Project:** Network Traffic Capture and Analysis Using Wireshark
- **Name:** [Shubham Awati]
- **Operating system:** Windows 11 
- **Capture tool:** Wireshark [5.0.1]
- **Capture driver:** Npcap 
- **Date:** [2026-12-17]
- **Network interface:** Wi-Fi 
- **Capture filename:** [filename.pcap]
- **Capture duration:** [60 seconds]
- **Total packets:** [15]

## 2. Objective
Capture live network packets and identify at least three protocols using Wireshark display filters and packet details.

## 3. Methodology
1. Installed Wireshark and Npcap.
2. Selected the active [Wi-Fi] interface.
3. Started a live packet capture.
4. Generated traffic using [ping / nslookup / web browsing].
5. Stopped the capture after approximately [30-60 seconds].
6. Saved the capture as [filename].
7. Applied display filters and inspected packet details.

## 4. Protocols identified

Only include protocols that you personally verified in the capture.

| Protocol | Filter used | Observed details |
|---|---|---|
| [e.g. DNS] | `dns` |	DNS query packets were observed when resolving the domain name example.com. The packets showed domain lookup requests and corresponding DNS responses containing resolved IP address information. |
| [e.g. TCP] | `tcp` |TCP packets were observed during network communication. The packets contained source and destination port numbers, sequence numbers, acknowledgement numbers and TCP flags such as SYN, ACK and FIN. |
| [e.g. TLS] | `tls` | TLS packets were observed during secure HTTPS communication. TLS handshake information was visible, indicating the establishment of an encrypted connection between the client and the remote server. |

## 5. Packet observations
- **Example packet number:** 15
- **Protocol shown:** DNS
- **Source:** Local device IP (private IPv4 address)
- **Destination:**DNS server IP
- **Relevant details:** A DNS query was observed for the domain example.com. The query requested IP address resolution using an A record. The DNS response provided the resolved IP address, if a response was captured.


## 6. Limitations
- HTTPS/TLS encrypts application data; packet capture generally does not reveal page contents.
- Results depend on network activity, browser behavior, DNS caching, VPN use, and network policies.
- ICMP may be blocked, and a filter may show no packets if that traffic was not generated.
- This capture represents only the selected interface and capture period.

## 7. Conclusion

I successfully learned how to capture and analyze live network traffic using Wireshark. I identified different protocols such as DNS, TCP, UDP, and TLS using display filters. I also learned to inspect packet details, understand basic network communication, and save captures in `.pcap` format. This practical improved my network analysis and cybersecurity skills.


