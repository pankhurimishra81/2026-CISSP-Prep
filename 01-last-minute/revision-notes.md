# CISSP last-minute revision notes

Dec 22, 2026 · @Pankhuri · Exam: Tue 29 Dec 2026, 12:00 PM · Outline effective 15 Apr 2024

## How to use + exam mindset

Read one domain per sitting; for each bullet, say the hook out loud. Anything you can’t explain in one sentence goes on a sticky note for 28 Dec.

**Domain weights (2024 outline):** D1 16% · D3, D4, D5, D7 13% each · D6 12% · D2, D8 10% each. Your weakest from practice tests: D4 (68%), D5 (71%), D3 (72%).

| \#  | Rule                                                                                          | Hook                      |
|-----|-----------------------------------------------------------------------------------------------|---------------------------|
| 1   | Think like a manager/advisor, not a technician                                                | Advise, don’t fix         |
| 2   | Human safety beats everything                                                                 | Life \> data \> money     |
| 3   | Senior management owns risk; security advises                                                 | Owner decides             |
| 4   | Policy/process first, then technology                                                         | Paper before tools        |
| 5   | Answer must meet EVERY requirement in the stem                                                | All boxes ticked          |
| 6   | Remove the risk \> reduce it \> detect it                                                     | Prevent \> detect         |
| 7   | Name the specific model/control, not the umbrella term                                        | MAC not non-discretionary |
| 8   | NOT/EXCEPT/LEAST questions: mark each option T/F                                              | Flip the question         |
| 9   | Long stem: read the question line first, then find role, stage and constraint                 | Last line first           |
| 10  | Pace: ~1 min average, 90–120 s for long ones; no going back on CAT                            | Commit and move           |
| 11  | First step in any process = what comes FIRST in the lifecycle (scope, identify, BIA, contain) | Order matters             |
| 12  | Hard questions mean the CAT is working                                                        | Hard = good               |

## Domain 1: Security & Risk Management (16%)

The biggest domain: governance, law, risk maths, BCP and people.

**1.1 Ethics.** ISC2 Code canons, in order: 1) protect society, the common good, public trust and infrastructure; 2) act honorably, honestly, justly, responsibly, legally; 3) provide diligent, competent service to principals; 4) advance and protect the profession. Hook: **S-H-P-P** (Society, Honest, Principals, Profession). A conflict between canons is resolved in that order.

**1.2 Five pillars.** CIA + authenticity + nonrepudiation. Nonrepudiation = digital signature (private key), never symmetric crypto or a hash alone. Opposite of CIA = DAD (Disclosure, Alteration, Destruction).

**1.3 Governance.**

- Strategic (3–5 yr) → tactical (1 yr) → operational (daily).

- Acquisitions/divestitures: assess security before the deal; on divestiture, sanitise and revoke access.

- Roles: senior mgmt = accountable for everything; CISO = advises; data owner = classifies; custodian = implements; user = follows; auditor = independent review.

- Due diligence = research/knowing (plan); due care = doing (act). Hook: **diligence = DISCOVER, care = CARRY OUT**. Prudent person rule.

| Framework       | What it is                                                         | Hook                                  |
|-----------------|--------------------------------------------------------------------|---------------------------------------|
| ISO 27001       | Certifiable ISMS requirements                                      | Certify                               |
| ISO 27002       | Control guidance/catalogue                                         | Controls                              |
| NIST CSF 2.0    | Govern, Identify, Protect, Detect, Respond, Recover                | GIPDRR                                |
| NIST 800-53     | US federal control catalogue                                       | Catalogue                             |
| NIST 800-37 RMF | Prepare, Categorize, Select, Implement, Assess, Authorize, Monitor | People Can See I Am Always Monitoring |
| COBIT           | IT governance aligned to business goals                            | Business ↔ IT                         |
| SABSA           | Business-driven security architecture, 6×6 matrix                  | Architecture by questions             |
| PCI DSS         | Card data, contractual (not law)                                   | Cards                                 |
| FedRAMP         | Cloud providers selling to US federal agencies                     | Federal cloud                         |
| ITIL            | IT service management                                              | Service                               |

**1.4 Legal & compliance.**

| Item             | Key point                                                      |
|------------------|----------------------------------------------------------------|
| Copyright        | Expression; life + 70 yrs; automatic                           |
| Trademark        | Logo/name; 10 yrs, renewable                                   |
| Patent           | Invention; 20 yrs; must be novel, useful, non-obvious          |
| Trade secret     | No registration; protect with NDA                              |
| Licensing        | Contractual, shrink-wrap, click-through, cloud/subscription    |
| Import/export    | ITAR (military), EAR (dual-use, commerce), Wassenaar           |
| Transborder flow | Data sovereignty; GDPR transfers via adequacy, SCCs, BCRs      |
| GDPR             | EU; 72-hr breach notice; DPO; right to erasure; fines up to 4% |
| CCPA/CPRA        | California consumer rights: know, delete, opt out of sale      |
| PIPL             | China privacy law                                              |
| POPIA            | South Africa privacy law                                       |
| HIPAA            | US health data (PHI)                                           |
| SOX              | US public-company financial reporting                          |
| GLBA             | US financial institutions’ customer data                       |
| FISMA            | US federal agencies’ own systems                               |

**1.5 Investigation types.**

| Type              | Standard of proof       | Hook            |
|-------------------|-------------------------|-----------------|
| Administrative    | Internal policy, lowest | HR matter       |
| Civil             | Preponderance (\>50%)   | Money           |
| Criminal          | Beyond reasonable doubt | Jail            |
| Regulatory        | Varies by regulator     | Government body |
| Industry standard | Contract (e.g. PCI)     | Not law         |

**1.6 Policy hierarchy.** Policy (mandatory, high-level, senior mgmt) → standard (mandatory, specific) → baseline (mandatory minimum config) → procedure (mandatory step-by-step) → guideline (optional advice). Only guidelines are optional.

**1.7 BC requirements.**

- BCP order: project scope → BIA → continuity planning → approval → implementation → testing/maintenance.

- BIA = identify critical functions, MTD, RTO, RPO, impacts. **RTO ≤ MTD**, always. RPO = data loss tolerance. WRT = work recovery time; MTD = RTO + WRT.

- External dependencies: suppliers, utilities, cloud providers, SLAs.

**1.8 Personnel security.** Background checks before hire; NDA + AUP at onboarding; job rotation and mandatory vacation (detect fraud); separation of duties (prevent fraud); termination = disable access first, escort, exit interview, collect assets. Third parties: contracts, SLAs, right to audit.

**1.9 Risk management.**

- Risk = threat × vulnerability (× impact). Asset value → threats → vulnerabilities → controls.

