# Final-week explainers (26–29 Dec)

Concepts I kept tripping on in the last week, explained the way that finally made them stick. Earlier explainers are in [concept-explainers.md](concept-explainers.md).

---

## Domain 4: networks

### Port states (what a scanner reports)

| State | What the scanner saw | Means |
| --- | --- | --- |
| **Open** | SYN → SYN/ACK | A service is listening and reachable |
| **Closed** | SYN → RST | Host is reachable, nothing listening on that port |
| **Filtered** | SYN → no reply, or ICMP unreachable | A firewall/filter is dropping traffic; can't tell if anything listens |
| **Unfiltered** | ACK scan → RST | Port is reachable (no filter), but open/closed is unknown |

Hooks: *Open answers, closed refuses, filtered ignores.* "Unfiltered" only shows up with an ACK scan, which maps firewall rules, not services.

### Deriving the OSI layer when you only know what a protocol does

Ask what the thing is *responsible for*, not its name:

| If its job is… | Layer |
| --- | --- |
| Signals, cables, bits, hubs, repeaters | 1 Physical |
| Frames, MAC addresses, switches, ARP, PPP, L2TP, 802.1X | 2 Data link |
| Routing between networks, IP addresses, ICMP, IPsec, routers | 3 Network |
| End-to-end delivery, ports, segments, reliability (TCP/UDP), TLS* | 4 Transport |
| Opening, keeping and closing a dialogue between apps (RPC, NetBIOS, SQL sessions, PPTP) | 5 Session |
| Format, encoding, compression, encryption of the data itself (JPEG, ASCII, MIME) | 6 Presentation |
| Gives the user/app a service (HTTP, DNS, SMTP, FTP, SNMP) | 7 Application |

\*TLS is taught at layer 4 in Sybex, but many sources place it at 5–6. On the exam, follow the options given.

**Why SQL can be a Session-layer answer:** SQL\*Net / the SQL session protocol sets up, manages and tears down the conversation between client and database server. That "manage a dialogue" job is the Session layer's. The *query language* isn't a network layer at all; when the exam names it with Session-layer protocols (RPC, NetBIOS, NFS), it means the session management.

### Firewall types and when each fits

| Type | Looks at | Layer | Use when |
| --- | --- | --- | --- |
| Static packet filter | Header only (IP, port), each packet alone | 3 | Fast, cheap edge screening; no state |
| Stateful inspection | Header + connection state table | 3–4 | Default perimeter: allow replies to sessions you started |
| Circuit-level gateway (SOCKS) | Session setup, not content | 5 | Verify the handshake/session is legitimate |
| Application-level proxy | Full content of one protocol | 7 | Deep inspection of a specific protocol (HTTP, SMTP) |
| WAF | HTTP/S requests to a web app | 7 | Block SQLi/XSS in front of a web application |
| NGFW | All of the above + app ID, user ID, IPS | 3–7 | Single enterprise device with app awareness |
| Host-based firewall | Traffic on one endpoint | 3–7 | Last layer, laptops, microsegmentation |

Hook: *the higher the layer, the more it understands and the slower it is.*

### FCoE vs FCIP vs iSCSI

| | Carries | Over | Routable? | Distance |
| --- | --- | --- | --- | --- |
| **FCoE** | Fibre Channel frames | Ethernet (L2) | No | Inside a data centre |
| **FCIP** | Fibre Channel, tunnelled | IP | Yes | Links two SANs across a WAN |
| **iSCSI** | SCSI commands | TCP/IP | Yes | Storage over an ordinary IP network, no FC at all |

Hook: *FCoE = only Ethernet, stays home. FCIP has IP, can travel.* If the stem says WAN, IP, or hundreds of km, it's FCIP (protect it with IPsec). If it says "no Fibre Channel hardware", it's iSCSI.

---

## Domain 1: governance, threats, law

### Double-blind testing

| Test type | Testers know about the target | Defenders (SOC/IT) know a test is happening |
| --- | --- | --- |
| Blind | Little (only the name) | Yes |
| **Double-blind** | Little | **No** |
| Targeted | Full | Yes, they work together |

A double-blind red team exercise tests the *response* too: the SOC treats it as a real attack. Only a few senior people (who authorised it) know.

### Threat modelling: PASTA vs STRIDE vs DREAD

| | What it is | Use it to |
| --- | --- | --- |
| **STRIDE** (Microsoft) | Threat *categories*: Spoofing, Tampering, Repudiation, Information disclosure, DoS, Elevation of privilege | Ask "what can go wrong?" per component |
| **PASTA** | 7-stage, *risk-centric* process from business objectives to attack simulation | Tie threats to business impact; full methodology |
| **DREAD** | *Scoring*: Damage, Reproducibility, Exploitability, Affected users, Discoverability | Rank threats you've found |

Hook: **STRIDE finds, DREAD ranks, PASTA runs the whole process with the business in mind.**
Others: VAST (scales for agile/DevOps), Trike (risk-based, from requirements), attack trees.

### Sharing threat intelligence: STIX, TAXII, TLP, NIST SP 800-150

| | What | Analogy |
| --- | --- | --- |
| **STIX** | Structured format for threat intel (indicators, TTPs, actors) | The language of the letter |
| **TAXII** | Transport protocol to exchange STIX over HTTPS | The postal service |
| **TLP** | Traffic Light Protocol: who you may share it with (RED, AMBER, AMBER+STRICT, GREEN, CLEAR) | The "do not forward" stamp |
| **NIST SP 800-150** | Guidance for setting up a threat-intel *sharing programme* | The rulebook for running the post office |

