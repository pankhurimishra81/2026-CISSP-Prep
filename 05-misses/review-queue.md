# Review queue (weak themes)

> Source: CISSP Study Tracker (Claude Sheet), exported 25 Dec 2026. The live tracker stays the master copy.

Sorted by total misses. Say the master hook out loud.

| Theme | Domain | Total misses | Master hook |
| --- | --- | --- | --- |
| Architecture & system types | D3 | 17 | Embedded = computer hidden inside · Fog = hub, Edge = device · MDM → EMM → UEM · Break out = VM escape |
| Authentication, SSO & Kerberos | D5 | 15 | KRBTGT = Golden · Are = biometrics · Fake server → mutual auth · Satisfy EVERY requirement |
| Network protocols & services | D4 | 14 | DNSSEC verifies; DoH hides · IGMP = Multicast Party · SIP dials, RTP talks · Count the needs = count the answers |
| Segmentation & NAT | D4 | 13 | Switch splits, Mask makes, Router relays · VPN tunnels, doesn't segment · NAT hides, doesn't filter |
| Risk mgmt concepts & frameworks | D1 | 11 | One sentence: [Threat] exploits [Vulnerability] via [Exploit] → [RISK = possible bad outcome] to [Asset] · ARO is an ingredient; FAIR is the recipe · Defence in depth = series |
| Access control models | D5 | 11 | Owner decides = DAC; Organisation decides = MAC |
| BCP, backups & reliability | D7 | 9 | Differential = Double; Incremental = Include all · Vault bulk, Journal logs, Mirror live · Retire tape on errors |
| Identity federation | D5 | 9 | SAML speaks XML; OIDC speaks JSON · RFC 6749 = OAuth (authorisation) |
| Physical & environmental | D3/D7 | 8 | Physical = you can touch it · Dry = Discharge · Worst near EMI = UTP · Heartbeat stops = alarm |
| Sanitisation & remanence | D2 | 8 | Erase → Clear → Purge → Destroy · Degauss = magnets only · Optical = destroy |
| Software dev, SDLC & DB | D8 | 7 | CMM: I Repeat, Document, Measure, Optimise · Simultaneous edits need a Lock · Absolutes = wrong |
| Laws, licences & export | D1 | 7 | FERPA schools, HIPAA health, GLBA banks · Big money = contract, box = shrink-wrap, online = click-wrap · Could it help an adversary? Controlled |
| Wireless | D4 | 7 | Tea, Coffee, Sugar (TKIP, CCMP, SAE) · Hop → Spread → Orthogonal · Air Avoids, Cable Catches |
| Firewalls, IDS & filtering | D4/D7 | 7 | Which direction? DLP = exit, DDoS = front door · Egress = outbound · Log on workstation = host FW |
| Crypto: modes & attacks | D3 | 7 | Counter = parallel; chain = serial · Temporal → replay |
| VPN & IPsec | D4 | 6 | Transport = Two hosts; Tunnel = Tie networks · L2TP has no padlock → IPsec · IPsec = Layer 3 |
| Third-party & vendor mgmt | D1 | 6 | Third party = outside · Many vendors, one dashboard = VMS · Interview + observe = on-site · FedRAMP = federal cloud |
| Evidence & investigations | D7 | 6 | Voluntary → Subpoena → Warrant → Exigent · Blocker blocks, hash proves · Parol ≈ oral |
| AAA & accountability | D5 | 6 | Identify → Authenticate → Authorise → Account · Logs are the tool; accountability is the goal |
| Attack categories & motives | D1/D7 | 6 | Follow the money: gain, save or sell = Financial · Hurt them = Grudge · For fun = Thrill · Secrets = Business/Military |
| Crypto: which key | D3 | 6 | I sign with MY private; I lock for YOU with YOUR public |
| Testing methods | D6 | 5 | Black = Blind, Gray = Glimpse, White = Wide open · No code + running app = DAST · No written approval = attack |
| Data roles & labelling | D2 | 5 | Owner decides, Custodian does · The stem's odd detail is the answer |
| DR tests & exercises | D7 | 5 | Read → Walk → Simulate → Parallel → Full · Primary OFF = Full interruption · Practise, don't just read |
| Crypto: key counts | D3 | 5 | Circle the crypto type first · Asymmetric 2n · Symmetric n(n−1)/2 · 'Private key crypto' = symmetric |
| Secure design principles | D3 | 5 | Out-of-box deny = secure defaults · Principles are not slogans |
| Baselines, scoping & tailoring | D2 | 5 | Scope = Subtract; Tailor = Tweak |
| Identity mgmt models | D5 | 5 | MOST control = on-prem · Many orgs = cloud · One org, two homes = hybrid |
| Risk maths | D1 | 4 | SLE = AV × EF (no probability) · ALE = SLE × ARO · Asked SLE or ALE? Count the zeros |
| Scanners & vuln mgmt | D6 | 4 | Nmap maps ports; Nessus names vulns · CVE Vuln, CCE Config, CPE Platform · ACK = already connected |
| Ports | D4/D5 | 4 | Kerberos 88 · RADIUS 1812/1813 · TACACS+ 49 · L2TP 1701 · The world sees only 80/443 |
| Standard of proof | D7 | 4 | Jail = Doubt; Money = More-likely |
| NAC & 802.1X | D4 | 4 | Only authenticated devices = 802.1X · Agentless scans, can't fix |
| Data protection & states | D2 | 4 | Rest sitting, Transit travelling, Use working · Pseudo = real name in a drawer · DRM = copyright |
| Audit & log review | D6 | 3 | Board → independent auditor · Fair sample = random · Clipping = threshold |
| Remote access | D4 | 3 | Cause = what the stem says · Service-specific, remote control, remote node, screen scraping |
| Ethics (ISC2 + RFC 1087) | D1 | 3 | ISC2 canons: Public, Public, Principal, Professional · RFC 1087: don't be 'A DWIP' (Access, Disrupt, Waste, Integrity, Privacy of users) |
| Asset management | D2/D7 | 3 | Goal = purpose, not a task · Tools see boxes, people run processes |
| Due care vs due diligence | D1 | 2 | Diligence = homework; Care = action · Care is shown by audits |
| Incident response | D7 | 2 | D-R-M-R-R-R-L · Stop the bleeding before you call the family |
| Cloud models | D3 | 2 | IaaS = I patch it all · Shared by similar orgs = community |
| Threat modelling | D1 | 2 | Assets, Attackers, Apps · DREAD Rates, STRIDE Sorts |
| Control types | D1 | 2 | Stop = preventive, spot = detective · Correct the wound; Recover the body |
| HOW TO USE (15 min every morning) |  |  |  |
| 1. Take the top 5 UNTICKED themes. 2. Cover column F, say the hook from memory. 3. Open the rows in column G, read only the Hook column. 4. Tick ✓ only when you can explain it to someone without looking. |  |  |  |
| New misses: fill Theme + Hook in Test Misses (columns J–K); the counts update by themselves. Re-sort this tab by Total when it changes. |  |  |  |
| COLOURS ON EVERY TAB: red = your most-missed themes, orange = repeated, yellow = missed once or twice. Key Concepts and Glossary now have a 'Times missed (live)' column that updates by itself; Exam Mindset and Ports show which rules/ports you broke. Filter any tab by colour column to study just the red rows. |  |  |  |