- Quantitative: **SLE = AV × EF**; **ALE = SLE × ARO**. Control value = ALE before − ALE after − annual control cost.

- Qualitative: high/medium/low, Delphi (anonymous).

- Responses: mitigate, transfer (insurance), avoid (stop the activity), accept (management signs). **Never ignore/reject.** Residual risk = total risk − control gap; must be within risk appetite.

- Control types: preventive, detective, corrective, deterrent, recovery, compensating, directive. Categories: administrative, technical/logical, physical.

- Control assessment (e.g. 800-53A), continuous monitoring, KRIs, reporting to the board.

- Maturity: CMMI levels 1–5 (initial → optimising).

**1.10 Threat modeling.**

| Method       | Focus                                                                    | Hook                         |
|--------------|--------------------------------------------------------------------------|------------------------------|
| STRIDE       | Spoofing, Tampering, Repudiation, Info disclosure, DoS, Elevation        | Microsoft, threat categories |
| PASTA        | 7 stages, risk-centric, attacker view                                    | Risk-centric                 |
| DREAD        | Damage, Reproducibility, Exploitability, Affected users, Discoverability | Scoring                      |
| VAST         | Agile, scalable                                                          | DevOps scale                 |
| Trike        | Requirements/risk-based                                                  | Acceptable risk              |
| MITRE ATT&CK | Real adversary TTPs                                                      | Tactics library              |

**1.11 Supply chain (SCRM).** Risks: tampering, counterfeits, implants. Mitigations: third-party assessment, minimum security requirements, SLRs/SLAs, **silicon root of trust** (immutable hardware anchor), **PUF** (chip’s unique physical fingerprint), **SBOM** (list of software components).

**1.12 Awareness.** Awareness (what) → training (how) → education (why). Methods: phishing simulations, security champions, gamification. Review content for emerging tech (AI, blockchain, crypto). Measure effectiveness: phishing click rate, incidents reported.

## Domain 2: Asset Security (10%)

Classify first; protection, handling and destruction follow from the classification.

**2.1 Classification.** Government: Top Secret → Secret → Confidential → Unclassified. Commercial: Confidential/Proprietary → Private → Sensitive → Public. Classify by value, sensitivity and impact of disclosure. **The owner classifies**, not IT. First step = inventory, then classify.

**2.2 Handling.** Marking/labelling (human-readable + metadata), handling, storage, transport, all set by the highest classification on the media.

**2.3 Provisioning.** Every asset has an owner; inventory tangible (hardware) and intangible (data, IP, licences); asset management = lifecycle tracking (CMDB).

**2.4 Data roles.**

| Role                   | Does                                       | Hook                 |
|------------------------|--------------------------------------------|----------------------|
| Data owner             | Classifies, accountable, approves access   | Decides              |
| Data controller (GDPR) | Decides why/how personal data is processed | The “why”            |
| Data processor         | Processes on the controller’s behalf       | Third party doing it |
| Data custodian         | Implements controls, backups, day-to-day   | IT does it           |
| Data steward           | Data quality and business meaning          | Quality              |
| Data subject           | The person the data is about               | The person           |
| User                   | Uses per policy                            | Follows rules        |

Lifecycle: create/collect → store → use → share → archive → destroy. Collect only what’s needed (data minimisation). Data location matters for sovereignty. Retention = keep as long as law/policy requires, then destroy (keeping longer = liability).

**Data remanence and destruction** (clear → purge → destroy):

| Medium           | Method                                              | Trap                                                     |
|------------------|-----------------------------------------------------|----------------------------------------------------------|
| HDD (magnetic)   | Overwrite (clear), degauss (purge), shred (destroy) | Degauss works                                            |
| SSD/flash        | Crypto erase, Sanitize command, fine shredding      | **Never degauss**; overwrite unreliable (wear levelling) |
| Tape             | Degauss or destroy                                  | Magnetic                                                 |
| Optical (CD/DVD) | Shred/incinerate only                               | Destroy only                                             |
| Paper            | Cross-cut shred, pulp, burn                         | Destroy only                                             |
| Mobile           | Factory reset = clear; crypto erase = purge         | Reset ≠ purge                                            |
| Cloud            | Crypto-shredding (destroy the keys)                 | You don’t own the disks                                  |

End-of-life + highly sensitive → **destroy**. Clear = reuse inside the org; purge = media leaves the org; destroy = can’t be recovered.

**2.5 Retention.** EOL = vendor stops selling; EOS = vendor stops patching (bigger risk). Plan replacement before EOS; if you can’t, isolate and add compensating controls.

**2.6 Data security controls.**

- Data states: at rest (encryption, AES), in transit (TLS/IPsec), in use (memory protection, secure enclaves, homomorphic encryption).

- **Scoping** = remove controls that don’t apply; **tailoring** = adjust the remaining controls to fit. Hook: scope = cut, tailor = adjust.

- Standards selection: pick a baseline (NIST 800-53, CIS benchmarks, ISO), then scope + tailor.

- DRM = controls use after distribution (copy/print); DLP = stops data leaving (network/endpoint/cloud, needs classification first); CASB = visibility and policy between users and cloud apps (shadow IT).

- Pseudonymisation (reversible, still personal data) vs anonymisation (irreversible, outside GDPR) vs tokenisation (swap with token, vault maps back) vs masking.

## Domain 3: Security Architecture & Engineering (13%)

The longest domain: design principles, models, crypto and physical security. Your practice average is 72%.

**3.1 Secure design principles.**

| Principle             | Meaning                                                                       | Hook                                     |
|-----------------------|-------------------------------------------------------------------------------|------------------------------------------|
| Least privilege       | Minimum access needed                                                         | Need only                                |
| Defense in depth      | Layered controls                                                              | Onion                                    |
| Secure defaults       | Ship locked down                                                              | Default deny                             |
| Fail securely         | Fail closed for data, fail open/safe for people (fire doors)                  | Fail-safe = people, fail-secure = assets |
| Separation of duties  | No one person completes a critical task                                       | Two people                               |
| Keep it simple (KISS) | Less complexity, smaller attack surface                                       | Simple = secure                          |
| Zero trust            | Never trust, always verify; PDP/PEP; micro-segmentation                       | Verify every request                     |
| Trust but verify      | Old perimeter model                                                           | Castle and moat                          |
| Privacy by design     | 7 principles, proactive, privacy as the default                               | Built in                                 |
| Shared responsibility | Cloud provider secures OF the cloud, customer IN the cloud                    | Of vs in                                 |
| SASE                  | Network (SD-WAN) + security (SWG, CASB, ZTNA, FWaaS) delivered from the cloud | Security at the edge                     |

