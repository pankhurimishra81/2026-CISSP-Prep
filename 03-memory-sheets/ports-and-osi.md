# CISSP memory sheet 2: Ports and OSI protocols

Dec 19, 2026 · @Pankhuri

## How to use this sheet

The ports and OSI protocols you must recall from memory, for the Sun 20 and Thu 24 memory blocks.

1.  **Brain dump (15 min):** close this sheet and write the checklist at the bottom from memory.

2.  **Check (15 min):** compare with the tables below and circle every miss.

3.  **Rewrite the misses (20 min):** write each circled item 3 times with its hook.

4.  **Recap (10 min):** say the must-know ports aloud in number order.

At night, re-read only the circled items (15 min).

## Must-know ports (in number order)

These come up again and again. Learn them as a sequence: 20-21-22-23-25-53-67/68-69-80-88-110-123-143-161/162-389-443-445-636-3389.

| Port      | Service           | TCP/UDP                      | Hook                                                         |
|-----------|-------------------|------------------------------|--------------------------------------------------------------|
| 20 / 21   | FTP               | TCP                          | 20 = data, 21 = control (“twenty-ONE is the ONE in control”) |
| 22        | SSH (+ SFTP, SCP) | TCP                          | 2 + 2 = the secure pair                                      |
| 23        | Telnet            | TCP                          | SSH + 1 = the insecure older sibling (cleartext)             |
| 25        | SMTP              | TCP                          | A 25 paise stamp = sending mail                              |
| 53        | DNS               | UDP (TCP for zone transfers) | “5-3, look it up for me”                                     |
| 67 / 68   | DHCP              | UDP                          | 67 server, 68 client (the server is the elder)               |
| 69        | TFTP              | UDP                          | Right after DHCP: network-boots devices, no authentication   |
| 80        | HTTP              | TCP                          | The plain web                                                |
| **88**    | **Kerberos**      | TCP/UDP                      | 88 looks like two rolled-up tickets                          |
| 110       | POP3              | TCP                          | Lower than IMAP: downloads and deletes                       |
| 123       | NTP               | UDP                          | “1-2-3, count the time”                                      |
| 143       | IMAP              | TCP                          | Higher than POP: keeps mail on the server                    |
| 161 / 162 | SNMP              | UDP                          | 161 queries, 162 traps                                       |
| 389       | LDAP              | TCP                          | Directory lookups in cleartext                               |
| **443**   | **HTTPS**         | TCP                          | The padlock port                                             |
| 445       | SMB               | TCP                          | 443’s neighbour that spread WannaCry                         |
| 636       | LDAPS             | TCP                          | 6-3-6 palindrome = locked at both ends                       |
| 3389      | RDP               | TCP                          | “33-89” remote desktop, ransomware favourite                 |

**Your test misses so far:** SIP 5060/5061, iSCSI 3260, Kerberos 88, RADIUS 1812/1813, TACACS+ 49, L2TP 1701, SSH 22, HTTPS 443. Spend extra time on these.

## Insecure → secure pairs

Exam questions often ask for the secure replacement. The secure version usually has a different port.

| Insecure   | Port    | Secure replacement                | Port                                  |
|------------|---------|-----------------------------------|---------------------------------------|
| Telnet     | 23      | SSH                               | 22                                    |
| FTP        | 20/21   | SFTP (over SSH) / FTPS (over TLS) | 22 / 989–990                          |
| TFTP       | 69      | SFTP                              | 22                                    |
| HTTP       | 80      | HTTPS                             | 443                                   |
| SMTP       | 25      | SMTP with TLS                     | 465 / 587                             |
| POP3       | 110     | POP3S                             | 995                                   |
| IMAP       | 143     | IMAPS                             | 993                                   |
| LDAP       | 389     | LDAPS                             | 636                                   |
| SNMP v1/v2 | 161/162 | SNMPv3                            | 161/162 (same ports, adds encryption) |
| SIP        | 5060    | SIPS (SIP over TLS)               | 5061                                  |
| Syslog     | 514     | Syslog over TLS                   | 6514                                  |
| PPTP       | 1723    | IPsec / TLS VPN                   | 500 (IKE) / 443                       |

**Hooks:** *secure mail lives in the 990s (993, 995). SIP and syslog add security with a +1 or a 6 in front.*

## Good-to-know ports

Less frequent, but several of these have already appeared in your misses.

