# Wireshark & PCAP Troubleshooting Cheat Sheet (EN / 中文)

A concise, copy-paste-ready reference for Wireshark display filters, BPF capture filters, `tshark` triage one-liners, and Windows Npcap diagnostics.

![5 Wireshark Display Filters Cheat Card](wireshark_5_filters_card.png)

---

## Top 15 Wireshark Display Filters

| Category | Filter | What It Shows |
| --- | --- | --- |
| IP | `ip.addr == 10.0.0.5` | Traffic to or from a specific IPv4 host |
| IP Pair | `ip.src == 10.0.0.5 && ip.dst == 10.0.0.10` | Directional flow between two hosts |
| Subnet | `ip.addr == 192.168.1.0/24` | All packets touching a CIDR range |
| Port | `tcp.port == 443` | HTTPS or TLS traffic on port 443 |
| Multiple Ports | `tcp.port in {80 443 8080}` | Common web service ports |
| HTTP | `http.request` | Plain-text HTTP requests |
| HTTP Status | `http.response.code >= 400` | HTTP 4xx and 5xx error responses |
| HTTP Slow | `http.time > 1` | HTTP responses taking longer than 1 second |
| TLS SNI | `tls.handshake.extensions_server_name contains "example"` | Filter HTTPS ClientHello by domain name |
| TLS Handshake | `tls.handshake.type == 1` | All TLS ClientHello packets |
| DNS | `dns` | All DNS queries and responses |
| DNS Errors | `dns.flags.rcode != 0` | NXDOMAIN, SERVFAIL, REFUSED DNS responses |
| TCP Loss | `tcp.analysis.retransmission` | Retransmitted TCP segments |
| TCP Reset | `tcp.flags.reset == 1` | Abruptly terminated TCP connections |
| TCP Buffer | `tcp.analysis.zero_window || tcp.analysis.window_full` | Flow control stalls and slow consumers |

---

## BPF Capture Filters vs Display Filters

Capture filters run **before** packets are written to disk (libpcap/Npcap BPF syntax); display filters slice already-captured packets inside Wireshark.

| Goal | Capture Filter (BPF) | Display Filter (Wireshark) |
| --- | --- | --- |
| Single host | `host 10.0.0.5` | `ip.addr == 10.0.0.5` |
| TCP port | `tcp port 443` | `tcp.port == 443` |
| Exclude SSH | `not port 22` | `!(tcp.port == 22)` |
| Host + port | `host 10.0.0.5 and port 80` | `ip.addr == 10.0.0.5 && tcp.port == 80` |
| DNS only | `udp port 53` | `dns` |

---

## Quick `tshark` One-Liners for Incident Triage

```bash
# Top talkers / IP conversation summary
tshark -r incident.pcapng -q -z conv,ip

# Protocol hierarchy breakdown
tshark -r incident.pcapng -q -z io,phs

# Extract failing DNS queries and response codes
tshark -r incident.pcapng -Y "dns.flags.rcode != 0" -T fields -e frame.time_relative -e dns.qry.name -e dns.flags.rcode

# List TLS SNI hostnames seen in a capture
tshark -r incident.pcapng -Y "tls.handshake.type == 1" -T fields -e ip.dst -e tls.handshake.extensions_server_name

# Export a single problematic TCP stream to a smaller capture
tshark -r incident.pcapng -Y "tcp.stream eq 14" -w stream14.pcapng
```

---

## Windows Npcap Quick Troubleshooting Checklist

If Wireshark opens with an empty capture interface list on Windows:

1. **Check the Npcap driver service** (Administrator CMD):
   ```cmd
   sc query npcap
   net start npcap
   ```
2. **Remove conflicting legacy WinPcap**: Uninstall WinPcap, reboot, and reinstall Npcap with *Install Npcap in WinPcap API-compatible Mode* checked if legacy apps require it.
3. **Verify administrator access**: If *Restrict Npcap driver's access to Administrators only* was selected during setup, launch Wireshark with *Run as administrator*.
4. **Loopback capture**: Ensure *Support loopback traffic* is checked during Npcap installation when debugging `127.0.0.1` services.

---

## Online Tools & Extended Guides

![OpenPCAP Browser-Based PCAP Viewer](openpcap_viewer_ui.png)

- [OpenPCAP Browser-Based PCAP Viewer](https://www.openpcap.com/viewer/) — Inspect `.pcap` / `.pcapng` files directly in your browser without installing software.
- [Full Wireshark Filter Cheat Sheet (EN)](https://www.openpcap.com/wireshark/filter-cheat-sheet) — Extended display and capture filter reference with examples.
- [Wireshark 过滤器中文速查教程 (ZH)](https://www.wiresharkcn.com/tutorial/filters.html) — 中文版捕获过滤器与显示过滤器入门及实战对照。

## License

MIT