**3.2 Security models.**

| Model                 | Protects                                     | Rules                                                             | Hook             |
|-----------------------|----------------------------------------------|-------------------------------------------------------------------|------------------|
| Bell-LaPadula         | Confidentiality                              | Simple: no read up; \*: no write down; strong \*: same level only | Military secrets |
| Biba                  | Integrity                                    | Simple: no read down; \*: no write up                             | Don’t get dirty  |
| Clark-Wilson          | Integrity                                    | Well-formed transactions via programs (access triple), SoD        | Commercial       |
| Brewer-Nash           | Conflict of interest                         | Access to A blocks access to competitor B                         | Chinese Wall     |
| Graham-Denning        | Secure creation/deletion of subjects/objects | 8 rules                                                           | Create/delete    |
| Harrison-Ruzzo-Ullman | Changing access rights                       | Extends Graham-Denning                                            | Rights change    |
| Take-Grant            | Rights transfer                              | Take, grant, create, remove                                       | Directed graph   |
| Lattice               | Upper and lower bounds                       | Basis for MAC                                                     | Bounds           |

Simple property = READ; star (\*) property = WRITE. Biba is BLP flipped.

**3.3 Selecting controls.** Evaluation: Common Criteria (ISO 15408): Protection Profile = what the customer needs; Security Target = what the vendor claims; EAL1–7 = assurance depth (EAL7 = formally verified). Certification = technical evaluation; accreditation = management accepts the risk (ATO).

**3.4 System capabilities.** Memory protection (process isolation, ASLR, DEP/NX); TPM = chip on the motherboard (keys, secure boot, measured boot, BitLocker); HSM = separate device for keys at scale; TEE/secure enclave; reference monitor + security kernel = TCB. Rings: 0 kernel → 3 user.

**3.5 Vulnerabilities by system type.**

| System            | Key risk / control                                                                       |
|-------------------|------------------------------------------------------------------------------------------|
| Client            | Malware, applets; EDR, patching                                                          |
| Server            | Data flow control, hardening                                                             |
| Database          | Aggregation, inference (fix: polyinstantiation, cell suppression, views), SQL injection  |
| Crypto systems    | Weak keys, poor implementation, key management                                           |
| ICS/SCADA         | Legacy, can’t patch; segment/air-gap; availability and safety first                      |
| Cloud             | IaaS = you manage the OS up; PaaS = app + data; SaaS = data + access only                |
| Distributed       | Many trust points                                                                        |
| IoT               | Default passwords, no patches; separate VLAN                                             |
| Microservices/API | Auth per API (OAuth, tokens), rate limiting, API gateway                                 |
| Containers        | Share host kernel; weaker isolation than VMs; scan images, run non-root                  |
| Serverless        | No OS to manage; secure code, IAM permissions, event inputs                              |
| Embedded          | Firmware updates, limited resources                                                      |
| HPC               | Shared, high-value compute; isolation, job scheduling                                    |
| Edge              | Processing near the data source; physical exposure                                       |
| Virtualised       | VM escape, VM sprawl; patch the hypervisor; Type 1 bare metal is more secure than Type 2 |

**3.6 Cryptography.**

| Symmetric          | Block/key                  | Note                   |
|--------------------|----------------------------|------------------------|
| AES (Rijndael)     | 128 block; 128/192/256 key | Current standard       |
| DES / 3DES         | 64 block; 56 key           | Broken / deprecated    |
| Blowfish / Twofish | 64 / 128 block             | Twofish = AES finalist |
| RC4                | Stream                     | Broken (WEP)           |
| ChaCha20           | Stream                     | Modern, fast           |

| Asymmetric     | Basis                       | Use                                              |
|----------------|-----------------------------|--------------------------------------------------|
| RSA            | Factoring large primes      | Encryption, signatures, key exchange             |
| Diffie-Hellman | Discrete log                | Key exchange only (no auth → MITM)               |
| ECC            | Elliptic curve discrete log | Same strength, smaller keys (256 ECC ≈ 3072 RSA) |
| ElGamal        | Extends DH                  | Encryption                                       |
| DSA            | Discrete log                | Signatures only                                  |

- Keys: symmetric n(n−1)/2; asymmetric 2n.

- Which key: encrypt for confidentiality = **recipient’s public**; sign = **sender’s private**; verify = sender’s public.

- Hashes: MD5 (128, broken), SHA-1 (160, broken), SHA-2/SHA-3 (current). HMAC = hash + secret key = integrity + authenticity.

- Modes: ECB (bad, patterns show), CBC (IV, chaining), CTR (stream-like, parallel), GCM (encryption + authentication).

- Lifecycle: generate → distribute → store → use → rotate → revoke/destroy. Algorithm selection: approved strength; plan crypto agility.

- Quantum: breaks RSA/ECC (Shor); halves symmetric strength (Grover), so use AES-256. Post-quantum: NIST ML-KEM (Kyber), ML-DSA (Dilithium). QKD = key exchange using quantum physics, eavesdropping is detectable.

- PKI: CA signs certificates (X.509); RA verifies identity; revocation via CRL or OCSP (real-time); OCSP stapling; certificate pinning. Key escrow (third party holds key) vs key recovery.

**3.7 Cryptanalytic attacks.**

| Attack                | Attacker has                                                   | Hook                    |
|-----------------------|----------------------------------------------------------------|-------------------------|
| Brute force           | Time; tries every key                                          | Longer key              |
| Ciphertext only       | Ciphertext only                                                | Hardest                 |
| Known plaintext       | Some plaintext + ciphertext pairs                              | Has pairs               |
| Chosen plaintext      | Can encrypt chosen input                                       | Chooses input           |
| Chosen ciphertext     | Can decrypt chosen ciphertext                                  | Chooses output          |
| Frequency analysis    | Letter patterns                                                | Substitution ciphers    |
| Implementation        | Flaw in code, not maths                                        | Bad code                |
| Side-channel          | Power, timing, EM, sound                                       | Leaks                   |
| Fault injection       | Induces errors (voltage, laser)                                | Glitch                  |
| Timing                | Measures operation time                                        | Time leaks              |
| MITM                  | Sits between parties                                           | Fix: mutual auth, certs |
| Pass the hash         | Reuses NTLM hash, no password needed                           | Hash = password         |
| Kerberos exploitation | Golden ticket (KRBTGT), silver ticket (service), Kerberoasting | Ticket abuse            |
| Ransomware            | Encrypts data for ransom                                       | Offline backups         |
| Birthday              | Hash collisions                                                | Longer hash             |
| Rainbow table         | Precomputed hashes                                             | Salt                    |

