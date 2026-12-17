# Wireshark Display Filter Cheat Sheet

Apply these in the Wireshark display-filter bar (not the capture-filter field).

| Filter | Purpose |
|---|---|
| `dns` | DNS packets |
| `tcp` | TCP packets |
| `udp` | UDP packets |
| `icmp` | ICMP packets |
| `tls` | TLS packets |
| `http` | HTTP packets |
| `arp` | ARP packets |
| `dhcp` | DHCP packets |
| `tcp.port == 443` | TCP packets using port 443 |
| `udp.port == 53` | UDP packets using port 53 |
| `ip.addr == 1.1.1.1` | Packets to or from this IPv4 address |
| `dns.qry.name` | DNS queries with a query-name field |
| `tcp.flags.syn == 1` | TCP packets with SYN flag set |

## How to use
1. Click the display-filter bar.
2. Type a filter, for example `dns`.
3. Press Enter.
4. Record whether matching packets appear and inspect one or more packet details.

A valid filter can return zero packets. That means no matching packets were present in this capture; do not report it as detected.
