# Glossary (abbreviations)

> Source: CISSP Study Tracker (Claude Sheet), exported 25 Dec 2026. The live tracker stays the master copy.

223 terms, A–Z.

| Abbrev. | Full form | Exam point | Domain |
| --- | --- | --- | --- |
| 3DES | Triple Data Encryption Standard | Symmetric block cipher applying DES three times; now deprecated | D3 |
| AAA | Authentication, Authorization, Accounting | Framework for controlling access and tracking usage (e.g., RADIUS, TACACS+) | D5 |
| ABAC | Attribute-Based Access Control | Access decided by if-then rules on attributes (user, resource, time, location, device); basis of Zero Trust policies | D5 |
| ACL | Access Control List | List of permissions attached to an object stating who can access it and how | D5 |
| AES | Advanced Encryption Standard | Symmetric block cipher (Rijndael); 128-bit blocks, 128/192/256-bit keys; current standard | D3 |
| AH | Authentication Header | IPsec protocol giving integrity and authentication only – NO encryption | D4 |
| ALE | Annualized Loss Expectancy | Expected yearly loss from a risk. ALE = SLE × ARO | D1 |
| APT | Advanced Persistent Threat | Skilled, well-funded attacker (often nation-state) keeping long-term covert access | D7 |
| ARO | Annualized Rate of Occurrence | Expected times per year a threat occurs (once every 5 years = 0.2) | D1 |
| ARP | Address Resolution Protocol | Maps IP addresses to MAC addresses (Layer 2); target of ARP poisoning for MITM | D4 |
| AS | Authentication Server | Kerberos component that authenticates the user and issues the TGT | D5 |
| ASLR | Address Space Layout Randomization | Randomizes memory locations so attackers can't predict where code sits; stops buffer-overflow exploits | D3 |
| ATO | Authorization to Operate | NIST RMF: senior official formally accepts residual risk and lets the system run | D1 |
| AUP | Acceptable Use Policy | Rules for how users may use organizational systems and data | D1 |
| AV | Asset Value | Monetary value of an asset, used in quantitative risk analysis | D1 |
| BCP | Business Continuity Plan(ning) | Keeps critical business functions running during and after a disruption. First step: senior management support and scope | D1 |
| BIA | Business Impact Analysis | Identifies critical functions and the impact of losing them; sets MTD, RTO and RPO | D1 |
| BYOD | Bring Your Own Device | Policy allowing personal devices for work; needs MDM and clear rules | D3 |
| CA | Certificate Authority | Trusted entity that issues and signs digital certificates. Root CA kept offline; intermediate CAs issue day to day | D3 |
| CAB | Change Advisory Board | Group that reviews and approves or rejects proposed changes | D7 |
| CASB | Cloud Access Security Broker | Enforces security policy between users and cloud services; gives visibility into shadow IT | D3 |
| CBC | Cipher Block Chaining | Block cipher mode: each block XORed with previous ciphertext; uses an IV; errors propagate | D3 |
| CC | Common Criteria (ISO/IEC 15408) | International product security evaluation using PP, ST, TOE and EAL 1–7 | D3 |
| CCPA | California Consumer Privacy Act | US state privacy law giving California residents rights over their personal data | D1 |
| CER | Crossover Error Rate (also EER) | Biometric point where FAR = FRR. Lower CER = more accurate system | D5 |
| CFAA | Computer Fraud and Abuse Act | US federal law against unauthorized access to computers | D1 |
| CHAP | Challenge Handshake Authentication Protocol | Challenge-response authentication with hashed secret; no cleartext password; re-authenticates periodically | D4 |
| CI/CD | Continuous Integration / Continuous Delivery | Automated build-test-deploy pipeline; secure it with DevSecOps (SAST, SCA in pipeline) | D8 |
| CIA | Confidentiality, Integrity, Availability | Core security triad; the opposite is DAD (Disclosure, Alteration, Destruction) | D1 |
| CIS | Center for Internet Security | Publishes CIS Benchmarks (secure configuration baselines) and CIS Controls | D7 |
| CISO | Chief Information Security Officer | Leads the security program; should report independently (CEO/board), not to the CIO | D1 |
| CMDB | Configuration Management Database | Repository of configuration items (assets) and their relationships | D7 |
| CMMI | Capability Maturity Model Integration | Process maturity levels: 1 Initial, 2 Managed, 3 Defined, 4 Quantitatively Managed, 5 Optimizing | D8 |
| COBIT | Control Objectives for Information and Related Technologies | ISACA framework for IT governance; aligns IT with business goals | D1 |
| COOP | Continuity of Operations Plan | Sustains essential functions at an alternate site for up to 30 days | D7 |
| COPE | Corporate-Owned, Personally Enabled | Company-owned device that allows some personal use | D3 |
| CPE | Common Platform Enumeration | Standard naming format for products and platforms (part of SCAP) | D6 |
| CPTED | Crime Prevention Through Environmental Design | Physical design to deter crime: natural surveillance, access control, territorial reinforcement | D3 |
| CRL | Certificate Revocation List | List of revoked certificates the CA publishes periodically; downloaded, can be out of date | D3 |
| CSF | Cybersecurity Framework (NIST) | Six functions in CSF 2.0: Govern, Identify, Protect, Detect, Respond, Recover. Voluntary, not a certification | D1 |
| CSIRT | Computer Security Incident Response Team | Team that handles security incidents (also CIRT) | D7 |
| CSR | Certificate Signing Request | Request sent to a CA containing the applicant's public key | D3 |
| CSRF | Cross-Site Request Forgery | Tricks a logged-in user's browser into sending an unwanted request. Defense: anti-CSRF tokens, SameSite cookies | D8 |
| CVE | Common Vulnerabilities and Exposures | Unique ID for a known vulnerability (e.g., CVE-2021-44228, Log4Shell) | D7 |
| CVSS | Common Vulnerability Scoring System | Severity score 0–10 for vulnerabilities; 9.0–10 = Critical | D7 |
| CWE | Common Weakness Enumeration | Catalog of software weakness TYPES (e.g., CWE-89 = SQL injection) | D8 |
| DAC | Discretionary Access Control | The OWNER decides who gets access (e.g., file permissions) | D5 |
| DAD | Disclosure, Alteration, Destruction | Opposite of the CIA triad | D1 |
| DAST | Dynamic Application Security Testing | Tests the RUNNING app from outside (black-box) | D8 |
| DDoS | Distributed Denial of Service | DoS launched from many sources, often a botnet | D4 |
| DEP | Data Execution Prevention | Marks memory regions non-executable to block injected code | D3 |
| DES | Data Encryption Standard | Old symmetric cipher with 56-bit key; broken | D3 |
| DH | Diffie-Hellman | Key exchange: two parties agree on a shared secret over an insecure channel; no authentication on its own | D3 |
| DKIM | DomainKeys Identified Mail | Digitally signs email so receivers can verify the sending domain | D4 |
| DLP | Data Loss Prevention | Detects and blocks sensitive data leaving the organization (network, endpoint, cloud) | D2 |
| DMARC | Domain-based Message Authentication, Reporting and Conformance | Email policy using SPF and DKIM; tells receivers what to do with spoofed mail | D4 |
| DMZ | Demilitarized Zone (screened subnet) | Buffer network for public-facing servers between internet and internal LAN | D4 |
| DNS | Domain Name System | Resolves names to IP addresses (port 53) | D4 |
| DNSSEC | DNS Security Extensions | Digitally SIGNS DNS records: integrity and authenticity; stops cache poisoning. Does NOT encrypt | D4 |
| DoH | DNS over HTTPS | ENCRYPTS DNS queries for privacy (confidentiality); DoT = DNS over TLS | D4 |
| DoS | Denial of Service | Attack that makes a resource unavailable | D4 |
| DPDP | Digital Personal Data Protection Act (India, 2023) | India's personal data protection law | D1 |
| DPO | Data Protection Officer | GDPR role that oversees data protection compliance | D2 |
| DREAD | Damage, Reproducibility, Exploitability, Affected users, Discoverability | Threat RATING model (scores threats; doesn't categorize them) | D1 |
| DRM | Digital Rights Management | Controls use, copying and distribution of digital content | D2 |
| DRP | Disaster Recovery Plan | Restores IT systems and data after a disaster. Tests: checklist → tabletop → simulation → parallel → full interruption | D7 |
| DSA | Digital Signature Algorithm | NIST standard algorithm for digital signatures | D3 |
| EAL | Evaluation Assurance Level | Common Criteria rigor levels 1–7; higher = more rigorous evaluation, not more features | D3 |
| EAP | Extensible Authentication Protocol | Authentication framework used with 802.1X; EAP-TLS (certificates both sides) is strongest | D4 |
| ECB | Electronic Codebook | Weakest block mode: identical plaintext blocks give identical ciphertext | D3 |
| ECC | Elliptic Curve Cryptography | Asymmetric crypto giving equal strength with much shorter keys; good for mobile/IoT | D3 |
| EDR | Endpoint Detection and Response | Monitors endpoints to detect, investigate and respond to threats (e.g., Defender, CrowdStrike) | D7 |
| EF | Exposure Factor | Percentage of asset value lost in one incident | D1 |
| ERM | Enterprise Risk Management | Organization-wide approach to identifying and managing risk | D1 |
| ESP | Encapsulating Security Payload | IPsec protocol giving ENCRYPTION plus integrity and authentication | D4 |
| FAR | False Acceptance Rate | Type II error: impostor accepted. The dangerous one ('Type 2 = Too many let in') | D5 |
| FIM | Federated Identity Management | Shared identity across organizations (SAML, OIDC). Also: File Integrity Monitoring | D5 |
| FIPS | Federal Information Processing Standards | US government computing standards; FIPS 140-3 validates crypto modules | D3 |
| FISMA | Federal Information Security Modernization Act | Requires US federal agencies to run information security programs (uses NIST RMF) | D1 |
| FRR | False Rejection Rate | Type I error: legitimate user rejected; a usability problem | D5 |
| FTP | File Transfer Protocol | Cleartext file transfer (ports 20/21). Replace with SFTP (over SSH) or FTPS (over TLS) | D4 |
| GDPR | General Data Protection Regulation | EU privacy law; applies by whose data you process; 72-hour breach notice; fines up to €20M or 4% of global turnover | D1 |
| GLBA | Gramm-Leach-Bliley Act | US law protecting customer financial data at financial institutions | D1 |
| GRC | Governance, Risk and Compliance | Integrated management of governance, risk and regulatory compliance | D1 |
| HIDS | Host-based Intrusion Detection System | IDS installed on a single host; sees local activity and decrypted traffic | D7 |
| HIPAA | Health Insurance Portability and Accountability Act | US law protecting health information (PHI) | D1 |
| HMAC | Hash-based Message Authentication Code | Hash + secret key: integrity AND authenticity (no non-repudiation) | D3 |
| HSM | Hardware Security Module | Dedicated tamper-resistant appliance for enterprise key management (in the data center) | D3 |
| HTTPS | Hypertext Transfer Protocol Secure | HTTP over TLS, port 443 | D4 |
| HVAC | Heating, Ventilation and Air Conditioning | Data center environment: positive air pressure keeps contaminants out | D3 |
| IaaS | Infrastructure as a Service | Cloud model where the customer secures OS, apps and data; provider secures hardware and hypervisor | D3 |
| IAM | Identity and Access Management | Processes and tools to manage identities and access across their lifecycle | D5 |
| ICS | Industrial Control System | Systems that control industrial processes; includes SCADA | D3 |
| IDaaS | Identity as a Service | Cloud-based identity and access management | D5 |
| IDOR | Insecure Direct Object Reference | Accessing others' data by changing an ID in a request; broken access control (#1 OWASP). Fix: server-side authorization check | D8 |
| IdP | Identity Provider | Authenticates users and issues assertions in federation (SAML/OIDC) | D5 |
| IDS | Intrusion Detection System | Detects and ALERTS on malicious activity (passive). Signature-based or anomaly-based | D7 |
| IKE | Internet Key Exchange | Negotiates keys and Security Associations for IPsec | D4 |
| IoC | Indicator of Compromise | Evidence that a breach occurred (malicious IP, file hash, domain) | D7 |
| IoT | Internet of Things | Networked smart devices, often weakly secured; isolate on separate network segments | D3 |
| IPS | Intrusion Prevention System | Sits INLINE and BLOCKS detected attacks (active) | D7 |
| IPsec | Internet Protocol Security | Secures IP traffic with AH, ESP, IKE. Transport mode = payload only (host to host); tunnel mode = whole packet (gateway to gateway) | D4 |
| IR | Incident Response | ISC2 steps: Detection, Response, Mitigation, Reporting, Recovery, Remediation, Lessons learned | D7 |
| ISMS | Information Security Management System | Systematic approach to managing security; certified against ISO 27001 | D1 |
| ISO 27001 | ISO/IEC 27001 | ISMS REQUIREMENTS – the standard organizations get CERTIFIED against | D1 |
| ISO 27002 | ISO/IEC 27002 | Code of practice: GUIDANCE on implementing controls. No certification | D1 |
| ITIL | Information Technology Infrastructure Library | IT service management best practices (incident, change, service desk) | D7 |
| IV | Initialization Vector | Random value so identical plaintexts encrypt differently | D3 |
| JIT | Just-In-Time access | Privileged access granted only when needed and for a limited time | D5 |
| KDC | Key Distribution Center | Kerberos AS + TGS. Holds all secret keys; SINGLE POINT OF FAILURE | D5 |
| Kerberos | Kerberos | Symmetric, ticket-based SSO: AS → TGT → TGS → service ticket → access. Needs synced clocks (stops replay). No certificates | D5 |
| KPI | Key Performance Indicator | Metric of how well a process or control performs | D6 |
| KRI | Key Risk Indicator | Metric that signals rising risk | D1 |
| L2TP | Layer 2 Tunneling Protocol | VPN tunneling protocol; no encryption on its own, usually paired with IPsec | D4 |
| LDAP | Lightweight Directory Access Protocol | Accesses directory services (port 389); LDAPS secure version on 636 | D5 |
| MAC (access) | Mandatory Access Control | SYSTEM enforces labels and clearances; users can't change them (military) | D5 |
| MAC (address) | Media Access Control address | 48-bit hardware address used at Layer 2; easily spoofed | D4 |
| MAC (crypto) | Message Authentication Code | Checksum with a secret key proving integrity and authenticity | D3 |
| MD5 | Message Digest 5 | 128-bit hash; broken (collisions) – don't use | D3 |
| MDM | Mobile Device Management | Centrally manages and secures mobile devices (remote wipe, policies) | D3 |
| MFA | Multifactor Authentication | Two or more DIFFERENT factor types: know, have, are. Password + PIN = ONE factor | D5 |
| MITM | Man-in-the-Middle (on-path attack) | Attacker secretly intercepts or alters communication between two parties | D4 |
| MOU | Memorandum of Understanding | Informal agreement of intent between parties; less binding than a contract | D1 |
| MSSP | Managed Security Service Provider | Outsourced security monitoring and management | D7 |
| MTBF | Mean Time Between Failures | Average operating time between failures of a REPAIRABLE device | D7 |
| MTD | Maximum Tolerable Downtime | Longest outage before irreparable business harm. RTO must be less than MTD (MTD = RTO + WRT) | D1 |
| MTTF | Mean Time To Failure | Expected lifetime of a NON-repairable device | D7 |
| MTTR | Mean Time To Repair | Average time to fix a failed component | D7 |
| NAC | Network Access Control | Checks device identity and health before allowing network access | D4 |
| NAT | Network Address Translation | Maps private IP addresses to public ones; hides internal addressing | D4 |
| NDA | Non-Disclosure Agreement | Legal contract protecting confidential information; protects trade secrets | D1 |
| NGFW | Next-Generation Firewall | Stateful inspection + application awareness + IPS + user identity | D4 |
| NIDS | Network-based Intrusion Detection System | Monitors network traffic; can't see inside encrypted traffic | D7 |
| NIST | National Institute of Standards and Technology | US body publishing SP 800 series (800-53 controls, 800-37 RMF, 800-34 contingency) and CSF | D1 |
| NTP | Network Time Protocol | Synchronizes clocks; essential for log correlation and Kerberos | D7 |
| OAuth | Open Authorization (2.0) | AUTHORIZATION only: delegated access without sharing passwords ('Allow app to read your calendar') | D5 |
| OCSP | Online Certificate Status Protocol | REAL-TIME revocation check for one certificate. Stapling = server attaches the CA's response | D3 |
| OCTAVE | Operationally Critical Threat, Asset, and Vulnerability Evaluation | Self-directed organizational risk assessment method (Carnegie Mellon) | D1 |
| OIDC | OpenID Connect | AUTHENTICATION layer on OAuth 2.0 using JSON/JWT tokens ('Sign in with Google') | D5 |
| OSI | Open Systems Interconnection model | 7 layers: Physical, Data Link, Network, Transport, Session, Presentation, Application | D4 |
| OSINT | Open-Source Intelligence | Intelligence gathered from publicly available sources | D6 |
| OTP | One-Time Password | Single-use password: HOTP (counter-based) or TOTP (time-based) | D5 |
| OWASP | Open Worldwide Application Security Project | Community publishing the OWASP Top 10 web application risks (#1 Broken Access Control) | D8 |
| PaaS | Platform as a Service | Cloud model where the customer secures apps and data; provider also handles OS and runtime | D3 |
| PAM | Privileged Access Management | Controls, vaults and monitors privileged accounts | D5 |
| PAP | Password Authentication Protocol | Sends credentials in CLEARTEXT – insecure | D4 |
| PASTA | Process for Attack Simulation and Threat Analysis | 7-stage, risk-centric, attacker-focused threat modeling | D1 |
| PBKDF2 | Password-Based Key Derivation Function 2 | Key stretching for password hashing (also bcrypt, scrypt, Argon2) | D3 |
| PCI DSS | Payment Card Industry Data Security Standard | Contractual (not legal) standard for protecting cardholder data | D1 |
| PFS | Perfect Forward Secrecy | Past session keys stay safe even if the long-term private key is later stolen | D3 |
| PHI | Protected Health Information | Health data protected under HIPAA | D2 |
| PII | Personally Identifiable Information | Data that can identify an individual | D2 |
| PKI | Public Key Infrastructure | CAs, RAs, certificates, CRL/OCSP and policies for managing public keys | D3 |
| PP | Protection Profile | Common Criteria: the CUSTOMER's security requirements ('what I want') | D3 |
| PPTP | Point-to-Point Tunneling Protocol | Old, insecure VPN protocol | D4 |
| PSK | Pre-Shared Key | Shared password (e.g., WPA2-Personal); open to offline cracking | D4 |
| RA | Registration Authority | Verifies identity of certificate applicants before the CA issues | D3 |
| RADIUS | Remote Authentication Dial-In User Service | Centralized AAA; UDP; encrypts only the password; authentication server in 802.1X | D5 |
| RAID | Redundant Array of Independent Disks | 0 = striping, no protection; 1 = mirror; 5 = survives 1 disk; 6 = survives 2; 10 = mirror + stripe. NOT a backup | D7 |
| RBAC | Role-Based Access Control | Access by job role (e.g., HR Manager); eases joiner/mover/leaver | D5 |
| RMF | Risk Management Framework (NIST SP 800-37) | Prepare, Categorize, Select, Implement, Assess (testers check), Authorize (boss signs ATO), Monitor (ongoing) | D1 |
| RPO | Recovery Point Objective | Maximum acceptable DATA LOSS measured in time; drives backup frequency | D7 |
| RSA | Rivest-Shamir-Adleman | Asymmetric algorithm based on factoring large prime numbers | D3 |
| RTO | Recovery Time Objective | Target TIME to restore a system after disruption; must be less than MTD | D7 |
| RUM | Real User Monitoring | PASSIVELY records what actual users experience (vs synthetic monitoring) | D6 |
| S/MIME | Secure/Multipurpose Internet Mail Extensions | Email encryption and signing using certificates | D4 |
| SaaS | Software as a Service | Cloud model where the customer mainly secures its data and user access | D3 |
| SABSA | Sherwood Applied Business Security Architecture | Business-driven security architecture framework | D3 |
| SAE | Simultaneous Authentication of Equals | WPA3 handshake replacing PSK; resists offline dictionary attacks | D4 |
| SAML | Security Assertion Markup Language | XML-based SSO between organizations; roles: principal (user), IdP, SP | D5 |
| SAST | Static Application Security Testing | Analyzes SOURCE CODE without running it (white-box, e.g., CodeQL) | D8 |
| SBOM | Software Bill of Materials | List of every component in a piece of software; supply chain security | D8 |
| SCA | Software Composition Analysis | Finds vulnerable third-party and open-source components (e.g., Mend) | D8 |
| SCADA | Supervisory Control and Data Acquisition | ICS type that monitors and controls industrial processes | D3 |
| SCAP | Security Content Automation Protocol | NIST suite including CVE, CVSS, CPE, CCE, XCCDF, OVAL for automated compliance | D6 |
| SCRM | Supply Chain Risk Management | Managing risk from vendors, suppliers and their vendors (fourth parties) | D1 |
| SDLC | Software Development Life Cycle | Phases from requirements to disposal; fixing security at requirements/design is cheapest | D8 |
| SDN | Software-Defined Networking | Separates control plane from data plane for central, programmable management | D4 |
| SHA | Secure Hash Algorithm | Hash family: SHA-2 and SHA-3 current; SHA-1 deprecated | D3 |
| SIEM | Security Information and Event Management | Centralizes, correlates and alerts on logs | D7 |
| SLA | Service Level Agreement | Measurable service commitments (e.g., 99.9% uptime) with penalties | D1 |
| SLE | Single Loss Expectancy | Loss from one incident. SLE = AV × EF | D1 |
| SNMP | Simple Network Management Protocol | Manages network devices; v1/v2 send community strings in cleartext; use SNMPv3 | D4 |
| SOAR | Security Orchestration, Automation and Response | Automates incident response workflows and playbooks | D7 |
| SOC (ops) | Security Operations Center | Team that monitors and responds to threats 24×7 | D7 |
| SOC 1/2/3 | System and Organization Controls reports | SOC 1 = financial reporting; SOC 2 = security details (private, NDA); SOC 3 = public summary. Type I = one date (photo); Type II = over a period (video) | D6 |
| SoD | Separation of Duties | No single person controls a critical process end to end; prevents fraud. Collusion defeats it | D1 |
| SOX | Sarbanes-Oxley Act | US law on integrity of financial reporting by public companies | D1 |
| SP (SAML) | Service Provider | In SAML, the application that relies on the IdP's assertion | D5 |
| SPF | Sender Policy Framework | DNS record listing servers allowed to send email for a domain | D4 |
| SQLi | SQL Injection | Malicious database commands in input. Best fix: parameterized queries (prepared statements) | D8 |
| SSH | Secure Shell | Encrypted remote command line (port 22); replaces Telnet (23) | D4 |
| SSO | Single Sign-On | One login gives access to many systems; convenient but a single point of compromise | D5 |
| ST | Security Target | Common Criteria: the VENDOR's security claims ('what I offer') | D3 |
| STIG | Security Technical Implementation Guide | US DoD (DISA) configuration baselines | D7 |
| STRIDE | Spoofing, Tampering, Repudiation, Information disclosure, Denial of service, Elevation of privilege | Microsoft threat CATEGORIZATION model | D1 |
| TACACS+ | Terminal Access Controller Access-Control System Plus | Cisco AAA protocol; TCP; encrypts the entire payload; separates authentication, authorization, accounting | D5 |
| TCB | Trusted Computing Base | All hardware, software and firmware that enforce the security policy | D3 |
| TCP | Transmission Control Protocol | Connection-oriented; 3-way handshake SYN → SYN-ACK → ACK. SYN flood abuses it | D4 |
| TGS | Ticket Granting Service | Kerberos component that takes a TGT and issues service tickets | D5 |
| TGT | Ticket Granting Ticket | First ticket a Kerberos user receives from the AS | D5 |
| TLS | Transport Layer Security | Encrypts data in transit; successor to SSL; use TLS 1.2/1.3 | D4 |
| TOCTOU | Time of Check to Time of Use | Race condition: a resource changes between being checked and being used | D3 |
| TOE | Target of Evaluation | Common Criteria: the product being evaluated | D3 |
| TOGAF | The Open Group Architecture Framework | Enterprise architecture framework | D3 |
| TOTP | Time-based One-Time Password | OTP that changes every ~30 seconds (authenticator apps) | D5 |
| TPM | Trusted Platform Module | Chip on the motherboard storing keys; supports BitLocker, secure boot, attestation (in the laptop) | D3 |
| UDP | User Datagram Protocol | Connectionless, fast, no delivery guarantee (DNS, VoIP) | D4 |
| UEBA | User and Entity Behavior Analytics | Detects anomalies in user and device behavior | D7 |
| UEFI | Unified Extensible Firmware Interface | Modern BIOS replacement; Secure Boot allows only signed code at startup | D3 |
| UPS | Uninterruptible Power Supply | Short-term battery power during outages; generators cover longer ones | D3 |
| VLAN | Virtual Local Area Network | Logical segmentation inside a network (e.g., HR vs Engineering) | D4 |
| VM | Virtual Machine | Threats: VM escape (break out to hypervisor) and VM sprawl (unmanaged VMs) | D3 |
| VPN | Virtual Private Network | Encrypted tunnel for remote access or site-to-site links | D4 |
| WAF | Web Application Firewall | Layer 7 firewall protecting web apps (SQLi, XSS); defense in depth, not the root fix | D4 |
| WEP | Wired Equivalent Privacy | Broken wireless security (RC4, weak IV) – never use | D4 |
| WPA2 | Wi-Fi Protected Access 2 | AES-CCMP; strong but PSK handshake open to offline cracking and KRACK | D4 |
| WPA3 | Wi-Fi Protected Access 3 | Current best; SAE replaces PSK; forward secrecy | D4 |
| WRT | Work Recovery Time | Time to verify systems and resume work after restoration. MTD = RTO + WRT | D7 |
| XACML | eXtensible Access Control Markup Language | XML language for writing ABAC policies | D5 |
| XDR | Extended Detection and Response | Detection and response across endpoints, network, cloud and email | D7 |
| XSS | Cross-Site Scripting | Injects malicious scripts that run in other users' browsers. Fix: output encoding + input validation | D8 |
| ZTA | Zero Trust Architecture | Never trust, always verify; no implicit trust by network location (NIST SP 800-207) | D3 |