**3.8–3.9 Site and facility.**

- CPTED: natural surveillance, access control, territorial reinforcement.

- Data centre in the middle of the building, not top floor/basement; no windows.

- Wiring closets/IDFs locked; media storage and evidence storage access-logged.

- Temperature 18–27°C (64–81°F); humidity 40–60% (too low = static; too high = corrosion). Positive pressurisation.

- Fire classes (US): A = common combustibles (water/foam), B = liquids (CO₂, foam), C = electrical (CO₂, gas, never water), D = metals (dry powder), K = kitchen oil (wet chemical).

- Sprinklers: wet pipe (fastest, freezing risk), dry pipe (cold areas), **pre-action** (best for data centres; two triggers), deluge (high hazard). Gas: FM-200, Inergen. Halon is banned.

- Power: fault = momentary loss, blackout = prolonged loss; sag = momentary low, brownout = prolonged low; spike = momentary high, surge = prolonged high. UPS (short-term) + generator (long-term).

**3.10 System lifecycle.** Stakeholder needs → requirements analysis → architecture design → development → integration → verification (built right) & validation (right thing built) → deployment → O&M → retirement/disposal. Security from requirements onwards.

## Domain 4: Communication & Network Security (13%)

Your weakest domain (68%), so give it the most time. Most questions: which layer, which protocol, which segmentation.

**4.1 OSI and TCP/IP.**

| \#  | OSI layer    | Unit             | Devices / protocols                        | TCP/IP                   |
|-----|--------------|------------------|--------------------------------------------|--------------------------|
| 7   | Application  | Data             | HTTP, DNS, SMTP, SNMP, WAF, proxy          | Application              |
| 6   | Presentation | Data             | Encryption, compression, JPEG, ASCII       | Application              |
| 5   | Session      | Data             | RPC, NetBIOS, SQL sessions                 | Application              |
| 4   | Transport    | Segment/datagram | TCP, UDP, (TLS starts here)                | Transport (host-to-host) |
| 3   | Network      | Packet           | IP, ICMP, IPsec, routers, packet-filter FW | Internet                 |
| 2   | Data link    | Frame            | MAC, ARP, switches, VLAN, PPP, L2TP        | Link                     |
| 1   | Physical     | Bits             | Cables, hubs, repeaters                    | Link                     |

Hook: **Please Do Not Throw Sausage Pizza Away** (1→7). TCP handshake = SYN, SYN/ACK, ACK. TCP = connection, reliable; UDP = connectionless, fast.

**IPv4/IPv6.** Unicast (one), broadcast (all, IPv4 only), multicast (group), anycast (nearest of many, e.g. DNS/CDN). IPv6 = 128-bit, IPsec built in, no broadcast. Private IPv4: 10/8, 172.16/12, 192.168/16. APIPA 169.254.

**Key ports.**

| Port        | Service                           | Secure alternative                      |
|-------------|-----------------------------------|-----------------------------------------|
| 20/21       | FTP                               | SFTP (22) / FTPS (989/990)              |
| 22          | SSH/SFTP/SCP                      | —                                       |
| 23          | Telnet (clear text)               | SSH                                     |
| 25          | SMTP                              | 587 submission / 465 SMTPS              |
| 53          | DNS (UDP; TCP for zone transfers) | DNSSEC (integrity, not confidentiality) |
| 67/68       | DHCP                              | —                                       |
| 69          | TFTP                              | —                                       |
| 80 / 443    | HTTP / HTTPS                      | —                                       |
| 88          | Kerberos                          | —                                       |
| 110 / 995   | POP3 / POP3S                      | —                                       |
| 143 / 993   | IMAP / IMAPS                      | —                                       |
| 161/162     | SNMP (v3 is secure)               | SNMPv3                                  |
| 389 / 636   | LDAP / LDAPS                      | —                                       |
| 445         | SMB                               | —                                       |
| 1812/1813   | RADIUS (UDP)                      | —                                       |
| 49          | TACACS+ (TCP)                     | —                                       |
| 3389        | RDP                               | Behind VPN/bastion                      |
| 1433 / 3306 | MS SQL / MySQL                    | —                                       |

**Secure protocols.**

- IPsec (Layer 3): AH = integrity + authentication, no encryption; ESP = encryption (+ integrity). Transport mode = payload only (host to host); tunnel mode = whole packet (gateway to gateway, VPN). IKE = key exchange; SA = one-way.

- SSH = secure remote admin. TLS 1.2/1.3 (SSL is dead); TLS 1.3 removes weak ciphers and gives forward secrecy.

- Multilayer protocols (e.g. DNP3, TCP/IP): flexible but allow covert channels and bypassing filters.

**Converged protocols.** iSCSI (storage over IP), FCoE, VoIP (SIP + RTP; secure with SRTP/TLS), InfiniBand over Ethernet (RoCE), Compute Express Link (CXL, high-speed CPU-memory interconnect), MPLS (label switching).

**Architecture terms.**

- Planes: data (forwards traffic), control (routing decisions), management (admin access).

- Switching: cut-through (fast, no error check) vs store-and-forward (checks the whole frame).

- Performance: bandwidth (capacity), latency (delay), jitter (variation in delay; kills VoIP), throughput (actual), SNR.

- Traffic flows: north-south (in/out of the data centre) vs east-west (server to server; lateral movement, so micro-segment).

**Segmentation.**

| Type               | Examples                                                                                   |
|--------------------|--------------------------------------------------------------------------------------------|
| Physical           | Separate hardware; in-band vs out-of-band management; air gap                              |
| Logical            | VLANs, VPNs, VRF (multiple routing tables on one router), virtual domains                  |
| Micro-segmentation | Per-workload policy, overlays/encapsulation (VXLAN), distributed firewalls/IDS, zero trust |

Edge networks: ingress/egress filtering (egress filtering stops spoofed outbound traffic and data exfiltration), peering. DMZ/screened subnet sits between two firewalls.

**Wireless.**

| Tech      | Key point                                                                                                                               |
|-----------|-----------------------------------------------------------------------------------------------------------------------------------------|
| Wi-Fi     | WEP (broken, RC4) → WPA (TKIP) → WPA2 (AES-CCMP) → WPA3 (SAE, replaces PSK handshake, forward secrecy). Enterprise mode = 802.1X/RADIUS |
| Bluetooth | Bluejacking (send spam), bluesnarfing (steal data), bluebugging (take control)                                                          |
| Zigbee    | Low-power IoT mesh, AES-128                                                                                                             |
| Satellite | High latency                                                                                                                            |
| 4G/5G     | 5G = better encryption and identity protection (SUPI concealment), more IoT surface                                                     |
| Others    | NFC (cm range), RFID, LiFi                                                                                                              |