### Frameworks and laws: the short list

| Need | Pick |
| --- | --- |
| Information security management system, certifiable | **ISO/IEC 27001** (27002 = control guidance) |
| Privacy extension to ISO 27001 | ISO/IEC 27701 |
| Risk management (generic) | ISO 31000; NIST SP 800-30 (assessment) |
| US federal risk management lifecycle | **NIST RMF** (SP 800-37): Prepare, Categorise, Select, Implement, Assess, Authorise, Monitor |
| US federal control catalogue | NIST SP 800-53 |
| Voluntary, outcome-based cyber programme | **NIST CSF 2.0**: Govern, Identify, Protect, Detect, Respond, Recover |
| IT governance (business alignment) | **COBIT** |
| IT service management | ITIL |
| Prioritised technical controls | CIS Controls |
| Enterprise security architecture | SABSA (business-driven), TOGAF (enterprise architecture), Zachman (matrix) |
| Healthcare | **HITRUST CSF** (maps to HIPAA) |
| Card payments | PCI DSS (contractual, not law) |
| Cloud controls | CSA CCM / STAR |
| Software security maturity | OWASP SAMM; BSIMM (descriptive) |

| Law | Covers |
| --- | --- |
| GDPR (EU) | Personal data of EU residents; 72-hour breach notice; up to 4% of global turnover |
| HIPAA / HITECH (US) | Health information (PHI); HITECH adds breach notification |
| SOX (US) | Integrity of public companies' financial reporting |
| GLBA (US) | Financial institutions' customer data |
| FERPA (US) | Student education records |
| COPPA (US) | Children under 13 online |
| FISMA (US) | Federal agencies' security programmes |
| CCPA / CPRA (California) | Consumer privacy rights |
| India DPDP Act 2023 | Digital personal data in India |

### FISMA vs FedRAMP

| | FISMA | FedRAMP |
| --- | --- | --- |
| What | A **law** | A **programme** |
| Applies to | Federal agencies (and their contractors' systems) | **Cloud service providers** selling to federal agencies |
| Requires | Agency-wide security programme using NIST RMF / 800-53 | Standardised assessment + authorisation (ATO) of a cloud service, once, reused by many agencies |

Hook: *FISMA = the agency must be secure. FedRAMP = the cloud vendor must be authorised before agencies use it.*

---

## Domain 2: data roles

| Role | Does | Example |
| --- | --- | --- |
| **Data owner** | Accountable; classifies the data, approves access | Head of HR for employee data |
| **Data controller** (GDPR) | Decides *why and how* personal data is processed | The company running payroll |
| **Data processor** (GDPR) | Processes data *on behalf of* the controller | The payroll SaaS vendor |
| **Data custodian** | Day-to-day protection as directed: backups, access controls, storage | IT / DBA team |
| **Data steward** | Data quality, metadata, business rules | Data governance team |
| Data subject | The person the data is about | The employee |

Hooks: **Owner decides who, controller decides why, processor does the work, custodian keeps it safe, steward keeps it right.**

---

## Domain 5: AAA protocols

See [network types and protocols](../03-memory-sheets/network-types-and-protocols.md#2-authentication--aaa-protocols-pick-the-door-first) for the full "door" map. Quick version:

| Door into… | Protocol |
| --- | --- |
| The network (Wi-Fi, VPN, dial-in) | **RADIUS** (UDP, encrypts only the password, combines authN + authZ) |
| A network **device's admin console** (routers, switches) | **TACACS+** (TCP 49, encrypts the whole packet, separates A/A/A, per-command authorisation) |
| Windows domain resources | **Kerberos** (tickets, time sync, KDC) |
| A web app, enterprise SSO | **SAML** (XML assertions, IdP → SP) |
| An API, on someone's behalf | **OAuth 2.0** (authorisation only, tokens) |
| Logging in with an identity to a modern app | **OpenID Connect** (identity layer on top of OAuth, ID token / JWT) |

**Spotting TACACS+:** "administrators", "routers and switches", "command-level authorisation", "full packet encryption", "separate authorisation and accounting" → TACACS+. "Wireless users", "VPN users", "network access" → RADIUS.

---

## Domain 7: operations

### Continuous data protection vs differential backup

| | Captures | Data you can lose (RPO) | Restore |
| --- | --- | --- | --- |
| Full | Everything | Since last full | One set |
| Differential | Changes since last **full** | Since last backup run | Full + latest differential |
| Incremental | Changes since last **any** backup | Since last backup run | Full + every incremental |
| **CDP** | Every change as it happens (journaled) | Seconds | Any point in time |

Stem says "constant changes", "CI/CD", "minimal data loss" → **CDP**. Daily differentials still lose up to a day.

### End-of-support servers holding data (27 Dec Q128)

Order of operations: **classify → retain what's required, securely (migrate to protected storage) → sanitise or destroy the old media → document it.** Destroying drives straight away answers "what do I do with the hardware?", but the question asked how to handle the *data*. Answer the noun in the question.

---

## Domain 8: software

### Buffer overflow tell-tales

Crafted or over-long input → **crash** → **arbitrary code execution** = buffer overflow. Fixes: input validation and bounds checking (root cause), then ASLR, DEP/NX, stack canaries and memory-safe languages (mitigations). An "API attack" is a vector, not the weakness.
