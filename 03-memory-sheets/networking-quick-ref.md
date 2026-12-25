# Networking quick reference (D4)

Built from the 23–24 Dec practice questions. D4 is the weakest domain (~68%).

## Headers by OSI layer

| Layer | Header | Key fields | Hook |
| --- | --- | --- | --- |
| 7 Application | HTTP / DNS / SMTP | URL, method, Host, cookies; DNS query name | WAF, proxy |
| 4 Transport | TCP | Source/dest **port**, seq/ack, **flags (SYN, ACK, FIN, RST)**, window | Stateful firewalls |
| 4 Transport | UDP | Source/dest port, length, checksum | Connectionless |
| 3 Network | IPv4 | Source/dest **IP**, **TTL**, **protocol number** (1 ICMP, 6 TCP, 17 UDP), DSCP, fragment flags | Routers, packet filters |
| 3 Network | IPv6 | 128-bit addresses, hop limit, next header, flow label | No header checksum |
| 2 Data link | Ethernet | Source/dest **MAC**, **EtherType**, 802.1Q **VLAN tag**, FCS | Switches |

A field that names the layer above (IP protocol = TCP, EtherType = IPv4) belongs to the layer whose header holds it. "Transport port" = L4, "hardware address" = L2, "IP prefix" = L3.

## Secure version of each protocol

| Traffic | Insecure | Secure |
| --- | --- | --- |
| VoIP media | RTP | **SRTP** |
| VoIP signalling | SIP | **SIPS / SIP over TLS** |
| Web | HTTP | HTTPS |
| File transfer | FTP | SFTP / FTPS |
| Remote shell | Telnet | SSH |
| DNS | DNS | DNSSEC (integrity only) |
| Directory | LDAP | LDAPS |
| Management | SNMPv1/2 | SNMPv3 |

Most networking questions are "which secure version of this protocol?" in disguise. Reject heavy (full VPN, asymmetric per packet), internal-only (VLAN), non-encrypting (MPLS, QoS) and custom options.

## PPP phases

LCP (negotiate the link: framing, MRU, auth method) → PAP / CHAP / EAP (authenticate) → NCP, e.g. IPCP (network settings) → data. *Link before network.*

## Switch protections

| Feature | Checks | Stops |
| --- | --- | --- |
| DHCP snooping | Trusted vs untrusted ports; builds MAC–IP–port binding table | Rogue DHCP servers |
| Dynamic ARP Inspection | ARP packets vs binding table | ARP spoofing |
| IP Source Guard | IP data packets' source IP vs binding table | IP spoofing |
| Port security | MAC addresses per port | MAC flooding |

*Snoop → ARP → Source.*

## Monitoring and DoS

- **SPAN vs TAP**: SPAN = switch copies when it has time (drops under load); TAP = hardware copies every packet. Visibility under load → a copy path sized for peak (TAP).
- **SYN flood**: half-open connections fill the backlog queue. **SYN cookies** = no state allocated until the ACK proves the client is real.
- **Nmap port states**: open (listening), closed (reachable, nothing there), filtered (firewall blocks, unknown), unfiltered (ACK scan: reachable, state unknown).
- **TEMPEST**: emanations → Faraday cage, white noise, control zone.

## B2B and remote access

- Partner over one web service → **DMZ API + mutual TLS** (encryption + unique identity, no internal routes). A site-to-site VPN opens network routes.
- Trust but verify = VPN + periodic audits. Zero trust = never trust, verify every request.
- Email gateway: strip incoming Authentication-Results headers and add your own; syntax, names and TLS don't make a header trustworthy.
- Email filtering: adaptive reputation/behaviour beats static black/whitelists.