Attacks: evil twin/rogue AP, deauth, war driving. EAP types: EAP-TLS (certs on both sides, strongest), PEAP/EAP-TTLS (TLS tunnel, server cert only), LEAP (broken).

**CDN, SDN, VPC.** CDN = cached content at edge, absorbs DDoS. SDN = separates control plane from data plane, programmable via API (northbound = apps, southbound = devices, e.g. OpenFlow). SD-WAN = SDN across WAN links. NFV = network functions as software. VPC = isolated network inside a public cloud (security groups = stateful, NACLs = stateless).

**Monitoring.** Observability, traffic shaping/QoS, capacity management, fault detection. NetFlow = metadata (who talked to whom); tap/SPAN = full packets.

**4.2 Network components.**

- Redundant power, warranty, support contracts.

- Media: twisted pair (UTP/STP), coax, fibre (no EMI, hardest to tap, best for long distance/security). Attenuation, crosstalk, EMI.

- Firewalls: packet filter (L3, stateless) → stateful → application/proxy (L7) → NGFW (deep inspection, app awareness, IPS). WAF = HTTP attacks (SQLi, XSS).

- NAC: 802.1X (supplicant → authenticator (switch/AP) → authentication server (RADIUS)); pre-admission (posture check) vs post-admission. Agent vs agentless.

- Endpoint security: host firewall, HIDS, EDR, anti-malware.

**4.3 Secure channels.**

- Voice/video/collaboration: SRTP, encrypted conferencing, meeting passwords, waiting rooms; VoIP attacks: vishing, toll fraud, SPIT.

- Remote access: VPN (IPsec or TLS), jump box/bastion for admin, MFA. Split tunnel = risk; full tunnel = safer.

- Data comms: backhaul (links edge sites to the core), satellite links.

- Third-party connectivity: telecom providers, vendor support access. Use ISAs/MOUs, least privilege, monitored and time-limited access.

- Legacy remote auth: PAP (clear text) \< CHAP (challenge-response, hash) \< EAP (extensible).

**Network attacks.**

| Attack                   | How                                         | Fix                        |
|--------------------------|---------------------------------------------|----------------------------|
| SYN flood                | Half-open connections                       | SYN cookies                |
| Smurf                    | ICMP to broadcast, spoofed victim IP        | Disable directed broadcast |
| Fraggle                  | Same as Smurf but **UDP**                   | Same                       |
| Ping of death / teardrop | Oversized / overlapping fragments           | Patch                      |
| ARP poisoning            | Fake MAC mapping (L2)                       | Dynamic ARP inspection     |
| DNS poisoning            | Fake DNS records                            | DNSSEC                     |
| VLAN hopping             | Double tagging, switch spoofing             | Disable auto trunking      |
| MAC flooding             | Fills the CAM table, switch acts like a hub | Port security              |

## Domain 5: Identity & Access Management (13%)

Identify → authenticate → authorise → account (audit). Your average is 71%; federation, factors and access models were your repeat misses.

**5.1 Physical and logical access.** Control access to information, systems, devices, facilities, applications and services. Physical examples: mantrap/access control vestibule (stops tailgating), turnstiles, badges (proximity card = coil antenna, no battery), guards (the only control that can make judgment calls).

**5.2 Identification and authentication.**

- Accountability = identification + authentication + auditing. A username is identification, **not a factor**.

- Factors: Type 1 = something you **know**, Type 2 = **have**, Type 3 = **are** (K-H-A). Plus somewhere you are, something you do. MFA = two **different** types (password + PIN ≠ MFA).

- Passwordless: FIDO2/WebAuthn passkeys, biometrics + device key.

- NIST 800-63: AAL1 (single factor) → AAL2 (two factors) → AAL3 (hardware crypto key, phishing-resistant). IAL = identity proofing strength; FAL = federation assertion strength.

| Biometric error | Meaning              | Hook                      |
|-----------------|----------------------|---------------------------|
| Type 1 / FRR    | Rejects a valid user | Annoying                  |
| Type 2 / FAR    | Accepts an impostor  | **Dangerous (worse)**     |
| CER / EER       | Where FRR = FAR      | **Lower = more accurate** |

Higher sensitivity = fewer Type 2, more Type 1. Physiological (fingerprint, iris, retina) vs behavioural (gait, voice, keystroke dynamics, signature).

- Groups and roles simplify management. AAA = authentication, authorisation, accounting.

- Session management: idle timeout, re-authentication, new session ID after login (prevents session fixation), cookie flags Secure/HttpOnly/SameSite (prevents CSRF), invalidate at logout. TLS alone is not session management.

- Registration and proofing: in person \> remote; dynamic KBA (from credit history) \> static KBA.

- Credential management: password vault, PAM; NIST says long passphrases, check against breached lists, no forced periodic change.

- JIT access = temporary elevated access, granted when needed and auto-revoked. JIT provisioning = account created at first SSO login.

**Federation, SSO and protocols.**

- Federation: the **home IdP authenticates**; the SP/relying party **trusts the signed assertion and authorises**. “Both do it” is always a trap.

- SSO = one login for many systems. Benefit: fewer passwords, central deprovisioning. Risk: one stolen credential opens everything, so add MFA.

| Protocol  | Format                                            | Purpose                                     | Hook             |
|-----------|---------------------------------------------------|---------------------------------------------|------------------|
| SAML 2.0  | XML assertions                                    | Enterprise web SSO (IdP, SP, principal)     | XML, enterprise  |
| OAuth 2.0 | Access tokens                                     | **Authorisation** (delegated access)        | Valet key        |
| OIDC      | JSON/JWT ID token on top of OAuth                 | **Authentication**                          | OAuth + identity |
| Kerberos  | Tickets                                           | On-prem SSO, AD                             | Port 88          |
| LDAP      | Directory                                         | Directory lookup                            | 389/636          |
| SCIM      | REST/JSON                                         | Automated provisioning between IdP and SaaS | Provisioning     |
| RADIUS    | UDP 1812/1813; encrypts password only             | Network access (VPN, Wi-Fi)                 | Network users    |
| TACACS+   | TCP 49; encrypts the whole payload; separates AAA | Device admin (routers/switches)             | Admins           |
| Diameter  | TCP/SCTP                                          | Successor to RADIUS (mobile/4G)             | RADIUS ×2        |

**Kerberos flow.** Client → AS (part of KDC) gets a **TGT** → presents TGT to **TGS** for a **service ticket** → sends service ticket + authenticator (timestamp) to the service. The service validates it with its own key and never calls the KDC. Needs time sync (5-min skew, NTP). KDC = single point of failure. Attacks: golden ticket (KRBTGT hash), silver ticket (service hash), Kerberoasting (crack service account tickets offline), pass the ticket.

