# Hooks by theme (from all test misses)

> Source: CISSP Study Tracker (Claude Sheet), exported 25 Dec 2026. The live tracker stays the master copy.

Read this before each test. Themes are sorted by how often they were missed.

## Architecture & system types (17 misses)

- Fog = central hub; Edge = at the device
- Breaking out of a VM = VM escape
- RPC, CORBA, DCOM = distributed-computing family
- Embedded = a computer hidden inside something else
- MDM → EMM → UEM: each manages more
- One building, many servers = load balancer; many cities, many servers = CDN. Global + DDoS → CDN
- Mixing personal + business is the problem? Remove the personal part → Corporate-owned (business only). COPE still says 'Personally Enabled'
- CDN = copies near the customer, load spread out, quality kept; client-based CDN = P2P. Not one big cloned cluster
- One VM infects its NEIGHBOURS or the HOST = VM ESCAPE. Don't grab an option because it echoes a stem word ('container')
- Grid = strangers' computers process your chunks → they can SEE your data (privacy). 'Security risk' ≠ performance problem
- Security perimeter = 2 boundaries: LOGICAL (around the TCB) + PHYSICAL (around the secure area)
- Running AT ONCE = number of CORES (1 thread per core). Total threads only matter for scheduling
- Minimal latency + mission-critical = RTOS (real-time, guaranteed timing). Arduino = hobby board. DCS = whole factory control
- DCE/IDL = 'call code on another machine': RPC, CORBA, DCOM. SAML=identity, OCSP=certs, SQL=database
- Survives a wipe + reinstall? Only FIRMWARE (BIOS/UEFI). RAM is wiped by a reboot
- ASLR = Address Space Layout RANDOMIZATION: shuffle memory addresses so exploits can't find their target. DEP/NX = data areas can't run code
- Container = app + its libraries, SHARED host kernel (no guest OS). Can run 1 or several apps; inter-container comms customisable. Full guest OS = VM

## Authentication, SSO & Kerberos (15 misses)

- KRBTGT = Golden ticket = master key to the kingdom
- Inactivity timeout, shortest for banking
- Are = biometrics (Type 3)
- Answer must satisfy EVERY stem requirement
- Fake server? Mutual authentication
- NTLM → Pass the HASH. Kerberos → tickets (Pass the ticket; KRBTGT = Golden). Rainbow = cracks to find the password
- Fake SERVER? Mutual auth (server proves itself too). MFA only proves the USER
- Kerberos: AS gives TGT → TGS gives service ticket → CLIENT shows ticket + authenticator to the service. Service never calls the KDC. No such thing as KVS
- Count factor TYPES, not items. Username = identification, not a factor. PIN + password = 1 type (know)
- Stem has 2 needs? The answer must meet BOTH. One credential set = SSO (and one strong password is easier to enforce)
- Type 1 = 1 good user turned away (False Reject). Type 2 = 2 people treated as 1 / imposter let in (False Accept, worse). Lower CER = better device
- Web session ID travels in a COOKIE or the URL (URL rewriting). TLS protects the pipe, doesn't track the session. IP tracking unreliable
- TGT = 'I've logged in, give me more tickets'. ST = 'I may use THIS service'. KDC = AS + TGS
- Factors count K-H-A: Type 1 Know, Type 2 Have, Type 3 Are. 'Type X ERROR' = biometrics (1 reject, 2 accept)
- Stolen password? MFA makes it useless on its own. Rotation only shortens the window. SSO makes one password MORE valuable

## Network protocols & services (14 misses)

