# CISSP memory sheet 3: Attacks and countermeasures

Dec 21, 2026 · @Pankhuri

## How to use this sheet

The attacks the exam names and the countermeasure for each, for the Mon 21 and Sat 26 memory blocks. Name the attack by **what the attacker does or exploits**, then pick the control that **removes** that weakness.

1.  **Brain dump (15 min):** write the checklist at the bottom from memory.

2.  **Check (15 min):** compare with the tables and circle every miss.

3.  **Rewrite the misses (20 min):** attack → countermeasure → hook, three times each.

4.  **Recap (10 min):** say each section’s hooks aloud.

Rows marked **(your miss)** have already cost you a question in practice.

## Network and DoS attacks

| Attack                                     | What happens                                                                   | Countermeasure                                           |
|--------------------------------------------|--------------------------------------------------------------------------------|----------------------------------------------------------|
| **Reconnaissance / port scan** (your miss) | One source touches many ports or hosts once each, to map what’s there          | IDS alerts, firewall default-deny, close unused ports    |
| **SYN flood**                              | Many half-open TCP handshakes exhaust the server                               | SYN cookies, rate limiting, DDoS service                 |
| **Smurf** (your miss)                      | Spoofed **ICMP** echo to a broadcast address; every host replies to the victim | Block directed broadcasts, filter inbound ICMP           |
| **Fraggle** (your miss)                    | Same trick using **UDP** (echo 7 / chargen 19)                                 | Block directed broadcasts, filter those UDP ports        |
| **Ping of death**                          | Oversized ICMP packet crashes the target                                       | Patch, drop malformed packets                            |
| **Teardrop**                               | Overlapping IP fragments crash reassembly                                      | Patch, IPS                                               |
| **LAND**                                   | Source address = destination address                                           | Drop such packets at the firewall                        |
| **DDoS / botnet**                          | Many compromised hosts flood one target                                        | Upstream scrubbing / CDN, ISP filtering                  |
| **Man-in-the-middle** (your miss)          | Attacker sits between two parties, reads or changes traffic                    | Mutual authentication, TLS with certificate validation   |
| **ARP spoofing / poisoning**               | Fake IP→MAC mapping on the LAN (one way into MITM)                             | Dynamic ARP inspection, static ARP for key hosts         |
| **DNS poisoning / hijacking**              | Fake IP for a domain name (another way into MITM)                              | DNSSEC, secure resolvers                                 |
| **VLAN hopping**                           | Switch spoofing or double tagging to reach another VLAN                        | Disable DTP/trunking on access ports, change native VLAN |
| **MAC flooding**                           | Floods switch’s CAM table so it broadcasts all traffic                         | Port security (limit MACs per port)                      |
| **Rogue access point / evil twin**         | Fake Wi-Fi that looks legitimate                                               | WIDS/WIPS, 802.1X, mutual authentication                 |

**Hooks:** *knocking on every door once = recon; kicking one door until it breaks = DoS. **S**murf **S**ends pings (ICMP); **F**raggle **F**loods UDP.*

## Application and web attacks

Most web attacks are fixed by **input validation** (server side) plus a specific extra control.

| Attack                                | What happens                                                                  | Countermeasure                                                                                |
|---------------------------------------|-------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------|
| **SQL injection**                     | Malicious SQL in an input field runs against the database                     | **Parameterised queries / prepared statements**, input validation, least-privilege DB account |
| **Cross-site scripting (XSS)**        | Attacker’s script runs in **another user’s browser** (stored, reflected, DOM) | **Output encoding**, input validation, Content Security Policy, HttpOnly cookies              |
| **Cross-site request forgery (CSRF)** | Another site makes **your browser** send a request using your session         | **Anti-CSRF tokens**, SameSite cookies, re-authenticate for sensitive actions                 |
| **Buffer overflow**                   | Input larger than the buffer overwrites memory and runs code                  | Bounds checking, safe languages, **ASLR**, **DEP/NX**                                         |
| **Directory traversal**               | ../../etc/passwd reaches files outside the web root                           | Input validation, least privilege, chroot                                                     |
| **Session hijacking** (your miss)     | Stolen session ID lets the attacker become you                                | HTTPS, Secure + HttpOnly cookies, timeouts                                                    |
| **Session fixation**                  | Attacker plants a known session ID before login                               | **Issue a new session ID at login**                                                           |
| **TOCTOU / race condition**           | State changes between the check and the use                                   | Atomic operations, locking                                                                    |
| **Privilege escalation**              | User gains more rights than granted                                           | Least privilege, patching, limited sudoers                                                    |
| **Backdoor / maintenance hook**       | Hidden access left in code                                                    | Code review, remove before release                                                            |
| **Supply chain attack**               | Compromise through a vendor’s software or update                              | SBOM, SCA, vendor assessment, signed updates                                                  |