**5.3 Federation with a third party.** On-premise (AD FS, you run it), cloud (IDaaS, e.g. Entra ID, Okta), hybrid (sync on-prem AD to the cloud).

**5.4 Authorisation models.**

| Model      | Who decides                                                         | Hook             |
|------------|---------------------------------------------------------------------|------------------|
| DAC        | The **owner**; can delegate (ACLs, Linux rwx, NTFS)                 | Owner’s choice   |
| MAC        | The **system**, by labels/clearance; lattice; users can’t change it | Labels, military |
| RBAC       | **Job role**                                                        | Role = job       |
| Rule-based | Global rules for everyone (firewall rules, time of day)             | If-then          |
| ABAC       | Many attributes (user, resource, environment); zero trust, SDN      | Attributes       |
| Risk-based | Real-time risk score (location, device, behaviour) → step-up MFA    | Context score    |

Non-discretionary = umbrella term (MAC, RBAC, rule-based). On the exam pick the specific model. Policy enforcement: **PDP** decides, **PEP** enforces (PIP = attribute source, PAP = policy admin).

**5.5 Provisioning lifecycle.**

- Account access reviews: periodic, for users, systems and service accounts. Fixes **privilege creep** (transfers keep old rights).

- Provisioning/deprovisioning: onboarding, transfers (remove old access), termination (disable at once, before or during exit).

- Role definition and transition.

- Privilege escalation: sudo (edit /etc/sudoers with visudo), log and audit its use; vertical vs horizontal escalation.

- Service accounts: no interactive login (red flag if seen), managed service accounts, rotate credentials, least privilege. Shared accounts break accountability.

**5.6 Authentication systems.** Directory services (AD, LDAP), Kerberos, RADIUS/TACACS+, SAML/OIDC IdPs, certificate-based auth (smart cards, PIV/CAC), 802.1X.

## Domain 6: Security Assessment & Testing (12%)

Know which test fits which goal, and who receives the report.

**6.1 Strategy.** Internal audit (own staff, ongoing assurance), external audit (independent firm, for regulators/shareholders), third-party audit (on a vendor/provider, e.g. reviewing their SOC 2 report). Location: on-prem, cloud (rely on SOC reports and right to audit), hybrid.

**6.2 Control testing.**

| Test                               | Key point                                                                                             | Hook                 |
|------------------------------------|-------------------------------------------------------------------------------------------------------|----------------------|
| Vulnerability assessment           | Finds weaknesses, no exploitation (Nessus, Qualys); credentialed scan = deeper, fewer false positives | Find                 |
| Penetration test                   | Exploits to prove impact; needs written permission and rules of engagement                            | Prove                |
| Pen test stages                    | Planning → discovery/recon → attack → reporting                                                       | Plan first           |
| Black / grey / white box           | No / partial / full knowledge                                                                         | Knowledge level      |
| Red / blue / purple team           | Attack / defend / work together to improve                                                            | Purple = collaborate |
| Log reviews                        | Sample logs; centralised, synced time (NTP)                                                           | Evidence             |
| Synthetic transactions             | Scripted test transactions to check availability/performance                                          | Robot user           |
| RUM                                | Real user monitoring, passive                                                                         | Real users           |
| Code review                        | Fagan inspection (most formal: plan, overview, prepare, inspect, rework, follow-up)                   | Formal               |
| SAST                               | Static, source code, early, white box                                                                 | Inside, no run       |
| DAST                               | Running app, black box                                                                                | Outside, running     |
| Fuzzing                            | Random/invalid input; mutation (modify real input) vs generational (built from spec)                  | Garbage in           |
| Misuse case testing                | Tests what an attacker would do                                                                       | Abuse case           |
| Coverage analysis                  | % of code/requirements tested (statement, branch, condition, function, loop)                          | How much tested      |
| Interface testing                  | UI, network interface, API                                                                            | Boundaries           |
| Breach and attack simulation (BAS) | Automated, continuous attack emulation                                                                | Continuous red team  |
| Compliance checks                  | Verify against a standard (PCI, CIS)                                                                  | Checklist            |

**Vulnerability scoring (SCAP).** CVE = vulnerability names; CVSS = severity score (0–10); CPE = product names; CCE = configuration names; XCCDF = checklist language; OVAL = test language. Hook: CVE = what, CVSS = how bad.

**6.3 Security process data.** Account management (are leavers disabled?), management review and approval, **KPIs** (how well, looking back) vs **KRIs** (risk warning, looking forward), backup verification (test restores, not just completed jobs), training and awareness metrics, DR/BC test results.

**6.4 Analyse and report.**

- Report for the audience: executive summary for management, technical detail for engineers.

- Remediation: prioritise by risk (CVSS + asset value), retest after fixing.

- Exception handling: documented, risk-accepted by management, time-limited, with compensating controls.

- Ethical disclosure: tell the vendor privately first, give time to fix (responsible/coordinated disclosure), then publish. Full disclosure = publish immediately.

**6.5 Audits.**

| Report        | For                   | Content                                                                          |
|---------------|-----------------------|----------------------------------------------------------------------------------|
| SOC 1         | Financial auditors    | Controls over financial reporting                                                |
| SOC 2 Type I  | Customers (under NDA) | Control design at a point in time                                                |
| SOC 2 Type II | Customers (under NDA) | Design + operating effectiveness over a period (6–12 months); **best assurance** |
| SOC 3         | Public                | General-use summary, seal                                                        |

Standards: SSAE 18 (US), ISAE 3402 (international). Auditor independence is essential; the auditor reports findings, management fixes them.

## Domain 7: Security Operations (13%)

The biggest list of sub-topics; most questions ask “what comes first” in investigations, incidents, change and DR.

**7.1 Investigations.**

- Evidence types: real (physical object), documentary, testimonial; best evidence rule (original document), parol evidence rule (written contract wins over oral). Evidence must be admissible: relevant, material, competent.

- **Chain of custody** = who, what, when, where for every handover (attorneys count too). Order of volatility: CPU registers/cache → RAM → swap → disk → logs/archives → backups. Collect most volatile first.

- Forensic process: identify → preserve → collect → examine → analyse → present. Work on a bit-for-bit image, never the original; hash it (SHA-256) to prove integrity; write blockers.

- Interview vs interrogation; Locard’s exchange principle (every contact leaves a trace); MOM = motive, opportunity, means.

- Artifacts: data, computer (registry, prefetch), network (logs, pcaps, NetFlow), mobile (call logs, GPS; isolate with Faraday bag).