- Cache → poisoning, split-response, DOM XSS
- Count the needs in the stem = count the answers
- DNSSEC verifies; DoH hides
- IGMP = I'm Going to a Multicast Party
- SIP dials, RTP talks; SRTP keeps it secret
- PHreaker = PHone → PBX. Boxes: Blue = trunk tones, Red = coin tones, Black = voltage, White = keypad tones
- Match the JOB: shell → SSH; files → SCP/SFTP (they ride on SSH). Most specific wins
- STORAGE over IP = iSCSI ('i = internet disks'); VOICE over IP = VoIP; Fibre over Ethernet = FCoE
- SD-WAN = a smart traffic cop: Rules + Watching + Learning. Org runs it, not the ISP
- SIP dials, RTP talks: secure the DIAL → SIPS; secure the TALK → SRTP
- TLS = 443 + Encrypt/Integrity/Server-auth + can be a VPN. Client cert optional; SSL is dead
- Look for the S: SIP (no S) = exposed dial; SRTP (has S) = safe talk
- PVC = Permanent (always there). SVC = Switched on demand (dial each time)
- Legacy/ICS gear joins the network → the big risk is it's now REACHABLE. Choose the broad, obvious exposure over a narrow exotic claim

## Segmentation & NAT (13 misses)

- NAT hides & shares; NAT is not a filter
- VPN tunnels; it doesn't segment
- VLAN = switch segments; router between them
- Zones for outsiders = DMZ + extranet
- VXLAN = VLAN stretched over L3
- Switch splits, Mask makes, Router relays
- IoT = Isolate it (VLAN) + Reach it safely (VPN)
- Different languages need a translator = Gateway. Same language = router (L3) or bridge/switch (L2)
- Modern office = Star (switch in the middle). Bus = old coax line. Ring = Token Ring/FDDI. Mesh = WAN/internet redundancy
- IPv4/IPv6 coexist: Both (dual stack), Wrap (tunnel), Translate (NAT-PT). IPsec secures, doesn't translate
- Switch splits (VLAN), Mask makes (subnet), Router relays. On NOT questions: mark each option T/F first
- Secure VoIP = Isolate (own VLAN) + Encrypt (SIPS + SRTP)
- NAT = Hide, Share, use Private ranges. NAT is NOT a filter

## Risk mgmt concepts & frameworks (11 misses)

- Analysis recommends; treatment implements
- Lenses = perspectives; register = the list
- Defence in depth = layers in SERIES
- Can't quantify the benefit = can't justify it
- ARO is an ingredient; FAIR is the recipe
- Ask 'what is the X?' in ONE sentence: [Threat = hacker] exploits [Vulnerability = missing patch] via [Exploit = SQLi] → [Risk = possibility of defacement] to [Asset = web server]
- Risk = the CHANCE (threat × vulnerability); Exposure = being OPEN to it; Safeguard = what CLOSES it
- Risk = the bad thing that MIGHT happen; Threat = WHO might do it
- Defence in depth = any LEVELS or BOUNDARIES: layers, zones, realms, rings, compartments, classifications, lattices, segments – all count
- AO's 4 decisions = DUCO: Deny, Use, Common control, Operate. Nothing else exists
- Shared responsibility = EVERYONE inside (staff), UPWARD (stakeholders), SIDEWAYS (third parties/cloud), OUTWARD (disclose to vendors/community)

## Access control models (11 misses)