**Hooks:** *SQLi → parameterise. XSS runs in the **victim’s** browser → encode output. CSRF rides **your** session from another site → tokens.*

## Identity, password and Kerberos attacks

| Attack                       | What happens                                                     | Countermeasure                                              |
|------------------------------|------------------------------------------------------------------|-------------------------------------------------------------|
| **Brute force**              | Tries every possible password                                    | Account lockout, long passwords, MFA                        |
| **Dictionary**               | Tries common words and leaked passwords                          | Block weak/breached passwords, MFA                          |
| **Password spraying**        | One common password tried against many accounts (avoids lockout) | MFA, monitoring for many-account failures                   |
| **Credential stuffing**      | Reuses username/password pairs leaked from another site          | MFA, breached-password checks                               |
| **Rainbow table**            | Precomputed hash → password lookup                               | **Salt** every password (plus slow hashing: bcrypt, PBKDF2) |
| **Pass the hash**            | Reuses a stolen **NTLM** hash without cracking it                | Kerberos only, Credential Guard, restrict admin logons      |
| **Golden ticket**            | Forged **TGT** using the stolen KRBTGT hash → whole domain       | Protect domain controllers, reset KRBTGT twice              |
| **Silver ticket**            | Forged **service ticket** for one service                        | Strong service account passwords, PAC validation            |
| **Kerberoasting**            | Requests service tickets and cracks them offline                 | Long, managed service account passwords                     |
| **Replay**                   | Captures and resends valid authentication traffic                | Timestamps (Kerberos authenticator), nonces, session tokens |
| **Phishing for credentials** | Fake login page collects passwords                               | Phishing-resistant MFA (FIDO2, AAL3), training              |

**Hooks:** *salt beats rainbow tables. Golden = forged **wristband** (TGT); silver = forged **ride ticket**. Pass the hash = NTLM; golden ticket = KRBTGT.*

## Crypto and side-channel attacks

Full detail is in memory sheet 1 (crypto). The essentials:

| Attack                            | Attacker has or does                                       | Countermeasure                                         |
|-----------------------------------|------------------------------------------------------------|--------------------------------------------------------|
| **Side channel** (your miss)      | Watches the **device**: power, timing, EM (TEMPEST), sound | Shielding, constant-time code                          |
| **Frequency analysis**            | Counts letter patterns in ciphertext                       | Modern ciphers (beats substitution, not transposition) |
| **Known plaintext**               | Has plaintext + matching ciphertext                        | Strong algorithm, unique keys                          |
| **Chosen plaintext / ciphertext** | Can encrypt or decrypt chosen input                        | Strong algorithm, authenticated encryption             |
| **Birthday**                      | Finds two inputs with the same hash                        | Longer hashes (SHA-256+)                               |
| **Meet-in-the-middle**            | Attacks double encryption from both ends                   | Why 2DES fails; use AES                                |
| **Downgrade**                     | Forces an old protocol (SSL, TLS 1.0)                      | Disable old versions                                   |

**Hook:** *watching the device = side channel; counting letters = frequency analysis.*

## Malware types