- eDiscovery (EDRM): identify, preserve (legal hold), collect, process, review, analyse, produce, present.

**7.2 Logging and monitoring.**

| Tool                    | Purpose                                                                             | Hook             |
|-------------------------|-------------------------------------------------------------------------------------|------------------|
| IDS / IPS               | Detect (passive, out of band) / block (inline)                                      | Alarm vs bouncer |
| Signature vs anomaly    | Known attacks vs baseline deviation (catches new/zero-day, more false positives)    | Known vs new     |
| SIEM                    | Collects, correlates, alerts across logs                                            | Correlate        |
| SOAR                    | Automates response with playbooks                                                   | Automate         |
| UEBA                    | Baselines user/entity behaviour, spots insiders                                     | Behaviour        |
| EDR / XDR / MDR         | Endpoint detect and respond / extended across layers / managed service (outsourced) | MDR = people     |
| DLP / egress monitoring | Stops data leaving; watch outbound                                                  | Exfil            |
| Threat intel            | Feeds (IOCs), threat hunting = proactive search assuming breach                     | Hunt             |

Log management: protect integrity (WORM/hashing, send to a central server), sync clocks (NTP), set retention. Clipping level = threshold before alerting. False positive = alert, no attack; false negative = attack, no alert (worse).

**7.3 Configuration management.** Provisioning from secure images, baselines (approved config), automation (IaC, SCCM/Intune, Ansible), drift detection. CM = what the config is; change management = how it changes.

**7.4 Foundational concepts.** Need-to-know + least privilege; separation of duties (prevents fraud) and two-person control; privileged account management (PAM, JIT, session recording); job rotation (detects fraud, cross-training); mandatory vacation (detects fraud); SLAs (with metrics and penalties), OLAs (internal), MOUs (intent, not binding), ISAs (technical interconnect).

**7.5 Resource protection.** Media management: label, store securely, track, sanitise. Data at rest = encrypt; in transit = TLS/VPN. Tape rotation: GFS (grandfather-father-son).

**7.6 Incident management.** Order (Sybex/ISC2): **Detection → Response → Mitigation → Reporting → Recovery → Remediation → Lessons learned.** Hook: **D-R-M-R-R-R-L**.

- Response = activate the team; mitigation = contain (isolate, don’t power off; preserve evidence).

- Reporting = internal and, where law requires, external (GDPR 72 hrs); say only confirmed facts.

- Recovery = restore to production; remediation = root cause fixed; lessons learned = improve the process (no blame).

- NIST 800-61: preparation → detection & analysis → containment, eradication & recovery → post-incident activity.

**7.7 Detective and preventive measures.**

- Firewalls: NGFW, WAF (L7 web), network firewalls.

- Whitelisting (allow list, deny all else; strongest) vs blacklisting (block list).

- Third-party security services: MSSP, MDR.

- Sandboxing = run suspicious code in isolation. Honeypot = decoy system; honeynet = decoy network; padded cell; darknet. Enticement (legal) vs entrapment (illegal).

- Anti-malware: signature + heuristic. ML/AI tools: anomaly detection, UEBA (watch for bias, false positives, adversarial attacks).

**7.8 Patch and vulnerability management.** Inventory → scan → prioritise (risk) → **test** → approve via change management → deploy → verify. Emergency patches still go through (expedited) change control.

**7.9 Change management.** Request → review/impact → approve (CAB) → test → schedule/implement → document → rollback plan. Unauthorised change = incident.

**7.10 Recovery strategies.**

| Backup       | Backs up                              | Restore needs                | Archive bit |
|--------------|---------------------------------------|------------------------------|-------------|
| Full         | Everything                            | Last full                    | Cleared     |
| Incremental  | Changes since last backup of any kind | Full + **every** incremental | Cleared     |
| Differential | Changes since last full               | Full + **last** differential | Not cleared |

Storage: onsite (fast), offsite (disaster-safe), cloud; 3-2-1 rule (3 copies, 2 media, 1 offsite). Electronic vaulting (bulk transfer) vs remote journaling (transaction logs) vs remote mirroring (real time).

| Site                              | Ready in                                     | Cost         |
|-----------------------------------|----------------------------------------------|--------------|
| Hot                               | Minutes–hours; fully equipped + current data | Highest      |
| Warm                              | Hours–days; equipment, no current data       | Medium       |
| Cold                              | Weeks; space and power only                  | Lowest       |
| Mobile                            | Trailer                                      | Varies       |
| Reciprocal agreement              | Share with another org; hard to enforce      | Cheap, risky |
| Cloud / multiple processing sites | Active-active                                | Varies       |

Resilience: HA (clustering, load balancing), fault tolerance (RAID, redundant PSUs), QoS. RAID: 0 = striping, no redundancy; 1 = mirroring; 5 = striping + parity, survives 1 disk (min 3); 6 = double parity, survives 2 (min 4); 10 = mirror + stripe (min 4). RAID is not a backup.

**7.11 DR process.** Response → personnel (roles, call trees) → communications (out-of-band methods, PR via one spokesperson) → assessment (damage) → restoration (least critical moved back to primary first; most critical recovered first at the alternate site) → training and awareness → lessons learned.

**7.12 DR tests** (least → most disruptive):

| Test                     | What happens                                          | Hook                            |
|--------------------------|-------------------------------------------------------|---------------------------------|
| Read-through / checklist | Each person reviews the plan alone                    | Read                            |
| Walkthrough / tabletop   | Group talks through a scenario                        | Talk                            |
| Simulation               | Practise a scenario, no real systems switched         | Pretend                         |
| Parallel                 | Bring up the alternate site; production keeps running | Both run                        |
| Full interruption        | Shut production, switch to alternate                  | Riskiest; needs senior approval |

Test communications: stakeholders, test status, regulators.

**7.13 BC exercises.** Participate in BCP; test and update the plan at least yearly and after major changes.

**7.14 Physical security.** Perimeter: fences (8 ft + barbed wire = deters determined intruders), bollards, lighting, CCTV, guards, dogs. Internal: mantrap, badges, locks, motion detectors, visitor logs and escorts.

**7.15 Personnel safety.**

- Travel: loaner laptops, VPN, no sensitive data, beware public Wi-Fi.

- Training: insider threat, social media oversharing, **MFA/2FA fatigue** (push-bombing; fix: number matching).

- Emergency management: evacuation plans, **life safety first**.

- Duress: silent alarm, duress code word/PIN.

## Domain 8: Software Development Security (10%)

Your home ground from AppSec. Exam angle: security built in from requirements, and the manager’s view of tooling.

**8.1 SDLC.**

