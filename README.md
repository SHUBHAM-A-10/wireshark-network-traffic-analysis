# Wireshark Network Traffic Capture & Analysis

A beginner-friendly cybersecurity project demonstrating live packet capture and basic protocol analysis using Wireshark on Windows 11.

## Objective
Capture live network packets, identify common protocols, apply display filters, and document observations in a short report.

## Tools
- Windows 11
- Wireshark
- Npcap (for live packet capture)
- PowerShell or Command Prompt
- Git and GitHub

## Repository structure
```text
wireshark-network-traffic-analysis/
├── README.md
├── .gitignore
├── LICENSE
├── filters.md
├── reports/
│   └── analysis-report-template.md
├── captures/
│   └── README.md
└── screenshots/
    └── README.md
```

## 1. Install Wireshark
1. Download the Windows installer from https://www.wireshark.org/download.html.
2. Run the installer.
3. Install Npcap when the installer offers it. Npcap enables live packet capture on Windows.
4. Finish setup and launch Wireshark.

## 2. Identify your active interface
1. Connect to your normal Wi-Fi or Ethernet network.
2. Open Wireshark.
3. On the start screen, look at the available interfaces.
4. Choose the interface showing activity (often Wi-Fi or Ethernet). If unsure, briefly disconnect/reconnect Wi-Fi and observe which graph changes.
5. Double-click that interface to start capturing.

Only capture traffic on a network and device you own or are explicitly authorized to monitor. Do not attempt to inspect other people's private communications.

## 3. Generate traffic
While the capture is running:
1. Open PowerShell.
2. Run `ping -n 4 1.1.1.1` to generate ICMP traffic (if ICMP is permitted on your network).
3. Run `nslookup example.com` to generate DNS lookup traffic.
4. Open `https://example.com` in your browser to generate TCP/TLS and DNS traffic as applicable.
5. Allow approximately 30–60 seconds of normal activity.

Note: Modern websites normally use HTTPS, so you should not expect to see readable HTTP page contents. You may see TLS, TCP, QUIC, DNS, and other metadata. A ping may fail if a network or server blocks ICMP; that does not necessarily mean your internet connection is broken.

## 4. Stop and save the capture
1. Return to Wireshark.
2. Click the red Stop button.
3. Select **File → Save As**.
4. Save the capture as `captures/network-traffic-analysis.pcapng` (Wireshark's native format) or choose **Wireshark/tcpdump - libpcap** format and save as `network-traffic-analysis.pcap`.
5. For this assignment, submit a `.pcap` file if specifically required. Verify the saved file opens in Wireshark.

Before publishing a capture, review it for private information. Captures can contain IP addresses, DNS queries, device names, cookies, or other sensitive metadata. Do not upload unredacted captures from shared, workplace, school, or public networks. If in doubt, keep the capture private or use a short capture generated on your own test network.

## 5. Analyze packets with display filters
Enter a filter in the display-filter bar and press Enter. Examples are in [filters.md](filters.md).

Useful filters:
- `dns` — DNS packets
- `tcp` — TCP packets
- `udp` — UDP packets
- `icmp` — ICMP packets
- `tls` — TLS packets
- `http` — unencrypted HTTP packets, if any
- `tcp.port == 443` — TCP traffic using port 443
- `ip.addr == 1.1.1.1` — packets involving that IPv4 address

Record at least three protocols that are actually present in your capture. Do not claim a protocol was found unless you can verify it in Wireshark.

## 6. Inspect packet details
Select a packet and expand the packet-details pane. Depending on the packet, inspect:
- Frame: capture length and arrival information
- Ethernet: source and destination MAC addresses
- Internet Protocol: source and destination IP addresses
- TCP/UDP: source and destination ports
- DNS: queried domain and response information
- TLS: handshake metadata (encrypted application content is not normally readable)

Use the packet list and details pane as evidence. Avoid publishing sensitive addresses or identifying details.

## 7. Complete your report
Copy `reports/analysis-report-template.md` and replace every placeholder with your real observations. Include:
- Capture date and duration
- Interface type (Wi-Fi/Ethernet)
- Capture filename and packet count
- At least three verified protocols
- Example packet observations
- Screenshots showing filters/results
- Limitations and conclusion

## 8. Add evidence and capture
- Put your `.pcap` file in `captures/` only after checking it contains no sensitive information.
- Put screenshots in `screenshots/`.
- Complete the report in `reports/`.
- Never fabricate packet counts, IP addresses, protocol observations, or screenshots.

## 9. Push to GitHub
Create a new GitHub repository named `wireshark-network-traffic-analysis`. Then run these commands from this project folder:

```bash
git init
git add .
git commit -m "Add Wireshark network traffic analysis project"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/wireshark-network-traffic-analysis.git
git push -u origin main
```

Replace `YOUR-USERNAME` with your GitHub username. If Git asks you to authenticate, complete the GitHub sign-in flow.

## Expected outcome
A completed repository containing a real packet capture (if safe to share), a protocol analysis report, and screenshots proving the analysis.

## Disclaimer
This project is for educational purposes. Capture only traffic you own or are authorized to analyze. A packet capture may expose private network metadata; review it before sharing publicly.