| Port            | Service              | TCP/UDP | Hook                                                       |
|-----------------|----------------------|---------|------------------------------------------------------------|
| **49**          | **TACACS+**          | TCP     | Cisco device admin, encrypts the whole packet              |
| 137–139         | NetBIOS              | TCP/UDP | Name, Datagram, Session (N-D-S), old Windows               |
| 179             | BGP                  | TCP     | “1-7-9 routes the internet” between ISPs                   |
| **500**         | **IKE (IPsec)**      | UDP     | IKE hands out the keys at 500                              |
| 514             | Syslog               | UDP     | Logs at 5:14                                               |
| 989 / 990       | FTPS                 | TCP     | Just below the secure-mail 990s                            |
| 1433            | Microsoft SQL Server | TCP     | Database, never internet-facing                            |
| **1701**        | **L2TP**             | UDP     | Starship NCC-1701 tunnels; no encryption → pair with IPsec |
| 1723            | PPTP                 | TCP     | Old, insecure VPN                                          |
| **1812 / 1813** | **RADIUS**           | UDP     | Year 1812 = old protocol; 1812 auth, 1813 accounting       |
| **3260**        | **iSCSI**            | TCP     | Storage over IP (converged protocol)                       |
| 3306            | MySQL                | TCP     | Database                                                   |
| **5060 / 5061** | **SIP**              | TCP/UDP | 5061 = SIP over TLS. SIP dials, RTP talks                  |

## Port ranges and never-expose list

| Range       | Name                          | Used by                                 |
|-------------|-------------------------------|-----------------------------------------|
| 0–1023      | Well-known (system)           | Standard services (22, 80, 443)         |
| 1024–49151  | Registered                    | Vendor apps (1433, 3389)                |
| 49152–65535 | Dynamic / ephemeral (private) | Temporary client-side ports for replies |

**Never expose these to the internet:** 22 (SSH, keep behind VPN), 23 (Telnet), 135–139 and 445 (Windows RPC, NetBIOS, SMB), 1433 / 3306 (databases), 3389 (RDP), 161 (SNMP).

**What the internet should see on a public web server:** only 80 and 443.

## OSI layers: protocols and devices

Port numbers live at Layer 4; the services that use them mostly live at Layer 7. Mnemonic, top down: **All People Seem To Need Data Processing**.

| Layer              | Works with                         | Protocols (Sybex)                                                                                                                        | Devices / firewalls            | Hook                             |
|--------------------|------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------|----------------------------------|
| **7 Application**  | What users and apps do             | HTTP/S, FTP, TFTP, SMTP, POP3, IMAP, Telnet, SSH, SNMP, DNS, DHCP, LDAP, Kerberos, RADIUS, TACACS+, SIP, RDP, NNTP, LPD, EDI, SET, S-RPC | Application-level proxy / WAF  | Web, files, mail, remote, manage |
| **6 Presentation** | How data looks                     | ASCII, EBCDIC, JPEG, GIF, TIFF, MPEG, MIDI; encryption & compression                                                                     | –                              | File formats                     |
| **5 Session**      | Opens, holds, closes conversations | SMB, NetBIOS, NFS, RPC, SQL                                                                                                              | Circuit-level proxy            | “SNORS”                          |
| **4 Transport**    | Ports, reliable delivery           | TCP, UDP, SSL/TLS, SPX                                                                                                                   | –                              | “Two Ugly Spies Talk”            |
| **3 Network**      | IP addresses, routing              | IP, ICMP, IGMP, IPsec, IPX, RIP, OSPF, BGP, NAT                                                                                          | Router, packet-filter firewall | The “I” family + routing         |
| **2 Data Link**    | MAC addresses, local links         | ARP, PPP, SLIP, PPTP, L2TP, L2F, 802.1X, FDDI, ISDN                                                                                      | Switch, bridge                 | Anything “L2” or point-to-point  |
| **1 Physical**     | Cables and signals                 | EIA/TIA-232/449, V.24, V.35, X.21, HSSI, SONET                                                                                           | Hub, repeater                  | Numbers and cables               |

**Trap words:** L2TP and PPTP are Layer 2 (tunnels), IPsec and IKE are Layer 3, TLS is Layer 4 in Sybex, SMB is Layer 5.

## Brain-dump checklist

Write these from memory before opening the sheet. Tick each one you got fully right.

- [ ] The must-know ports in number order, with their services (20 through 3389)

- [ ] Which of those use UDP

- [ ] Kerberos, RADIUS, TACACS+ and IKE ports (with TCP/UDP)

- [ ] SIP plain vs secure; iSCSI; L2TP

- [ ] Twelve insecure → secure pairs with both port numbers

- [ ] The three port ranges and their names

- [ ] Six ports that should never face the internet

- ☑ ~~The seven OSI layers in order, with the mnemonic~~

- ☑ ~~Three protocols for each layer~~

- ☑ ~~Which device or firewall type works at Layers 1, 2, 3, 5 and 7~~

- ☑ ~~The layer for L2TP, PPTP, IPsec, TLS and SMB~~