| Methodology       | Key point                                                                          |
|-------------------|------------------------------------------------------------------------------------|
| Waterfall         | Sequential, no going back; good for fixed requirements                             |
| Spiral            | Iterative, risk analysis each loop                                                 |
| Agile / Scrum     | Sprints, user stories, product owner; security = abuse stories, definition of done |
| DevOps            | Dev + Ops, CI/CD, fast releases                                                    |
| DevSecOps         | Security automated in the pipeline; “shift left”                                   |
| SAFe              | Agile at enterprise scale                                                          |
| RAD / prototyping | Fast prototypes                                                                    |
| Cleanroom         | Prevent defects, formal methods                                                    |

- Maturity models: CMM/CMMI 1 initial → 2 repeatable → 3 defined → 4 managed (quantitative) → 5 optimising. OWASP SAMM (governance, design, implementation, verification, operations). BSIMM = descriptive (what others do).

- IDEAL model: Initiating, Diagnosing, Establishing, Acting, Learning.

- Operations and maintenance: patching, monitoring. Change management: request → approve → test → release; separate dev/test/prod.

- Integrated Product Team (IPT) = cross-functional team including security from the start.

**8.2 Development ecosystem controls.**

- Programming languages: compiled (harder to read) vs interpreted; memory-safe (Rust, Java) vs unsafe (C/C++, buffer overflows). Strong typing helps.

- Libraries: third-party/open-source risk (Log4Shell); keep inventory (SBOM), use SCA.

- Tool sets and IDE: secure plugins, linting, secrets scanning.

- Runtime: sandboxing, managed runtimes (JVM, .NET CLR), RASP.

- CI/CD: signed commits/artifacts, secrets out of code (vault), pipeline access control, automated security gates.

- Software configuration management: version control, baselines, build reproducibility.

- Code repositories: branch protection, access control, no secrets committed.

| AppSec test | How                                  | When                | Hook             |
|-------------|--------------------------------------|---------------------|------------------|
| SAST        | Source code, not running (white box) | Early, in IDE/build | Inside, static   |
| DAST        | Running app from outside (black box) | Test/staging        | Outside, running |
| IAST        | Agent inside the running app         | QA testing          | Inside + running |
| SCA         | Open-source components and licences  | Build               | Dependencies     |
| RASP        | Protects in production from inside   | Runtime             | Self-defending   |

**8.3 Effectiveness.** Audit and log changes (who changed what code), code review, risk analysis and mitigation, metrics (vulnerabilities per release, mean time to remediate).

**8.4 Acquired software.**

| Type                     | Key point                                                                           |
|--------------------------|-------------------------------------------------------------------------------------|
| COTS                     | No source code; rely on vendor assurance, testing, certifications (Common Criteria) |
| Open source              | Code visible but no warranty; check community health, licences, SCA                 |
| Third-party / outsourced | Contracts, right to audit, code escrow (source released if vendor fails)            |
| Managed services         | SLAs, SOC 2 Type II reports                                                         |
| Cloud (SaaS/PaaS/IaaS)   | Shared responsibility; customer always owns data and access                         |

**8.5 Secure coding.**

- OWASP Top 10: broken access control (#1), crypto failures, injection, insecure design, misconfiguration, vulnerable components, auth failures, integrity failures, logging failures, SSRF.

- Source-code weaknesses: buffer overflow (bounds checking), SQL injection (**parameterised queries**), XSS (output encoding, CSP), CSRF (anti-CSRF tokens, SameSite), race condition/TOCTOU, insecure deserialisation, hard-coded credentials, backdoors/maintenance hooks, covert channels (storage vs timing).

- **Input validation server-side** (client-side can be bypassed); allow lists over block lists.

- API security: authentication (OAuth tokens, API keys aren’t user auth), authorisation per object (BOLA), rate limiting, input validation, API gateway, TLS.

- Secure practices: least privilege, fail securely (generic error messages), session management, secure defaults, code signing.

- Software-defined security: security policy as code, applied automatically to dynamic infrastructure (SDN, cloud).

- Databases: ACID (atomicity, consistency, isolation, durability); aggregation and inference attacks; polyinstantiation; views restrict access.

- Software testing: unit → integration → system → user acceptance; regression testing after changes.

## Final checklist for 28 Dec

Revision day: no new questions, stop by 6 pm. Tick each item once you can say it without looking.

- [ ] ISC2 canons in order (S-H-P-P)

- [ ] SLE = AV × EF; ALE = SLE × ARO; control value formula

- [ ] Policy → standard → baseline → procedure → guideline (only guideline optional)

- [ ] BCP order; RTO ≤ MTD; RPO = data loss

- [ ] Data roles: owner, controller, processor, custodian, steward

- [ ] Clear / purge / destroy by medium (SSD never degauss)

- [ ] Scoping = cut, tailoring = adjust

- [ ] BLP (no read up, no write down) vs Biba (no read down, no write up); Clark-Wilson, Brewer-Nash

- [ ] Which key: encrypt = recipient’s public; sign = sender’s private

- [ ] Symmetric vs asymmetric algorithms; key counts n(n−1)/2 vs 2n

- [ ] Fire classes A/B/C/D/K; pre-action sprinkler for data centres

- [ ] Power terms: fault/blackout, sag/brownout, spike/surge

- [ ] OSI layers with devices and protocols

- [ ] Top 20 ports

- [ ] IPsec AH vs ESP; transport vs tunnel

- [ ] WPA2 vs WPA3; EAP-TLS strongest

- [ ] Smurf = ICMP, Fraggle = UDP

- [ ] K-H-A factors; FRR (Type 1) vs FAR (Type 2); lower CER = better

- [ ] Federation: IdP authenticates, SP authorises; SAML/OAuth/OIDC

- [ ] Kerberos flow: AS → TGT → TGS → service ticket; port 88; 5-min skew

- [ ] RADIUS vs TACACS+

- [ ] DAC / MAC / RBAC / rule-based / ABAC / risk-based

- [ ] SAST / DAST / IAST / SCA / RASP; fuzzing types

- [ ] SOC 1 / SOC 2 Type I & II / SOC 3

- [ ] SCAP parts (CVE, CVSS, CPE, CCE, XCCDF, OVAL)

- [ ] Order of volatility; chain of custody

- [ ] Incident steps D-R-M-R-R-R-L

- [ ] Full / incremental / differential restore

- [ ] Hot / warm / cold sites; DR test types in order

- [ ] RAID 0, 1, 5, 6, 10

- [ ] OWASP Top 10 headline items and their fixes

Exam morning, 29 Dec: brunch about 9:30, leave about 10:00, arrive by 11:30. Read the question line first. Manager mindset. Safety first.