| Malware                       | Defining trait                                       | Countermeasure                                                         |
|-------------------------------|------------------------------------------------------|------------------------------------------------------------------------|
| **Virus**                     | Attaches to a file; needs a **user** to run it       | Antimalware, don’t run unknown files                                   |
| **Worm**                      | **Self-propagates** across networks, no user needed  | Patching, segmentation, block SMB 445 at perimeter                     |
| **Trojan**                    | Looks legitimate, hides a malicious payload          | Trusted sources, application allow-listing                             |
| **RAT**                       | Trojan giving the attacker remote control            | EDR, egress filtering                                                  |
| **Ransomware**                | Encrypts data and demands payment                    | **Offline / immutable backups**, EDR, patching                         |
| **Rootkit**                   | Hides deep in the OS (or firmware) with admin rights | Secure Boot, reimage; **firmware** rootkits survive a wipe (your miss) |
| **Logic bomb**                | Triggers on a date or condition                      | Code review, separation of duties                                      |
| **Spyware / keylogger**       | Records activity or keystrokes                       | Antimalware, MFA                                                       |
| **Polymorphic / metamorphic** | Changes its code to dodge signatures                 | **Behaviour-based (anomaly) detection**, EDR                           |
| **Fileless**                  | Lives in memory or scripts (PowerShell)              | EDR, script logging, application control                               |
| **Zero-day**                  | Unknown, unpatched vulnerability                     | Anomaly detection, defence in depth, fast patching                     |

**Hooks:** *virus needs a click; worm crawls by itself; Trojan wears a disguise. New / unknown malware → **anomaly** detection, not signatures (your miss). Less work for your team → **MDR**.*

## Social engineering and physical attacks

The countermeasure for almost all of these is **security awareness training**, plus the specific control listed.

| Attack                        | What happens                                    | Countermeasure                                             |
|-------------------------------|-------------------------------------------------|------------------------------------------------------------|
| **Phishing**                  | Mass fake email                                 | Training, email filtering, MFA                             |
| **Spear phishing**            | Targeted at a specific person                   | Training, verification procedures                          |
| **Whaling**                   | Targets executives                              | Executive training, payment verification                   |
| **Vishing / smishing**        | Phone call / SMS                                | Call-back verification                                     |
| **Pretexting**                | Invented scenario to gain trust (“I’m from IT”) | Identity verification procedures                           |
| **Business email compromise** | Fake CEO/vendor asks for a payment              | Out-of-band confirmation of payment changes                |
| **Watering hole**             | Infects a site the targets visit                | Patching, web filtering                                    |
| **Tailgating / piggybacking** | Follows an authorised person through a door     | **Mantrap / access control vestibule**, guards, turnstiles |
| **Shoulder surfing**          | Watches someone type                            | Privacy screens, awareness                                 |
| **Dumpster diving**           | Searches discarded paper and media              | Shredding, secure disposal / media destruction             |
| **Card cloning**              | Copies proximity / magstripe cards              | Smart cards with crypto, PIN plus card                     |

**Hooks:** *whaling = big fish (executives). Tailgating → mantrap. Dumpster diving → shred.*

## Brain-dump checklist

Write these from memory before opening the sheet. Tick each one you got fully right.

- [ ] Recon vs DoS: how to tell them apart in a stem

- [ ] Smurf vs Fraggle: protocol for each and the shared countermeasure

- [ ] SYN flood, ping of death, teardrop, LAND: one line each

- [ ] MITM and two techniques that lead to it, with countermeasures

- [ ] SQL injection, XSS, CSRF: what each does and its main fix

- [ ] Buffer overflow and its two OS-level defences

- [ ] Session hijacking vs fixation, and the fix for each

- [ ] Brute force, dictionary, spraying, credential stuffing, rainbow table: countermeasure for each

- [ ] Pass the hash vs golden ticket vs silver ticket vs Kerberoasting

- [ ] Side channel vs frequency analysis

- [ ] Virus vs worm vs Trojan; what survives a disk wipe

- [ ] Best defence against new/unknown malware, and against ransomware

- [ ] Phishing, spear phishing, whaling, BEC, pretexting

- [ ] Tailgating, shoulder surfing, dumpster diving: control for each
