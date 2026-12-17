# Wireshark Network Traffic Analysis Report

## 1. Project information
- **Project:** Network Traffic Capture and Analysis Using Wireshark
- **Name:** [Your name]
- **Operating system:** Windows 11 [edition/build]
- **Capture tool:** Wireshark [version]
- **Capture driver:** Npcap [version, if known]
- **Date:** [YYYY-MM-DD]
- **Network interface:** [Wi-Fi / Ethernet]
- **Capture filename:** [filename.pcap]
- **Capture duration:** [e.g. approximately 60 seconds]
- **Total packets:** [value shown by Wireshark]

## 2. Objective
Capture live network packets and identify at least three protocols using Wireshark display filters and packet details.

## 3. Methodology
1. Installed Wireshark and Npcap.
2. Selected the active [Wi-Fi/Ethernet] interface.
3. Started a live packet capture.
4. Generated traffic using [ping / nslookup / web browsing].
5. Stopped the capture after approximately [duration].
6. Saved the capture as [filename].
7. Applied display filters and inspected packet details.

## 4. Protocols identified

Only include protocols that you personally verified in the capture.

| Protocol | Filter used | Observed details |
|---|---|---|
| [e.g. DNS] | `dns` | [Describe an observed query/response; do not include private data] |
| [e.g. TCP] | `tcp` | [Describe source/destination ports or TCP flags] |
| [e.g. TLS] | `tls` | [Describe visible handshake metadata, if present] |
| [Optional protocol] | [filter] | [Your observation] |

## 5. Packet observations
- **Example packet number:** [number]
- **Protocol shown:** [protocol]
- **Source:** [redacted or generalized address]
- **Destination:** [redacted or generalized address]
- **Relevant details:** [ports, flags, DNS query type, TLS handshake type, etc.]

## 6. Screenshots / evidence
Add screenshots to the `screenshots/` folder and reference them here.

- `screenshots/01-interface-and-capture.png` — [What it demonstrates]
- `screenshots/02-dns-filter.png` — [What it demonstrates]
- `screenshots/03-tcp-or-tls-filter.png` — [What it demonstrates]
- `screenshots/04-packet-details.png` — [What it demonstrates]

## 7. Findings and analysis
[Summarize which protocols were present and what they were used for in the observed traffic. Distinguish observations from assumptions.]

## 8. Limitations
- HTTPS/TLS encrypts application data; packet capture generally does not reveal page contents.
- Results depend on network activity, browser behavior, DNS caching, VPN use, and network policies.
- ICMP may be blocked, and a filter may show no packets if that traffic was not generated.
- This capture represents only the selected interface and capture period.

## 9. Conclusion
[Explain what you learned about packet capture, protocol identification, and basic network communication.]

## 10. Safety and privacy
The capture was reviewed before sharing. Sensitive IP addresses, device identifiers, DNS queries, credentials, cookies, and other private metadata were removed or the capture was kept private.

---
**Important:** Replace all bracketed placeholders with your own measured results. Never invent packet counts, protocol findings, or evidence.
