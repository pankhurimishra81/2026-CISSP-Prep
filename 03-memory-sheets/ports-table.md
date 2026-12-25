# Ports table (from tracker)

> Source: CISSP Study Tracker (Claude Sheet), exported 25 Dec 2026. The live tracker stays the master copy.

| Port | Service | TCP/UDP | Secure alternative | Hook | Purpose | OSI layer |
| --- | --- | --- | --- | --- | --- | --- |
| 20/21 | FTP | TCP | SFTP (22) / FTPS | 20 = data, 21 = control ('twenty-ONE is the ONE in control') | Transfers files between client and server; 21 carries commands, 20 carries the data | L7 Application |
| 22 | SSH (also SFTP, SCP) | TCP | – (it IS the secure one) | 2 + 2 = the secure pair' | Encrypted remote command-line login; also carries SFTP and SCP file transfers | L7 Application |
| 23 | Telnet | TCP | SSH (22) | SSH + 1 = SSH's insecure older sibling (cleartext) | Unencrypted remote command-line login | L7 Application |
| 25 | SMTP | TCP | SMTP with TLS (465/587) | 25 paise stamp' = sending mail | Sends email between mail servers and from client to server | L7 Application |
| 53 | DNS | UDP/TCP | DNSSEC (integrity), DoH/DoT (privacy) | 5-3, look it up for me'. UDP for queries, TCP for zone transfers | Translates domain names to IP addresses | L7 Application |
| 67/68 | DHCP | UDP | – | 67 server, 68 client – the server is the 'elder' (lower number) | Automatically hands out IP address, subnet mask, gateway and DNS to devices | L7 Application |
| 69 | TFTP | UDP | SFTP | Sits right after DHCP (67-68-69): together they network-boot devices; no authentication | Very simple file transfer with no login or encryption | L7 Application |
| 80 | HTTP | TCP | HTTPS (443) | The plain web | Delivers web pages in cleartext | L7 Application |
| 88 | Kerberos | TCP/UDP | – | 88 looks like two rolled-up tickets' = ticket system | Ticket-based single sign-on authentication (KDC issues TGTs and service tickets) | L7 Application |
| 110 | POP3 | TCP | POP3S (995) | POP is lower than IMAP (110 < 143): downloads and deletes from server | Downloads email to one device and (usually) deletes it from the server | L7 Application |
| 123 | NTP | UDP | – | 1-2-3, count the time' – clock sync for logs and Kerberos | Synchronises clocks across systems | L7 Application |
| 143 | IMAP | TCP | IMAPS (993) | Higher than POP (143): keeps mail ON the server | Reads email while leaving it on the server, synced across devices | L7 Application |
| 161/162 | SNMP | UDP | SNMPv3 | 161 = queries, 162 = traps (traps one higher). v1/v2 cleartext community strings | Monitors and manages network devices; 161 = manager polls device, 162 = device sends alerts (traps) | L7 Application |
| 389 | LDAP | TCP | LDAPS (636) | Directory lookups in cleartext | Queries and updates a directory of users, groups and devices | L7 Application |
| 443 | HTTPS | TCP | – | The padlock port' | Web traffic encrypted with TLS | L7 Application (TLS itself = L4 in Sybex) |
| 445 | SMB | TCP | SMB 3 with encryption | 443's neighbour that spread WannaCry (EternalBlue) – never expose to internet | Windows file and printer sharing | L5 Session (Sybex) |
| 636 | LDAPS | TCP | – | 6-3-6 palindrome = locked at both ends' = secure directory | LDAP encrypted with TLS | L7 Application |
| 3389 | RDP | TCP | RDP via VPN/gateway + MFA | 33-89' remote desktop – ransomware favourite; put behind VPN + MFA | Graphical remote desktop to Windows machines (encrypted, but heavily attacked) | L7 Application |
| 49 | TACACS+ | TCP | – | Cisco device admin over TCP, encrypts whole packet | AAA for network DEVICE administration; encrypts the whole packet; separates authentication, authorisation, accounting | L7 Application |
| 1812/1813 | RADIUS | UDP | – | Like the year 1812 – an old protocol'; 1812 auth, 1813 accounting | Centralised AAA for network ACCESS; encrypts only the password | L7 Application |
| 500 | IKE (IPsec) | UDP | – | IKE hands out the keys at 500' | Negotiates and exchanges keys and security associations for IPsec | L3 Network (IPsec family) |
| 514 | Syslog | UDP | Syslog over TLS (6514) | Logs at 5:14' | Sends system and device log messages to a central collector | L7 Application |
| 465/587 | SMTP secure / submission | TCP | – | Mail-sending with TLS | Mail submission/sending with TLS (587 = submission with STARTTLS; 465 = implicit TLS) | L7 Application |
| 993/995 | IMAPS / POP3S | TCP | – | Secure mail lives in the 990s' | Encrypted versions of IMAP (993) and POP3 (995) | L7 Application |
| 1433 | Microsoft SQL Server | TCP | – | Database – never expose to internet | Microsoft SQL Server database connections | L5 Session (SQL in Sybex) |
| 3306 | MySQL | TCP | – | Database | MySQL database connections | L5 Session (SQL in Sybex) |
| 1723 | PPTP | TCP | IPsec / TLS VPN | Old, insecure VPN – avoid | Old remote-access VPN tunnelling protocol (weak MS-CHAP/MPPE encryption) | L2 Data Link |
| 5060/5061 | SIP (VoIP) | TCP/UDP | SIP over TLS (5061) | 5060 plain, 5061 = SIP over TLS (+1 = secure) | Sets up, manages and ends VoIP calls (signalling); the voice itself travels in RTP/SRTP | L7 Application |
| 3260 | iSCSI | TCP | – | Storage over IP (converged protocol) | Carries SCSI storage commands over IP networks | L5/L7 (SCSI commands over TCP – converged protocol) |
| Ranges | Port ranges | – | – | 0–1023 well-known; 1024–49151 registered; 49152–65535 dynamic/ephemeral | Divides port numbers by who uses them | L4 Transport (ports live here) |
| 137/138/139 | NetBIOS | TCP/UDP | SMB direct on 445 (disable NetBIOS) | Counts up in order: 137 Name, 138 Datagram, 139 Session ('N-D-S'). Old Windows naming/sharing – block at the perimeter | Old Windows name lookup (137), datagram (138) and session (139) services | L5 Session |
| 179 | BGP | TCP | – | 1-7-9 routes the internet' – Big Gateway Path between ISPs; runs over TCP | Exchanges routes between large networks (autonomous systems) on the internet | L3 Network (routing protocol in Sybex) |
| 989/990 | FTPS (FTP over TLS) | TCP | – (it IS the secure one) | Just below the secure-mail 990s (993/995); 989 data, 990 control – same pattern as FTP 20/21 | FTP secured with TLS (989 data, 990 control) | L7 Application |
| 1701 | L2TP | UDP | L2TP/IPsec | Starship Enterprise NCC-1701 tunnels through space'. No encryption of its own → pair with IPsec | Layer 2 tunnelling for VPNs; provides NO encryption on its own | L2 Data Link |