- Owner decides = DAC; Organisation decides = MAC
- Account stolen? Privilege must need a SEPARATE credential (root password), not the same one (sudo uses Larry's own)
- BIBA = Integrity only (no read down, no write up). BLP = Confidentiality only (no read up, no write down). No classic model covers availability
- Competitors / conflict of interest / 'once you've seen A, no B' = BREWER-NASH (Chinese wall). Clark-Wilson = transactions + separation of duties
- SIMPLE = READ, STAR = WRITE. Biba: no read DOWN → implied read UP. BLP: no read UP → implied read DOWN. Biba is BLP flipped
- MAC = EVERYTHING wears a label (subjects = clearance, objects = classification). Compartments sit INSIDE labels
- SDN / zero trust / cloud = ABAC (many attributes: who + what + where + when). DAC = owner, MAC = labels, RBAC = job role
- Labels / lattice / upper & lower bounds = MAC. Non-discretionary = umbrella (MAC + RBAC + rule-based). Specific mechanism → specific name
- sudo rules live in /etc/sudoers (edit with visudo): WHO can run WHICH commands as root. 'sudoers' = the list of sudo-ers
- Owner sets permissions on own file (chmod / NTFS ACL) = DAC. Role = RBAC, labels = MAC, global rules = rule-based
- Users CAN share/delegate = DAC. Users CANNOT, system enforces = MAC

## BCP, backups & reliability (9 misses)

- Vault = bulk; Journal = logs; Mirror = live
- Flood needs its own policy
- Downtime = availability: RAID, UPS, dual power, backups
- Retire on errors; MTTF = Final
- Differential = Double; Incremental = Include all
- Flood needs its own policy (Sybex answer, every time)
- INCREMENTAL = since LAST backup → same size daily, slow restore (full + all). DIFFERENTIAL = since last FULL → grows daily, fast restore (full + last)
- MTD = the business's DEADLINE (measured, fixed). RTO = YOUR recovery time → minimise it, must be ≤ MTD. RPO = data loss allowed
- SAFETY FIRST: any option that protects human life beats every business system. Industry detail in the stem (grain dust) = hint

## Physical & environmental (8 misses)

- Fire damage = heat, smoke, suppressant – not light
- Worst near EMI = UTP (no shield)
- Physical = you can touch it
- Dry = Discharge, Damp = Decay
- Field-powered = RFID
- Heartbeat stops = something's wrong
- Momentary first: SPIKE (high) / SAG (low) / FAULT (none). Prolonged: SURGE / BROWNOUT / BLACKOUT
- Coil of wire inside = antenna = PROXIMITY (RFID). Swipe stripe outside = magnetic. Gold contact chip with processor = smart card

## Identity federation (8 misses)

- RFC 6749 = OAuth (IETF); OIDC = OpenID Foundation
- SAML speaks XML; OIDC speaks JSON
- RFC 6749 → OAuth 2.0
- OAuth = AUTHORIZATION ('Auth-orize'). OpenID/OIDC = AUTHENTICATION ('ID' = identity), built on OAuth. SAML = XML enterprise SSO
- RFC 6749 = OAuth 2.0. If the stem gives the RFC, the RFC wins
- Federation: HOME IdP proves who you are; partner SP just TRUSTS the assertion (and decides what you can do). One identity, many sites
- Federation benefits: SSO, easier account mgmt, productivity. NOT brute-force protection (one key to many doors = bigger target → add MFA)
- Federated login: ONLY the IdP (Google) authenticates. The app/SP never sees the password, just trusts the token. 'Both' = trap

## Firewalls, IDS & filtering (7 misses)

- Similarity' → what they SHARE (detection), not placement
- Log on the workstation → host firewall
- Egress = outbound; a foreign source = spoofed
- DLP guards the exit; DDoS bangs on the front door
- VDOM = one firewall box, many virtual firewalls (like VMs, but for firewalls)
- NEW / zero-day threats = ANOMALY (behaviour) detection. Signature = known only. NIDS/HIDS = location; active/passive = response
- Less work for MY team = MANAGED = MDR. EDR = the tool you run. NGEP = smarter antivirus. UEBA = odd USER behaviour

## Software dev, SDLC & DB (7 misses)

- IPT = Integrated Product Team (cross-functional, parallel)
- Absolutes & sweeping claims = wrong
- Scrum = daily involvement
- Script languages are interpreted
- Framework = built-in sessions = easiest
- Simultaneous edits need a Lock (concurrency)
- I Repeat, Document, Measure, Optimise

## Wireless (7 misses)

- 802.1X is NOT part of 802.11
- Air Avoids, Cable Catches (CA vs CD)
- Tea, Coffee, Sugar (TKIP, CCMP, SAE)
- Hop → Spread → Orthogonal
- Modern protocol? Default answer = AES. Only WEP/WPA-TKIP = RC4. ROT13 is a joke, not encryption
- Newest = fastest: n (4) → ac (5) → ax (6) → be (7). 'ax is after ac'
- Cellular gives Encrypt + SIM + Device auth. Towers are shared by everyone – no private towers

## Sanitisation & remanence (7 misses)

- MOST remanence = weakest = erasing
- Reject absurd options (incinerated = gone)
- Leaving? Stop the data leaving with it
- Degauss = magnets only; optical = destroy
- Declassify = cost more than new + might fail → just destroy it
- SSD + reuse → ENCRYPT (crypto-erase). Degauss = magnets only (HDD/tape). Wear leveling hides old copies in spare blocks
- Highly sensitive + end of life (no reuse) = DESTROY the drives. Ladder: erase < clear < purge/sanitise < destroy

## Crypto: modes & attacks (7 misses)

- Counter modes run in parallel; chains run in series
- Temporal = time → replay; fix = nonce/timestamp
- Transposition = same letters, shuffled (English frequencies survive). Substitution = different letters. AES/3DES = random noise
- Picture shows someone IN THE MIDDLE? → MITM. ARP/DNS = HOW they got there, only if the stem says so
- SSL = dead (POODLE). TLS 1.0/1.1 = retired. TLS 1.2 = OK. TLS 1.3 = best
- Hash = FIXED length whatever the input. SHA-2 = 224/256/384/512. SHA-1 = 160. MD5 = 128. 2048 = RSA key, not a hash
- Watching the DEVICE (power, timing, EM, sound) = SIDE CHANNEL. Counting LETTERS in ciphertext = frequency analysis

## Evidence & investigations (6 misses)

- Blocker Blocks; Hash proves
- Parol ≈ oral → the paper beats the talk
- Internal = inside job – just ask the owner
- Name it by where it ends: discipline → Administrative, lawsuit → Civil, jail → Criminal, regulator → Regulatory
- Need CONTENTS of network traffic = TAP (best, hardware, passive) or SPAN (switch mirror). NetFlow = metadata only. Workstation capture = one host, untrusted
- Chain of custody = EVERYONE who HOLDS the evidence, seizure → court: police, technicians, attorneys. Court reporter only types

## AAA & accountability (6 misses)

- AAA ends in Accounting, not Availability
- Accountability needs audit trails
- Logs are the tool; accountability is the goal
- Who checks the USER? RADIUS (back-end AAA). Who checks the PACKET? AH
- In RADIUS the NAS (VPN box / Wi-Fi AP / switch) is the CLIENT. The RADIUS server is the AAA server. The user is neither
- Accountable logs need a trustworthy WHO = unique IDENTIFICATION + strong AUTHENTICATION. Auditing reviews logs; it doesn't make them accurate

## Third-party & vendor mgmt (6 misses)

- Interview + observe = on-site assessment
- FedRAMP = Federal + cloud
- Third party = outside the org
- Many vendors, one dashboard = VMS
- Must enforce it? SLA (binding, penalties). Just intend it? MOU (handshake)
- Vendor goes bust → SOURCE CODE ESCROW (third party holds the code). Escrow ≠ only keys. MAA = two orgs share sites in disaster

## Attack categories & motives (6 misses)

- Follow the money: gain it, save it or sell it = Financial; hurt them = Grudge; for fun = Thrill
- Goal = the damage done; recon is only a step
- Bomb = the email IS the weapon (flood). Spoof/masquerade = fake WHO sent it. Smurf = ICMP broadcast flood
- Ego = Thrill · Money = Financial · Revenge = Grudge
- SMURF = ICMP (Smurfs Make Ping). FRAGGLE = UDP (Fraggle = Funny-Unreliable = UDP). Both broadcast amplification
- All ports, one source, quick = PORT SCAN = RECONNAISSANCE (counts as an attack type). DoS = flood to exhaust

## DR tests & exercises (5 misses)

- Primary OFF = Full interruption; primary ON = Parallel
- Is the primary still running? No → Full interruption
- Read → Walk → Simulate → Parallel → Full
- Practise it, don't just read it
- After the event, learn from experience = LESSONS LEARNED. BIA = before

## Testing methods (5 misses)

- No code + running app = DAST
- Interface testing = API, UI, Physical
- No written approval = it's an attack
- Branch = every path of every if
- Black = Blind, Gray = Glimpse, White = Wide open

## VPN & IPsec (5 misses)

- IPsec = IP = Layer 3
- VPN = IPsec, TLS, SSH (never skip IPsec)
- Transport = Two hosts; Tunnel = Tie networks
- L2TP = a pipe without a padlock (IPsec adds it)
- AH = Authentic but Hollow (proves, doesn't hide) · ESP = Encrypts · IKE = hands out the Keys

## Secure design principles (5 misses)

- Principles are not slogans
- Out-of-box deny-all = secure defaults
- PbD = 'Pretty Dogs Eat Fresh Eggs Very Regularly': Proactive, Default, Embedded, Full functionality, End-to-end, Visibility, Respect. 'Trust/verify' = zero trust, not PbD
- PbD = 'Pretty Dogs Eat Fresh Eggs Very Regularly'. Defence in depth is NOT one of them. NOT question → find the single F
- Zero trust = WHO you are, never WHERE you are. IP / 'inside the network' = least appropriate

## Baselines, scoping & tailoring (5 misses)

- Baseline → scope/tailor → select standard
- Scope = Subtract; Tailor = Tweak
- Baseline = the FLOOR (minimum), then SCOPE (remove what doesn't apply) + TAILOR (adjust). So not 'must implement all'
- CIS Benchmarks = ready-made secure CONFIG baselines per product (like DISA STIGs). Secure coding = OWASP/CERT
- PROVISIONING new systems = deploy a hardened IMAGE (baseline). CHANGE mgmt = controlled changes AFTER deployment

## Laws, licences & export (5 misses)

- FERPA schools; HIPAA health; GLBA banks; SOX public co.
- DMCA = don't break copy protection
- Big money = signed contract; box = shrink-wrap; online = click-wrap
- Could it help an adversary? Then it's controlled
- Copyright = life + 70; co-authors → clock starts when the LAST author dies. Work for hire = 95/120

## Crypto: which key (5 misses)

- I lock for YOU with YOUR public key
- I sign with MY private; I lock for YOU with YOUR public
- CRL = list of SERIAL NUMBERS (like a blacklist of banknote numbers). OCSP = ask live about one cert
- SECRET message → RECIPIENT's keys (encrypt with their public, they decrypt with their private). SIGNATURE → SENDER's keys (sign private, verify public)
- DSS = 'DRE': DSA, RSA, ECDSA. ElGamal is NOT in it

## Identity mgmt models (5 misses)

- MOST control = on-premises
- Many orgs → Cloud; one org, two homes → Hybrid
- No staff + on-site need = buy an ON-PREM THIRD-PARTY identity service. SAML/OAuth = protocols, not a solution. Cloud = IDaaS, both = hybrid
- Service account = for software, never people. INTERACTIVE login on it = red flag (compromise). Password rotation = normal
- Online identity PROOFING = dynamic KBA (questions from credit-report data). Match the solution to the channel: website → remote proof

## Answer must meet every requirement (5 misses)

- Stem says monitor AND control USB → pick the control that does BOTH on the endpoint. Policy alone = no teeth.
- Specific technical risk + 'MOST critical safeguard' → the control that protects the data itself. Policy-first only when the stem is about setting up a program.
- WHO is the stem protecting? Occupants → tell them how to get out. Life safety = evacuate.
- PREVENT + ALLOW → approved devices + auto-scan. Malware doesn't read compliance forms.
- Robust + don't block business → ADAPTIVE (reputation/behaviour). Static blacklists are always one domain behind.

## Scanners & vuln mgmt (4 misses)

- sqlmap = SQL; Nessus = vulns; Nmap = ports
- ACK scan = pretends it's already connected
- Nmap maps ports; Nessus names vulns
- Middle letter: V-uln, C-onfig, P-latform

## Ports (4 misses)

- RADIUS 1812 (the year); TACACS+ 49
- SQLi travels through the web front door (443)
- Two fat 8s guard the gate (Kerberos 88)
- The world sees the shop window, not the back office

## NAC & 802.1X (4 misses)

- Only authenticated devices on the network = 802.1X
- Agentless scans but can't fix
- NAC = the bouncer: WHO are you (identity), are you HEALTHY (compliance), are you ALLOWED (policy) – rogues stay out
- Real EAP families: TLS twins (TLS, TTLS) · P pair (PEAP, POTP) · Cisco pair (LEAP, FAST) · SIM & MD5. Strongest = EAP-TLS, weakest = MD5/LEAP

## Data protection & states (4 misses)

- DRM = copyright; DLP = leaks; CASB = cloud
- Pseudo = fake name, real one kept in a drawer
- Rest = sitting, Transit = travelling, Use = working
- Best protection for data on a device = DON'T KEEP IT THERE. Remove the risk > reduce the risk

## Risk maths (4 misses)

- SLE ignores probability
- EF = only what's actually lost
- Probability never goes into EF or SLE
- Asked SLE or ALE? Count the zeros

## Data roles & labelling (4 misses)

- The stem's odd detail is the answer
- Owner decides, Custodian does
- Classify first → then Label → then Handle → then Destroy. 'Best' = the root (classification)
- Senior mgmt SIGNS (accountable); Security professional WRITES & DOES (functional); Auditor CHECKS

## Use the stem's unique details (4 misses)

- Underline the stem's UNIQUE details (global, distributed, quickly detect) → they point to the answer. Can't respond to what you can't see.
- Testing COMMS in DR? Take away the primary channels. Surprise tests readiness; outage tests communication.
- Vendor missing the SLA? Use the SLA: measure → review meeting → remedies/credits → escalate → exit last. Don't fix their problem with your money.
- Hostile environment' + remote device → the threat is to the LINK (intercept, jam, hijack). Pick the option that counters THAT threat.

## Remote access (3 misses)

- Service-specific, Remote control, Remote node, Screen scraping
- Cause = what the stem gives, not an imagined attack
- Encrypted by design: SSH, RDP. Cleartext: Telnet, dial-up. 'Risky to expose' ≠ 'unencrypted'

## Asset management (3 misses)

- Primary goal = the purpose, not a task
- Tools see boxes; people run processes
- GATHER + INVENTORY + report = ConfigMgr (SCCM). ENFORCE settings = Group Policy. MONITOR health = SCOM

## Crypto: key counts (3 misses)

- Asymmetric 2n; symmetric n(n−1)/2
- Circle the crypto type first; 'private key crypto' = symmetric
- Public key? Everyone owns a PAIR → 2n (2 people = 4). Symmetric = n(n-1)/2 (2 people = 1)

## Audit & log review (3 misses)

- Board needs an independent auditor
- Clipping = count past a threshold (non-statistical)
- Fair sample = random sample

## Ethics (ISC2 + RFC 1087) (3 misses)

- Public, Public, Principal, Professional
- RFC 1087 = don't be 'A DWIP': Access, Disrupt, Waste, Integrity, Privacy of USERS
- Ethics = Inside you (personal); Laws = Imposed on you (government); Codes = Issued to members (profession)

## Can't outsource accountability / fix the control gap (3 misses)

- Missing control? BUILD it. You can outsource work, never accountability.
- Alignment with policy/regulation = management decides. Consultants advise, managers approve.
- Aligns with BEST PRACTICES' = BENCHMARK. The committee owns the task; outsiders advise, never own.

## Investigate before you act (3 misses)

- Alert, cause unknown? INVESTIGATE first. Cause known? FIX it.
- Could potentially' = unknown → PAUSE and REVIEW. Don't fix what you haven't assessed.
- Read the question's GOAL: 'confirm genuine' = ANALYSE. Confirm, then contain.

## Prevent > detect (3 misses)

- Stem says PREVENT → pick a PREVENTIVE control matching the cause. Unauthorised access? Fix ACCESS. IDS only watches.
- Protect THE ROOM, PREVENT entry → badge/electronic lock at the room door (individual creds + audit). Logs on paper only record, never stop.
- Safeguard + prioritise → PREVENTIVE foundation first (who can access what). Detection is the second line.

## Standard of proof (2 misses)

- Jail = Doubt; Money = More-likely

## Cloud models (2 misses)

- IaaS = I patch it all (most responsibility)
- Shared by orgs with common needs = community

## Threat modelling (2 misses)

- DREAD Rates; STRIDE Sorts
- Assets, Attackers, Apps

## Control types (2 misses)

- Stop it = preventive; spot it = detective
- Correct the wound; Recover the body

## Remove > reduce (data minimisation) (2 misses)

- Best breach protection = don't have the data. Remove > reduce. MFA protects ONE door, minimisation empties the room.
- EOL? REPLACE it. Isolation is the bandage, migration is the cure. Remove > reduce.

## Due care vs due diligence (1 misses)

- Care is shown by audits

## Incident response (1 misses)

- Stop the bleeding before you call the family

## Kerberos attacks (golden/silver/Kerberoasting) (1 misses)

- Many TGS requests for ONE service = Kerberoasting (roast the service account).

## Crypto vs stego / traffic analysis (1 misses)

- Can't read it? Watch WHO talks to WHOM, WHEN, HOW MUCH = metadata. Stego = hidden, crypto = scrambled.

## Privilege creep → access review (1 misses)

- Transfer/leaver gap? REVIEW ACCESS first. Match the fix to the root cause, not generic hardening.

## Hybrid crypto (asym = key exchange, sym = bulk) (1 misses)

- PKI carries the KEY, AES carries the VOICE. Asymmetric = envelope, symmetric = the letter.

## Negative stem (hinder/NOT/LEAST) misread (1 misses)

- Frequency analysis needs VOLUME. Short text = no pattern. Substitution = its favourite victim. Circle 'hinder'.

## Frameworks: which one fits (1 misses)

- Small org, no team, essential controls = CIS (IG1 = cyber hygiene). COBIT = governance, ISO = certify, CSF = outcomes.

## TEMPEST / emanations (1 misses)

- Electronic eavesdropping on a FACILITY = TEMPEST (Faraday cage, white noise, control zone). IDS watches packets, not radio leaks.

## Real-world habit vs exam answer (1 misses)

- Third-party code? VERIFY before you TRUST (SCA/SAST before integration). Latest ≠ safest.

## Protect the data itself (encryption) (1 misses)

- Stem says DATA privacy / unauthorised DATA access → protect the data itself = ENCRYPT. Walls reduce, encryption protects.

## Vulnerability ≠ breach (1 misses)

- Vendor finds a hole in its own product → FIX it (patch) = due care. Lawyers come in for breaches, not bugs.

## Zero trust vs trust but verify (1 misses)

- Trust but verify = let in, check later (VPN + audits). Zero trust = never trust, verify every request. 'Unrestricted' = always wrong.

## Digital signature vs watermark vs DRM (1 misses)

- VERIFY authenticity = digital SIGNATURE (private signs, public verifies). Watermark = label, DRM = lock, signature = proof.

## DLP vs CASB vs DRM (1 misses)

- CLOUD + unauthorised apps (shadow IT) = CASB. Any channel/content = DLP. After distribution = DRM.

## Maturity models (CMMI/SAMM/BSIMM) (1 misses)

- SECURITY + SOFTWARE = SAMM. Any process (generic) = CMMI. Benchmark vs peers = BSIMM.

## Implementation vs cryptanalytic attacks (1 misses)

- Broke the MATHS = cryptanalysis. Stole the KEY from where it's stored = implementation (key extraction). Never hard-code keys → TPM/HSM.

## Match the fix to the root cause (1 misses)

- Root cause HUMAN (phishing, social engineering) → TRAINING. Root cause TECHNICAL (USB malware, access) → technical control. Money justifies, it never prevents.

## Foundation first (prerequisite) (1 misses)

- Ask 'which one makes the others pointless if missing?' = the foundation. No secure access → no remote work. Capacity is scale, not foundation.

## Vendor assurance = audit reports (1 misses)

- Validate a VENDOR against standards → read their independent AUDIT reports (SOC 2 Type II / ISO). You can't monitor inside their house.
